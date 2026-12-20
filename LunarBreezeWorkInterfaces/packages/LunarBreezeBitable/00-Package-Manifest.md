# `LunarBreezeBitable` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：飞书级多维表格应用/数据表管理、行写策略配置、**14 种字段类型（含升级版组织架构多选 `USER` 选人器）**、跨表 `LINK / LOOKUP / ROLLUP`、绑定表级 `timeZoneID`（默认 `"Asia/Shanghai"`）调用 L0 `18` 位 `HALF_UP` + DAG 判环 `LunarBreezeEngines.FormulaEvaluating` 实时预览、`updateCell` 直接消费服务端权威增量回包 **`CellRecalcDeltaBatch`** 局部刷新脏格（免整页 200 行重拉解密；`DesktopShell` Tauri 与 `AndroidShell` 轻端亦直接消费该增量回包免重复维护多语言公式引擎）、跨端冻结首列虚拟双向网格、6 大视图（含 Swift Charts `DASHBOARD`）、表级自动化机器人与全程基于 `SecureBuffer` 零 CoW `Data` 堆残留的 `.xlsx`/`.csv` 导入导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（严禁依赖任何其他 L3 业务包）
- **硬性红线**：严禁在本包定义任何跨网 `Codable` DTO（100% 引用 `nonisolated` L0 `LunarBreezeModels`）；单元格与导入导出明文流全程驻留于 `SecureBuffer` / `SecureKeyedBufferBatch`，禁止普通 CoW `Data` 明文堆残留。

## 本包内分模块契约文件
1. `01-DualAxisGridAndFormula-Contract.md` — 跨端双向虚拟网格、表级时区 `18` 位定点公式与 `CellRecalcDeltaBatch` 增量重算契约
2. `02-SixViewsAndAutomation-Contract.md` — 6 大视图、筛选分组、自动化与 `SecureBuffer` Excel/CSV 互通契约
