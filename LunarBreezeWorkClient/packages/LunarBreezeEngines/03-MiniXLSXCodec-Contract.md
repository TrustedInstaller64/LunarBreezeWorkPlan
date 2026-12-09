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
}

public protocol SpreadsheetCoding: Sendable {
    func encodeXLSX(_ sheet: TabularSheet) throws(SpreadsheetError) -> Data
    func decodeXLSX(_ data: Data, maxRows: Int) throws(SpreadsheetError) -> TabularSheet
    func encodeCSV(_ sheet: TabularSheet, sanitizeFormulaCells: Bool) -> Data
    func decodeCSV(_ data: Data, maxRows: Int) throws(SpreadsheetError) -> TabularSheet
}
```

## 安全不变量
- 解压 `.xlsx` 强制限制最大解压字节比与行数防 Zip Bomb，禁用 XML 外部实体（XXE）；导出 CSV/XLSX 默认对以 `=`, `+`, `-`, `@` 开头的不可信单元格做公式注入防护。
