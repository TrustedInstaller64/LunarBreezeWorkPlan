# `02-InboxAndFederatedSearch` · 通知信箱与 `⌘K` 双路联邦搜索契约

## 对应未来源码文件（`Sources/LunarBreezeWorkspace/Stores/`、`Views/`）
- `Stores/NotificationInboxStore.swift`、`Views/NotificationInboxView.swift`
- `Stores/FederatedSearchStore.swift`、`Views/SpotlightSearchOverlay.swift`

## Swift 6 公开接口契约
```swift
public struct FederatedSearchResult: Sendable, Identifiable, Equatable {
    public let id: String
    public let source: String // "server_remote" | "local_encrypted_memory"
    public let route: AppRoute
    public let titleOrEncryptedRef: String
    public let score: Double
}

@MainActor
public protocol FederatedSearchCoordinating {
    /// 并发查询 ① 服务端 /api/search（同事/审批/多维表/Wiki/公共部门盘/CRM）
    /// ② 本地 MemorySearchIndexing（E2EE 聊天正文/语音 transcript/个人盘文件名）；
    /// 内置 RequestToken 取消机制，迟到旧结果严禁覆盖新查询。
    func search(query: borrowing SecureBuffer) async throws -> [FederatedSearchResult]
    func markAllNotificationsRead() async throws
}
```
