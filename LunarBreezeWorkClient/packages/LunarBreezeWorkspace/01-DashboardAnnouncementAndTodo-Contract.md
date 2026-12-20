# `01-DashboardAnnouncementAndTodo` · 工作台态势、行锁原子已读公告与个人待办 CRUD 契约

## 对应未来源码文件（`Sources/LunarBreezeWorkspace/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/WorkspaceModule.swift` — 实现 `FeatureModuleContract`（`.workspace`）与依赖装配入口
- `Public/RequestToken.swift` — 单调递增世代请求取消令牌（防止并发刷新与高频输入时迟到旧响应覆盖新状态）
- `Public/WorkspaceError.swift` — 工作台、公告、待办与联邦检索统一领域错误枚举
- `Stores/WorkspaceDashboardStore.swift` — 工作台四合一态势、行锁原子已读公告与个人待办完整 CRUD 状态机
- `Views/WorkspaceDashboardView.swift`、`Views/AnnouncementSheetView.swift` — 工作台主页与企业置顶公告详情弹窗
- `Components/MetricTileView.swift`、`Components/AnnouncementBannerView.swift`、`Components/TodoQuickListView.swift` — 液态玻璃指标磁贴、公告横幅与待办速办组件

## Swift 6 公开接口契约
```swift
public enum WorkspaceError: Error, Sendable, Equatable {
    case staleOrCancelledRequest(RequestToken)
    case invalidTodoPriority(String)
    case emptyQueryRejected
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 单调递增并发请求取消令牌（本地非 Codable 值类型，供工作台刷新、待办列表与 ⌘K 双路联邦搜索统一防旧覆盖）。
public struct RequestToken: Sendable, Equatable, Comparable, Hashable {
    public let sequence: UInt64
    public init(sequence: UInt64)
    public static func < (lhs: RequestToken, rhs: RequestToken) -> Bool { lhs.sequence < rhs.sequence }
}

public struct WorkspaceSummarySnapshot: Sendable, Equatable {
    public let pendingApprovalCount: Int
    public let unreadMessageCount: Int
    public let pendingTodoCount: Int
    public let todayAttendanceLabel: String
    public let recentWikiDocIDs: [Int64] // 最近 8 篇有权限文档 ID（点击经 AppRoute.wikiDocument 零横向耦合跳转）
}

@MainActor
public protocol WorkspaceDashboardManaging {
    func issueNextRequestToken() -> RequestToken

    /// 绑定 RequestToken 拉取工作台四合一聚合态势；若返回时 token < currentLatestToken 则静默丢弃旧快照。
    func refreshSummary(token: RequestToken) async throws(WorkspaceError) -> WorkspaceSummarySnapshot

    /// 企业公告分页列表、按需解封详情、发布与删除（对接 L0 AnnouncementItemSummary / AnnouncementDetailDTO）：
    func fetchAnnouncements(page: Int, pageSize: Int) async throws(WorkspaceError) -> PageSlice<AnnouncementItemSummary>
    func fetchAnnouncementDetail(id: Int64) async throws(WorkspaceError) -> AnnouncementDetailDTO
    func publishAnnouncement(
        title: String,
        contentUTF8: borrowing SecureBuffer,
        level: String,
        pinned: Bool
    ) async throws(WorkspaceError) -> Int64
    func deleteAnnouncement(id: Int64) async throws(WorkspaceError)

    /// 企业置顶公告已读回写（POST /api/notices/{id}/read）：
    /// 对接服务端双模 rowWriteLockClause 行锁原子去重写入已读记录并更新阅读计数，支持多端重复并发点击 100% 幂等零重计。
    func markAnnouncementRead(id: Int64) async throws(WorkspaceError)

    /// 个人待办（todo_item）完整 CRUD（标题内容以 borrowing SecureBuffer 承载提交至服务端 [L4 Enc]，免普通 String 明文常驻）：
    func fetchTodos(includeCompleted: Bool, token: RequestToken) async throws(WorkspaceError) -> [TodoItemDTO]
    func createTodo(
        title: borrowing SecureBuffer,
        priority: String,
        dueDateEpochMs: Int64?
    ) async throws(WorkspaceError) -> TodoItemDTO
    func updateTodo(
        id: Int64,
        title: borrowing SecureBuffer,
        priority: String,
        dueDateEpochMs: Int64?
    ) async throws(WorkspaceError) -> TodoItemDTO
    func toggleTodo(id: Int64) async throws(WorkspaceError) -> TodoItemDTO
    func deleteTodo(id: Int64) async throws(WorkspaceError)
}
```

## 前置条件与安全不变量
- **`RequestToken` 单调防回退不变量**：`WorkspaceDashboardStore` 维护单调递增 `latestSummaryToken` 与 `latestTodoQueryToken`；任何晚于新令牌返回的在途响应必须抛出 `.staleOrCancelledRequest(token)` 或丢弃，严禁回退 UI 状态。
- **公告行锁原子去重幂等不变量**：同一员工在多台设备同时打开同一置顶公告触发 `markAnnouncementRead(id:)` 时，服务端凭行级写锁原子去重，客户端本地已读集合保证幂等收敛。
- **临时聊天严禁入待办不变量**：本模块的 `createTodo` 仅接受用户在工作台主动录入或来自普通持久会话的显式转待办，独立临时聊天消息在源头硬禁写入 `todo_item` 表。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`createTodo` / `updateTodo` 接收的 `title: borrowing SecureBuffer` 在序列化封装进轨道二会话密文后立即在输入组件栈帧内 `zeroizeNow()`；收到 `VaultLifecycleController` 锁屏事件 `< 5ms` 清空内存中已加载的待办明文片段与工作台态势快照。
- **离线单元测试注入边界**：注入可控制响应延迟顺序的 `EncryptedTransporting` Mock，断言 ① 先发 `token(1)` 慢响应、后发 `token(2)` 快响应时，最终工作台与待办列表 100% 锁定为 `token(2)` 数据；② 连续两次调用 `markAnnouncementRead(id:)` 幂等无错；③ 待办增查改翻转删五项 CRUD 完整闭环。
