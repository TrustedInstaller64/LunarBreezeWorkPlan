# `02-ProtectedMemoryIndex` · 绑定抢占式零化总线的受保护内存全文倒排索引契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/Actors/`）
- `MemorySearchIndexing.swift` — 公开内存搜索协议与索引元数据描述符
- `LockedPostingArena.swift` — 基于 `Synchronization.Mutex` 托管 `SecureBuffer` 词典页与倒排列表页的锁页内存池（支持 `nonisolated` `< 5ms` 抢占清零）
- `ProtectedMemorySearchIndex.swift` — 仅驻留 `mlock` 内存页（绝不落盘 SQLite `FTS5`）且初始化即挂载至 `VaultLifecycleControlling` 同步零化总线的倒排检索引擎

## Swift 6 公开接口契约
```swift
public enum LocalIndexedAssetKind: String, Sendable {
    case chatMessageText
    case voiceTranscript
    /// 全三层云盘（PERSONAL / DEPT / SHARED）统一为 [L3 E2EE] 后，所有已同步目录树的真实文件名均在此受保护内存索引中承载 `⌘K` / `/search` 全局检索（服务端零文件名明文）。
    case driveFilename
}

public struct IndexedAssetMetadata: Sendable, Equatable {
    public let conversationID: Int64?
    public let targetID: Int64
    public let sortBucket: Int64
    public let encryptedSnippetRef: UUID
    public init(conversationID: Int64?, targetID: Int64, sortBucket: Int64, encryptedSnippetRef: UUID)
}

public struct LocalSearchHit: Sendable, Identifiable, Equatable {
    public let id: String
    public let kind: LocalIndexedAssetKind
    public let conversationID: Int64?
    public let targetID: Int64
    public let sortBucket: Int64
    public let relevanceScore: Double
    /// 不直接携带明文摘要 String；UI 按需定位密文切片借用渲染高亮片段。
    public let encryptedSnippetRef: UUID
}

public protocol MemorySearchIndexing: Sendable {
    /// 前置条件：独立临时聊天（isTemporarySession == true）严禁调用此方法入全局搜索索引，确保临时对话无痕隔离。
    func indexTokens(
        assetID: String,
        kind: LocalIndexedAssetKind,
        plaintext: borrowing SecureBuffer,
        metadata: IndexedAssetMetadata
    ) async

    func search(query: borrowing SecureBuffer, limit: Int) async -> [LocalSearchHit]
    func removeIndexedAsset(assetID: String) async
    func removeConversationAssets(conversationID: Int64) async

    /// 注册至 VaultLifecycleControlling.registerSynchronousZeroizeHook 抢占式同步零化总线：
    /// 收到锁屏/休眠/willResignActive 信号时绕过 Actor 排队，在 < 5ms 内同步原地清空全部 SecureBuffer 词典与倒排页！
    nonisolated func emergencyWipeSynchronously()

    /// 异步主动清空入口（内部直接复用 emergencyWipeSynchronously()）。
    func wipeAllMemoryEntries() async
}
```

## 前置条件与安全不变量
- **零磁盘 FTS 与零 `String` 词表不变量**：所有分词词元哈希、词典槽位与倒排 Posting 页 100% 驻留于 `SecureBuffer` 锁页内存（`#if os(Linux)` 附加 `MADV_DONTDUMP`），严禁将明文词元构造为 Swift `String` 放入标准库 `[String: [Int64]]` ARC 普通堆字典，亦严禁写入任何磁盘文件。
- **抢占式 `< 5ms` 同步零化联动不变量**：`ProtectedMemorySearchIndex` 在构造时必须向 `VaultLifecycleControlling` 注册 `registerSynchronousZeroizeHook`，确保 `emergencyZeroizeSynchronously` 触发的同一调用栈内同步执行 `emergencyWipeSynchronously()`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`indexTokens` / `search` 内部切分的瞬时 UTF-8 词元切片在函数栈帧结束时立即清零；锁屏、失焦超时、切号或退登触发 `emergencyWipeSynchronously()` 时，在 `< 5ms` 内对全部 `LockedPostingArena` 页执行 `MemoryZeroizer.wipe` 并归还锁页。
- **离线单元测试注入边界**：`ProtectedMemoryIndexTests` 注入 `VaultLifecycleController` 实例并写入 10,000 条中英文混合文档与三层云盘文件名，模拟后台检索并发进行时触发 `emergencyZeroizeSynchronously(reason: .screenLocked)`，断言耗时 `< 5ms`、词典页字节 100% 归零且 `search` 立即返回空数组。
