# `02-InboxAndFederatedSearch` · 站内信箱与 `⌘K` 热投影双路联邦搜索契约

## 对应未来源码文件（`Sources/LunarBreezeWorkspace/Stores/`、`Views/`）
- `Stores/NotificationInboxStore.swift`、`Views/NotificationInboxView.swift` — 站内通知信箱分页加载、已读同步与跨模块 `AppRoute` 分发（含审批提醒、日程提醒与云盘冲突 `DRIVE_PR_CARD` 深链跳转）
- `Stores/FederatedSearchStore.swift` — 绑定 `RequestToken` 并发调度服务端锁页内存 `15min` 热投影 `/api/search` 与端侧 `ProtectedMemorySearchIndex` 的双路融合排序状态机
- `Views/SpotlightSearchOverlay.swift` — `⌘K` 液态玻璃全局搜索浮层（输入字节直入 `SecureBuffer`、无 `String` 堆泄漏渲染）

## Swift 6 公开接口契约
```swift
public enum FederatedSearchSource: String, Sendable, Equatable {
    /// 服务端锁页内存 15min 自动清零驱逐热投影索引（同事组织 / 审批 / 多维表 / Wiki / CRM 共 5 类非云盘 L4 资产）。
    case serverLockedHotProjection = "server_hot_projection"
    /// 客户端本地受保护锁页内存倒排索引（普通持久会话 E2EE 聊天正文 / 离线语音 transcript / 全三层 PERSONAL·DEPT·SHARED 云盘真实文件名）。
    case localProtectedMemoryIndex = "local_protected_memory"
}

public struct FederatedSearchResult: Sendable, Identifiable, Equatable {
    public let id: String
    public let source: FederatedSearchSource
    public let route: AppRoute
    /// 本地 E2EE 命中项仅存放 UUID 引用（UI 按需解密渲染），绝不存放聊天或云盘明文摘要 String。
    public let displayBadgeOrEncryptedRef: String
    public let score: Double
}

@MainActor
public protocol FederatedSearchCoordinating {
    /// 签发新一代单调搜索令牌，并同步取消前序未完成的本地检索与远端 /api/search 请求（联动服务端释放单用户搜索任务与全局解密信号量）。
    func issueNextSearchTokenAndCancelPrevious() -> RequestToken

    /// 绑定 RequestToken 双路并发联邦检索：
    /// ① 远端路请求 POST /api/search：命中服务端按操作者 DataScope 隔离的锁页内存 15min 自动清零驱逐热投影索引（解码 L0 [L4ScopedSearchHitDTO]，覆盖 5 类 L4 资产）；
    /// ② 本地路查询 MemorySearchIndexing：检索普通持久 E2EE 聊天、离线语音转写及全三层 [L3 E2EE] 云盘已同步文件名（独立临时聊天 100% 物理排除）；
    /// ③ 合并排序前强校验 token == currentActiveToken，迟到旧结果严禁覆盖新查询！
    func search(
        query: borrowing SecureBuffer,
        token: RequestToken
    ) async throws(WorkspaceError) -> [FederatedSearchResult]

    func fetchNotifications(
        unreadOnly: Bool,
        page: Int,
        pageSize: Int
    ) async throws(WorkspaceError) -> PageSlice<InboxNotificationSummary>
    func markNotificationRead(id: Int64) async throws(WorkspaceError)
    func markAllNotificationsRead() async throws(WorkspaceError)
}
```

## 前置条件与安全不变量
- **双路取消联动与防旧结果覆盖不变量**：每次用户在 `⌘K` 搜索框键入新字符必先调用 `issueNextSearchTokenAndCancelPrevious()` 终止旧 Swift Structured Concurrency 子任务（触发底层 HTTP 流关闭通知服务端 `/api/search` 立即中止该用户前序热投影扫描）；任何 `token != activeSearchToken` 的返回结果 100% 丢弃。
- **全云盘零服务端明文检索与临时聊天隔离不变量**：`SHARED / DEPT / PERSONAL` 三层云盘均为 `[L3 E2EE]`，服务端 `/api/search` 0% 触碰云盘文件名，全部云盘文件名检索 100% 由端侧 `.localProtectedMemoryIndex` 完成；独立临时无痕会话（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）零词条进入本地索引，搜索结果恒不可见。
- **零横向耦合深链跳转不变量**：点击任意 `FederatedSearchResult` 或站内通知（如云盘冲突 PR 通知映射 `AppRoute.drivePullRequest(prID:)`）统一向上层回调抛出 `result.route`，不横向依赖任何其他 L3 业务包。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：搜索关键词全程存放于 `query: borrowing SecureBuffer`，`⌘K` 浮层关闭、清空搜索框或触发锁屏 `< 5ms` 零化事件时立即对输入缓冲执行 `zeroizeNow()`（服务端热投影亦在闲置满 `15min` 后由服务端自动锁页清零驱逐）。
- **离线单元测试注入边界**：注入 `MemorySearchIndexing` Mock 与可控时序的 `EncryptedTransporting` Mock，断言 ① 连续三次击键发出的 `token(1), token(2), token(3)` 中，前两次请求被显式取消且即使模拟 `token(1)` 晚归也绝不污染 `token(3)` 的融合结果；② 本地结果仅暴露加密引用 UUID、零明文片段落入 `FederatedSearchResult`；③ 临时聊天注入测试夹具在搜索结果中命中数恒为 `0`。
