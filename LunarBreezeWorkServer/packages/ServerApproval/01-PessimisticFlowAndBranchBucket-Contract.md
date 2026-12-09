# `01-PessimisticFlowAndBranchBucket` · 悲观锁审批状态机与分桶会签契约

## 对应未来源码文件（`Sources/ServerApproval/`）
- `ApprovalConditionTreeEvaluator.swift` — 最大深度 `16` 条件分支求值与 4 种找人（指定人/部门主管/发起人自选/角色）解析器
- `BranchSeqBucketAllocator.swift` — `BRANCH_SEQ_BUCKET = 100_000` 前加签/后加签/并行分支序号无冲突分配器
- `PessimisticApprovalStateMachine.swift` — `SELECT ... FOR UPDATE` 悲观行锁实例流转、`ANY/ALL/SEQUENTIAL/ANY_SEQUENTIAL` 四模式判定与 `PREVIOUS` 轮次递增退回器
- `BatchApproveSavepointRunner.swift` — 独立 `SAVEPOINT` 批量同意与请假/多维表联动隔离执行器
- `ApprovalTimeoutSupervisorActor.swift` — 10 分钟周期扫描超时待办（自动提醒 / 自动通过 / 自动转交）与 `SafeWebhookDispatching` 触发器
- `ApprovalController.swift` — `/api/approvals/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerApprovalError: Error, Sendable, Equatable {
    case conditionDepthExceeded(maxDepth: Int)
    case taskNotAssignableToCaller
    case instanceAlreadyTerminal(status: String)
    case delegateSelfLoopRejected
}

/// 跨模块零横向依赖回调契约（由顶层 LunarBreezeServerApp 装配注入）。
public protocol ApprovalSideEffectHandling: Sendable {
    func onLeaveApproved(userID: Int64, startDate: String, endDate: String, leaveType: String, on session: any ParameterizedSQLSession) async throws
    func onBitableWritebackRequested(targetTableID: Int64, mappedFieldsJSON: borrowing SecureBuffer, on session: any ParameterizedSQLSession) async throws
    func onEncryptedBotCardNeeded(assigneeUserID: Int64, cardJSON: borrowing SecureBuffer) async throws
}

public protocol ApprovalWorkflowExecuting: Sendable {
    public static var maxConditionDepth: Int { get } // 16
    public static var branchSeqBucket: Int { get }   // 100_000

    func submitInstance(initiatorID: Int64, templateID: Int64, formDataJSON: borrowing SecureBuffer) async throws(ServerApprovalError) -> Int64
    func handleTaskDecision(callerUserID: Int64, taskID: Int64, decision: String, comment: borrowing SecureBuffer) async throws(ServerApprovalError)
    func addSigners(callerUserID: Int64, taskID: Int64, beforeCurrent: Bool, newAssigneeIDs: [Int64]) async throws(ServerApprovalError)
    func batchApproveTasks(callerUserID: Int64, taskIDs: [Int64], comment: borrowing SecureBuffer) async throws -> [Int64: Bool]
}
```

## 前置条件与安全不变量
- **行锁串行化不变量**：`handleTaskDecision` 与 `addSigners` 必须在事务首句执行 `SELECT * FROM approval_instance WHERE id = $1 FOR UPDATE` 锁死实例行，再锁定关联 `approval_task`，彻底消灭 50 并发会签下的竞态双推进或跨步提前解锁。
- **批量隔离不变量**：`batchApproveTasks` 按 `instance_id` 升序加锁，每张单据置于 `TransactionalExecuting.inIsolatedSavepoint` 内执行，单张联动异常仅回滚该单据 Savepoint，不影响同批其余合法单据。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`form_data_json` 在内存中完成条件树求值并经 `L4ColumnSealing` 加密落盘后，瞬时 `SecureBuffer` 立即清零。
- **测试注入边界**：注入空操作或故障注入版 `ApprovalSideEffectHandling`，执行 50 并发协程混合会签/前加签/后加签/退回压测，断言 0 死锁、0 状态丢失。
