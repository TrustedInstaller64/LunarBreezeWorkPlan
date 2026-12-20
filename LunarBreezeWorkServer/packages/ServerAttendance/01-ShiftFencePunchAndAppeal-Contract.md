# `01-ShiftFencePunchAndAppeal` · 考勤多班次切日、围栏打卡、分槽位补卡审核、同会话请假回写与月报导出契约

## 对应未来源码文件（`Sources/ServerAttendance/`）
- `AttendanceRuleAndShiftService.swift` — 第 36 表 `att_rule` 配置与第 37 表 `att_shift` 全量 CRUD（含 `dayCutoffHour` 跨零点切日计算与班次优先覆盖全局规则解析器）（单文件 `<= 270` 行）
- `HaversineAndIPFenceJudge.swift` — 球面距离计算（`1..50,000m`）与 CIDR/前缀白名单软硬双模纯函数判定器（单文件 `<= 210` 行）
- `AttendancePunchService.swift` — `UNIQUE(user_id, work_date)` 双模 `session.rowWriteLockClause` 幂等打卡记录更新与 L4 坐标/IP 加密器（单文件 `<= 280` 行）
- `AttendanceAppealAndLeaveSyncService.swift` — 按上/下班槽位独立修正的补卡申诉审核 `reviewAppeal` 与显式接收 `on session: any ParameterizedSQLSession` 的同事务请假回写服务（单文件 `<= 290` 行）
- `AttendanceReportExporter.swift` — 按 `DataScope` 聚合月度统计并调用 `LunarBreezeEngines.SpreadsheetCoding` 输出防公式注入 `.xlsx`（单文件 `<= 240` 行）
- `AttendanceController.swift` — `/api/attendance/*` 路由装配（单文件 `<= 280` 行）

## Swift 6 公开接口契约
```swift
// 跨网 DTO（AttendancePunchSlot / AttendanceRuleDTO / AttendanceDailyRecordDTO / AttendanceMonthlySummaryItemDTO）已统一归口至 L0 LunarBreezeModels。

public enum ServerAttendanceError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case attendanceManagePermissionRequired
    case invalidFenceRadius(Int)
    case invalidShiftTimeOrCutoffHour(Int)
    case shiftNotFound
    case outsideHardFenceAndIPWhitelist(distanceMeters: Double)
    case appealNotFoundOrAlreadyHandled
    case appealPermissionDenied
    case spreadsheetExportFailed(SpreadsheetError)
}

public protocol AttendanceManaging: Sendable {
    // MARK: - 全局考勤规则与多班次 att_shift CRUD（含 dayCutoffHour 跨零点切日线）
    func getAttendanceRule(
        caller: AuthenticatedGatewayContext
    ) async throws(ServerAttendanceError) -> AttendanceRuleDTO

    func saveAttendanceRule(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        rule: AttendanceRuleDTO,
        epochMillis: Int64
    ) async throws(ServerAttendanceError) -> AttendanceRuleDTO

    func createOrUpdateShift(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        existingShiftID: Int64?,
        shift: AttendanceShiftDTO,
        epochMillis: Int64
    ) async throws(ServerAttendanceError) -> AttendanceShiftDTO

    func listShifts(
        caller: AuthenticatedGatewayContext
    ) async throws(ServerAttendanceError) -> [AttendanceShiftDTO]

    func deleteShift(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        shiftID: Int64
    ) async throws(ServerAttendanceError)

    // MARK: - 围栏 + IP 双模打卡、当日打卡状态与按槽位独立修正的补卡申诉查询/审核
    func getTodayPunchStatus(
        caller: AuthenticatedGatewayContext,
        epochMillis: Int64
    ) async throws(ServerAttendanceError) -> TodayPunchStatusDTO

    /// 按员工匹配班次的 dayCutoffHour（默认凌晨 4 点）切算归属 work_date（夜班凌晨签退精准归入前一日），班次上下班时间与容差优先覆盖全局 att_rule。
    func recordPunch(
        caller: AuthenticatedGatewayContext,
        verifiedClientIP: String,
        latitude: Double?,
        longitude: Double?,
        slot: AttendancePunchSlot,
        epochMillis: Int64
    ) async throws(ServerAttendanceError) -> AttendanceDailyRecordDTO

    func submitAppeal(
        caller: AuthenticatedGatewayContext,
        workDateISO: String,
        slot: AttendancePunchSlot,
        targetTimeHHMM: String,
        reason: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerAttendanceError) -> Int64

    func listAppeals(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        callerScope: DataScope,
        statusFilter: String?,
        slotFilter: AttendancePunchSlot?
    ) async throws(ServerAttendanceError) -> [AttendanceAppealDTO]

    /// 分槽位独立修正补卡审核：在 session.rowWriteLockClause 行锁下校验审核人 DataScope 与权限；
    /// 当 approved == true 时，仅独立更新申诉对应的 check_in_* 或 check_out_* 单个槽位，绝不盲目洗白同一天另一槽位的迟到/早退/缺卡异常！
    func reviewAppeal(
        reviewer: AuthenticatedGatewayContext,
        reviewerPerms: Set<RBACPermission>,
        reviewerScope: DataScope,
        appealID: Int64,
        approved: Bool,
        reviewNote: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerAttendanceError)

    // MARK: - 同会话审批请假联动回写、月报统计与防公式注入 MiniXLSX 导出
    /// 供顶层宿主 LunarBreezeServer 实现 ApprovalCrossDomainLinking 桥接调用：直接复用审批流转所在的活跃 ParameterizedSQLSession 事务，0 跨连接自死锁！
    func applyApprovedLeave(
        userID: Int64,
        startDateISO: String,
        endDateISO: String,
        leaveType: String,
        epochMillis: Int64,
        on session: any ParameterizedSQLSession
    ) async throws(ServerAttendanceError)

    func computeMonthlySummary(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope,
        yearMonthISO: String
    ) async throws(ServerAttendanceError) -> [AttendanceMonthlySummaryItemDTO]

    func exportMonthlyReportXLSX(
        caller: AuthenticatedGatewayContext,
        callerScope: DataScope,
        yearMonthISO: String
    ) async throws(ServerAttendanceError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **班次覆盖优先级与 `dayCutoffHour` 跨零点切日不变量**：`dayCutoffHour` 严格校验 `0...12`（默认 `4`）；当员工打卡当地小时 `< shift.dayCutoffHour` 时，`work_date` 自动回拨至前一个自然日，解决跨零点夜班签退错绑次日难题；时间判定优先级恒为 `员工专属 att_shift > 默认 att_shift > 全局 att_rule`。
- **围栏边界与分槽位补卡防洗白不变量**：`fenceRadiusMeters` 锁定 `1...50_000`；`strictGeo` 模式下仅当「球面距离超半径 **且** `verifiedClientIP` 不命中白名单」时抛 `.outsideHardFenceAndIPWhitelist`；`reviewAppeal` 批准上班（`CHECK_IN`）补卡时，`SQL UPDATE` 仅修改 `check_in_time` 与 `check_in_status`，`check_out_status` 保持原值（下班补卡反之）。
- **同会话跨包原子一致性不变量**：`applyApprovedLeave` 全程在传入的 `on session: any ParameterizedSQLSession` 上执行 `SQLQueryString` 幂等写入 `att_record.leave_type`，绝不私自调用连接池新开事务。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：员工瞬时经纬度串、真实客户端 IP、申诉 `reason`、审核 `reviewNote` 及 `exportMonthlyReportXLSX` 输出的表格流在完成 L4 密封落库或 L2 出站加密后立即 `zeroizeNow()`。
- **离线单元测试注入边界**：固定虚拟 `epochMillis`（覆盖 `02:30` 夜班跨零点签退），使用 `Swift Testing` 验证 ① 上班迟到且下班缺卡的一天，仅申诉通过上班补卡后 `checkOutStatus` 仍保持缺卡未被洗白；② 在 SQLite `BEGIN IMMEDIATE` 同一 `session` 内调用 `applyApprovedLeave` 零死锁落库；③ 月报 `.xlsx` 导出对恶意员工姓名/备注前缀 `=` 自动转义。
