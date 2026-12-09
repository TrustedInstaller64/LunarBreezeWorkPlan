# `01-DualEncryptedStore` · 互斥双容器全密文存储契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/SwiftDataModels/`、`Containers/`、`Actors/`）
- `StorageError.swift` — 持久化错误枚举
- `EncryptedChatThreadModel.swift`、`EncryptedMessageArchiveModel.swift`、`EncryptedPersonalDraftModel.swift`（子 Schema A：禁用 `@Attribute(.unique)`、全默认值、全 Optional 关系）
- `EncryptedRuntimeCacheModel.swift`（子 Schema B：启用 `@Attribute(.unique) var cacheKey: String`）
- `ChatBackupContainerFactory.swift`（`cloudKitDatabase: .private("iCloud.<ORG_IDENTIFIER>.LunarBreezeWork")`）
- `RuntimeCacheContainerFactory.swift`（`cloudKitDatabase: .none`，按 `<tenantHash>_<userId>.store` 物理隔离）
- `ChatArchiveActor.swift`、`RuntimeCacheActor.swift`（`@ModelActor` 后台串行读写）

## Swift 6 公开接口契约
```swift
public enum StorageError: Error, Sendable, Equatable {
    case containerInitializationFailed(String)
    case vaultLocked
    case recordCorrupted(UUID)
    case diskPurgeFailed(String)
}

public protocol ChatArchiveStoring: Sendable {
    /// 幂等合并：按 (tenantHash, ownerUserID, clientMessageUUID) 查重，杜绝 CloudKit 重复行。
    /// 硬性隔离铁律：当 slice.isTemporarySession == true（独立临时聊天）时，严禁写入 CloudKit PersonalChatBackup（杜绝 iCloud 云端备份复活）！仅允许暂存于纯本地非同步 CompanyRuntimeCache。
    func upsertEncryptedMessage(_ slice: EncryptedMessageSlice, tenantHash: String, ownerUserID: Int64) async throws(StorageError)
    func fetchEncryptedTimeline(
        tenantHash: String, ownerUserID: Int64, conversationID: Int64, beforeSortBucket: Int64?, limit: Int
    ) async throws(StorageError) -> [EncryptedMessageSlice]
}

public protocol RuntimeCacheStoring: Sendable {
    func putEncryptedCache(key: String, kind: Int, sealedBlob: Data, sortBucket: Int64) async throws(StorageError)
    func getEncryptedCache(key: String) async throws(StorageError) -> Data?
    /// 独立临时会话点击「结束临时聊天」或闲置 24h 到期时：零字节覆写并连根删除本地暂存行、会话条目及本地 IM_EPHEMERAL_ATTACHMENT .lbvault 缓存块（本地 SQLite 强制开启 PRAGMA secure_delete = ON）。
    func purgeTemporaryConversationLocally(tenantHash: String, conversationID: Int64, attachmentUUIDs: [UUID]) async throws(StorageError)
    /// 切号、退登或收到 401 设备吊销时，卸载容器并物理抹除 .store / -wal / -shm。
    func purgeTenantCacheFiles(tenantHash: String, userID: Int64) async throws(StorageError)
}
```
