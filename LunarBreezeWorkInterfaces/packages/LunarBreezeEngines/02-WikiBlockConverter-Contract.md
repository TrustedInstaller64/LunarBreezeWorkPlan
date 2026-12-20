# `02-WikiBlockConverter` · `WikiBlock` 双向无损转换器契约

## 对应未来源码文件（`Sources/LunarBreezeEngines/WikiConverter/`）
- `WikiBlockToMarkdown.swift`、`MarkdownToWikiBlock.swift`
- `WikiBlockToHTML.swift`、`HTMLSanitizerRules.swift`
- `WikiBlockThreeWayMerger.swift` — 基于 `WikiBlock.id` 的离线/乐观锁 `409` 块级三路合并器
- `WikiTOCExtractor.swift` — 实时标题大纲提取器

## Swift 6 公开接口契约
```swift
public struct WikiTOCItem: Sendable, Equatable, Identifiable {
    public let id: UUID     // 对应 WikiBlock.id
    public let level: Int   // 1...3
    public let title: String
}

public struct WikiBlockConflictPair: Sendable, Equatable, Identifiable {
    public let id: UUID
    public let baseBlock: WikiBlock?
    public let remoteBlock: WikiBlock?
    public let localBlock: WikiBlock?
}

public enum WikiBlockMergeResult: Sendable, Equatable {
    case cleanlyMerged([WikiBlock])
    case blockConflicts(mergedDraft: [WikiBlock], conflicts: [WikiBlockConflictPair])
}

public protocol WikiDocumentConverting: Sendable {
    func markdown(from blocks: [WikiBlock]) -> String
    func blocks(fromMarkdown markdown: String) -> [WikiBlock]
    /// 仅放行 http/https 与站内 /api/drive/files/ 或 lbvault:// 安全图片源。
    func sanitizedHTML(from blocks: [WikiBlock]) -> String
    func extractTOC(from blocks: [WikiBlock]) -> [WikiTOCItem]
    func extractPlainText(from blocks: [WikiBlock]) -> String
    /// 当客户端断网 > 45s 或并发保存收到 Int64 expectedVersion 409 冲突载荷时，按 WikiBlock.id 自动合并不同段落块并精准高亮同块冲突（彻底废除盲目丢失他人修改的 forceOverwrite）。
    func mergeBlocksThreeWay(
        base: [WikiBlock],
        remoteMain: [WikiBlock],
        localDraft: [WikiBlock]
    ) -> WikiBlockMergeResult
}
```

## 前置条件与安全不变量
- **XSS 净化白名单不变量**：转换 HTML 时严格过滤 `<script>`、`<iframe>`、事件属性（`on*`）、`javascript:` 与 `data:text/html` URI，仅放行合法的 `http/https` 与站内受 `WIKI_MEDIA` 空间 ACL 保护的媒体引用。
- **块级无损合并与禁强覆不变量**：正交修改不同 `WikiBlock.id` 的节点自动保序合入 `.cleanlyMerged`；两人同时编辑同一 `WikiBlock.id` 必返回 `.blockConflicts` 供用户在双栏视图手动裁决。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：服务端与客户端在完成 HTML 净化、L4 压缩加密或视图快照渲染后，不得将明文 `blocks` 缓存至未受锁屏清零管控的全局静态单例。
- **离线单元测试注入边界**：`WikiBlockConverterTests` 必测恶意 `<img src=x onerror=alert(1)>` 净化剥离、Markdown 往返幂等性，以及双人并发增删改 `WikiBlock` 的三路自动合入与同块冲突定位。
