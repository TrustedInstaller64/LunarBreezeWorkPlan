# `02-SigningActionsAndDelegate` · 四模式签批、逐单短事务批量同意与零 CoW PDF 存档契约

## 对应未来源码文件（`Sources/LunarBreezeApproval/Stores/`、`Views/`、`Components/`）
- `Public/ApprovalOperatingError.swift` — 签批乐观锁冲突、委托环路（`maxHops = 5`）与 PDF 内存渲染错误枚举
- `Stores/ApprovalCenterStore.swift` — 四模式会签（`ANY / ALL / SEQUENTIAL / ANY_SEQUENTIAL`）、逐单短事务批量同意、前后加签与退回状态机
- `Stores/ApprovalDelegateStore.swift` — 外出审批委托配置与 `maxHops = 5` 多跳防环校验状态机
- `Views/ApprovalCenterView.swift`、`Views/ApprovalDetailView.swift`、`Views/ApprovalStatsSheet.swift` — 审批待办/已办中心、单据详情流转时间线与统计报表页
- `Components/ApprovalActionSheet.swift` — 同意/驳回（引用 L0 `RejectStrategy`）/前后加签（引用 L0 `AddSignPosition`）/转交操作面板
- `Components/ApprovalPDFRenderer.swift` — 产出会签水印存档 PDF 锁页 `SecureBuffer` 并通过 `CGDataProvider` 零 CoW 堆拷贝喂给 `EncryptedPDFMemoryView`

## Swift 6 公开接口契约
```swift
public enum ApprovalOperatingError: Error, Sendable, Equatable {
    case instanceOptimisticLockConflict      // LB-SYNC-409 并发签批版本冲突
    case delegationCycleOrMaxHopsExceeded    // 命中 A->...->A 环路或超过 maxHops = 5
    case invalidDelegationDateRange
    case pdfRenderAllocationFailed
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 批量同意逐单独立短事务执行明细（纯本地非 Codable 值类型：单单据冲突绝不拖垮整批回滚）。
public struct BatchApprovalResult: Sendable, Equatable {
    public let succeededTaskIDs: [Int64]
    public let failedByTaskID: [Int64: String]
    public init(succeededTaskIDs: [Int64], failedByTaskID: [Int64: String])
}

@MainActor
public protocol ApprovalTaskOperating {
    func listInstances(
        statusFilter: String?,
        page: Int,
        pageSize: Int
    ) async throws(ApprovalOperatingError) -> PageSlice<ApprovalInstanceDTO>

    func fetchInstanceDetail(
        instanceID: Int64
    ) async throws(ApprovalOperatingError) -> ApprovalInstanceDetailDTO

    func listWebhookLogs(
        instanceID: Int64
    ) async throws(ApprovalOperatingError) -> [ApprovalWebhookLogDTO]

    func approveTask(id: Int64, comment: String) async throws(ApprovalOperatingError)

    /// 批量同意待办任务（POST /api/approvals/tasks/batch-approve）：
    /// 对接服务端逐单独立短事务机制——每张审批单在各自独立短事务内校验版本锁并推进流转，
    /// 个别单据因他人抢先签批或撤回失败时仅记录于 failedByTaskID，其余成功单据即时持久化生效并返回明细。
    func batchApprove(
        taskIDs: [Int64],
        comment: String
    ) async throws(ApprovalOperatingError) -> BatchApprovalResult

    /// 驳回任务（RejectStrategy 直接引用自 L0 LunarBreezeModels，本包零重复定义：支持 .terminate 终止或 .previousNode 退回上一节点）。
    func rejectTask(
        id: Int64,
        strategy: RejectStrategy,
        reason: String
    ) async throws(ApprovalOperatingError)

    /// 前签 / 后签（AddSignPosition 直接引用自 L0 LunarBreezeModels：服务端按 BRANCH_SEQ_BUCKET = 100_000 插槽，间距归 1 时自动全节点等距重编号）。
    func addSign(
        taskID: Int64,
        targetUserID: Int64,
        position: AddSignPosition,
        reason: String
    ) async throws(ApprovalOperatingError)

    func transferTask(id: Int64, toUserID: Int64, reason: String) async throws(ApprovalOperatingError)
    func withdrawInstance(id: Int64) async throws(ApprovalOperatingError)
    func urgeInstance(id: Int64, message: String) async throws(ApprovalOperatingError)

    /// 配置外出自动委托代理（服务端强执行 maxHops = 5 有向图遍历判环，拦截 A->B->C->A 任意 <= 5 跳环路与超长代理链）。
    func saveDelegate(
        delegateUserID: Int64,
        startDateISO: String,
        endDateISO: String,
        enabled: Bool
    ) async throws(ApprovalOperatingError)

    /// 在受保护锁页内存中渲染带防伪审计摘要的签批存档 PDF：
    /// 返回 ~Copyable SecureBuffer 交由 CGDataProvider / EncryptedPDFMemoryView 直接按页借用只读物理页渲染，
    /// 严禁返回普通 Data 或调用 PDFDocument(data:) 触发 ARC CoW 明文堆残留！
    func renderArchivePDFInMemory(instanceID: Int64) async throws(ApprovalOperatingError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **零跨网枚举私定不变量**：`AddSignPosition`、`RejectStrategy` 与 `ApproveMode` 100% 引用自 `nonisolated` L0 `LunarBreezeModels`，本包严禁保留任何重复 `Codable` 定义。
- **批量逐单独立短事务隔离不变量**：`batchApprove` 针对 `N` 个 `taskIDs` 不开启跨单据长事务锁表；客户端收到 `BatchApprovalResult` 后必须从待办列表移除 `succeededTaskIDs`，并对 `failedByTaskID` 非空项精准高亮错误原因供用户复核。
- **加签重编号与 `maxHops = 5` 防环不变量**：连续前加签触发相邻 `seqOrder` 间距归 `1` 时由服务端在行锁内按 `BRANCH_SEQ_BUCKET = 100_000` 自动等距重编号，端侧以服务端返回的最新 `seqOrder` 排序展示；委托链跳数恒 `<= 5` 且有向无环。
- **零 CoW `Data` PDF 渲染不变量**：`renderArchivePDFInMemory` 全程向预分配锁页 `SecureBuffer` 写入 PDF 字节流，仅允许通过无拷贝 `CGDataProvider` 绑定生命期预览；若用户需导出 PDF 至磁盘（需 `approval:export` 权限），必须经 `ControlledFileExporting` 四道护栏显式授权落盘。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`renderArchivePDFInMemory` 产出的 `SecureBuffer` 在用户关闭 PDF 存档预览弹窗或收到 `VaultLifecycleController` 锁屏 `< 5ms` 零化广播时，先解绑销毁 `CGPDFDocument` / `CGDataProvider` 视图句柄，再立即调用 `zeroizeNow()` 抹除全部 PDF 页明文字节。
- **离线单元测试注入边界**：注入 `10` 单批量同意（其中第 `4`、`8` 单模拟 `LB-SYNC-409` 冲突）、`A -> B -> C -> A` 三角委托环路与 `6` 跳超长委托链的 `EncryptedTransporting` Mock，断言 ① `batchApprove` 返回 `8` 单成功、`2` 单失败明细且 UI 待办精确收敛；② 三角环路与 6 跳委托 100% 映射 `.delegationCycleOrMaxHopsExceeded`；③ `renderArchivePDFInMemory` 产出的 `SecureBuffer` 头部包含 `%PDF-` 魔数且执行 `zeroizeNow()` 后全页字节为 `0x00`。
