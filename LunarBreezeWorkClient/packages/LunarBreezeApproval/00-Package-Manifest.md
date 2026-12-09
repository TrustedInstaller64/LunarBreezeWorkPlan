# `LunarBreezeApproval` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：钉钉级可视化表单与明细子表设计器、最大 `16` 层 `AND/OR` 条件分支路由编排与提交前动态预览、4 种找人策略与 4 种会签模式（`ANY / ALL / SEQUENTIAL / ANY_SEQUENTIAL`）签批、批量同意、前/后加签、转交、`PREVIOUS` 退回、外出委托防环、Webhook 日志、统计导出与签批 PDF 存档。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-FormAndConditionFlow-Contract.md` — 表单/子表设计器与条件分支预览
2. `02-SigningActionsAndDelegate-Contract.md` — 四模式签批动作、委托与 PDF 存档
