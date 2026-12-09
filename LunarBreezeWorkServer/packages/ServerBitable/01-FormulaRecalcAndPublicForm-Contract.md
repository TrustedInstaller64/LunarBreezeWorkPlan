# `01-FormulaRecalcAndPublicForm` · 多维表公式复算、跨表汇总与公开表单契约

## 对应未来源码文件（`Sources/ServerBitable/`）
- `BitableSchemaAndACLService.swift` — 应用/表 CRUD、`edit_policy` 行写权限与 `bitable:admin` 门禁校验器
- `ServerFormulaAndRollupEngine.swift` — 瞬时解密相关行调用 `LunarBreezeEngines.FormulaEvaluating` 复算 22 函数（深度 `<= 32`）与 `LINK/LOOKUP/ROLLUP` 级联重算器
- `BitableAutomationRunner.swift` — 条件匹配后触发站内通知、盲槽推送或经 `ControlledSMTPMailing` 发信
- `SafeSpreadsheetImportExporter.swift` — 封装 `LunarBreezeEngines.SpreadsheetCoding`（防 Zip Bomb + 防公式注入）
- `PublicFormZeroRTTReceiver.swift` — `/api/bitables/public/{tableId}/submit` 校验 `public_form_enabled == true` 后写入 L4 密文行
- `BitableController.swift` — `/api/bitables/*` 路由装配

## Swift 6 公开接口契约
```swift
public enum ServerBitableError: Error, Sendable, Equatable {
    case writePermissionDenied
    case publicFormDisabled
    case cyclicFormulaOrRollupReference
    case spreadsheetBombOrMalformedArchive
}

public protocol BitableRecordCalculating: Sendable {
    func upsertAndRecalculateRecords(
        callerUserID: Int64,
        tableID: Int64,
        mutatedCellsByRow: [Int64: SecureBuffer]
    ) async throws(ServerBitableError)

    func acceptPublicZeroRTTSubmission(
        tableID: Int64,
        submittedCellsJSON: borrowing SecureBuffer
    ) async throws(ServerBitableError) -> Int64
}
```

## 前置条件与安全不变量
- **前后端计算 100% 同源不变量**：服务端严禁另写第二套公式解析器，必须 100% 复用 `LunarBreezeEngines.FormulaEvaluator`，确保与客户端双向网格本地实时预览结果字节级一致。
- **公开表单最小暴露不变量**：公开表单仅在 `public_form_enabled == true` 时开放字段 Schema 脱敏子集与只写提交，绝不暴露表内任何既有 `bitable_record`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：参与跨行 `ROLLUP` 与公式重算的瞬时明文单元格字典在重加密写回 `bitable_record.cells_json` 后立即销毁清零。
- **测试注入边界**：单测喂入高压缩比恶意 `.xlsx` Zip Bomb 与 `"=CMD|'/C calc'!A0"` 载荷，断言 100% 拦截或安全转义。
