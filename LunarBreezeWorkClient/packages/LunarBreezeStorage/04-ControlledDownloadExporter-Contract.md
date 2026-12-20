# `04-ControlledDownloadExporter` · 强制复核零化世代号的 `~/Downloads` 四道护栏受控导出契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/IPCAndExport/`）
- `FilenameSanitizer.swift` — 基底名提取、路径穿越与 ANSI/控制符剥离、`.` 隐藏文件前置 `_` 纯函数清洗器
- `ControlledDownloadExporter.swift` — 四道安全护栏流式验签解密 + 零化世代号（`currentGenerationToken`）临界复核 + `.part` 原子转正导出 `actor`

## Swift 6 公开接口契约
```swift
public enum ExportError: Error, Sendable, Equatable {
    case userConsentMissing
    case temporarySessionExportForbidden
    case invalidOrEmptyFilename
    case chunkIntegrityFailed(chunkIndex: UInt64)
    case sha384Mismatch
    /// 导出流式写出期间发生过锁屏/休眠抢占式零化（currentGenerationToken 跳变），.part 临时文件已被物理抹除。
    case generationTokenInvalidated
    case destinationWriteFailed(String)
}

public struct UserExportConsentToken: Sendable, Equatable {
    public let storageBlobUUID: UUID
    public let isTemporarySession: Bool
    public let grantedAt: Date
    public let source: String // "gui_button" | "cli_save_command"
    public init(storageBlobUUID: UUID, isTemporarySession: Bool = false, source: String, grantedAt: Date = .now)
}

public protocol ControlledFileExporting: Sendable {
    /// 强制执行四道护栏与逐块世代号临界门禁（注：VaultLifecycleControlling 由 ControlledDownloadExporter.init 在装配期注入，绝不暴露于本协议签名，确保未依赖 LunarBreezeVault 的 5 个 L3 业务包在 Swift 6.4 MemberImportVisibility 下 100% 干净编译）：
    /// ① 显式 Consent 校验（独立临时会话 isTemporarySession == true 硬禁导出落盘，且 consent.storageBlobUUID 显式绑定 .lbvault AAD）；
    /// ② 按 .lbvault 29B 物理块 AAD 逐块（4MB）流式验签解压写 O_NOFOLLOW | O_EXCL .lbw_<uuid>.part（每写完 1 块及原子 RENAME_EXCL/RENAME_NOREPLACE 转正前同步复核 currentGenerationToken == startToken）；
    /// ③ 路径穿越/NUL/ANSI 控制序列/Unicode Bidi（U+202A..202E, U+2066..2069）剥离与 `.` 隐藏文件名加 `_` 前缀；
    /// ④ 同名自动递增 `(1)` 防覆盖 + POSIX `0o644` 强制剥离可执行位（macOS 强制写入 com.apple.quarantine 激活 Gatekeeper）。
    func exportToDownloads(
        consent: UserExportConsentToken,
        encryptedVaultURL: URL,
        fileKey: borrowing SecureBuffer
    ) async throws(ExportError) -> URL

    /// 供多维表、考勤月报与审批签批存档 PDF 将锁页内存生成的 SecureBuffer 经同一套四道护栏与世代号门禁安全导出至 ~/Downloads。
    func exportBufferToDownloads(
        consent: UserExportConsentToken,
        plaintext: borrowing SecureBuffer,
        suggestedFilename: String
    ) async throws(ExportError) -> URL
}
```

## 前置条件与安全不变量
- **`moveItem` 前强制复核 `currentGenerationToken` 原子门禁不变量**：`exportToDownloads` 启动首步同步记录 `let startToken = vaultLifecycle.currentGenerationToken`；在全部 `.lbvault` 分块 AEAD 验签与全文件 `plaintextSHA384` 核对通过后、调用原子 `moveItem(at: partURL, to: finalURL)` 之前的**最后一步**，必须再次同步核验 `vaultLifecycle.currentGenerationToken == startToken`。若不一致（代表导出中途发生合盖/锁屏/`willResignActive` `< 5ms` 抢占清零），**必须立即对 `.part` 执行零字节覆写与物理 `unlink` 删除，严禁生成最终文件，并抛出 `.generationTokenInvalidated`**。
- **文件名去毒与非可执行不变量**：清洗器剥离 `/`、`\`、`..`、`0x00..0x1F`、`0x7F` 及 CSI ANSI 序列；若原文件名以 `.` 开头（如 `.zshrc`）强制改为 `_.zshrc`；落盘文件权限恒锁死为 `0o644`（macOS 同步支持附加安全隔离属性，Linux 优先落盘 `$XDG_DOWNLOAD_DIR`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：流式解密单块产出的 `SecureBuffer` 在写入 `.part` 文件描述符后的当次循环 `defer` 内立即 `zeroizeNow()`；任何块验签失败、SHA-384 失配或世代号失效均在 `catch/defer` 内覆写并物理删除 `.part` 残片。
- **离线单元测试注入边界**：`ControlledDownloadExporterTests` 注入隔离导出沙盒与可控 `VaultLifecycleController`：① 喂入 `"../../\u{001B}[31m.zshrc"` 验证净化为 `"_.zshrc"` 且权限 `0o644`；② 在最后一块写完、`moveItem` 前模拟触发 `emergencyZeroizeSynchronously(reason: .screenLocked)`，断言精准抛出 `.generationTokenInvalidated` 且导出目录 `.part` 与目标文件均为 `0` 残留。
