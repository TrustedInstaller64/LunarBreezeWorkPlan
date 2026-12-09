# `02-AppealAndMonthlyReport` · 补卡申诉与考勤月报契约

## 对应未来源码文件（`Sources/LunarBreezeAttendance/Stores/`、`Views/`）
- `Stores/AppealStore.swift`、`Views/AppealReviewView.swift`
- `Stores/MonthlyReportStore.swift`、`Views/MonthlyReportView.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol AttendanceAppealAndReporting {
    func submitAppeal(workDateISO: String, punchType: String, targetTimeHHMM: String, reason: String) async throws -> AttAppealDTO
    /// 需 attendance:manage 权限；通过后自动修正当日 att_record 为 NORMAL 并推送站内通知。
    func reviewAppeal(id: Int64, approved: Bool, note: String) async throws -> AttAppealDTO
    func fetchMonthlyReport(yearMonth: String) async throws -> [AttendanceMonthlyRowDTO]
    func exportMonthlyReport(yearMonth: String, format: String, consent: UserExportConsentToken) async throws -> URL
}
```
