# `01-ScheduleAndRoomConflict` · 共享周期日程、会议室防撞与会前 `15` 分钟提醒契约

## 对应未来源码文件（`Sources/LunarBreezeCalendar/Public/`、`Stores/`、`Views/`、`Components/` · 单文件 `<= 300` 行）
- `Public/CalendarModule.swift` — 实现 `FeatureModuleContract`（`.calendar`），响应 `AppRoute.calendarHome(focusDateISO:)`（含会前 `15` 分钟提醒深链直达）
- `Public/CalendarClientError.swift` — 日程客户端编译级错误枚举（零跨网 `Codable` 定义）
- `Stores/TeamCalendarStore.swift` — 直接消费 L0 `LunarBreezeModels.CreateCalendarEventInput`（含 `colorHex` 与 `recurrenceUntilEpochMs`）、周期实例窗口展开、实体会议室冲突预检与会前 `15` 分钟提醒调度器
- `Views/TeamCalendarView.swift`、`Views/EventEditorSheet.swift`
- `Components/RoomConflictAlertBanner.swift`、`Components/EventTimelineBlock.swift`

## Swift 6 公开接口契约
```swift
public enum CalendarClientError: Error, Sendable, Equatable {
    case invalidTimeRange(startEpochMs: Int64, endEpochMs: Int64)
    case recurrenceEndPrecedesStart(untilEpochMs: Int64)
    case meetingRoomConflict(roomName: String)
    case unauthorizedEventModification
    case network(NetworkError)
}

@MainActor
public protocol TeamCalendarManaging {
    /// 全栈锁死统一会前提醒提前量：15 分钟（与服务端 15min last_reminded_occurrence_at 去重扫描窗口严格一致）。
    static var reminderLeadMinutes: Int { get } // 恒为 15

    /// 按闭开时间窗口 [fromEpochMs, toEpochMs) 拉取当前用户可见的日程及 WEEKLY / MONTHLY 周期展开实例。
    func listVisibleEvents(
        fromEpochMs: Int64,
        toEpochMs: Int64
    ) async throws(CalendarClientError) -> [CalendarEventDTO]

    /// 新建日程：直接引用 L0 LunarBreezeModels.CreateCalendarEventInput（含 colorHex 与 recurrenceUntilEpochMs；本包 0 重复 Codable 定义）；
    /// 非线上实体会议室（roomName 非空）将触发服务端事务级排他锁半开区间 [start, end) 重叠阻断校验。
    func createEvent(
        _ input: CreateCalendarEventInput
    ) async throws(CalendarClientError) -> CalendarEventDTO

    func updateEvent(
        id: Int64,
        input: CreateCalendarEventInput
    ) async throws(CalendarClientError) -> CalendarEventDTO

    func deleteEvent(id: Int64) async throws(CalendarClientError)
}
```

## 前置条件与安全不变量
- **L0 单一输入 DTO 与时间区间合法性不变量**：本包**严禁私自定义 `CreateCalendarEventInput` 或任何 `Codable` 结构体**，100% 直接复用 L0 `LunarBreezeModels.CreateCalendarEventInput`；发网前强制校验 `input.endTimeEpochMs > input.startTimeEpochMs`，且当 `input.recurrence != .none` 且指定 `recurrenceUntilEpochMs` 时满足 `recurrenceUntilEpochMs >= input.endTimeEpochMs`。
- **实体会议室半开区间防双订与统一 `15` 分钟提醒不变量**：同一非空实体 `roomName`（含周期展开实例）按半开区间 `existing.start < new.end && existing.end > new.start` 判定冲突（`10:00-11:00` 与 `11:00-12:00` 首尾相接合法放行；重叠返回 `409` 映射为 `.meetingRoomConflict`）；端云会前提醒统一锁定 **会前 `15` 分钟**（服务端按 `last_reminded_occurrence_at` 幂等去重投递第 2 盲槽/站内通知，点击通过 `AppRoute.calendarHome(focusDateISO:)` 直达焦点时段）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：日程解密标题与会议纪要描述仅驻留于当前活跃日历窗口内存中（绝不写入未加密系统日历数据库或明文通知扩展磁盘日志），收到系统锁屏/挂起 `< 5ms` 零化信号时立即清空 `TeamCalendarStore` 内存事件列表与编辑草稿缓冲。
- **离线单元测试注入边界**：`TeamCalendarStoreTests` 注入 Mock `EncryptedTransporting`，验证 ① `TeamCalendarManaging.reminderLeadMinutes == 15`；② 带 `colorHex` 与 `recurrenceUntilEpochMs` 的 L0 `CreateCalendarEventInput` 区间合法性前置拦截；③ 实体会议室 `409` 响应精准映射为 `.meetingRoomConflict` 并驱动 `RoomConflictAlertBanner` 高亮。
