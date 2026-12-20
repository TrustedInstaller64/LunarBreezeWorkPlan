# `01-NoticeTodoAndScopedSearch` · 工作台态势、行锁去重公告、信箱、待办 CRUD 与 `ProtectedL4SearchProjectionActor` 热投影检索契约

## 对应未来源码文件（`Sources/ServerWorkspace/`）
- `WorkspaceDashboardAggregator.swift` — 待我审批计数、今日考勤打卡状态、未读置顶公告/站内通知计数与近期未完成待办四合一态势聚合器
- `AnnouncementAndInboxService.swift` — 第 12 表 `sys_announcement` 全量 CRUD + **`ParameterizedSQLSession.rowWriteLockClause` 行锁原子去重更新 `read_user_ids_json`**，以及第 13 表 `sys_notification` 列表与单条/全部已读服务
- `PersonalTodoService.swift` — 第 41 表 `todo_item` 仅本人可见全量 CRUD（`HLCInt64IDGenerator` 预生主键绑定 `todo_item|title|<id>` L4 AAD）
- `ProtectedL4SearchProjectionActor.swift` — **锁页内存（`SecureBuffer`）空闲 `15min` 自动清零驱逐热投影索引 Actor**（内置全局解密并发信号量防 CPU/锁页突发洪泛，支持单用户连续输入抢占取消检查）
- `DataScopeSearchService.swift` — 先按 `RBAC DataScope` 与 `wiki_space_acl` 在 SQL 层裁剪授权主键集、再经 `ProtectedL4SearchProjectionActor` 毫秒级匹配 5 类服务端 L4 资产（同事、审批单、多维表、Wiki、CRM）的 `/api/search` 服务
- `WorkspaceController.swift` — `/api/workspace/*`、`/api/notices/*`、`/api/todos/*` 与 `/api/search` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerWorkspaceError: Error, Sendable, Equatable {
    case permissionDenied
    case announcementNotFound(Int64)
    case notificationNotFound(Int64)
    case todoItemNotFound(Int64)
    case searchCancelledOrTimedOut
    case vaultSealed
    case persistence(PersistenceError)
}

// 跨网工作台与检索 DTO（L4SearchAssetCategory / WorkspaceDashboardSummary / AnnouncementItemSummary / InboxNotificationSummary）已统一归口至 L0 LunarBreezeModels。

/// 供顶层宿主 LunarBreezeServer 桥接至 ServerOrg / ServerApproval / ServerBitable / ServerWiki / ServerCRM 的热投影写穿失效协议（严守 S3 零横向 import 铁律）。
public protocol L4SearchProjectionInvalidating: Sendable {
    func invalidateProjectedRow(category: L4SearchAssetCategory, rowID: Int64) async
}

/// 驻留于锁页内存（SecureBuffer）、空闲满 15min 自动清零驱逐的 L4 轻量热投影索引 Actor（彻底根除 /api/search O(N) 全表重复解密风暴）。
public actor ProtectedL4SearchProjectionActor: L4SearchProjectionInvalidating {
    public static let defaultIdleEvictionSeconds: Int64 = 900 // 15min

    public init(
        l4Cipher: any L4ColumnSealing,
        maxConcurrentDecryptions: Int = 8,
        idleEvictionSeconds: Int64 = 900
    )

    /// 业务表发生更新或删除时即时写穿清零对应行热投影槽位。
    public func invalidateProjectedRow(category: L4SearchAssetCategory, rowID: Int64)

    /// 进程收到 SIGTERM 或保险库退守 SEALED 时 < 5ms 全量清零驱逐。
    public func purgeAllProjectionsImmediately()

    /// 仅针对已通过 SQL DataScope / ACL 预裁剪的 authorizedRowIDs 执行热投影命中或受全局信号量限流的按需 L4 解密加载；
    /// 逐批次执行 Task.checkCancellation()，若用户已敲入下一字符取消旧请求立即抛 .searchCancelledOrTimedOut 释放解密名额。
    public func filterMatchingRowIDs(
        category: L4SearchAssetCategory,
        authorizedRowIDs: [Int64],
        queryKeyword: borrowing SecureBuffer,
        limit: Int,
        fetchMissingCipherBlobs: @Sendable ([Int64]) async throws(PersistenceError) -> [Int64: Data]
    ) async throws(ServerWorkspaceError) -> [Int64]
}

public protocol WorkspaceAndNoticeManaging: Sendable {
    // MARK: - 个人工作台四合一态势聚合
    func fetchDashboardSummary(
        callerUserID: Int64,
        callerDeptID: Int64
    ) async throws(ServerWorkspaceError) -> WorkspaceDashboardSummary

    // MARK: - 企业公告全量 CRUD + rowWriteLockClause 行锁去重已读
    func listAnnouncements(
        callerUserID: Int64,
        page: Int,
        pageSize: Int
    ) async throws(ServerWorkspaceError) -> PageSlice<AnnouncementItemSummary>

    func getAnnouncementDetail(
        callerUserID: Int64,
        announcementID: Int64
    ) async throws(ServerWorkspaceError) -> AnnouncementDetailDTO

    func getAnnouncementDecryptedContent(
        callerUserID: Int64,
        announcementID: Int64
    ) async throws(ServerWorkspaceError) -> SecureBuffer

    func createAnnouncement(
        actorUserID: Int64,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        title: String,
        contentUTF8: borrowing SecureBuffer,
        level: String,
        pinned: Bool
    ) async throws(ServerWorkspaceError) -> Int64

    func updateAnnouncement(
        actorUserID: Int64,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        announcementID: Int64,
        title: String,
        contentUTF8: borrowing SecureBuffer,
        level: String,
        pinned: Bool
    ) async throws(ServerWorkspaceError)

    func deleteAnnouncement(
        actorUserID: Int64,
        callerRoleCode: String,
        callerPerms: Set<RBACPermission>,
        announcementID: Int64
    ) async throws(ServerWorkspaceError)

    /// 事务内使用 `SELECT id, read_user_ids_json FROM sys_announcement WHERE id = \(bind: id) \(session.rowWriteLockClause)` 获取双模排他行锁，
    /// 原地有序 Set<Int64> 去重合并 callerUserID 后写回，100% 根除全员早高峰同点置顶公告时的并发覆盖丢数且兼容 PG/SQLite 双库。
    func markAnnouncementReadAtomically(
        callerUserID: Int64,
        announcementID: Int64
    ) async throws(ServerWorkspaceError)

    // MARK: - 站内通知信箱列表、单条已读与全部已读
    func listNotifications(
        callerUserID: Int64,
        unreadOnly: Bool,
        page: Int,
        pageSize: Int
    ) async throws(ServerWorkspaceError) -> PageSlice<InboxNotificationSummary>

    func markNotificationRead(
        callerUserID: Int64,
        notificationID: Int64
    ) async throws(ServerWorkspaceError)

    @discardableResult
    func markAllNotificationsRead(callerUserID: Int64) async throws(ServerWorkspaceError) -> Int

    // MARK: - 个人待办 todo_item 全量 CRUD（仅本人可见，返回强类型 [TodoItemDTO]）
    func listPersonalTodos(
        callerUserID: Int64,
        includeCompleted: Bool
    ) async throws(ServerWorkspaceError) -> [TodoItemDTO]

    func createPersonalTodo(
        callerUserID: Int64,
        titleUTF8: borrowing SecureBuffer,
        priority: String,
        dueDateEpochMs: Int64?
    ) async throws(ServerWorkspaceError) -> TodoItemDTO

    func updatePersonalTodo(
        callerUserID: Int64,
        todoID: Int64,
        titleUTF8: borrowing SecureBuffer,
        completed: Bool,
        priority: String,
        dueDateEpochMs: Int64?
    ) async throws(ServerWorkspaceError) -> TodoItemDTO

    func deletePersonalTodo(
        callerUserID: Int64,
        todoID: Int64
    ) async throws(ServerWorkspaceError)
}

public protocol ScopedWorkspaceSearching: Sendable {
    /// 毫秒级 /api/search：自动取消同一 callerUserID 前序未完成在途搜索 Task，先按 callerScope 与 wiki_space_acl 在 SQL 层裁剪授权主键集，
    /// 再经 ProtectedL4SearchProjectionActor 检索 5 类 L4 资产（同事、审批单、多维表、Wiki、CRM；严禁触碰 im_message 与全三层 [L3 E2EE] 云盘表）。
    func executeScopedSearch(
        callerUserID: Int64,
        callerDeptID: Int64,
        callerScope: DataScope,
        queryKeyword: borrowing SecureBuffer,
        limitPerCategory: Int
    ) async throws(ServerWorkspaceError) -> [L4ScopedSearchHitDTO]
}
```

## 前置条件与安全不变量
- **先 SQL 鉴权裁剪后热投影匹配不变量**：`executeScopedSearch` 必须在 SQL 层先按 `callerScope`（`SELF / DEPT / DEPT_AND_SUB / ALL`，其中 CRM 在 `SELF` 下同时强验 `owner_id == callerUserID AND owner_dept_id == callerDeptID`，其余级别严格校验固化的 `owner_dept_id`）与 `wiki_space_acl` 锁定当前用户有权访问的行主键列表，仅把授权 `authorizedRowIDs` 送入 `ProtectedL4SearchProjectionActor`，**0% 解密或探测无权限的跨部门行**；其余 S3 包发生增改删时经宿主桥接的 `L4SearchProjectionInvalidating` 即时写穿抹零对应热投影槽位。
- **热投影锁页配额、并发节流与 `15min` 自动清零不变量**：`ProtectedL4SearchProjectionActor` 投影词条全部存于 `SecureBuffer` 锁页内存，冷启动回填受 `maxConcurrentDecryptions` 全局信号量限制；任一条目或租户连续空闲满 `900s`（`15min`）由后台定时器自动 `zeroizeNow()` 抹零回收物理锁页。
- **公告已读双模行锁原子去重不变量**：`markAnnouncementReadAtomically` 严禁裸写 `FOR UPDATE`，一律拼接 `\(session.rowWriteLockClause)`，确保百人并发点击同一公告已读时 `read_user_ids_json` 既不重复膨胀也不丢失任何已读员工 ID。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`queryKeyword`、`contentUTF8`、`titleUTF8` 及瞬时组装响应缓冲在交由 L2 网关加密出站后的同一栈帧 `defer` 内立即 `zeroizeNow()`，严禁将搜索关键词或待办标题写入任何日志。
- **测试注入边界**：单测验证 ① 50 并发协程同时对同一公告调用 `markAnnouncementReadAtomically`，最终 `read_user_ids_json` 去重人数精确等于 `50`（PG 与 SQLite 双后端通过）；② A 部门 `DataScope.deptOnly` 员工搜索 B 部门私有 Wiki / 审批 / CRM 关键词命中数恒为 `0`；③ 推进虚拟时钟超过 `901s` 后热投影锁页槽位 100% 自动清零驱逐，以及同一用户连发两次搜索时前一次立即触发取消释放信号量。
