# `01-FormulaRecalcAndPublicForm` · 多维表全量 CRUD、`18` 位 `HALF_UP` 增量复算、锁页热投影与公开表单契约

## 对应未来源码文件（`Sources/ServerBitable/`）
- `BitableSchemaAndViewService.swift` — `BitableApp` / `BitableTable`（含 `time_zone_id` 与 L0 `validateSyntaxAndDAG` 判环）/ 6 视图 CRUD、`edit_policy` 与 `bitable:admin` 门禁校验器（单文件 `<= 320` 行）
- `ServerFormulaAndRollupEngine.swift` — 消费 `borrowing SecureKeyedBufferBatch<Int64>`、调用 L0 `FormulaEvaluating`（`18` 位 `HALF_UP` + `timeZoneIdentifier` + 深度 `<= 32`）与 `LINK/LOOKUP/ROLLUP` 级联计算产出 `CellRecalcDeltaBatch`（单文件 `<= 340` 行）
- `BitableLockedProjectionCacheActor.swift` — 锁页内存（`mmap + mlock`）`15min` 自动清零驱逐的列投影热缓存器，支撑跨页过滤、排序与 `DASHBOARD` 聚合统计（单文件 `<= 270` 行）
- `BitableAutomationService.swift` — `BitableAutomation` CRUD 与触发后站内信箱/第 2 盲槽/受控 `ControlledSMTPMailing` 动作执行器（单文件 `<= 260` 行）
- `SafeSpreadsheetImportExporter.swift` — 封装 L0 `SpreadsheetCoding`（防 Zip Bomb/XXE + 防公式注入单引号转义）（单文件 `<= 220` 行）
- `PublicFormZeroRTTReceiver.swift` — 解密前后双级频率限流、`public_form_enabled` 核验与 L4 `zstd + 256B/1024B` 分桶填充写库器（单文件 `<= 210` 行）
- `BitableController.swift` — `/api/bitables/*` 路由装配（单文件 `<= 300` 行）

## Swift 6 公开接口契约
```swift
// 跨网 DTO（BitableSpreadsheetFormat / BitableTableSchemaDTO / BitableProjectedQueryResult）已统一归口至 L0 LunarBreezeModels。

public enum ServerBitableError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case appOrTableNotFound
    case adminPermissionRequired
    case writePermissionDenied
    case invalidTimeZoneIdentifier(String)
    /// 公式语法非法、深度超 32 或检出 A -> B -> C -> A 字段循环引用。
    case formulaValidationFailed(FormulaError)
    case cyclicCrossTableLinkOrRollup
    case publicFormDisabled
    case publicFormRateLimited
    case spreadsheetImportExportFailed(SpreadsheetError)
}

public protocol BitableManaging: Sendable {
    // MARK: - BitableApp 全量 CRUD
    func createOrUpdateApp(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        existingAppID: Int64?,
        name: String,
        icon: String,
        description: String,
        epochMillis: Int64
    ) async throws(ServerBitableError) -> BitableAppDTO

    func listApps(
        caller: AuthenticatedGatewayContext
    ) async throws(ServerBitableError) -> [BitableAppDTO]

    func deleteApp(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        appID: Int64
    ) async throws(ServerBitableError)

    // MARK: - BitableTable（含 timeZoneID 与 validateSyntaxAndDAG 判环）与 6 视图持久化
    func createOrUpdateTable(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        existingTableID: Int64?,
        appID: Int64,
        name: String,
        timeZoneID: String,
        fields: [BitableFieldSchema],
        editPolicy: String,
        allowedUserIDs: [Int64],
        publicFormEnabled: Bool,
        sortOrder: Int,
        epochMillis: Int64
    ) async throws(ServerBitableError) -> BitableTableSchemaDTO

    func listTables(
        caller: AuthenticatedGatewayContext,
        appID: Int64
    ) async throws(ServerBitableError) -> [BitableTableSchemaDTO]

    func deleteTable(
        caller: AuthenticatedGatewayContext,
        callerPerms: Set<RBACPermission>,
        tableID: Int64
    ) async throws(ServerBitableError)

    func saveTableViews(
        caller: AuthenticatedGatewayContext,
        tableID: Int64,
        views: [BitableViewDTO],
        epochMillis: Int64
    ) async throws(ServerBitableError) -> [BitableViewDTO]

    func listTableViews(
        caller: AuthenticatedGatewayContext,
        tableID: Int64
    ) async throws(ServerBitableError) -> [BitableViewDTO]

    // MARK: - 锁页 15min 热投影跨页查询、批行增量公式重算与自动化 CRUD
    func queryRecordsWithHotProjection(
        caller: AuthenticatedGatewayContext,
        tableID: Int64,
        viewID: String?,
        filterExpressionJSON: String?,
        page: Int,
        pageSize: Int,
        nowEpochMillis: Int64
    ) async throws(ServerBitableError) -> BitableProjectedQueryResult

    /// 严禁使用非法的 [Int64: SecureBuffer]，统一接收 L0 线性非拷贝批容器 borrowing SecureKeyedBufferBatch<Int64>（key <= 0 代表使用 HLCInt64IDGenerator 新建行）；
    /// 支持显式透传 on session: (any ParameterizedSQLSession)?（供审批完结跨包同会话原子回写，普通请求传 nil 自开事务）；
    /// 调用 L0 18 位 HALF_UP + table.time_zone_id 公式引擎级联重算并返回受影响脏格增量集 CellRecalcDeltaBatch！
    func upsertAndRecalculateRecords(
        callerUserID: Int64,
        tableID: Int64,
        mutatedCellsByRow: borrowing SecureKeyedBufferBatch<Int64>,
        epochMillis: Int64,
        on session: (any ParameterizedSQLSession)?
    ) async throws(ServerBitableError) -> CellRecalcDeltaBatch

    func deleteRecords(
        caller: AuthenticatedGatewayContext,
        tableID: Int64,
        recordIDs: [Int64],
        epochMillis: Int64
    ) async throws(ServerBitableError) -> CellRecalcDeltaBatch

    func upsertAutomation(
        caller: AuthenticatedGatewayContext,
        existingAutomationID: Int64?,
        automation: BitableAutomationDTO,
        conditionValue: borrowing SecureBuffer,
        actionConfigJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerBitableError) -> BitableAutomationDTO

    func listAutomations(
        caller: AuthenticatedGatewayContext,
        tableID: Int64
    ) async throws(ServerBitableError) -> [BitableAutomationDTO]

    func deleteAutomation(
        caller: AuthenticatedGatewayContext,
        automationID: Int64
    ) async throws(ServerBitableError)

    // MARK: - MiniXLSX 导入导出与双级限流 0-RTT 公开表单
    func importSpreadsheetRecords(
        caller: AuthenticatedGatewayContext,
        tableID: Int64,
        format: BitableSpreadsheetFormat,
        archiveBytes: borrowing SecureBuffer,
        maxRows: Int,
        epochMillis: Int64
    ) async throws(ServerBitableError) -> CellRecalcDeltaBatch

    func exportSpreadsheet(
        caller: AuthenticatedGatewayContext,
        tableID: Int64,
        viewID: String?,
        format: BitableSpreadsheetFormat
    ) async throws(ServerBitableError) -> SecureBuffer

    /// 0-RTT 公开表单结构拉取（GET /api/bitables/public/{tableId}/schema）：前置纳入 (clientIP, tableID) 细粒度频率限流并强验 public_form_enabled == true，仅返回脱敏可写字段列表 writableFields 与表时区，0% 泄露表内既有记录。
    func getPublicFormSchema(
        clientIP: String,
        tableID: Int64
    ) async throws(ServerBitableError) -> PublicFormSchemaDTO

    /// 0-RTT 公开表单提交：前置通过粗粒度 IP 漏斗与解密后 (clientIP, tableID) 细粒度提交频率限流，校验 public_form_enabled == true；
    /// 严格按 writableFields 白名单剔除一切只读公式/关联/汇总列伪造键值、触发同表公式初算并同步失效/更新热投影缓存，经 HLCInt64IDGenerator 预生主键后执行锁页 zstd level 3 压缩 + 256B/1024B 分桶填充 + table|cells_json|id AAD 硬件 AES-256-GCM 写库。
    func acceptPublicZeroRTTSubmission(
        clientIP: String,
        tableID: Int64,
        submittedCellsJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerBitableError) -> Int64
}
```

## 前置条件与安全不变量
- **`18` 位 `HALF_UP` + 表级时区 + DAG 判环不变量**：`createOrUpdateTable` 保存字段列表前，对每一个 `.formula` 字段强制调用 `LunarBreezeEngines.FormulaEvaluating.validateSyntaxAndDAG` 并在跨表图上校验 `LINK/LOOKUP/ROLLUP` 无环（检出环路立即抛 `.formulaValidationFailed(.circularReferenceDetected(...))` 或 `.cyclicCrossTableLinkOrRollup`），同时校验 `TimeZone(identifier: timeZoneID) != nil`；`upsertAndRecalculateRecords` 返回完整 `CellRecalcDeltaBatch`，使 Tauri/Android 轻端免重拉整页即可原地刷新脏格。
- **锁页内存 `15min` 列投影热缓存配额与外部事务写失效不变量**：跨页过滤与 `DASHBOARD` 聚合将活跃表列投影保存在受全局 `mlock` 字节配额上限（默认 `<= 128 MiB` LRU 零化淘汰）约束的锁页缓存槽中；自开事务提交后即时增量同步，当 `upsertAndRecalculateRecords` 通过非空 `on session:` 参与审批完结等外部跨包事务时采用 **写失效（Invalidate-on-Write）** 清空该表热缓存槽位（防止外部事务回滚在内存中残留脏投影），连续 `15 分钟` 无访问或收到 `SEALED`/关停信号 `< 5ms` 强制擦除驱逐。
- **公开表单双级限流与 `256B/1024B` 填充抗长度侧信道不变量**：`acceptPublicZeroRTTSubmission` 严禁暴露任何存量 `bitable_record`；`cells_json` 在锁页 `zstd` 压缩后必须补齐至 `256B`（`<= 4KB`）或 `1024B`（`> 4KB`）整数倍再加密落库，彻底封死外部攻击者借枚举输入观测密文体积变化的 CRIME/BREACH 长度侧信道。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`mutatedCellsByRow`（`SecureKeyedBufferBatch<Int64>`）遍历重算并经 L4 压缩填充封装写回 `bitable_record.cells_json` 后立即由调用方 `zeroizeAll()`；`exportSpreadsheet` 产出的 `SecureBuffer` 在 L2 网关加密出站后于 `defer` 内 `zeroizeNow()`。
- **离线单元测试注入边界**：使用 `Swift Testing` 验证 ① 提交 `A = {B} + 1, B = {A} + 1` 表结构 100% 抛 `.formulaValidationFailed(.circularReferenceDetected)`；② 跨 `Asia/Shanghai` 与 `UTC` 表时区的 `TODAY()` 及财务乘除 `18` 位 `HALF_UP` 产出精确 `CellRecalcDeltaBatch`；③ 传入非空 `on session:` 在 SQLite `BEGIN IMMEDIATE` 下与审批联动零死锁提交；④ 公开表单高频洪泛精准触发 `.publicFormRateLimited` 且落盘密文长度恒为 `256B/1024B` 倍数。
