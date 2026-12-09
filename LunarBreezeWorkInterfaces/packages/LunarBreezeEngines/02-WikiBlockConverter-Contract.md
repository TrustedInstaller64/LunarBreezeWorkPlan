# `02-WikiBlockConverter` · `WikiBlock` 双向无损转换器契约

## 对应未来源码文件（`Sources/LunarBreezeEngines/WikiConverter/`）
- `WikiBlockToMarkdown.swift`、`MarkdownToWikiBlock.swift`
- `WikiBlockToHTML.swift`、`HTMLSanitizerRules.swift`
- `WikiTOCExtractor.swift` — 实时标题大纲提取器

## Swift 6 公开接口契约
```swift
public struct WikiTOCItem: Sendable, Equatable, Identifiable {
    public let id: UUID     // 对应 WikiBlock.id
    public let level: Int   // 1...3
    public let title: String
}

public protocol WikiDocumentConverting: Sendable {
    func markdown(from blocks: [WikiBlock]) -> String
    func blocks(fromMarkdown markdown: String) -> [WikiBlock]
    /// 仅放行 http/https 与站内 /api/drive/files/ 或 lbvault:// 安全图片源。
    func sanitizedHTML(from blocks: [WikiBlock]) -> String
    func extractTOC(from blocks: [WikiBlock]) -> [WikiTOCItem]
    func extractPlainText(from blocks: [WikiBlock]) -> String
}
```

## 安全不变量
- 转换 HTML 时严格过滤 `<script>`、事件属性（`on*`）、`javascript:` 与 `data:text/html` URI，防范 XSS 注入。
