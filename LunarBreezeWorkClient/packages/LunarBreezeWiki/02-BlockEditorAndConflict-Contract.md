# `02-BlockEditorAndConflict` · 块级编辑器、心跳锁释放、`Int64` 三路合并与 `WIKI_MEDIA` 契约

## 对应未来源码文件（`Sources/LunarBreezeWiki/Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Stores/WikiEditorStore.swift` — 维护本地编辑基准快照 `baseBlocks`、`45s` 心跳续期/退出显式释放、乐观锁 `409` / 断网 `> 45s` 重连触发 L0 `WikiDocumentConverting.mergeBlocksThreeWay` 状态机
- `Stores/WikiMediaLoaderStore.swift` — `WIKI_MEDIA` 私有加密配图上传（返回 `DriveFileDTO`）与实时 `wiki_space_acl` 鉴权换取短期 `X-LB-Capability` 流票据解入 `SecureBuffer` 加载器
- `Views/WikiBlockEditorView.swift`、`Views/WikiConflictMergeSheet.swift`、`Views/WikiRevisionHistoryView.swift`
- `Components/SlashCommandPopover.swift`、`Components/DocumentTOCPanel.swift`、`Components/WikiBlockRowView.swift`

## Swift 6 公开接口契约
```swift
/// Wiki 保存结果（非跨网 Codable 类型）：硬禁无锁强制覆盖，409 冲突一律走 WikiBlock.id 块级三路合并或双栏同块手动裁决。
public enum WikiSaveOutcome: Sendable, Equatable {
    case saved(newVersion: Int64)
    /// 收到 409 WikiConflictPayloadDTO 或断网 > 45s 重连后，经 L0 mergeBlocksThreeWay 自动保序合并正交段落并以 latestVersion: Int64 提交成功。
    case autoMergedCleanly(newVersion: Int64, mergedBlocks: [WikiBlock])
    /// 双人同时修改同一 WikiBlock.id：产出已合并无冲突段落草稿与同块冲突对列表，驱动双栏冲突视图手动裁决。
    case requiresManualBlockResolution(
        conflictPayload: WikiConflictPayloadDTO,
        mergedDraft: [WikiBlock],
        blockConflicts: [WikiBlockConflictPair]
    )
}

@MainActor
public protocol WikiDocumentEditing {
    /// 打开文档加载元数据与最新解密块列表（返回 L0 WikiDocContentDTO，并在本地冻结 baseBlocks 与 expectedVersion: Int64）。
    func loadDocument(docID: Int64) async throws(WikiClientError) -> WikiDocContentDTO

    /// 进入编辑态定期发送心跳锁（TTL 45s），返回当前同屏编辑同事显示名列表。
    func sendLockHeartbeat(docID: Int64) async throws(WikiClientError) -> [String]

    /// 退出编辑页、切换文档或窗口关闭时显式释放服务端心跳锁（DELETE /api/wiki/docs/{id}/lock）。
    func releaseEditHeartbeat(docID: Int64) async throws(WikiClientError)

    /// 乐观锁保存文档（全量统一 expectedVersion: Int64，无任何跳过版本校验的强覆参数）：
    /// 若服务端返回 409（携带 WikiConflictPayloadDTO）或客户端检测到断网 > 45s 重连，立即调用 L0 WikiDocumentConverting.mergeBlocksThreeWay(base:remoteMain:localDraft:) 按 WikiBlock.id 执行块级三路合并。
    func saveDocument(
        docID: Int64,
        blocks: [WikiBlock],
        expectedVersion: Int64
    ) async throws(WikiClientError) -> WikiSaveOutcome

    /// 用户在双栏冲突面板逐块完成同块冲突裁决后，绑定 conflictPayload.latestVersion (Int64) 重新执行乐观锁提交。
    func submitResolvedConflictBlocks(
        docID: Int64,
        resolvedBlocks: [WikiBlock],
        latestExpectedVersion: Int64
    ) async throws(WikiClientError) -> WikiSaveOutcome

    /// 回滚至指定历史快照（绑定 expectedCurrentVersion: Int64 执行原子乐观锁校验防无锁强覆），返回递增后的新 version: Int64 WikiDocDTO。
    func restoreRevision(
        docID: Int64,
        revisionID: Int64,
        expectedCurrentVersion: Int64
    ) async throws(WikiClientError) -> WikiDocDTO

    /// 配图严格以随机 32B FileKey 加密为 .lbvault 上传至隐藏空间 WIKI_MEDIA 并绑定所属 wikiSpaceID（complete 时经轨道二会话将 32B FileKey 交服务端 L4 封存于 drive_file.encrypted_meta_blob；严禁暴露在普通云盘列表或生成分享外链），返回完整 DriveFileDTO。
    func uploadPrivateWikiImage(
        docID: Int64,
        imagePlaintext: borrowing SecureBuffer,
        filename: String,
        mimeType: String
    ) async throws(WikiClientError) -> DriveFileDTO

    /// 加载 WIKI_MEDIA 加密配图：经服务端实时核验当前用户对该空间的 wiki_space_acl 读权限后，从轨道二回包 IssuedStreamCapabilityDTO 取得短期 X-LB-Capability 流票据与 wikiMediaFileKey32B（即刻拷入锁页 SecureBuffer 并抹零传输缓冲），拉取 .lbvault 解密供 EncryptedImageView 渲染。
    func loadPrivateWikiImage(
        docID: Int64,
        mediaFileID: Int64
    ) async throws(WikiClientError) -> SecureBuffer

    func importMarkdown(
        spaceID: Int64,
        markdownUTF8: borrowing SecureBuffer,
        filename: String
    ) async throws(WikiClientError) -> WikiDocDTO
}
```

## 前置条件与安全不变量
- **零无锁强覆与块级三路合并闭环不变量**：客户端与线级契约**彻底移除无锁强制覆盖机制**；每次打开文档加载成功时冻结本地 `baseBlocks` 与 `expectedVersion: Int64`；当 `saveDocument(docID:blocks:expectedVersion:)` 收到 HTTP `409`（`WikiConflictPayloadDTO`）或离线重连间隔 `> 45s` 时，必须调用 L0 `WikiDocumentConverting.mergeBlocksThreeWay`——不同 `WikiBlock.id` 的增删改自动无损合入，同一 `WikiBlock.id` 的并发修改必返回 `.requiresManualBlockResolution` 交由用户裁决，100% 杜绝静默覆盖他人段落。
- **心跳锁显式释放不变量**：`WikiBlockEditorView.onDisappear` 与切换文档分支必须调用 `releaseEditHeartbeat(docID:)` 立即消除同屏占用提示（异常断电由服务端 `45s` TTL 兜底回收）。
- **`WIKI_MEDIA` 实时空间 ACL 流桥接不变量**：`WIKI_MEDIA` 配图绝不生成静态公开 URL 或云盘分享口令；每次渲染前必须经控制面实时核验 `wiki_space_acl` 换取绑定 `storageBlobUUID` 的短期 `X-LB-Capability` Header 流票据（人员被移出知识空间 ACL 后，既有文档内嵌图片流访问即刻被 `403` 阻断）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`uploadPrivateWikiImage` 与 `loadPrivateWikiImage` 的图片明文字节全程驻留于锁页 `SecureBuffer`，转交 `EncryptedImageView` 生成位图纹理或分片加密完结后立即在 `defer` 内调用 `zeroizeNow()`；锁屏 `< 5ms` 零化时同步销毁编辑器 `baseBlocks` / 草稿内存树与已解码 `CGImage`。
- **离线单元测试注入边界**：`WikiEditorConflictAndMediaTests` 注入 Mock `EncryptedTransporting` 与真实 L0 `WikiDocumentConverting`，验证 ① A/B 基于 `expectedVersion: Int64 = 10` 分别修改第 1 段与第 3 段，慢提交方收到 `409` 后自动三路合并升至 `version = 12`；② A/B 同改同一 `WikiBlock.id` 精准返回 `.requiresManualBlockResolution`；③ 退出编辑器 100% 触发 `DELETE /api/wiki/docs/{id}/lock`；④ 被撤销 `wiki_space_acl` 后调用 `loadPrivateWikiImage` 100% 抛出 `.mediaSpaceACLRejected`。
