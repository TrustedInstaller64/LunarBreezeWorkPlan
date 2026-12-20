# `02-AppealAndMonthlyReport` · 分槽位补卡申诉审核与 `SecureBuffer` 考勤月报契约

## 对应未来源码文件（`Sources/LunarBreezeAttendance/Stores/`、`Views/` · 单文件 `<= 300` 行）
- `Stores/AppealStore.swift` — 按 `(workDateISO, AttendancePunchSlot)` 上/下班槽位独立建单、独立列表展示与主管逐槽位审核状态机
- `Stores/MonthlyReportStore.swift` — 按当前角色 `RBAC DataScope` 拉取月度考勤聚合，并在锁页 `SecureBuffer` 内编码防公式注入 `.xlsx` / `.csv` 经四道护栏导出
- `Views/AppealReviewView.swift`、`Views/SlotAppealSubmitSheet.swift`、`Views/MonthlyReportView.swift`

## Swift 6 公开接口契约
```swift
/// 单槽位补卡申诉本地已解封视图模型（非跨网 Codable 类型，严格隔离上班与下班独立审核流）。
public struct AttendanceSlotAppealItem: Sendable, Equatable, Identifiable {
    public let id: Int64
    public let applicantUserID: Int64
    public let applicantDisplayName: String
    public let workDateISO: String
    public let slot: AttendancePunchSlot // .checkIn 与 .checkOut 独立建单展示，互不覆盖
    public let targetTimeHHMM: String
    public let status: String            // "PENDING" | "APPROVED" | "REJECTED"
    public let reviewerUserID: Int64?
    public let createdAtEpochMs: Int64
}

public struct AttendanceMonthlyRowItem: Sendable, Equatable, Identifiable {
    public var id: Int64 { userID }
    public let userID: Int64
    public let displayName: String
    public let deptName: String
    public let shiftName: String
    public let normalDays: Int
    public let lateCheckInCount: Int
    public let earlyCheckOutCount: Int
    public let missingCheckInCount: Int
    public let missingCheckOutCount: Int
    public let approvedLeaveDays: Double
}

public enum AttendanceReportFormat: String, Sendable, Equatable {
    case xlsx = "xlsx"
    case csv = "csv"
}

@MainActor
public protocol AttendanceAppealAndReporting {
    /// 按指定日期与独立槽位（.checkIn 上班槽 或 .checkOut 下班槽）提交补卡申诉；理由明文借用 SecureBuffer 封装发送，零 String 堆长驻。
    func submitSlotAppeal(
        workDateISO: String,
        slot: AttendancePunchSlot,
        targetTimeHHMM: String,
        reasonUTF8: borrowing SecureBuffer
    ) async throws(AttendanceClientError) -> AttendanceSlotAppealItem

    /// 按上/下班槽位独立列出待审或历史申诉记录（同一天早晚均漏卡时展示为两条独立槽位记录分别裁决）。
    func listSlotAppeals(
        statusFilter: String?,
        slotFilter: AttendancePunchSlot?
    ) async throws(AttendanceClientError) -> [AttendanceSlotAppealItem]

    /// 主管审核单槽位补卡申诉（需 attendance:manage 权限）：批准后仅精准修正对应日期的该单一槽位（上班或下班）状态为 NORMAL，绝不误抹另一槽位异常记录。
    func reviewSlotAppeal(
        appealID: Int64,
        approved: Bool,
        reviewNoteUTF8: borrowing SecureBuffer
    ) async throws(AttendanceClientError) -> AttendanceSlotAppealItem

    func fetchMonthlyReport(
        yearMonth: String
    ) async throws(AttendanceClientError) -> [AttendanceMonthlyRowItem]

    /// 全程在锁页 SecureBuffer 内编码月报 .xlsx / .csv（强制开启 sanitizeFormulaCells = true 防员工名/申诉备注公式注入，零普通 CoW Data 堆残留）。
    func exportMonthlyReportToBuffer(
        yearMonth: String,
        format: AttendanceReportFormat
    ) async throws(AttendanceClientError) -> SecureBuffer

    /// 校验 UserExportConsentToken 后将 SecureBuffer 月报流经四道落盘护栏写 .part 原子导出至 ~/Downloads。
    func exportMonthlyReport(
        yearMonth: String,
        format: AttendanceReportFormat,
        consent: UserExportConsentToken
    ) async throws(AttendanceClientError) -> URL
}
```

## 前置条件与安全不变量
- **上/下班分槽位正交申诉审核不变量**：补卡申诉强绑定 `(workDateISO, slot: AttendancePunchSlot)`；同一员工同一考勤日若同时存在上班迟到与下班缺卡，必须拆分为 `.checkIn` 与 `.checkOut` 两条独立申诉单分别展示与审核——批准 `.checkIn` 申诉仅修正当日上班槽位状态，下班缺卡状态保持原样直至对应的 `.checkOut` 申诉获批。
- **`SecureBuffer` 零明文堆导出与防注入不变量**：月报导出严禁通过 `Foundation.Data` 缓冲中转；必须直接生成或接收进锁页 `SecureBuffer`，由 L0 `SpreadsheetCoding` 开启 `sanitizeFormulaCells = true` 转义潜在公式注入前缀，并凭显式 `UserExportConsentToken` 经 `ControlledFileExporting` 四道护栏落盘。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`submitSlotAppeal` 的 `reasonUTF8`、`reviewSlotAppeal` 的 `reviewNoteUTF8` 以及 `exportMonthlyReport` 内部持有的月报 `SecureBuffer` 在网络信封加密完成或 `.part` 原子落盘结束后的 `defer` 块内立即调用 `zeroizeNow()`。
- **离线单元测试注入边界**：`AttendanceAppealAndReportTests` 验证 ① 同一 `workDateISO` 提交 `.checkIn` 与 `.checkOut` 两笔申诉，审核通过 `.checkIn` 后当日 `.checkOut` 异常槽位 100% 保留未受波及；② 导出月报在 `SecureBuffer` 内拦截转义 `"=HYPERLINK(...)"` 恶意字段且无 `UserExportConsentToken` 时 100% 抛 `.exportFailed(.userConsentMissing)`。
