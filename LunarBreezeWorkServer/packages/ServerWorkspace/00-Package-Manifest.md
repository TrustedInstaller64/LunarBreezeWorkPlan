# `ServerWorkspace` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：个人工作台四合一聚合态势、企业公告全量 CRUD + `ParameterizedSQLSession.rowWriteLockClause` 行锁原子去重更新 `read_user_ids_json`、站内通知信箱列表与单条/全部已读（`sys_notification`）、个人待办全量 CRUD（`todo_item`）、以及依托**锁页内存 `15min` 自动清零驱逐热投影索引 `ProtectedL4SearchProjectionActor`（配全局解密并发信号量与单用户新搜索自动取消检查）**按 RBAC `DataScope` 与空间 ACL 检索 **5 类服务端 L4 资产（同事、审批单、多维表、Wiki、CRM）**的毫秒级 `/api/search`。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：`/api/search` 严禁触碰任何 `[L3 E2EE]` 表（`im_message` 与全三层 `PERSONAL / DEPT / SHARED` 云盘文件名均由客户端端侧内存索引检索融合），且对 L4 资产必须先按 `DataScope` / `wiki_space_acl` 过滤候选行主键集再查热投影匹配；`ServerWorkspaceError` 必须内嵌 `.vaultSealed` 与 `.persistence(PersistenceError)`。

## 本包内分模块契约文件
1. `01-NoticeTodoAndScopedSearch-Contract.md` — 工作台聚合、行锁去重公告、通知信箱、个人待办 CRUD 与 `ProtectedL4SearchProjectionActor` 热投影检索契约
