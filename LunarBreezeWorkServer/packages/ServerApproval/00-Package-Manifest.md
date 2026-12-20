# `ServerApproval` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：智能审批模板全量 CRUD（`approval:template`）与 `previewResolvedFlow` 动态预解析、16 层嵌套条件分支求值、4 种找人策略、4 种会签模式（`ANY / ALL / SEQUENTIAL / ANY_SEQUENTIAL`）、`BRANCH_SEQ_BUCKET = 100_000` 序号分桶（**单步内连续前加签间距归 `1` 时在行锁内自动等距重编号 Rebalance**）、双模 `session.rowWriteLockClause` 悲观行锁并发状态机、发起/同意/**批量同意（逐单独立短事务防 PG `40P01` 跨表死锁全批回滚）**/驳回（终止或 `PREVIOUS`）/前后加签/转交/撤回/催办/流程评论、**强制 Visited Set 多跳判环（`maxHops = 5`）的外出委托代理**、10 分钟周期超时督办、**经宿主桥接协议 `ApprovalCrossDomainLinking` 显式透传 `on session: any ParameterizedSQLSession` 同会话联动考勤请假与多维表回写 + `TransactionalOutboxEnqueuing` 同事务异步投递/回刷 IM 卡片与签名 Webhook**、以及统计汇总与复用 `LunarBreezeEngines` 的防公式注入 `MiniXLSX` 导出（`approval:export`）。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeEngines`、`ServerCryptoGateway`、`ServerPersistence`、`ServerOutboundGuard`、`ServerBlindPush`。
- **硬性红线**：严禁横向 `import ServerAttendance` / `ServerBitable` / `ServerMessaging`（跨 S3 写库统一走 `ApprovalCrossDomainLinking` 透传当前 `ParameterizedSQLSession`，IM 卡片与 Webhook 统一走同事务 `TransactionalOutboxEnqueuing`）；审批条件深度硬上限 `16`、委托代理链深度硬上限 `maxHops = 5`；严禁在 `protocol` 内部编写非法的 `public` 修饰符。

## 本包内分模块契约文件
1. `01-PessimisticFlowAndBranchBucket-Contract.md` — 模板全量 CRUD、`rowWriteLockClause` 悲观锁状态机、间距归 `1` 自动重编号、逐单短事务批量同意、`maxHops = 5` 委托判环、同会话跨包联动 + Outbox 与 `MiniXLSX` 导出契约
