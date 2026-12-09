# `01-DualAxisGridAndFormula` · 跨端双向虚拟网格与实时公式契约

## 对应未来源码文件（`Sources/LunarBreezeBitable/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/BitableModule.swift` — 实现 `FeatureModuleContract`（`.bitable`）
- `Stores/BitableTableStore.swift`（注入 `FormulaEvaluating` 实现编辑态毫秒级预览）
- `Views/BitableGridViewMac.swift`（`#if os(macOS)` 虚拟化 `NSTableView`：冻结首列、列宽拖拽、键盘巡航）
- `Views/BitableGridViewUIKit.swift`（`#if canImport(UIKit)` 双向 `UICollectionViewLayout`：冻结首列+表头）
- `Components/UserPickerFieldView.swift`、`Components/CellInlineEditorPopover.swift`、`Components/SummaryFooterRow.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol BitableRecordOperating {
    func loadPage(tableID: Int64, page: Int, pageSize: Int) async throws // 20/50/100/200
    /// 本地即刻经 FormulaEvaluator 预览重算并提交服务端；提交失败自动回滚单元格显示态。
    func updateCell(recordID: Int64, fieldID: String, value: FormulaValue) async throws
    func createRecord(tableID: Int64, initialCells: [String: FormulaValue]) async throws -> BitableRecordDTO
    func reorderRecord(recordID: Int64, newRowOrder: Int) async throws
}
```
