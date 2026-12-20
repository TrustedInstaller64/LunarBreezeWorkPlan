# `01-DualAxisGridAndFormula` · 跨端双向虚拟网格、表级时区公式与 `CellRecalcDeltaBatch` 增量重算契约

## 对应未来源码文件（`Sources/LunarBreezeBitable/Public/`、`Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Public/BitableModule.swift` — 实现 `FeatureModuleContract`（`.bitable`），对外仅通过 `AppRoute` 解耦通信
- `Public/BitableClientError.swift` — 多维表客户端编译级错误枚举（零跨网 `Codable` 定义）
- `Stores/BitableTableStore.swift` — 绑定表级 `timeZoneID`（默认 `"Asia/Shanghai"`）、注入 L0 `FormulaEvaluating`（`18` 位 `HALF_UP` + DAG 判环）并直接消费 `CellRecalcDeltaBatch` 局部刷新脏格
- `Views/BitableGridViewMac.swift` — `#if os(macOS)` 虚拟化 `NSTableView`（冻结首列、列宽拖拽、键盘单元格巡航）
- `Views/BitableGridViewUIKit.swift` — `#if canImport(UIKit)` 双向 `UICollectionViewLayout`（冻结首列 + 固定表头）
- `Components/UserPickerFieldView.swift`、`Components/CellInlineEditorPopover.swift`、`Components/SummaryFooterRow.swift`

## Swift 6 公开接口契约
```swift
public enum BitableClientError: Error, Sendable, Equatable {
    case invalidPageSize(Int)
    case emptyTimeZoneIdentifier
    case formulaValidationFailed(FormulaError)
    case writePermissionDenied
    case spreadsheetFailed(SpreadsheetError)
    case exportFailed(ExportError)
    case cryptoFailure(CryptoError)
    case network(NetworkError)
}

@MainActor
public protocol BitableRecordOperating {
    /// 当前激活数据表绑定的 IANA 时区标识（对应第 24 表 bitable_table.time_zone_id，缺省恒为 "Asia/Shanghai"）。
    var activeTableTimeZoneID: String { get }

    /// 分页加载记录（pageSize 严格限制为 20 / 50 / 100 / 200），视口外记录保持密文常驻。
    func loadPage(
        tableID: Int64,
        timeZoneID: String,
        page: Int,
        pageSize: Int
    ) async throws(BitableClientError) -> BitableProjectedQueryResult

    /// 新增或编辑公式列前调用 L0 FormulaEvaluating.validateSyntaxAndDAG，拦截深度 > 32 与跨列循环引用。
    func validateFormulaField(
        targetFieldID: String,
        expression: String,
        allFields: [BitableFieldSchema]
    ) throws(BitableClientError) -> [String]

    /// 编辑单元格：
    /// 1. Apple 原生端先以 activeTableTimeZoneID 与 L0 18 位 HALF_UP FormulaEvaluating 执行本地毫秒级乐观预览；
    /// 2. 提交 PATCH /api/bitables/.../cells 并直接返回、消费服务端权威增量回包 CellRecalcDeltaBatch，仅按 (tableID, recordID, fieldID) 局部刷新受影响的同行公式与跨表 ROLLUP/LOOKUP 脏格（彻底免除整页 200 行重拉解密）；
    /// 3. DesktopShell (Tauri) 与 AndroidShell 轻端同样直接消费服务端返回的 CellRecalcDeltaBatch 渲染，免重复维护 Rust/Kotlin 多语言公式引擎；提交失败原子回滚乐观预览态。
    @discardableResult
    func updateCell(
        tableID: Int64,
        recordID: Int64,
        fieldID: String,
        value: FormulaValue
    ) async throws(BitableClientError) -> CellRecalcDeltaBatch

    func applyRecalcDeltaBatch(_ batch: CellRecalcDeltaBatch)

    func createRecord(
        tableID: Int64,
        initialCells: [String: FormulaValue]
    ) async throws(BitableClientError) -> BitableRecordDTO

    func reorderRecord(
        tableID: Int64,
        recordID: Int64,
        newRowOrder: Int64
    ) async throws(BitableClientError)
}
```

## 前置条件与安全不变量
- **表级时区与 `18` 位 `HALF_UP` 同源求值不变量**：构造 `FormulaContext` 时必须显式注入该表的 `timeZoneID`（默认 `"Asia/Shanghai"`），禁止读取客户端系统本地 `TimeZone.current`，确保 `TODAY` / `DATEDIF` / `DATEADD` 及 `18` 位定点 `HALF_UP` 财务运算在跨时区 Apple 客户端与 Linux 服务端 100% 比特一致；公式 AST 深度上限锁死 `32`，检出 `A -> B -> A` 环路必抛出 `.formulaValidationFailed(.circularReferenceDetected)`。
- **权威增量回包局部刷新与原子回滚不变量**：`updateCell` 必须以服务端返回的 `CellRecalcDeltaBatch` 作为最终权威状态覆写本地乐观预览值（同步更新跨表 `ROLLUP / LOOKUP` 汇总格，零整页 200 行重拉开销）；若网络或服务端行级写权限（`edit_policy`）校验失败，必须原子恢复编辑前单元格原快照。
- **轻端零重复引擎不变量**：`DesktopShell`（Windows/Linux Tauri）与 `AndroidShell` 严禁另行移植第二套 TS/Rust/Kotlin 公式求值器，统一消费服务端 `CellRecalcDeltaBatch` 权威增量回包更新网格视图。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：当前虚拟滚动视口内的已解密行单元格批量托管于 L0 `SecureKeyedBufferBatch<Int64>`，行滑出视口、切换数据表或收到系统锁屏/失焦 `< 5ms` 零化信号时立即调用 `zeroizeAll()` 物理抹零；`FormulaContext` 临时行字典随单次求值栈帧结束释放。
- **离线单元测试注入边界**：`BitableGridAndFormulaStoreTests` 注入 Mock `EncryptedTransporting` 与确定性 `FormulaEvaluating`，参数化验证 ① `Asia/Shanghai` vs `America/Los_Angeles` 客户端操作同一张 `timeZoneID = "Asia/Shanghai"` 表时日期公式预览恒一致；② `updateCell` 消费含跨表 `ROLLUP` 的 `CellRecalcDeltaBatch` 仅触发 `1` 次 `PATCH` 请求（`0` 次整页 `loadPage` 重拉）；③ 服务端返回 `403` 时乐观预览 100% 回滚。
