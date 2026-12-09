# `02-BlockEditorAndConflict` · 块级编辑器与乐观锁冲突契约

## 对应未来源码文件（`Sources/LunarBreezeWiki/Stores/`、`Views/`、`Components/`）
- `Stores/WikiEditorStore.swift`、`Views/WikiBlockEditorView.swift`、`Views/WikiConflictMergeSheet.swift`、`Views/WikiRevisionHistoryView.swift`
- `Components/SlashCommandPopover.swift`、`Components/DocumentTOCPanel.swift`、`Components/WikiBlockRowView.swift`

## Swift 6 公开接口契约
```swift
public enum WikiSaveOutcome: Sendable, Equatable {
    case saved(newVersion: Int64)
    case conflict(latestVersion: Int64, updatedByName: String, serverBlocks: [WikiBlock])
}

@MainActor
public protocol WikiDocumentEditing {
    /// 定期发送心跳锁返回当前同屏编辑同事姓名列表（TTL 45s）。
    func sendLockHeartbeat(docID: Int64) async throws -> [String]
    func releaseLock(docID: Int64) async
    func saveDocument(docID: Int64, title: String, blocks: [WikiBlock], expectedVersion: Int64, forceOverwrite: Bool, createRevision: Bool) async throws -> WikiSaveOutcome
    func restoreRevision(docID: Int64, revisionID: Int64) async throws -> WikiDocDTO
    /// 图片严格上传至隐藏空间 WIKI_MEDIA 并绑定 wikiSpaceId，严禁暴露在云盘列表或生成外链。
    func uploadPrivateWikiImage(docID: Int64, imageData: Data, mimeType: String) async throws -> UUID
    func importMarkdown(spaceID: Int64, markdownText: String, filename: String) async throws -> WikiDocDTO
}
```
