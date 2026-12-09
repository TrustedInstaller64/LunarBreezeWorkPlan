# `ServerPersistence` · Package 清单与边界规范

- **层级**：`S1 · 服务端安全网关与持久化底座层`（`nonisolated` / `actor`）
- **单一职责**：服务端 **41 张持久化物理表**的纯 **`SQLKit`** 双库（`PostgresNIO` 生产模式 + `SQLiteNIO` 单机评估模式，**彻底弃用 Fluent ORM `@Model` 引用类型反射**）轻量 `MigrationRunner`、静态表列名枚举 `DBSchema`（同源绑定 L4 `AAD`）、预分配 `Int64` 主键分配器、**编译级封禁裸 `String` SQL（仅接受 `SQLQueryString` 参数化查询）**的悲观行锁（`FOR UPDATE`）/ Savepoint / 原子 CAS 事务执行器、以及 Redis 7 / 内存 Actor 双模事件总线。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`；外部依赖 `vapor/sql-kit`、`vapor/postgres-nio`、`vapor/sqlite-nio`、`swift-server/RediStack`、`swift-server/swift-service-lifecycle`（**零 `vapor/fluent` 依赖**）。
- **硬性红线**：严禁暴露任何接受裸 `String` SQL 的公开执行方法；严禁使用 `SELECT *` 无差别拉取大密文列；所有跨 Actor 流转的数据行必须为 `100% Sendable struct` 纯值类型。

## 本包内分模块契约文件
1. `01-DatabaseMigrationsAndPool-Contract.md` — 41 张表迁移、连接池与悲观锁/CAS 事务原语契约
2. `02-ClusterEventBusAndReplayStore-Contract.md` — Redis 7 与内存双模集群广播、在线心跳及协同锁契约
