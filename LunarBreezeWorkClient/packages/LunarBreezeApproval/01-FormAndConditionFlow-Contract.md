# `01-FormAndConditionFlow` · 可视化表单与 `16` 层条件分支路由契约

## 对应未来源码文件（`Sources/LunarBreezeApproval/Public/`、`Stores/`、`Views/`、`Components/`）
- `Public/ApprovalModule.swift` — 实现 `FeatureModuleContract`（`.approval`）与依赖装配入口
- `Public/ApprovalDesignError.swift` — 模板权限、条件嵌套深度超限与必填校验领域错误枚举
- `Stores/ApprovalDesignerStore.swift` — 可视化表单 Schema、明细子表汇总映射与 `<= 16` 层条件树编辑状态机
- `Views/TemplateDesignerView.swift`、`Views/ApprovalFlowPreviewView.swift` — 审批模板设计器与提交前动态审批流解析预览页
- `Components/SubtableEditorView.swift` — 明细子表行增删与数值字段自动汇总回填 `summaryFieldId` 组件
- `Components/ConditionBranchCard.swift` — `AND / OR` 条件分支树可视化卡片（内置深度计数器硬限 `16` 层）

## Swift 6 公开接口契约
```swift
public enum ApprovalDesignError: Error, Sendable, Equatable {
    case insufficientTemplatePermission      // 需 approval:template 权限
    case conditionDepthExceeded(maxDepth: Int) // 硬上限 maxDepth = 16
    case missingRequiredFormField(fieldID: String)
    case selfSelectedApproversMissing(nodeName: String)
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public protocol ApprovalTemplateDesigning {
    static var maxConditionNestingDepth: Int { get } // 恒为 16

    /// 保存或更新审批模板（需 RBACPermission.approvalTemplate）：
    /// 端侧前置校验条件分支树最大深度 <= 16，支持表单字段及内置 _initiator_dept_id / _initiator_role_code 条件求值。
    func saveTemplate(_ template: ApprovalTemplateDTO) async throws(ApprovalDesignError) -> ApprovalTemplateDTO

    /// 提交前动态解析审批路径预览（POST /api/approvals/preview-flow）：
    /// 表单 JSON 在锁页 SecureBuffer 内构造出站，返回命中分支后的有序节点列表（引用 L0 LunarBreezeModels.ApprovalFlowNode）。
    func previewResolvedFlow(
        templateID: Int64,
        formDataJSON: borrowing SecureBuffer,
        selfSelectedApprovers: [Int64]
    ) async throws(ApprovalDesignError) -> [ApprovalFlowNode]

    /// 发起审批单实例（POST /api/approvals/instances）：
    /// 服务端对大表单 form_data_json 执行锁页 zstd + 256B/1024B 分桶填充 L4 AEAD 落库，并通过 Outbox 异步投递审批通知与卡片。
    func submitInstance(
        templateID: Int64,
        title: String,
        formDataJSON: borrowing SecureBuffer,
        selfSelectedApprovers: [Int64],
        ccUserIDs: [Int64]
    ) async throws(ApprovalDesignError) -> ApprovalInstanceDTO
}
```

## 前置条件与安全不变量
- **`16` 层条件嵌套硬边界不变量**：任何 `AND / OR` 条件组合树的深度严禁超过 `16` 层；超出时端侧 `saveTemplate` 在发包前直接抛出 `.conditionDepthExceeded(maxDepth: 16)`，与服务端 `ServerApproval` 条件求值器硬门禁严格同构防栈溢出。
- **跨领域联动零横向依赖不变量**：当模板启用请假联动（`leaveLinkEnabled == true`）或多维表归档（`targetBitableTableID != nil`）时，全部跨模块写入由服务端在终审通过的同一 `ParameterizedSQLSession` 事务 + Outbox 内完成，客户端 `LunarBreezeApproval` 与 `LunarBreezeAttendance` / `LunarBreezeBitable` 保持 **0 横向 `import`**。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：用户在发起页填写的表单敏感字段与明细子表载荷全程序列化于 `formDataJSON: borrowing SecureBuffer`，在 `previewResolvedFlow` 或 `submitInstance` 封装进轨道二 AEAD 请求帧后（或退出表单页/锁屏 `< 5ms` 时）立即 `zeroizeNow()`。
- **离线单元测试注入边界**：注入 `17` 层极端嵌套条件树夹具、子表多行金额汇总用例与 `EncryptedTransporting` Mock，断言 ① 第 `17` 层条件 100% 触发 `.conditionDepthExceeded(maxDepth: 16)`；② 子表 `Decimal` 汇总零浮点精度漂移；③ 表单提交返回后源 `SecureBuffer` 字节全清零。
