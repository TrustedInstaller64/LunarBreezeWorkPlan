# `ServerWorkspace` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：个人工作台四合一态势聚合、企业公告发布与已读追踪（`sys_announcement`）、站内通知信箱（`sys_notification`）、个人待办 CRUD（`todo_item`）、以及严格受当前用户 RBAC `dataScope` 与空间 ACL 约束的 `/api/search` 5 类可控资产检索（供客户端与端侧 `ProtectedMemorySearchIndex` 执行双路联邦合并）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：`/api/search` 严禁触碰 `[L3 E2EE]` 表（`im_message`、`PERSONAL` 云盘文件名均不在服务端检索范围内），且对 L4 资产必须先按 `dataScope` / `wiki_space_acl` 过滤候选集再做内存瞬时匹配，严禁全表解密扫描后才做权限裁剪。

## 本包内分模块契约文件
1. `01-NoticeTodoAndScopedSearch-Contract.md` — 工作台聚合、公告通知、待办与受控联邦检索契约
