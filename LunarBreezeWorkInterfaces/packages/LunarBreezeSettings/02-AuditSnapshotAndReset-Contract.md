# `02-AuditSnapshotAndReset` · 安全审计、密文冷备、`TPM2_Quote` 解封/换锚与净库契约

## 对应未来源码文件（`Sources/LunarBreezeSettings/Stores/`、`Views/`）
- `Public/SystemMaintenanceError.swift` — 离线密文冷备、`TPM2_Quote` 验签、Shamir 分步投递与净库门禁错误枚举
- `Stores/AuditLogStore.swift`、`Views/AuditLogView.swift` — 全操作安全审计日志分页检索与过滤视图
- `Stores/SystemMaintenanceStore.swift` — 密文域 `zstd --ultra` 冷备导入导出、服务端 `SEALED` 态分步 Shamir 解封、异机 `EK -> AK` 双高管换锚与非生产评估净库状态机
- `Views/ColdArchiveAndResetView.swift` — 密文冷备归档直存/灾备恢复向导与非生产评估净库面板
- `Views/VaultShamirCeremonyView.swift` — 服务端 `SEALED` 态 `TPM2_Quote` 指纹核验、分步签名投递 Shamir 分片与主板损毁异机双高管换锚仪式页

## Swift 6 公开接口契约
```swift
public enum SystemMaintenanceError: Error, Sendable, Equatable {
    case adminRoleRequired
    case archiveSignatureOrIntegrityFailed
    case destinationWriteFailed(String)
    case invalidTPM2QuoteAttestation(reason: String)
    case counterExecutiveSignatureInvalid
    case invalidResetConfirmPhrase
    case productionResetHardLocked       // 服务端 --env prod 双层硬锁返回 403 LB-RBAC-403
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 端侧已完成 TPM2_Quote 硬件证明与 PCR 四层摘要核验的服务端 SEALED 态解封态势（纯本地非 Codable 值类型，字段与 L0 SealedUnsealAttestationDTO 及服务端 ShamirShareSubmission 5 字段签名 Transcript 严格 1:1 对齐）。
public struct VerifiedVaultUnsealAttestation: Sendable, Equatable {
    public let ceremonyNonce: Data                     // 32B 随机仪式挑战值
    public let ephemeralServerKEMPublicKey: HybridKEMPublicKey
    public let tpmQuoteSignature: Data
    public let pcrPolicyAuthorizeDigestSHA384: Data
    public let verifiedPCRSummary: String
    public let collectedValidShareCount: Int
    public let requiredThresholdCount: Int             // 恒为 2 (2-of-3)
}

@MainActor
public protocol SystemAuditingAndMaintenance {
    func fetchAuditLogs(
        actionFilter: String?,
        page: Int,
        pageSize: Int
    ) async throws(SystemMaintenanceError) -> PageSlice<AuditLogDTO>

    /// 全库离线冷备密文域直存导出（POST /api/settings/cold-backup/export，经 L2 加密请求体安全传递 archivePassphrase）：
    /// 彻底脱离明文解密导出器 ControlledFileExporting！服务端以 archivePassphrase（Argon2id + AES-256-GCM）流式封装密文域外层 zstd --ultra 归档流
    ///（含已加密 PG 快照、索引流、vault_keyring.envelope 与直通高熵 .lbvault 块，内存 0 明文字典），
    /// 客户端写同卷 .part 并校验归档头 SHA-384 签名清单通过后原子 moveItem 至 destinationURL。
    func exportEncryptedColdBackupArchive(
        to destinationURL: URL,
        archivePassphrase: borrowing SecureBuffer
    ) async throws(SystemMaintenanceError)

    /// 灾备恢复密文归档导入（POST /api/settings/cold-backup/import）：
    /// 先在本地校验离线冷备外层 zstd --ultra 归档签名与完整性，再携 archivePassphrase 流式上传恢复密文库快照与 vault_keyring.envelope，返回导入回执。
    func importEncryptedColdBackupArchive(
        from archiveURL: URL,
        archivePassphrase: borrowing SecureBuffer
    ) async throws(SystemMaintenanceError) -> ColdBackupImportReceipt

    /// 服务端 SEALED 态第 1 步（TLS 1.3 主备双 SPKI Pinning 免 L2 请求封装白名单 GET /api/admin/vault/unseal/attestation，L2AuthMode.tlsPinnedUnwrapped）：
    /// 无需静态或数据库 L2 公钥前置条件，直接拉取 L0 SealedUnsealAttestationDTO（服务端锁页内存现生的一次性临时 PQ 公钥 ephemeralUnsealPublicKey 与本机 TPM2_Quote），端侧强验已钉扎 AK 签名与四层 PCR 度量摘要防伪造中间人。
    func fetchAndVerifySealedVaultQuote() async throws(SystemMaintenanceError) -> VerifiedVaultUnsealAttestation

    /// 服务端 SEALED 态第 2 步（轨道一 0-RTT POST /api/admin/vault/unseal/share，以第 1 步获取的 ephemeralServerKEMPublicKey 封装首包）：
    /// 高管在独立客户端核验 VerifiedVaultUnsealAttestation 通过后，使用本机硬件 MasterSigningPrivateKey 对与服务端 ShamirShareSubmission 严格一致的 5 字段 Transcript
    /// `(ceremonyNonce || ephemeralServerKEMPublicKey.fingerprintSHA384 || tpmQuoteSignature || shareIndex || resealDualAnchors)` 执行 Ed25519 签名，
    /// 并用服务端一次性临时 PQ 公钥封装本人持有的单份 Shamir 2-of-3 分片（shareIndex: 1..3）分步独立投递（凑齐 2 位高管即解锁并更新 vault_keyring.envelope）。
    func submitSignedShamirUnsealShare(
        _ shamirShare: borrowing SecureBuffer,
        shareIndex: UInt8,
        verifiedAttestation: VerifiedVaultUnsealAttestation,
        resealDualAnchors: Bool
    ) async throws(SystemMaintenanceError) -> Int

    /// 主板损毁异机灾备恢复换锚仪式（先调第 1 步免 L2 封装获取新机一次性临时 PQ 公钥，再以该临时公钥封装 0-RTT POST /api/admin/vault/reanchor）：
    /// 提交 L0 HardwareReanchorAuthorizationDTO（含 reanchorNonce、新机 EK/AK DER、新机 TPM2_Quote、冷备含持片高管法定公钥集 AAD 的 vault_keyring.envelope 及两位持主钥高管的交叉签名），
    /// 服务端零 SQL 依赖验过双高管联署换绑新机 AK 公钥锚点后方可开启后续 Shamir 分步解封（严禁单高管单点换锚）。
    func submitDualExecutiveHardwareReanchor(
        _ authorization: HardwareReanchorAuthorizationDTO
    ) async throws(SystemMaintenanceError)

    /// 演示评估环境一键净库（仅限非生产评估环境！）：
    /// confirmPhrase 必须严格等于 "CONFIRM_RESET"；生产环境（--env prod）服务端启用启动参数与路由层双层硬锁恒返 403，客户端映射抛出 .productionResetHardLocked。
    func resetDemoData(confirmPhrase: String) async throws(SystemMaintenanceError)
}
```

## 前置条件与安全不变量
- **冷备纯密文域零解密导出与口令保护不变量**：`exportEncryptedColdBackupArchive` 与 `importEncryptedColdBackupArchive` 严禁调用 `ControlledFileExporting` 或在客户端解封任何 L3/L4 密钥，导出请求强制走 `POST` L2 加密信封携带 `archivePassphrase`（严禁拼入 `GET` Query），全程以密文流直通读写（`0` 百兆 `mlock` 明文字典开销）。
- **`TPM2_Quote` 先验签后投片与 5 字段签名绑定不变量**：未通过 `fetchAndVerifySealedVaultQuote()` 本地 AK 验签前，`submitSignedShamirUnsealShare` 拒绝封装任何分片；`1 <= shareIndex <= 3`，且签名必须精确绑定 `(ceremonyNonce || ephemeralServerKEMPublicKey.fingerprintSHA384 || tpmQuoteSignature || shareIndex || resealDualAnchors)` 5 个字段；异机换锚必须完整核验 `HardwareReanchorAuthorizationDTO` 中两位不同高管的硬件主钥签名。
- **生产环境 `--env prod` 净库硬禁不变量**：`resetDemoData` 仅在非生产评估环境生效；`confirmPhrase != "CONFIRM_RESET"` 在端侧立即抛 `.invalidResetConfirmPhrase`，而在生产服务端 `--env prod` 下无论何种角色调用均双层硬锁返回 `403`（`.productionResetHardLocked`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：高管输入的 `archivePassphrase: borrowing SecureBuffer` 与单份 `shamirShare: borrowing SecureBuffer` 在完成请求封装后的同一栈帧 `defer` 内立即 `zeroizeNow()`，并同步触发 `AutoExpiringClipboardControlling.purgeImmediately()` 清空剪贴板。
- **离线单元测试注入边界**：注入伪造 AK 签名的 `TPM2_Quote` 向量、单高管缺席签名的换锚响应与模拟 `--env prod` 返回 `LB-RBAC-403` 的 `EncryptedTransporting` Mock，断言 ① 伪造 `TPM2_Quote` 100% 抛 `.invalidTPM2QuoteAttestation` 且分片零出站；② 冷备导出在校验失败时自动清理残余 `.part` 文件；③ `--env prod` 下 `resetDemoData(confirmPhrase: "CONFIRM_RESET")` 精准抛出 `.productionResetHardLocked`。
