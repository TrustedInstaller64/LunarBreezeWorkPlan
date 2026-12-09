# `LunarBreezeOrg` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：树形多级部门架构管理、员工花名册增删改停用与 CSV 批量导入、一次性邀请激活码签发/作废、企业通讯录（按 `dataScope` 隔离，点击同事经 `AppRoute.messagingConversation` 拉起私聊）、以及 RBAC 10 项功能权限 + 4 级 `DataScope` 角色矩阵防越权管理。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-DepartmentAndRoster-Contract.md` — 部门树、花名册、CSV 导入与发码
2. `02-RBACMatrixAndDirectory-Contract.md` — 角色权限矩阵与企业通讯录
