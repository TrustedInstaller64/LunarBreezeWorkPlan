# `01-PessimisticFlowAndBranchBucket` · 悲观锁审批状态机、分桶重编号、逐单批量短事务与跨包同会话联动契约

## 对应未来源码文件（`Sources/ServerApproval/`）
- `ApprovalTemplateAndPreviewService.swift` — 模板新建/编辑/启停/列表（`approval:template`）与 `previewResolvedFlow` 无副作用预解析器（单文件 `<= 280` 行）
- `ApprovalConditionTreeEvaluator.swift` — 最大深度 `16` 条件树求值、4 种找人策略与 `maxHops = 5` Visited Set 多跳委托代理链解析器（单文件 `<= 320` 行）
- `BranchSeqBucketAllocator.swift` — `BRANCH_SEQ_BUCKET = 100_000` 前后加签分配与单步间距归 `1` 行锁内自动等距重编号（Rebalance）器（单文件 `<= 240` 行）
- `PessimisticApprovalStateMachine.swift` — 双模 `session.rowWriteLockClause` 行锁流转、四会签模式、`PREVIOUS` 退回、转交/撤回/催办/评论、`ApprovalCrossDomainLinking` 同会话写库与 `TransactionalOutboxEnqueuing` 入队器（单文件 `<= 350` 行）
- `BatchApproveShortTxRunner.swift` — 逐单独立短事务批量同意执行器（根除单大事务 `SAVEPOINT` 跨表锁滞留引发 PG `40P01` 整批连坐回滚）与统计/`MiniXLSX` 导出器（单文件 `<= 290` 行）
- `ApprovalTimeoutSupervisorActor.swift` — 10 分钟周期超时扫描（自动提醒 / 自动通过 / 自动转交）服务（单文件 `<= 230` 行）
- `ApprovalController.swift` — `/api/approvals/*` 路由装配（单文件 `<= 310` 行）

## Swift 6 公开接口契约
```swift
public enum ApprovalEngineConstants: Sendable {
    public static let maxConditionDepth: Int = 16
    public static let branchSeqBucket: Int64 = 100_000
    public static let maxDelegateHops: Int = 5
}

public enum ServerApprovalError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case templateOrInstanceNotFound
    case permissionDenied(required: RBACPermission)
    case conditionDepthExceeded(maxDepth: Int)
    case taskNotAssignableToCaller
    case instanceNotWithdrawableByCaller
    case instanceAlreadyTerminal(status: String)
    /// 外出委托命中自环、双向环（A->B->A）、三角环（A->B->C->A）或超过 maxHops = 5 跳数上限。
    case delegateCycleOrMaxHopsExceeded(chain: [Int64])
    case crossDomainLinkFailed(detail: String)
    case spreadsheetExportFailed(SpreadsheetError)
}

// 跨网 DTO（ApprovalCommentRecord / ApprovalDelegateRecord / BatchApprovalExecutionReport / ApprovalStatisticsSummary）已统一归口至 L0 LunarBreezeModels。

/// 跨 S3 业务包同事务桥接协议（由顶层宿主 LunarBreezeServer 装配桥接至 ServerAttendance 与 ServerBitable）：
/// 必须显式透传当前活跃事务的 on session: any ParameterizedSQLSession，彻底根除 SQLite BEGIN IMMEDIATE 跨连接重入自死锁！
public protocol ApprovalCrossDomainLinking: Sendable {
    func applyApprovedLeave(
        userID: Int64,
        startDateISO: String,
        endDateISO: String,
        leaveType: String,
        epochMillis: Int64,
        on session: any ParameterizedSQLSession
    ) async throws

    func writeApprovedInstanceToBitable(
        actorUserID: Int64,
        targetTableID: Int64,
        mappedCellsJSON: borrowing SecureBuffer,
        epochMillis: Int64,
        on session: any ParameterizedSQLSession
    ) async throws
}

/// 写入 ServerPersistence.TransactionalOutboxEnqueuing 的同事务审批异步副作用事件（IM 互动卡片投递、或签卡片状态回刷与签名 Webhook 出站均在行锁事务提交后由 Outbox Worker 投递）。
public enum ApprovalOutboxPayload: Codable, Sendable, Equatable {
    case deliverBotApprovalCard(assigneeUserID: Int64, instanceID: Int64, taskID: Int64, encryptedCardPayload: Data)
    case refreshOrSignBotCardState(assigneeUserID: Int64, instanceID: Int64, resolvedStatus: String)
    case dispatchSignedWebhook(instanceID: Int64, eventType: String)
}

public protocol ApprovalWorkflowExecuting: Sendable {
    // MARK: - 模板全量 CRUD 与动态流程预解析
    func createOrUpdateTemplate(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        existingTemplateID: Int64?,
        template: ApprovalTemplateDTO,
        formSchemaJSON: borrowing SecureBuffer,
        flowNodesJSON: borrowing SecureBuffer,
        bitableMappingJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> ApprovalTemplateDTO

    func setTemplateEnabled(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        templateID: Int64,
        enabled: Bool,
        epochMillis: Int64
    ) async throws(ServerApprovalError)

    func listTemplates(
        caller: AuthenticatedGatewayContext,
        includeDisabled: Bool
    ) async throws(ServerApprovalError) -> [ApprovalTemplateDTO]

    func previewResolvedFlow(
        caller: AuthenticatedGatewayContext,
        templateID: Int64,
        formDataJSON: borrowing SecureBuffer,
        selfSelectedApprovers: [Int64],
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> [ApprovalFlowNode]

    // MARK: - 实例发起、列表/详情/Webhook 日志查询、签批状态机、加签重编号、转交/撤回/催办与逐单批量短事务
    func submitInstance(
        caller: AuthenticatedGatewayContext,
        templateID: Int64,
        title: borrowing SecureBuffer,
        formDataJSON: borrowing SecureBuffer,
        selfSelectedApprovers: [Int64],
        ccUserIDs: [Int64],
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> ApprovalInstanceDTO

    func listInstancesPaged(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope,
        statusFilter: String?,
        page: Int,
        pageSize: Int
    ) async throws(ServerApprovalError) -> PageSlice<ApprovalInstanceDTO>

    func getInstanceDetail(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope,
        instanceID: Int64
    ) async throws(ServerApprovalError) -> ApprovalInstanceDetailDTO

    func listWebhookLogs(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        instanceID: Int64
    ) async throws(ServerApprovalError) -> [ApprovalWebhookLogDTO]

    func handleTaskDecision(
        caller: AuthenticatedGatewayContext,
        taskID: Int64,
        approved: Bool,
        rejectStrategy: RejectStrategy?,
        comment: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> ApprovalInstanceDTO

    /// 批量同意：严格采用「逐单独立短事务」（每张 taskID 单独开启一次 inTransaction 提交释放行锁，严禁单大事务跨多单 SAVEPOINT 滞留行锁），返回逐单成功与失败错误码明细。
    func batchApproveTasks(
        caller: AuthenticatedGatewayContext,
        taskIDs: [Int64],
        comment: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> BatchApprovalExecutionReport

    /// 前/后加签：当单步内连续前加签导致相邻 seq_order 间距归 1（currentSeq - prevSeq <= 1）时，在 session.rowWriteLockClause 行锁内自动将当前步未完结任务按序等距重编号（k * 100_000）后再插入新任务。
    func addSigners(
        caller: AuthenticatedGatewayContext,
        taskID: Int64,
        position: AddSignPosition,
        newAssigneeIDs: [Int64],
        reason: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError)

    func transferTask(
        caller: AuthenticatedGatewayContext,
        taskID: Int64,
        targetUserID: Int64,
        reason: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError)

    func withdrawInstance(
        caller: AuthenticatedGatewayContext,
        instanceID: Int64,
        reason: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError)

    func urgeInstance(
        caller: AuthenticatedGatewayContext,
        instanceID: Int64,
        message: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError)

    // MARK: - 流程评论、外出委托（maxHops = 5 判环）、超时扫描、统计与 MiniXLSX 导出
    func addComment(
        caller: AuthenticatedGatewayContext,
        instanceID: Int64,
        content: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> ApprovalCommentRecord

    func listComments(
        caller: AuthenticatedGatewayContext,
        instanceID: Int64
    ) async throws(ServerApprovalError) -> [ApprovalCommentRecord]

    /// 保存/更新外出委托：在 session.rowWriteLockClause 下使用 Visited Set 沿委托图表遍历有效区间重叠的代理链，深度超过 maxHops = 5 或检出 A -> B -> C -> A 任意环路立即抛 .delegateCycleOrMaxHopsExceeded。
    func upsertDelegate(
        caller: AuthenticatedGatewayContext,
        delegateUserID: Int64,
        startDateISO: String,
        endDateISO: String,
        enabled: Bool,
        epochMillis: Int64
    ) async throws(ServerApprovalError) -> ApprovalDelegateRecord

    func listDelegates(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope
    ) async throws(ServerApprovalError) -> [ApprovalDelegateRecord]

    func scanAndHandleTimedOutTasks(
        nowEpochMillis: Int64
    ) async throws(ServerApprovalError) -> Int

    func computeStatistics(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope,
        startEpochMs: Int64,
        endEpochMs: Int64
    ) async throws(ServerApprovalError) -> ApprovalStatisticsSummary

    /// 核验 approval:export 权限与 callerScope，经 LunarBreezeEngines.SpreadsheetCoding 在锁页 SecureBuffer 内生成防公式注入的 .xlsx 字节流。
    func exportApprovalReportXLSX(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        startEpochMs: Int64,
        endEpochMs: Int64
    ) async throws(ServerApprovalError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **双模 `rowWriteLockClause` 行锁与间距归 `1` 自动重编号不变量**：所有状态变迁首句必须使用 `SELECT ... FROM approval_instance WHERE id = $1 \(session.rowWriteLockClause)` 锁定实例行（PG 展开为 `FOR UPDATE`，SQLite 依赖 `BEGIN IMMEDIATE` 展开为空串零语法报错）；当对同一步骤连续执行 `>= 17` 次前加签触发二分序号间距 `<= 1` 时，自动在行锁保护下将该步未完结任务按 `(seq_order, id)` 保序重排为 `100_000, 200_000, ...`，保证无限次前加签永不发生序号碰撞。
- **逐单独立短事务防 PG `40P01` 全批回滚不变量**：`batchApproveTasks` 绝不将多张审批单包裹在同一个外层长事务 + `SAVEPOINT` 中（否则多单跨表锁考勤/多维表极易引发 PostgreSQL `40P01` 死锁直接废除整个外层事务，导致已审成功的前序单据被连坐回滚）；每单均通过独立短事务立即提交并记录至 `BatchApprovalExecutionReport`。
- **同会话 `ParameterizedSQLSession` 联动 + 同事务 `TransactionalOutboxEnqueuing` 不变量**：审批单流转至终态 `APPROVED` 时，考勤请假与多维表写入通过 `ApprovalCrossDomainLinking` **复用当前同一 `session`**（根除 SQLite 嵌套开新写连接导致的 `SQLITE_BUSY` 自死锁）；而耗时或跨网的 IM `BOT_APPROVAL` 互动卡片投递、或签（`ANY`）其余审批人卡片已处理状态回刷及外部 Webhook 均在同一 `session` 内调用 `TransactionalOutboxEnqueuing` 落库，不在锁内做任何网络等待。
- **委托多跳判环不变量**：`upsertDelegate` 与任务派发解析器共用 `Visited Set`（硬上限 `maxHops = 5`），100% 拦截自委托、二元环与 `A -> B -> C -> A` 多跳三角环。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`formDataJSON`、`formSchemaJSON`、`flowNodesJSON`（大 JSON 列启用锁页 `zstd + 256B/1024B` 填充 + `HLCInt64IDGenerator` 主键 AAD 加密）、签批意见及 `exportApprovalReportXLSX` 输出的 `SecureBuffer` 在交由 L4 落盘或 L2 响应密封后立即 `zeroizeNow()`。
- **离线单元测试注入边界**：在 SQLite 单机模式与 PG 模拟锁下使用 `Swift Testing` 验证 ① 连续 `25` 次前加签自动触发 Rebalance 且签批顺序 100% 严格保持后进先审；② 构造 `A -> B`、`B -> C` 后提交 `C -> A` 必抛 `.delegateCycleOrMaxHopsExceeded([C, A, B, C])`；③ 批量审批 10 单中第 5 单联动失败时，其余 9 单已独立提交且 SQLite 联动考勤+多维表 0 自死锁；④ 导出含 `=HYPERLINK(...)` 标题的审批单被单引号安全转义。
