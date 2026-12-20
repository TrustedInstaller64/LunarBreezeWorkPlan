# `LunarBreezeOrg` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：树形多级部门架构管理、员工花名册增删改/跨部门调岗/停用与 CSV 批量导入、一次性邀请激活码签发、管理员为全丢机员工签发 `15min` 一次性恢复码（锁页 `SecureBuffer` 承载）、停用/调岗自动触发关联群与原部门云盘 `rotation_required` 脏纪元屏障联动、企业通讯录（按 `dataScope` 隔离，点击同事经 `AppRoute.messagingDirectWithUser(targetUserID:)` 零耦合拉起私聊）、以及 RBAC 10 项功能权限 + 4 级 `DataScope` 角色矩阵防越权管理。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（0 横向 L3 依赖；全部跨网 `Codable` DTO 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-DepartmentAndRoster-Contract.md` — 部门树、花名册、调岗/停用脏纪元联动、邀请码与 `15min` 一次性恢复码签发
2. `02-RBACMatrixAndDirectory-Contract.md` — 角色防提权矩阵与企业通讯录（含管理员恢复码签发入口）
