# `01-FormulaEngine` · 22 函数 AST 公式引擎契约

## 对应未来源码文件（`Sources/LunarBreezeEngines/Formula/`）
- `FormulaToken.swift`、`FormulaLexer.swift` — 词法扫描（支持 `{字段ID}` 与 `{字段名}`）
- `FormulaASTNode.swift`、`FormulaParser.swift` — 递归下降 AST 解析器（最大深度 `32`）
- `FormulaBuiltinFunctions.swift` — 22 个内置函数精确语义实现
- `FormulaEvaluator.swift` — 公开求值入口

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
    case unknownFunction(String)
    case unknownFieldReference(String)
    case divisionByZero
    case typeMismatch(expected: String)
}

public struct FormulaContext: Sendable {
    public let fields: [BitableFieldSchema]
    public let rowValuesByFieldID: [String: FormulaValue]
    public let referenceDate: Date
    public let timeZoneIdentifier: String // 默认 "Asia/Shanghai"
}

public protocol FormulaEvaluating: Sendable {
    /// 内置完整覆盖 22 函数：
    /// IF, AND, OR, NOT, SUM, AVG, MIN, MAX, ROUND, ABS,
    /// CONCAT, LEN, LEFT, RIGHT, UPPER, LOWER, TRIM, SUBSTITUTE,
    /// TODAY, DATEDIF, DATEADD, COALESCE
    func evaluate(expression: String, context: FormulaContext) -> FormulaValue
    func validateSyntax(expression: String, fields: [BitableFieldSchema]) -> Result<Void, FormulaError>
}
```

## 测试契约
- 使用 Swift Testing 参数化测试 `@Test(arguments:)` 100% 覆盖 22 个函数、运算符优先级（`+ - * / % & == != <> > >= < <=`）、除零保护、以及 33 层恶意嵌套公式触发 `.maxRecursionDepthExceeded(limit: 32)`。
