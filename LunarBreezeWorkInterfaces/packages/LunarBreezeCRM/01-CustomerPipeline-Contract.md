# `01-CustomerPipeline` · 客户台账与阶段流转契约

## 对应未来源码文件（`Sources/LunarBreezeCRM/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/CRMModule.swift` — 实现 `FeatureModuleContract`（`.crm`）
- `Stores/CRMContactStore.swift`、`Views/CRMContactListView.swift`、`Views/CRMContactDetailView.swift`、`Views/CRMContactEditorSheet.swift`
- `Components/CRMStageBadge.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol CRMContactManaging {
    func listContacts(stageFilter: CRMStage?, keyword: String?) async throws -> [CRMContactDTO]
    func createContact(_ draft: CRMContactDTO) async throws -> CRMContactDTO
    /// 权限前置条件：仅归属负责人本人、具备 crm:manage 权限者或系统 ADMIN 可修改与删除。
    func updateContact(_ contact: CRMContactDTO) async throws -> CRMContactDTO
    func deleteContact(id: Int64) async throws
}
```
