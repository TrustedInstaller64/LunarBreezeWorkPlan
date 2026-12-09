# `01-DepartmentAndRoster` · 部门树、花名册与邀请码契约

## 对应未来源码文件（`Sources/LunarBreezeOrg/Public/`、`Stores/`、`Views/`）
- `Public/OrgModule.swift` — 实现 `FeatureModuleContract`（`.org`）
- `Stores/DepartmentTreeStore.swift`、`Views/DepartmentTreeEditorView.swift`
- `Stores/RosterStore.swift`、`Views/RosterManagementView.swift`、`Views/CSVImportSheet.swift`、`Views/InviteCodeSheet.swift`

## Swift 6 公开接口契约
```swift
public struct IssuedInviteToken: Sendable, Equatable {
    public let userID: Int64
    public let oneTimeCode: String
    public let expiresAt: Date
}

@MainActor
public protocol OrgRosterManaging {
    func createDepartment(name: String, parentID: Int64?, leaderUserID: Int64?) async throws -> DepartmentDTO
    /// 前置条件：部门下存在员工时服务端拒绝删除。
    func deleteDepartment(id: Int64) async throws
    func createMemberAndIssueInvite(username: String, displayName: String, deptID: Int64, roleCode: String) async throws -> IssuedInviteToken
    func deactivateMember(userID: Int64) async throws // 递增 token_version 并吊销全部设备
    func importMembersCSV(data: Data) async throws -> (importedCount: Int, skippedUsernames: [String])
}
```
