# `04-ControlledDownloadExporter` · `~/Downloads` 四道护栏受控导出契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/IPCAndExport/`）
- `FilenameSanitizer.swift` — 基底名提取、路径穿越与 ANSI/控制符剥离、`.` 隐藏文件前置 `_`
- `ControlledDownloadExporter.swift` — 四道护栏流式验签原子落盘 `actor`

## Swift 6 公开接口契约
```swift
public enum ExportError: Error, Sendable, Equatable {
    case userConsentMissing
    case invalidOrEmptyFilename
    case chunkIntegrityFailed(chunkIndex: UInt64)
    case sha384Mismatch
    case destinationWriteFailed(String)
}

public struct UserExportConsentToken: Sendable {
    public let fileUUID: UUID
    public let grantedAt: Date
    public let source: String // "gui_button" | "cli_save_command"
    public init(fileUUID: UUID, source: String, grantedAt: Date = .now)
}

public protocol ControlledFileExporting: Sendable {
    /// 强制执行四道护栏：① 显式 Consent 校验 ② 4MB 分块流式验签写 .part 后原子 moveItem（内存 < 16MB）
    /// ③ 路径穿越/ANSI 转义清洗 ④ 同名递增 `(1)` 防覆盖 + POSIX 0o644 剥离可执行位。
    func exportToDownloads(
        consent: UserExportConsentToken,
        encryptedVaultURL: URL,
        fileKey: borrowing SecureBuffer,
        fileVersion: UInt32
    ) async throws(ExportError) -> URL
}
```
