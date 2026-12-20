# `01-DatabaseMigrationsAndPool` · 纯 `SQLKit` 43 表双模迁移、`HLCInt64IDGenerator`、双模 `rowWriteLockClause` 与同事务 Outbox 契约

## 对应未来源码文件（`Sources/ServerPersistence/Database/` & `Migrations/`）
- `PersistenceError.swift` — 跨 `PostgresNIO` 与 `SQLiteNIO` 归一化的编译级强类型持久化错误枚举
- `DatabaseModeConfig.swift` — `postgresCluster` (`PostgresNIO`) 与 `sqliteStandalone` (`SQLiteNIO` WAL 单写串行队列) 双模连接池装配器
- `DBSchemaConstants.swift` — **43 张持久化物理表**静态表名/列名常量枚举（**同源供建表 DDL、`SQLQueryString` 查询与 L4 `AAD (table|column|pk)` 三处共用**，编译期消灭列名拼错）
- `HLCInt64IDGenerator.swift` — **内存 `O(1)` 免查库混合逻辑时钟（HLC）正数 `63-bit Int64` 主键生成器**（彻底废除跨连接查库发号，根除 SQLite 写事务重入自死锁）
- `SQLKitMigrationRunner.swift` — 维护系统基础设施表 `_lb_schema_migrations` 与 `_lb_transactional_outbox`、并执行全部 **43 张核心业务表**（批次 `01`~`04`）的轻量双库方言 DDL 执行器
- `TypedSQLTransactionExecutor.swift` — **仅接受 `SQLKit.SQLQueryString`（硬封禁裸 `String`）**、内置双模 `rowWriteLockClause`、Savepoint 与原子 CAS 执行器
- `TransactionalOutboxStore.swift` — 基于系统表 `_lb_transactional_outbox`（指数退避重试 `next_retry_at_ms`；超管首次签发 `SYSTEM_BOT_ONLY` 证书前卡片事件置于 `PENDING_BOT_CERT` 安全挂起不丢单）的跨 S3 零横向耦合同会话事务 Outbox 入队与投递器

## Swift 6 公开接口契约
```swift
public enum PersistenceError: Error, Sendable, Equatable {
    case connectionPoolExhausted
    case uniqueConstraintViolation(constraint: String)
    case foreignKeyConstraintViolation
    case optimisticLockOrCASConflict
    case serializationOrDeadlockFailure
    case rowDecodingFailed(column: String)
    case migrationFailed(version: String, reason: String)
    case underlyingDriverError(code: String)
}

/// 内存 O(1) 免查库混合逻辑时钟主键生成器：48-bit 单调毫秒 HLC + 6-bit nodeID (0..63) + 9-bit 同毫秒序列 = 恒正数 63-bit Int64。
/// 支持业务层在进入数据库事务前零 I/O 预生主键计算 L4 AAD (table|column|id)，彻底消除跨连接查库与二次 UPDATE 窗口。
public struct HLCInt64IDGenerator: Sendable {
    public init(nodeID: UInt16)
    public func nextMonotonicID(nowEpochMillis: Int64) -> Int64
}

public protocol ParameterizedSQLSession: Sendable {
    /// 双模悲观写锁子句：PostgreSQL 生产模式返回 `"FOR UPDATE"`；SQLite 单机模式（已处于 `BEGIN IMMEDIATE` 单写排他事务）返回空 `""`，严禁业务包裸写方言 `FOR UPDATE`！
    var rowWriteLockClause: SQLQueryString { get }

    /// 编译级防 SQL 注入护栏：公开接口只接受预编译绑定参数的 SQLQueryString，严禁传入裸 String 或使用 SELECT * / NOW()！
    func queryRows<Row: Decodable & Sendable>(
        _ sql: SQLQueryString,
        as type: Row.Type
    ) async throws(PersistenceError) -> [Row]

    @discardableResult
    func executeStatement(_ sql: SQLQueryString) async throws(PersistenceError) -> Int
}

public protocol TransactionalExecuting: Sendable {
    func inTransaction<T: Sendable>(
        _ operation: @Sendable (any ParameterizedSQLSession) async throws -> T
    ) async throws -> T

    /// 独立子事务边界（用于单事务内局部可恢复步骤隔离；注：批量审批顶层采用逐单独立短事务防长锁）。
    func inIsolatedSavepoint<T: Sendable>(
        name: String,
        on session: any ParameterizedSQLSession,
        _ operation: @Sendable (any ParameterizedSQLSession) async throws -> T
    ) async throws -> T
}

/// 同事务可靠异步副作用信封（例如审批流转同事务写库后异步投递加密机器人互动卡片与 Webhook）。
public struct OutboxEventEnvelope: Codable, Sendable, Equatable {
    public let eventID: Int64
    public let topic: String
    public let aggregateID: Int64
    public let encryptedPayloadBlob: Data
    public let createdAtEpochMs: Int64

    public init(eventID: Int64, topic: String, aggregateID: Int64, encryptedPayloadBlob: Data, createdAtEpochMs: Int64)
}

public protocol TransactionalOutboxEnqueuing: Sendable {
    /// 与主业务变更共用同一个 ParameterizedSQLSession 原子写入 Outbox，确保业务提交与异步通知 100% 最终一致、回滚则零幽灵通知。
    func enqueueOutboxEvent(
        _ event: OutboxEventEnvelope,
        on session: any ParameterizedSQLSession
    ) async throws(PersistenceError)
}
```

## 前置条件与安全不变量
- **免查库发号防自死锁不变量**：全栈彻底废除任何查库获取下一个主键的方法；一切新行主键均由 `HLCInt64IDGenerator.nextMonotonicID(nowEpochMillis:)` 在内存原子无锁/微锁 `O(1)` 生成正数 `63-bit Int64`（最高符号位恒为 `0`，时钟回拨自动单调顺延逻辑毫秒或进位序列），先在 `SecureBuffer` 内绑定 `DBSchema` `table|column|pk` AAD 算完 L4 密文，再在事务内执行单条 `INSERT`。
- **零方言泄漏与零 ORM ARC 滞留不变量**：全服务端严禁在业务 SQL 中裸写 `FOR UPDATE`（统一插值 `\(session.rowWriteLockClause)`）、`NOW()`（统一绑定 Swift `Int64` 毫秒时间戳）或 `SELECT *`；一律按「第一步仅查 `id / dept_id / owner_id` 裁剪权限 -> 第二步仅拉授权行的目标密文列 `Sendable struct` -> 解入 `SecureBuffer` 即焚计算」执行。
- **43 张业务表 + 2 张系统表结构与锁序不变量**：除 `_lb_schema_migrations` 与 `_lb_transactional_outbox`（随离线密文冷备一并归档未消费行）两张系统表外，43 张业务表中 `im_message` 物理表无 `sender_id` 列，`push_blind_subscription` 无 `user_id`/`device_id` 列；同一事务锁定多行时必须按主键升序加锁防 PG 死锁；跨 S3 写库协同统一显式透传 `on session: any ParameterizedSQLSession` + `TransactionalOutboxEnqueuing`。

## 零明文清零责任与可测试注入点
- **日志脱敏与清零**：SQL 慢查询与 `PersistenceError` 严禁打印任何绑定参数值或密文字节；`OutboxEventEnvelope.encryptedPayloadBlob` 必须先经 L3/L4 加密后再入队落库。
- **测试注入边界**：单测验证 ① `HLCInt64IDGenerator` 在 64 并发 Task 下生成 100,000 个 ID（含模拟系统时钟回拨 `500ms`）100% 严格单调递增、零碰撞且恒 `> 0`；② 同一套含 `\(session.rowWriteLockClause)` 的事务代码在内存 SQLite 与 PostgreSQL 16 双后端 100% 零语法报错跑通 43 表正向迁移与并发提交。
