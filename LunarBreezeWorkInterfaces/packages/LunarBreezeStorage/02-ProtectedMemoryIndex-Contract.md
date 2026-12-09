# `02-ProtectedMemoryIndex` · 受保护内存全文倒排索引契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/Actors/`）
- `MemorySearchIndexing.swift` — 公开内存搜索协议
- `ProtectedMemorySearchIndex.swift` — 仅驻留内存页（绝不落盘 SQLite FTS5）的分词倒排 `actor`

## Swift 6 公开接口契约
```swift
public enum LocalIndexedAssetKind: String, Sendable {
    case chatMessageText, voiceTranscript, personalDriveFilename
}

public struct LocalSearchHit: Sendable, Identifiable, Equatable {
    public let id: String
    public let kind: LocalIndexedAssetKind
    public let conversationID: Int64?
    public let targetID: Int64
    public let sortBucket: Int64
    public let relevanceScore: Double
    /// 不直接携带明文摘要 String；UI 通过密文切片按需光栅化渲染高亮片段。
    public let encryptedSnippetRef: UUID
}

public protocol MemorySearchIndexing: Sendable {
    /// 前置条件：独立临时聊天（isTemporarySession == true）严禁调用此方法入全局搜索索引，确保临时对话无痕隔离。
    func indexTokens(assetID: String, kind: LocalIndexedAssetKind, plaintext: borrowing SecureBuffer, meta: (Int64?, Int64, Int64)) async
    func search(query: borrowing SecureBuffer, limit: Int) async -> [LocalSearchHit]
    func removeIndexedAsset(assetID: String) async
    func removeConversationAssets(conversationID: Int64) async
    /// 订阅 VaultLifecycleController 零化事件，< 5ms 清零全部内存词典与 PostingList。
    func wipeAllMemoryEntries() async
}
```
