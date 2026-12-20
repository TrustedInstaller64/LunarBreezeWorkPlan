# `LunarBreezeApproval` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：钉钉级可视化表单与明细子表设计器、最大 `16` 层 `AND/OR` 条件分支路由编排与提交前动态预览、4 种找人策略与 4 种会签模式（`ANY / ALL / SEQUENTIAL / ANY_SEQUENTIAL`）签批、对接服务端逐单独立短事务成败明细的批量同意、前/后加签（`BRANCH_SEQ_BUCKET = 100_000` 间距归 1 自动重编号）、转交、`PREVIOUS` 退回、`maxHops = 5` 多跳防环外出委托、统计导出以及返回锁页 `SecureBuffer` 供 `CGDataProvider` 零 CoW 堆渲染的签批存档 PDF。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（0 横向 L3 依赖；`AddSignPosition`、`RejectStrategy` 等全部跨网 `Codable` 类型 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-FormAndConditionFlow-Contract.md` — 可视化表单/明细子表设计器与 `16` 层条件分支动态预览
2. `02-SigningActionsAndDelegate-Contract.md` — 四模式签批、逐单短事务批量同意、`maxHops = 5` 防环委托与 `SecureBuffer` 零 CoW PDF 存档
