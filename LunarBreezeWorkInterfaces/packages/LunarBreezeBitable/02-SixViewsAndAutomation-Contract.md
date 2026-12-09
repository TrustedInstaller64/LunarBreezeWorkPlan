# `02-SixViewsAndAutomation` · 6 大视图、自动化与 Excel 互通契约

## 对应未来源码文件（`Sources/LunarBreezeBitable/Stores/`、`Views/`）
- `Stores/BitableViewFilterStore.swift`、`Stores/BitableAutomationStore.swift`
- `Views/KanbanBoardView.swift`、`Views/CalendarGridView.swift`、`Views/GalleryView.swift`
- `Views/DashboardChartsView.swift`（Swift Charts，兼容原版 `STATS`）、`Views/PublicFormConfigView.swift`、`Views/AutomationRulesSheet.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol BitableViewAndAutomationManaging {
    func saveViewConfiguration(tableID: Int64, view: BitableViewDTO) async throws
    func saveAutomationRule(tableID: Int64, rule: BitableAutomationDTO) async throws -> BitableAutomationDTO
    func importSpreadsheet(tableID: Int64, fileData: Data, format: String) async throws -> Int // 导入行数
    func exportSpreadsheet(tableID: Int64, format: String, consent: UserExportConsentToken) async throws -> URL
}
```
