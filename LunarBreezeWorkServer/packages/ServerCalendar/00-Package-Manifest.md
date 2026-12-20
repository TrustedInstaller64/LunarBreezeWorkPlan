# `ServerCalendar` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**，已与考勤模块彻底解耦）
- **单一职责**：团队共享日程与周期循环事件全量 CRUD（`cal_event`，含 `colorHex` 主题色标、`recurrence`、`recurrenceUntilEpochMs` 与日程删除）、**实体会议室预订按规范化 `room_name` 加事务级排他锁（PostgreSQL `pg_advisory_xact_lock` / SQLite `BEGIN IMMEDIATE`）并展开单次与周期日程区间检测重叠（彻底根除 `Write Skew` 并发双订幻读）**、以及**全栈统一会前 `15` 分钟（`15min`）定时扫描并按 `last_reminded_occurrence_at` 逐周期精准联动本地 S2 包 `ServerBlindPush` 唤醒第 2 盲槽 `SYSTEM_BOT_DEDICATED`**。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerBlindPush`。
- **硬性红线**：凡指定非空 `roomName` 的创建或改期，必须在事务首步对规范化会议室名获取事务级排他锁并展开全部周期日程半开区间 `[start, end)` 检测重叠（严禁仅对已有行做 `FOR UPDATE` 漏放并发新插入幻读）；会前提醒提前量全栈统一锁定 **`15 分钟`（`900_000 ms`）**，严禁退回旧 `5 分钟` 或仅用布尔 `reminded` 导致周期周会第 2 周起断提醒。

## 本包内分模块契约文件
1. `01-ScheduleRoomConflictAndReminder-Contract.md` — 含 `colorHex`/`recurrenceUntilEpochMs` 的周期日程 CRUD、`room_name` 排他锁防双订幻读与会前 `15min` 逐周期第 2 盲槽提醒契约
