# `01-ScheduleRoomConflictAndReminder` · 共享日程、会议室防撞与提醒契约

## 对应未来源码文件（`Sources/ServerCalendar/`）
- `MeetingRoomConflictGuard.swift` — 同一 `room_name` 时间区间 `[start, end)` 事务级冲突检测器
- `CalendarScheduleService.swift` — 日程 CRUD、参与者可见性过滤与 `title`/`description` L4 密文存储服务
- `CalendarReminderCronActor.swift` — 每 60s 扫描未来 `5 分钟` 内未提醒日程并原子置 `reminded = true` 触发通知
- `CalendarController.swift` — `/api/calendar/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerCalendarError: Error, Sendable, Equatable {
    case invalidTimeRange
    case meetingRoomConflict(roomName: String, conflictingEventID: Int64)
    case unauthorizedEventModification
}

public protocol CalendarScheduleManaging: Sendable {
    func createOrUpdateEvent(
        actorUserID: Int64,
        existingEventID: Int64?,
        startTimeEpochMs: Int64,
        endTimeEpochMs: Int64,
        roomName: String?,
        participantUserIDs: [Int64],
        title: borrowing SecureBuffer,
        description: borrowing SecureBuffer
    ) async throws(ServerCalendarError) -> Int64
}
```

## 前置条件与安全不变量
- **半开区间防撞不变量**：强制 `endTimeEpochMs > startTimeEpochMs`；重叠判定条件恒为 `existing.start_time < newEnd && existing.end_time > newStart`，并发抢订同一会议室必有一方回滚返回 HTTP `409`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：日程 `title` 与会议纪要 `description` 经 L4 加密落盘后瞬时缓冲立即清零。
- **测试注入边界**：测试 `10:00-11:00` 与 `11:00-12:00` 首尾相接放行、`10:30-11:30` 部分重叠 100% 抛 `.meetingRoomConflict`。
