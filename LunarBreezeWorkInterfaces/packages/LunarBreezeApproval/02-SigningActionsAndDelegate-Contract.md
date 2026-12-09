# `02-SigningActionsAndDelegate` · 签批状态机动作与委托契约

## 对应未来源码文件（`Sources/LunarBreezeApproval/Stores/`、`Views/`、`Components/`）
- `Stores/ApprovalCenterStore.swift`、`Stores/ApprovalDelegateStore.swift`
- `Views/ApprovalCenterView.swift`、`Views/ApprovalDetailView.swift`、`Views/ApprovalStatsSheet.swift`
- `Components/ApprovalActionSheet.swift`、`Components/ApprovalPDFRenderer.swift`

## Swift 6 公开接口契约
```swift
public enum AddSignPosition: String, Codable, Sendable { case before = "BEFORE", after = "AFTER" }
public enum RejectStrategy: String, Codable, Sendable { case terminate = "TERMINATE", previousNode = "PREVIOUS" }

@MainActor
public protocol ApprovalTaskOperating {
    func approveTask(id: Int64, comment: String) async throws
    func batchApprove(taskIDs: [Int64], comment: String) async throws -> (succeeded: [Int64], failed: [Int64: String])
    func rejectTask(id: Int64, strategy: RejectStrategy, reason: String) async throws
    func addSign(taskID: Int64, targetUserID: Int64, position: AddSignPosition, reason: String) async throws
    func transferTask(id: Int64, toUserID: Int64, reason: String) async throws
    func withdrawInstance(id: Int64) async throws
    func urgeInstance(id: Int64, message: String) async throws
    /// 服务端防双向循环代理（禁止 A->B 同时 B->A）。
    func saveDelegate(delegateUserID: Int64, startDateISO: String, endDateISO: String, enabled: Bool) async throws
    func renderArchivePDFInMemory(instanceID: Int64) async throws -> Data
}
```
