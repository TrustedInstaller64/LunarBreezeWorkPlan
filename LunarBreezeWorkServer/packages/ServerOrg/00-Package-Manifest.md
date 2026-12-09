# `ServerOrg` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：树形部门管理（防环校验）、员工花名册与 CSV 批量预建账号、签发一次性高熵邀请码、10 项 RBAC 权限点与 4 级 `dataScope` 防提权角色矩阵管理、以及全公司员工主公钥与活跃子设备交叉证书目录查询。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：一切角色创建/编辑与用户赋权必须调用同源 `LunarBreezeModels.RBACPolicyEvaluator.canActor(...)`，严禁非 `ADMIN` 操作者创建或赋予超出自身权限子集/`dataScope` 等级的角色。

## 本包内分模块契约文件
1. `01-DeptRosterAndRBACService-Contract.md` — 组织树、花名册邀请签发、RBAC 防提权与设备证书目录契约
