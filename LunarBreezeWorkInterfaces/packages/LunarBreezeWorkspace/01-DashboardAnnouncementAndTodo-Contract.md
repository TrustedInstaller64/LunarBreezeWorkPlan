# `01-DashboardAnnouncementAndTodo` · 工作台、公告与待办契约

## 对应未来源码文件（`Sources/LunarBreezeWorkspace/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/WorkspaceModule.swift` — 实现 `FeatureModuleContract`（`.workspace`）
- `Stores/WorkspaceDashboardStore.swift`、`Views/WorkspaceDashboardView.swift`、`Views/AnnouncementSheetView.swift`
- `Components/MetricTileView.swift`、`Components/AnnouncementBannerView.swift`、`Components/TodoQuickListView.swift`

## Swift 6 公开接口契约
```swift
public struct WorkspaceSummarySnapshot: Sendable, Equatable {
    public let pendingApprovalCount: Int
    public let unreadMessageCount: Int
    public let pendingTodoCount: Int
    public let todayAttendanceLabel: String
    public let recentWikiDocIDs: [Int64] // 最近 8 篇有权限文档
}

@MainActor
public protocol WorkspaceDashboardManaging {
    func refreshSummary() async throws -> WorkspaceSummarySnapshot
    func markAnnouncementRead(id: Int64) async throws
    func createTodo(title: String, priority: String, dueDateISO: String?) async throws -> TodoItemDTO
    func toggleTodo(id: Int64) async throws
}
```
