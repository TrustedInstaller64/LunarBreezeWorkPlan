# `01-ScheduleAndRoomConflict` · 共享日程与会议室冲突检测契约

## 对应未来源码文件（`Sources/LunarBreezeCalendar/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/CalendarModule.swift` — 实现 `FeatureModuleContract`（`.calendar`）
- `Stores/TeamCalendarStore.swift`、`Views/TeamCalendarView.swift`、`Views/EventEditorSheet.swift`
- `Components/RoomConflictAlertBanner.swift`、`Components/EventTimelineBlock.swift`

## Swift 6 公开接口契约
```swift
public struct CreateCalendarEventInput: Codable, Sendable, Equatable {
    public let title: String
    public let startTime: Date
    public let endTime: Date
    public let roomName: String? // 非“线上会议”的实体会议室将触发重叠占用阻断校验
    public let recurrence: CalendarRecurrence
    public let participantUserIDs: [Int64]
    public let description: String?
    public let colorHex: String
}

@MainActor
public protocol TeamCalendarManaging {
    func listVisibleEvents(from: Date, to: Date) async throws -> [CalendarEventDTO]
    func createEvent(_ input: CreateCalendarEventInput) async throws -> CalendarEventDTO
    func deleteEvent(id: Int64) async throws
}
```
