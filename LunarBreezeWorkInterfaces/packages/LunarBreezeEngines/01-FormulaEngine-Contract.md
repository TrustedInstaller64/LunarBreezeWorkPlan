# `01-FormulaEngine` · 22 函数 AST 公式引擎契约

## 对应未来源码文件（`Sources/LunarBreezeEngines/Formula/`）
- `FormulaToken.swift`、`FormulaLexer.swift` — 词法扫描（支持 `{字段ID}` 与 `{字段名}`）
- `FormulaASTNode.swift`、`FormulaParser.swift` — 递归下降 AST 解析器（最大深度 `32`）
- `FixedScale18Decimal.swift` — 跨 Darwin/Linux 100% 比特一致的 `18` 位小数定点 `HALF_UP` 算术封装
- `FormulaDependencyDAG.swift` — 字段引用拓扑排序与循环依赖检测器（防 `A -> B -> A` 死循环）
- `FormulaBuiltinFunctions.swift` — 22 个内置函数精确语义实现（日期函数绑定表级 `timeZoneIdentifier`）
- `FormulaEvaluator.swift` — 公开求值与级联脏格增量计算入口

## Swift 6 公开接口契约
```swift
public enum FormulaValue: Sendable, Equatable, Codable {
    case number(Decimal)
    case string(String)
    case boolean(Bool)
    case dateISO(String)
    case empty
    case error(FormulaError)
}

public enum FormulaError: Error, Sendable, Equatable, Codable {
    case syntaxError(position: Int, detail: String)
    case maxRecursionDepthExceeded(limit: Int) // limit = 32
    case circularReferenceDetected(cyclePath: [String])
    case unknownFunction(String)
    case unknownFieldReference(String)
    case divisionByZero
    case typeMismatch(expected: String)
}

public struct FormulaContext: Sendable {
    public static let canonicalDecimalScale = 18 // 固定 18 位 HALF_UP 舍入
    public let fields: [BitableFieldSchema]
    public let rowValuesByFieldID: [String: FormulaValue]
    public let referenceDate: Date
    /// 绑定第 24 表 bitable_table.time_zone_id（默认 "Asia/Shanghai"），确保 TODAY/DATEDIF/DATEADD 跨时区客户端与服务端求值恒一致。
    public let timeZoneIdentifier: String
}

public protocol FormulaEvaluating: Sendable {
    /// 内置完整覆盖 22 函数：
    /// IF, AND, OR, NOT, SUM, AVG, MIN, MAX, ROUND, ABS,
    /// CONCAT, LEN, LEFT, RIGHT, UPPER, LOWER, TRIM, SUBSTITUTE,
    /// TODAY, DATEDIF, DATEADD, COALESCE
    func evaluate(expression: String, context: FormulaContext) -> FormulaValue
    func validateSyntaxAndDAG(
        targetFieldID: String,
        expression: String,
        allFields: [BitableFieldSchema]
    ) -> Result<[String], FormulaError> // 成功返回拓扑重算顺序列表
}
```

## 前置条件与安全不变量
- **跨平台精度锁死不变量**：所有乘除、均值与 `ROUND` 运算统一按小数点后 `18` 位 `HALF_UP` 归一化，严禁使用二进制 `Double` 浮点参与财务金额聚合；`validateSyntaxAndDAG` 检出环路必返回 `.circularReferenceDetected`。
- **单源引擎消费不变量**：Apple/Linux 原生 Swift 端与服务端共用本 L0 引擎，Tauri/Android 轻端直接消费服务端返回的 `CellRecalcDeltaBatch`（不重复实现第二套公式解析器）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`FormulaContext` 仅在单次单元格变更求值栈帧内借用已解密行值，求值生成 `CellRecalcDeltaBatch` 加密后立即随栈帧释放。
- **离线单元测试注入边界**：使用 Swift Testing `@Test(arguments:)` 注入虚拟 `referenceDate` 与跨时区 `timeZoneIdentifier`（`Asia/Shanghai` vs `UTC`），100% 覆盖 22 函数、运算符优先级、除零、`A -> B -> C -> A` 三角环路检测及 33 层嵌套触发 `.maxRecursionDepthExceeded(limit: 32)`。
