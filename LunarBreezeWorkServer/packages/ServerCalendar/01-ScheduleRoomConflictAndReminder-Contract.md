# `01-ScheduleRoomConflictAndReminder` · 周期日程展开、会议室排他锁防双订幻读与会前 `15min` 盲槽提醒契约

## 对应未来源码文件（`Sources/ServerCalendar/`）
- `RecurrenceWindowExpander.swift` — `NONE / WEEKLY / MONTHLY`（截止 `recurrenceUntilEpochMs`）周期实例半开区间 `[start, end)` 纯函数展开器（单文件 `<= 220` 行）
- `MeetingRoomExclusiveLockGuard.swift` — 规范化 `room_name` 双模事务级排他锁（PG `pg_advisory_xact_lock` / SQLite `BEGIN IMMEDIATE`）与周期展开重叠防撞器（单文件 `<= 250` 行）
- `CalendarScheduleService.swift` — 日程创建/编辑/删除/窗口展开查询（含 `colorHex`、`recurrenceUntilEpochMs`）与 `title` / `description` `HLCInt64IDGenerator` 主键 AAD L4 密文存储服务（单文件 `<= 300` 行）
- `CalendarReminderCronActor.swift` — 遵循 `ServiceLifecycle.Service`：每 `60s` 扫描未来 **`15 分钟`（`900_000 ms`）** 内即将开始的单次/周期实例，按 `last_reminded_occurrence_at` 幂等写入站内通知并经 `ServerBlindPush` 唤醒第 2 盲槽（单文件 `<= 260` 行）
- `CalendarController.swift` — `/api/calendar/*` 路由装配（单文件 `<= 240` 行）

## Swift 6 公开接口契约
```swift
public enum CalendarConstants: Sendable {
    /// 全栈统一锁死会前 15 分钟（900_000 ms）提醒提前量。
    public static let reminderLeadTimeMillis: Int64 = 15 * 60 * 1_000
    /// 周期会议室防撞最大展开实例数安全护栏（如每周例会最多向前展开 104 期 = 2 年）。
    public static let maxRecurrenceExpansionInstances: Int = 104
}

public enum ServerCalendarError: Error, Sendable, Equatable {
    case vaultSealed
    case persistence(PersistenceError)
    case eventNotFound
    case invalidTimeRange
    case invalidColorHex(String)
    case recurrenceHorizonExceeded(maxInstances: Int)
    /// 规范化会议室在同一时段（含周期展开后的某期实例）已被占用（映射 HTTP 409 LB-SYNC-409）。
    case meetingRoomConflict(roomName: String, conflictingEventID: Int64, conflictOccurrenceStartMs: Int64)
    case unauthorizedEventModification
}

public protocol CalendarScheduleManaging: Sendable {
    /// 创建（existingEventID == nil）或修改日程：完整持久化 input 中的 colorHex、recurrence、recurrenceUntilEpochMs、roomName 与 participantUserIDs；
    /// 若 input.roomName 非空，强制在事务内按规范化 roomName 加排他锁并展开新旧全部周期区间检测重叠！
    func createOrUpdateEvent(
        actor: AuthenticatedGatewayContext,
        existingEventID: Int64?,
        input: CreateCalendarEventInput,
        title: borrowing SecureBuffer,
        description: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerCalendarError) -> CalendarEventDTO

    /// 按时间窗口展开查询当前用户可见（本人创建或属于 participantUserIDs）的单次及周期日程实例。
    func listEventsInWindow(
        caller: AuthenticatedGatewayContext,
        windowStartEpochMs: Int64,
        windowEndEpochMs: Int64
    ) async throws(ServerCalendarError) -> [CalendarEventDTO]

    /// 删除日程：仅创建人 creatorUserID 或系统管理员可执行。
    func deleteEvent(
        actor: AuthenticatedGatewayContext,
        actorRoleCode: String,
        eventID: Int64
    ) async throws(ServerCalendarError)

    /// 会前 15 分钟（900_000 ms）定时提醒分发：计算下一期 occurrenceStartMs，当 0 < occurrenceStartMs - nowEpochMillis <= 900_000
    /// 且 (last_reminded_occurrence_at == nil || last_reminded_occurrence_at! < occurrenceStartMs) 时，
    /// 原子更新 last_reminded_occurrence_at = occurrenceStartMs 并通过 BlindPushManaging.enqueueSystemWakeupForUser(targetUserID:encryptedSystemNotice:on:) 唤醒参会人第 2 盲槽。
    func scanAndDispatchFifteenMinuteReminders(
        nowEpochMillis: Int64
    ) async throws(ServerCalendarError) -> Int
}
```

## 前置条件与安全不变量
- **规范化 `room_name` 事务级排他锁防 `Write Skew` 幻读与自身编辑豁免不变量**：当两笔并发事务同时向尚无记录的 `"301 会议室"`（或 `" 301 会议室 "`）插入重叠日程时，普通 `SELECT ... FOR UPDATE` 因锁不住不存在的行会导致 PostgreSQL `READ COMMITTED` 下双双插入成功（`Write Skew` 双订幻读）。因此服务端必须先规范化 `normRoom = roomName.trimmingCharacters(in: .whitespacesAndNewlines).lowercased()`，在事务首句对 PostgreSQL 执行 `SELECT pg_advisory_xact_lock(hashtext(\(bind: normRoom)))`（SQLite 自动由 `BEGIN IMMEDIATE` 串行化写事务），随后展开该会议室除 `existingEventID` 自身旧行外的全部现存单次与周期日程实例区间 `[startA, endA)` 与新日程展开区间 `[startB, endB)` 逐对核验 `startA < endB && endA > startB`（首尾相接 `endA == startB` 允许放行；若编辑将开始时间顺延至未来则同步重置 `last_reminded_occurrence_at = nil`），并发双订 100% 阻断。
- **会前 `15` 分钟逐周期精准提醒与短事务解耦不变量**：提前量恒为 `15min`（`900_000 ms`）；通过 `cal_event.last_reminded_occurrence_at BIGINT` 记录最近已提醒的那一期实例开始毫秒数，先在毫秒级短事务内完成 `last_reminded_occurrence_at` 更新与站内通知落库提交，随后在数据库事务锁外调用 HTTP/2 `BlindPushManaging` 唤醒参会人第 2 盲槽 `SYSTEM_BOT_DEDICATED`（严禁持数据库锁等待外部 APNs/FCM 网络往返）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：日程 `title` 与 `description` 在完成 L4 加密写库后立即于同一栈帧清零；参会人第 2 盲槽凭证 `SystemBlindSlotBindingDTO` 由 `BlindPushManaging.enqueueSystemWakeupForUser(targetUserID:encryptedSystemNotice:on:)` 内部瞬时解封投递后立即清零。
- **离线单元测试注入边界**：使用 `Swift Testing` 验证 ① 两个并发任务同时预订空白 `"Room-A"` 的 `14:00-15:00` 严格 `1` 成 `1` 抛 `.meetingRoomConflict`；② 本周三创建的 `WEEKLY` 周会与三周后周三的单次同会议室预订精准检出第 4 期重叠冲突；③ 虚拟时钟分别拨至第 1 周会前 `14min` 与第 2 周会前 `14min`，断言 `scanAndDispatchFifteenMinuteReminders` 每期各触发 `1` 次盲槽推送且同周重复扫描触发数为 `0`。
