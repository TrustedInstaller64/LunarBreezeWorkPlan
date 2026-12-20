# `01-DualEncryptedStore` · 互斥双容器全密文存储、Linux 加密 SQLite 与 NSE 轻量队列契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/SwiftDataModels/`、`Containers/`、`Actors/`）
- `StorageError.swift` — 持久化、NSE 隔离门禁、云盘热集配额与同卷安全校验错误枚举
- `EncryptedChatThreadModel.swift`、`EncryptedMessageArchiveModel.swift`、`EncryptedPersonalDraftModel.swift` — `#if canImport(SwiftData)` 子 Schema A（禁用 `@Attribute(.unique)`、全默认值、全 Optional 关系）
- `EncryptedRuntimeCacheModel.swift` — `#if canImport(SwiftData)` 子 Schema B（启用 `@Attribute(.unique) var cacheKey: String`）
- `ChatBackupContainerFactory.swift`、`RuntimeCacheContainerFactory.swift` — `#if canImport(SwiftData)` Apple 双独立 `ModelContainer` 工厂（内置 `.appex` 扩展进程阻断哨兵）
- `ChatArchiveActor.swift`、`RuntimeCacheActor.swift` — `#if canImport(SwiftData)` `@ModelActor` 后台串行存储实现
- `LinuxEncryptedSQLiteStore.swift` — `#if !canImport(SwiftData)` Linux `lbw` 对称加密 `SQLite3` 双库引擎（强制 `PRAGMA secure_delete = ON`）
- `NSEPendingCiphertextQueue.swift` — 基于 App Group POSIX `flock` 文件锁的纯追加原始密文队列（零 `SwiftData` 依赖，专供 iOS NSE 安全暂存与主进程唤醒单点提交）

## Swift 6 公开接口契约
```swift
public enum StorageError: Error, Sendable, Equatable {
    case containerInitializationFailed(String)
    /// 明令禁止 iOS NotificationServiceExtension (.appex) 挂载任何 SwiftData 容器（防 0xdead10cc 崩溃与 24MiB OOM）。
    case nseSwiftDataMountForbidden
    case vaultLocked
    case recordCorrupted(UUID)
    case activeHotsetQuotaExceeded(limitBytes: Int64, requestedBytes: Int64)
    case crossFilesystemOrSymlinkEscapeBlocked(path: String)
    case documentMergeFailed(DocumentMergeError)
    case cryptoFailed(CryptoError)
    case generationTokenInvalidated
    case diskPurgeFailed(String)
}

public protocol ChatArchiveStoring: Sendable {
    /// 幂等合并：按 (tenantHash, ownerUserID, clientMessageUUID) 查重，杜绝 CloudKit 重复行。
    /// 硬性隔离铁律：当 slice.isTemporarySession == true（独立临时聊天）时，严禁写入 CloudKit PersonalChatBackup（杜绝 iCloud 云端备份复活），仅允许暂存于纯本地非同步 CompanyRuntimeCache。
    func upsertEncryptedMessage(_ slice: EncryptedMessageSlice, tenantHash: String, ownerUserID: Int64) async throws(StorageError)
    func fetchEncryptedTimeline(
        tenantHash: String, ownerUserID: Int64, conversationID: Int64, beforeSortBucket: Int64?, limit: Int
    ) async throws(StorageError) -> [EncryptedMessageSlice]
}

public protocol RuntimeCacheStoring: Sendable {
    func putEncryptedCache(key: String, kind: Int, sealedBlob: Data, sortBucket: Int64) async throws(StorageError)
    func getEncryptedCache(key: String) async throws(StorageError) -> Data?
    /// 独立临时会话点击「结束临时聊天」或闲置 24h 到期时：零字节覆写并连根删除本地暂存行、会话条目及本地 IM_EPHEMERAL_ATTACHMENT .lbvault 缓存块（强制开启 PRAGMA secure_delete = ON）。
    func purgeTemporaryConversationLocally(tenantHash: String, conversationID: Int64, attachmentUUIDs: [UUID]) async throws(StorageError)
    /// 切号、退登或收到 401 设备吊销时，卸载容器并物理抹除 .store / -wal / -shm（或 Linux vault.db）。
    func purgeTenantCacheFiles(tenantHash: String, userID: Int64) async throws(StorageError)
}

/// iOS NotificationServiceExtension 暂存的原始密文记录（NSE 仅调用 peekReceivingKey 只读解密预览，绝不推进持久化棘轮状态；纯本地二进制帧落队列）。
public struct NSEQueuedCiphertextItem: Sendable, Equatable {
    public let tenantHash: String
    public let receivedAtEpochMs: Int64
    public let encryptedSlice: EncryptedMessageSlice
    public init(tenantHash: String, receivedAtEpochMs: Int64, encryptedSlice: EncryptedMessageSlice)
}

/// 免 SwiftData 的 App Group 文件锁轻量队列（彻底规避 NSE 后台挂起 SQLite 锁死 0xdead10cc 与 24MiB 内存溢出）。
public struct NSEPendingCiphertextQueue: Sendable {
    public init(appGroupQueueFileURL: URL)
    /// 供 iOS NSE 进程调用：仅入队持久会话原始密文帧（isTemporarySession == true 的临时会话仅脱敏提醒，硬禁入队落盘！），以 O_CREAT | O_APPEND + flock(LOCK_EX) 毫秒级写入并立即释放句柄。
    public func enqueueFromExtension(_ item: NSEQueuedCiphertextItem) throws(StorageError)
    /// 供主 App 唤醒/前台激活后单点调用：微秒级持锁将队列原子 rename 切为 .draining 快照并立即释放 flock（防跨 await 0xdead10cc），在锁外推进 SymmetricChainRatchetState 与落入双密文容器，成功后零字节覆写 unlink（离线重连对账发现服务端已不存在的本地 TEMPORARY_* 会话同步触发 6 点物理清零）。
    public func drainAndCommitInMainProcess(
        commitBatch: @Sendable ([NSEQueuedCiphertextItem]) async throws(StorageError) -> Void
    ) async throws(StorageError)
}
```

## 前置条件与安全不变量
- **iOS NSE 严禁挂载 `SwiftData` 硬门禁**：`ChatBackupContainerFactory` 与 `RuntimeCacheContainerFactory` 首行必校验当前 `Bundle.main.bundleURL.pathExtension != "appex"`；一旦在 NSE 扩展进程中误调用，立即确定性抛出 `.nseSwiftDataMountForbidden`。NSE 推送解密仅允许走 `LockedSlabArena` + `peekReceivingKey` 只读预览并将密文交由 `NSEPendingCiphertextQueue.enqueueFromExtension` 追加。
- **`#if canImport(SwiftData)` 与 Linux `SQLite3` 同义加密不变量**：无论 Apple 双 `ModelContainer` 还是 Linux `LinuxEncryptedSQLiteStore`，物理表均严禁包含任何明文业务文本列，且本地 SQLite 连接初始化必执行 `PRAGMA secure_delete = ON`。
- **临时会话零云同步不变量**：`slice.isTemporarySession == true` 的切片在 `ChatArchiveStoring` 入口处强制路由至纯本地非同步存储，CloudKit 私有库恒为 `0` 条临时聊天记录。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`upsertEncryptedMessage` / `putEncryptedCache` 仅接收已封装密文 `Data` 或 `EncryptedMessageSlice`；`NSEPendingCiphertextQueue.drainAndCommitInMainProcess` 在 `commitBatch` 完成后对队列日志文件先零字节覆写再 `ftruncate(..., 0)`。
- **离线单元测试注入边界**：Apple 端单测注入 `isStoredInMemoryOnly: true` 内存容器，Linux 端注入临时沙盒加密 `SQLite3` 文件；`NSEPendingQueueTests` 必测 16 并发进程/线程抢锁调用 `enqueueFromExtension` + 主进程单次 `drainAndCommitInMainProcess` 100% 保序无损提交且无 `0xdead10cc` 文件锁残留。
