# `01-DatabaseMigrationsAndPool` · 纯 `SQLKit` 41 表双模迁移、静态 `DBSchema` 与参数化锁事务契约

## 对应未来源码文件（`Sources/ServerPersistence/Database/` & `Migrations/`）
- `DatabaseModeConfig.swift` — `postgresCluster` (`PostgresNIO`) 与 `sqliteStandalone` (`SQLiteNIO`) 双模连接池装配器
- `DBSchemaConstants.swift` — 41 张表静态表名/列名常量枚举（**同源供建表 DDL、`SQLQueryString` 查询与 L4 `AAD (table|column|pk)` 三处共用**，编译期消灭列名拼错）
- `PrimaryKeyPreallocator.swift` — 预分配确定性 `Int64` 主键（支持内存中先算完 L4 AAD 密文再执行单条原子 `INSERT`，零二次 `UPDATE` 窗口）
- `SQLKitMigrationRunner.swift` — 维护 `_lb_schema_migrations` 的轻量双库方言 DDL 执行器（批次 `01`~`04` 覆盖全部 41 表）
- `TypedSQLTransactionExecutor.swift` — **仅接受 `SQLKit.SQLQueryString`（硬封禁裸 `String`）**的跨 PG（`SELECT ... FOR UPDATE`）与 SQLite（`BEGIN IMMEDIATE`）悲观锁、Savepoint 与原子 CAS 执行器

## Swift 6 公开接口契约
```swift
public protocol ParameterizedSQLSession: Sendable {
    /// 编译级防 SQL 注入护栏：公开接口只接受预编译绑定参数的 SQLQueryString，严禁传入裸 String！
    func queryRows<Row: Decodable & Sendable>(
        _ sql: SQLQueryString,
        as type: Row.Type
    ) async throws(PersistenceError) -> [Row]

    @discardableResult
    func executeStatement(_ sql: SQLQueryString) async throws(PersistenceError) -> Int
}

public protocol TransactionalExecuting: Sendable {
    func nextPrimaryKey(tableName: String) async throws(PersistenceError) -> Int64

    func inTransaction<T: Sendable>(
        _ operation: @Sendable (any ParameterizedSQLSession) async throws -> T
    ) async throws -> T

    /// 独立子事务边界（用于批量审批中单单据联动请假/多维表失败隔离，不污染批次中其他单据）。
    func inIsolatedSavepoint<T: Sendable>(
        name: String,
        on session: any ParameterizedSQLSession,
        _ operation: @Sendable (any ParameterizedSQLSession) async throws -> T
    ) async throws -> T
}
```

## 前置条件与安全不变量
- **零 ORM ARC 明文滞留不变量**：无任何 `class` 模型对象；一律按「第一步仅查 `id / dept_id / owner_id` 裁剪权限 -> 第二步仅拉授权行的目标密文列 `struct` -> 解入 `SecureBuffer` 即焚计算」执行。
- **41 表零漂移不变量**：`im_message` 物理表无 `sender_id` 列，`push_blind_subscription` 无 `user_id`/`device_id` 列；同时锁多行必按主键升序获取 `FOR UPDATE` 防死锁。

## 零明文清零责任与可测试注入点
- **日志脱敏**：SQL 慢查询与错误日志严禁打印绑定参数值（防止瞬时参数或盲令牌进日志）。
- **测试注入边界**：每个测试用例创建独立内存/临时文件 SQLite 库（或独立 PG Test Schema），一键跑完 41 表正向迁移与回滚测试。
