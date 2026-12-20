# `ServerPersistence` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（`nonisolated` / `actor`）
- **单一职责**：服务端 **43 张持久化物理表**的纯 **`SQLKit`** 双库（`PostgresNIO` 生产模式 + `SQLiteNIO` 单机评估模式，**彻底弃用 Fluent ORM `@Model` 引用类型反射**）轻量 `MigrationRunner`、统一错误 `PersistenceError`、静态表列名枚举 `DBSchema`（同源绑定 L4 `AAD`）、**内存 `O(1)` 免查库 `HLCInt64IDGenerator` 混合逻辑时钟主键生成器**（彻底废除跨连接查库发号，根除 SQLite 写事务重入自死锁）、**编译级封禁裸 `String` SQL（仅接受 `SQLQueryString` 参数化查询）且内置双模 `rowWriteLockClause`（PG `"FOR UPDATE"` / SQLite `""`）**的悲观行锁 / Savepoint / 原子 CAS 事务执行器、跨 S3 同事务 Outbox `TransactionalOutboxEnqueuing`、以及独立隔离 0-RTT 去重池、`2048` 位滑窗位图、盲槽 `3s` 冷却锁与 Redis 7 / 内存 Actor 双模集群总线。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `vapor/sql-kit`、`vapor/postgres-nio`、`vapor/sqlite-nio`、`swift-server/RediStack`、`swift-server/swift-service-lifecycle`（**零 `vapor/fluent` 依赖，零 `URLSession` 依赖**）。
- **硬性红线**：严禁暴露任何接受裸 `String` SQL 的公开执行方法；严禁裸写数据库方言 `FOR UPDATE`、`NOW()` 或 `SELECT *`；所有跨 Actor 流转的数据行必须为 `100% Sendable struct` 纯值类型。

## 本包内分模块契约文件
1. `01-DatabaseMigrationsAndPool-Contract.md` — 43 张表迁移、`PersistenceError`、`HLCInt64IDGenerator`、双模 `rowWriteLockClause` 事务与同事务 Outbox 契约
2. `02-ClusterEventBusAndReplayStore-Contract.md` — 独立 0-RTT 去重池、`2048` 位滑窗位图、盲槽 `3s` 冷却锁与双模集群广播/协同锁契约
