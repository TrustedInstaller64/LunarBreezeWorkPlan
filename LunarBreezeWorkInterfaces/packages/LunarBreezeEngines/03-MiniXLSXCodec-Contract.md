# `03-MiniXLSXCodec` · 纯 Swift 轻量 OOXML 二维表编解码契约

## 对应未来源码文件（`Sources/LunarBreezeEngines/MiniXLSX/`）
- `OOXMLSharedStrings.swift` — 共享字符串池与 XML 实体转义
- `OOXMLSheetReader.swift` — 流式 `sheet1.xml` 解析（防 XXE 与 Zip Bomb 上限）
- `OOXMLSheetWriter.swift` — 标准 `.xlsx` 打包输出
- `CSVTableCodec.swift` — RFC 4180 UTF-8 BOM 兼容 CSV 编解码
- `MiniXLSXCodec.swift` — 公开统一入口

## Swift 6 公开接口契约
```swift
public struct TabularSheet: Sendable, Equatable {
    public let name: String
    public let headers: [String]
    public let rows: [[String]]
}

public enum SpreadsheetError: Error, Sendable, Equatable {
    case invalidArchive
    case exceedsSafetyRowLimit(Int)
    case xmlParseFailed(String)
    case formulaInjectionBlocked
    case memoryAllocationFailed(CryptoError)
}

public protocol SpreadsheetCoding: Sendable {
    /// 全程在 SecureBuffer 内打包/解析表格明文，消除普通 CoW Data 堆残留。
    func encodeXLSX(_ sheet: TabularSheet) throws(SpreadsheetError) -> SecureBuffer
    func decodeXLSX(_ data: borrowing SecureBuffer, maxRows: Int) throws(SpreadsheetError) -> TabularSheet
    func encodeCSV(_ sheet: TabularSheet, sanitizeFormulaCells: Bool) throws(SpreadsheetError) -> SecureBuffer
    func decodeCSV(_ data: borrowing SecureBuffer, maxRows: Int) throws(SpreadsheetError) -> TabularSheet
}
```

## 前置条件与安全不变量
- **防 Zip Bomb 与 XXE 不变量**：解压 `.xlsx` 强制限制最大膨胀比（`<= 100x`）、解压总字节上限（`<= 64 MiB`）与 `maxRows` 上限，禁用一切 XML 外部实体（XXE）。
- **防 CSV/Excel 公式注入不变量**：导出审批报表、考勤月报与多维表时，`sanitizeFormulaCells == true` 默认对以 `=`, `+`, `-`, `@`, `\t`, `\r` 开头的不可信文本前置单引号 `'` 转义。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`encodeXLSX / encodeCSV` 产出的 `SecureBuffer` 在交由 L2 响应信封加密或 `.part` 受控导出器写出后立即 `zeroizeNow()`。
- **离线单元测试注入边界**：`MiniXLSXCodecTests` 注入含 `=CMD|' /C calc'!A0` 公式注入载荷与高倍率畸形 ZIP 流，断言 100% 安全转义或抛出 `.exceedsSafetyRowLimit` / `.invalidArchive`。
