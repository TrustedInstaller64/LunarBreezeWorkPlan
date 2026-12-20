# `ServerOrg` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：树形部门全量 CRUD（防环校验、非空禁删、设置部门主管）、10 项 `RBACPermission` 与 4 级 `DataScope` 防提权角色 CRUD、员工创建/编辑/停用/跨部门调岗（**停用或跨部门调岗同事务自动置位所属群聊第 14 表与原部门/公共云盘第 42 表 `rotation_required = TRUE`**）、CSV 批量预建导入（以 `SecureKeyedBufferBatch<String>` 安全返回邀请码）、签发 `15min` 一次性恢复码 `issueOneTimeRecoveryCode`、以及全公司员工主公钥与活跃子设备交叉证书目录查询。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：一切角色创建/编辑与用户赋权必须调用同源 `LunarBreezeModels.RBACPolicyEvaluator.canActor(...)` 防提权；严禁将 `~Copyable SecureBuffer` 放入标准库 `Array`/`Dictionary`；`ServerOrgError` 必须内嵌 `.vaultSealed` 与 `.persistence(PersistenceError)`。

## 本包内分模块契约文件
1. `01-DeptRosterAndRBACService-Contract.md` — 部门树 CRUD、角色防提权矩阵、员工调岗/停用脏纪元联动、CSV 导入与 `15min` 恢复码签发契约
