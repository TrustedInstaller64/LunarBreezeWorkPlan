# `LunarBreezeCRM` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：企业客户台账管理（`crm_contact`）、潜在/跟进中/已签约/归档四阶段看板流转、**严格遵循当前角色 `RBAC DataScope`（`SELF / DEPT / DEPT_AND_SUB / ALL`）可见性隔离（固化立项归属部门 `ownerDeptID` 防调岗带单，非管理员新建强绑本人）**、**调用服务端租户 `HMAC-SHA384` 盲索引的脱敏防撞单查询（`checkDuplicateContact`）**、以及敏感联系方式（手机号/邮箱/跟进备注）`SecureBuffer` 按需解封与防截屏安全展示。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeDesignSystem`（严禁依赖任何其他 L3 业务包）
- **硬性红线**：严禁在本包定义任何跨网 `Codable` DTO（100% 引用 `nonisolated` L0 `LunarBreezeModels`）；严禁绕过 `RBAC DataScope` 做全员无差别明文展示；客户手机号 `phoneE164`、邮箱与备注全程借用 `SecureBuffer` 处理，禁止落入普通 `String` 长驻缓存。

## 本包内分模块契约文件
1. `01-CustomerPipeline-Contract.md` — 严格 `RBAC DataScope` 客户台账、固化 `ownerDeptID`、`HMAC-SHA384` 盲索引脱敏防撞单与 `SecureBuffer` 密文详情契约
