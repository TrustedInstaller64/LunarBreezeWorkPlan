# `LunarBreezeBitable` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：飞书级多维表格应用/数据表管理、行写策略配置、**14 种字段类型（含升级版组织架构多选 `USER` 选人器）**、跨表 `LINK / LOOKUP / ROLLUP`、客户端调用 `LunarBreezeEngines.FormulaEvaluator` 实时预览、跨端冻结首列虚拟双向网格、6 大视图（含 Swift Charts `DASHBOARD`）、表级自动化机器人与 `.xlsx`/`.csv` 导入导出。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeEngines`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-DualAxisGridAndFormula-Contract.md` — 跨端双向虚拟网格、14 字段与实时公式
2. `02-SixViewsAndAutomation-Contract.md` — 6 大视图、筛选分组、自动化与 Excel 互通
