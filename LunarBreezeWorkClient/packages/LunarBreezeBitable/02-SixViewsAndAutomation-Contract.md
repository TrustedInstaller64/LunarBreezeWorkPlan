# `02-SixViewsAndAutomation` · 6 大视图、自动化与 `SecureBuffer` Excel/CSV 互通契约

## 对应未来源码文件（`Sources/LunarBreezeBitable/Stores/`、`Views/` · 单文件 `<= 300` 行）
- `Stores/BitableViewFilterStore.swift` — 6 大视图（`GRID / KANBAN / CALENDAR / GALLERY / DASHBOARD / FORM`）配置、筛选排序与分组状态管理
- `Stores/BitableAutomationStore.swift` — 表级条件触发器与通知/邮件动作规则管理
- `Stores/BitableSpreadsheetTransferStore.swift` — 对接 L0 `SpreadsheetCoding` 与 L1 `ControlledFileExporting` 的全程 `SecureBuffer` 导入导出协调器
- `Views/KanbanBoardView.swift`、`Views/CalendarGridView.swift`、`Views/GalleryView.swift`
- `Views/DashboardChartsView.swift`（Swift Charts 聚合看板，向后兼容 `"STATS"` 视图类型）
- `Views/PublicFormConfigView.swift`、`Views/AutomationRulesSheet.swift`

## Swift 6 公开接口契约
```swift
// 导入导出格式枚举直接复用 L0 LunarBreezeModels.BitableSpreadsheetFormat（.xlsx = "XLSX", .csv = "CSV"），零重复定义。

@MainActor
public protocol BitableViewAndAutomationManaging {
    /// 轨道一 0-RTT 拉取免登录公开收集表单（/form/:tableId）脱敏可写字段结构（0% 暴露表内既有记录）。
    func fetchPublicFormSchema(
        tableID: Int64
    ) async throws(BitableClientError) -> PublicFormSchemaDTO

    func saveViewConfiguration(
        tableID: Int64,
        view: BitableViewDTO
    ) async throws(BitableClientError)

    func saveAutomationRule(
        tableID: Int64,
        rule: BitableAutomationDTO
    ) async throws(BitableClientError) -> BitableAutomationDTO

    /// 全程借用锁页 SecureBuffer 解析 .xlsx / .csv 并批量加密导入（彻底消除普通 CoW Data 明文堆残留）。
    func importSpreadsheet(
        tableID: Int64,
        payload: borrowing SecureBuffer,
        format: BitableSpreadsheetFormat,
        maxRows: Int
    ) async throws(BitableClientError) -> Int

    /// 在锁页 SecureBuffer 内编码当前表数据（强制开启公式注入转义 sanitizeFormulaCells = true）。
    func exportSpreadsheetToBuffer(
        tableID: Int64,
        format: BitableSpreadsheetFormat
    ) async throws(BitableClientError) -> SecureBuffer

    /// 经用户显式授权 UserExportConsentToken 后，将 SecureBuffer 导出流通过四道落盘护栏（.part 验签 -> 原子替换 -> 0o644 剥离执行位）落盘至 ~/Downloads。
    func exportSpreadsheet(
        tableID: Int64,
        format: BitableSpreadsheetFormat,
        consent: UserExportConsentToken
    ) async throws(BitableClientError) -> URL
}
```

## 前置条件与安全不变量
- **零 CoW `Data` 堆残留与防炸弹/防注入不变量**：`importSpreadsheet` 与 `exportSpreadsheet*` 严禁将明文表格字节装入普通 `Foundation.Data` 或长生命周期 `String`；导入强制委托 L0 `SpreadsheetCoding.decodeXLSX / decodeCSV` 执行防 XXE、最大解压比 `<= 100x`、总解压上限 `<= 64 MiB` 与 `maxRows` 硬护栏；导出强制对 `=`, `+`, `-`, `@`, `\t`, `\r` 开头单元格前置 `'` 转义防 CSV/Excel 公式注入。
- **受控导出与公开表单隔离不变量**：未持有有效 `UserExportConsentToken` 调用 `exportSpreadsheet` 必抛出 `.exportFailed(.userConsentMissing)`；公开收集表单（`BitableViewType.form`）开启后仅允许外部匿名 0-RTT 只写提交（载荷按 `zstd + 256B/1024B` 分桶填充且 `63-bit HLC Int64` ID 走 `BigInt` 安全解析），绝不向匿名端暴露表内既有记录。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`importSpreadsheet` 调用方在导入返回后立即对源 `SecureBuffer` 执行 `zeroizeNow()`；`exportSpreadsheet` 内部生成的 `SecureBuffer` 在 `.part` 文件完成 `fsync` 与原子 `moveItem` 的 `defer` 块内立即 `zeroizeNow()`。
- **离线单元测试注入边界**：`BitableViewsAndSpreadsheetTests` 在 `/private/tmp/LunarBreezeTests/<uuid>/` 隔离沙盒中验证 ① 含 `"=CMD|' /C calc'!A0"` 单元格经 `exportSpreadsheetToBuffer` 后 100% 安全转义；② 畸形高膨胀比 `.xlsx` 触发 `.spreadsheetFailed(.invalidArchive)`；③ 无 `UserExportConsentToken` 导出 100% 阻断且磁盘零残留文件。
