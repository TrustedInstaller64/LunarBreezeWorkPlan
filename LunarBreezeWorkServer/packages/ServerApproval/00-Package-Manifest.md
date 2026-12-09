# `ServerApproval` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：智能审批模板管理（`approval:template`）、16 层嵌套条件分支动态路由求值、4 种找人策略、4 种会签模式（`ANY / ALL / SEQUENTIAL / ANY_SEQUENTIAL`）、`BRANCH_SEQ_BUCKET = 100_000` 序号分桶、PostgreSQL `SELECT ... FOR UPDATE` 悲观行锁并发状态机、前后加签/转交/退回上一步（`PREVIOUS`）/批量同意（Savepoint 子事务隔离）、委托代理、10 分钟超时督办、以及经 `ServerOutboundGuard` 触发 HMAC 签名 Webhook。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility` | `Swift Testing`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`、`ServerBlindPush`。
- **硬性红线**：严禁横向 `import ServerAttendance` / `ServerBitable` / `ServerMessaging`（请假回写、多维表回写与审批机器人卡片投递统一通过构造器注入闭包/轻量领域事件协议解耦）；审批深度硬上限 `16`，严禁无 `FOR UPDATE` 行锁直接改写 `approval_instance` 状态。

## 本包内分模块契约文件
1. `01-PessimisticFlowAndBranchBucket-Contract.md` — 16 层分支路由、`FOR UPDATE` 悲观锁状态机与 `100_000` 分桶会签契约
