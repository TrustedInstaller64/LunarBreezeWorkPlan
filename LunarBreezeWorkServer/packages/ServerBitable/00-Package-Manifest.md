# `ServerBitable` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：多维表格 `BitableApp` 与 `BitableTable`（含表级 `time_zone_id` 与 L0 `validateSyntaxAndDAG` 语法/循环依赖判环）全量 CRUD、14 种字段类型与 6 大视图（`GRID / KANBAN / CALENDAR / GALLERY / DASHBOARD / FORM`，兼容解码 `"STATS"`）L4 密文持久化、基于 `borrowing SecureKeyedBufferBatch<Int64>` 的非拷贝批行修改、调用同源 L0 `LunarBreezeEngines.FormulaEvaluator`（`18` 位 `HALF_UP` 定点精度 + 最大递归深度 `32` + 表级时区）执行本表公式与跨表 `LINK / LOOKUP / ROLLUP` 权威级联复算并直接返回 **`CellRecalcDeltaBatch`**（支持透传 `on session: (any ParameterizedSQLSession)?` 同事务联动）、依托锁页内存 `15min` 自动清零列投影热缓存的跨页过滤与聚合统计、`BitableAutomation` 全量 CRUD、调用 L0 `MiniXLSX` 安全导入导出、以及经双级频率限流与 L4 `zstd + 256B/1024B` 填充写库的 0-RTT 公开收集表单。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`、`ServerBlindPush`。
- **硬性红线**：严禁将 `~Copyable SecureBuffer` 放入 `Dictionary / Array / Tuple`（批量行入参强制使用 `SecureKeyedBufferBatch<Int64>`）；`.xlsx` / `.csv` 导出必须转义以 `=`, `+`, `-`, `@`, `\t`, `\r` 开头的危险文本单元格防公式注入，导入严格限制膨胀比防 Zip Bomb；公开表单 `cells_json` 落盘必须执行锁页 `zstd + 256B/1024B` 分桶填充防长度侧信道。

## 本包内分模块契约文件
1. `01-FormulaRecalcAndPublicForm-Contract.md` — App/Table/View/Automation 全量 CRUD、`SecureKeyedBufferBatch<Int64>`、`18` 位 `HALF_UP` 级联复算 `CellRecalcDeltaBatch`、`15min` 锁页热投影、导入导出与双级限流公开表单契约
