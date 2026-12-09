# `ServerCRM` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：客户关系台账（`crm_contact`）CRUD、商机四阶段流转（线索 / 跟进中 / 报价签约 / 成交归档）、按当前登录人 RBAC `dataScope` 裁剪查询列表、严格锁定「仅客户归属负责人本人、持有 `crm:manage` 权限者或 `ADMIN`」可编辑/删除、以及客户敏感联系方式（`phone` / `email` / `notes`）的 L4 行列绑定密文存储。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：普通员工严禁越过 `dataScope` 枚举他人名下客户或篡改非本人负责的客户记录。

## 本包内分模块契约文件
1. `01-CustomerPipelineService-Contract.md` — 客户台账流转、归属编辑门禁与 L4 密文联系方式契约
