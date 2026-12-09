# `01-FormAndConditionFlow` · 表单与 16 层条件分支路由契约

## 对应未来源码文件（`Sources/LunarBreezeApproval/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/ApprovalModule.swift` — 实现 `FeatureModuleContract`（`.approval`）
- `Stores/ApprovalDesignerStore.swift`、`Views/TemplateDesignerView.swift`、`Views/ApprovalFlowPreviewView.swift`
- `Components/SubtableEditorView.swift`（明细子表自动汇总回填 `summaryFieldId`）、`Components/ConditionBranchCard.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol ApprovalTemplateDesigning {
    /// 前置条件：条件嵌套深度 <= 16；支持表单字段及内置 _initiator_dept_id / _initiator_role_code。
    func saveTemplate(_ template: ApprovalTemplateDTO) async throws -> ApprovalTemplateDTO
    func previewResolvedFlow(templateID: Int64, formDataJSON: Data, selfSelectedApprovers: [Int64]) async throws -> [ApprovalFlowNode]
    func submitInstance(templateID: Int64, title: String, formDataJSON: Data, selfSelectedApprovers: [Int64]) async throws -> ApprovalInstanceDTO
}
```
