# `02-L4ColumnEnvelopeCipher` · L4 `4-Pro` 双机锚点、`TPM2_Quote` 分步解锁、换锚与 `zstd+填充+AAD` 列加密契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/L4ColumnCipher/`）
- `TPM2PolicyAuthorizeSealer.swift` — `/dev/tpmrm0` (`libtss2-esys`) 硬件 SRK 封存、`PCR 0,2,4,7,8,9` + **`PCR 15` `TPM2_PolicyAuthorize`（绑定企业发布签名公钥）**解封与 **`TPM2_Quote` 硬件远程证明 / `EK -> AK` 校验**器
- `TangBlindSentinelClient.swift` — 基于 **`AsyncHTTPClient`**（零 `URLSession`）的机房独立内网盲哨兵 McCallum-Relyea 盲化椭圆曲线半片恢复客户端（**强制钉死 Tang 签名公钥 JWK SHA-384 指纹**）
- `EphemeralUnsealCeremonyActor.swift` — `SEALED` 态锁页内存现生不落盘的一次性 `EphemeralUnsealPQKeyPair`、两位持片高管硬件主私钥分步签名投递 `ShamirShareSubmission` `2-of-3` 合成与主板损毁异机双高管交叉签认 `EK -> AK` 换锚状态机
- `VaultKeyringEnvelopeStore.swift` — 本地 **`vault_keyring.envelope`**（由 `K_root` AEAD 封装历代 `mk_v1..mk_vN` 与根域密钥种子，且 AEAD `AAD` 头部同时钉扎持片高管法定仲裁根公钥集 `[ExecutiveQuorumPublicKeyPinDTO]`）原子读写与 `MasterKeyVaultActor`（遵循 `ServiceLifecycle.Service`，`SIGTERM < 5ms` 全清零）
- `L4ColumnEnvelopeCipher.swift` — 通过 `LunarBreezeCrypto.CompressedSecurePayload` 执行大 JSON 列「锁页 `zstd` -> `256B/1024B` 分桶填充 -> 静态 `DBSchema` `tableName|columnName|rowPrimaryKey` AAD 硬件 `AES-256-GCM`」加解密器

## Swift 6 公开接口契约
```swift
public enum ServerVaultState: Sendable, Equatable {
    case sealed(reason: String)
    case awaitingSecondShamirShare(firstExecutiveUserID: Int64, expiresAtEpochMs: Int64)
    case unsealedDualAnchor(activeKeyVersion: String)
    case unsealedShamirManual(activeKeyVersion: String)
}

public enum L4CipherError: Error, Sendable, Equatable {
    case serverVaultSealed
    case missingDualHardwareAnchor(detail: String)
    case tpmPCRorPolicyAuthorizeMismatch
    case tangSentinelJWKThumbprintMismatch
    case tpmQuoteOrEKChainVerificationFailed
    case executiveSignatureInvalidOrDuplicateSigner
    case invalidShamirThresholdShares
    case reanchorQuorumNotMet
    case keyringEnvelopeCorruptedOrKeyMismatch
    case unknownMasterKeyVersion(String)
    case crossRowTransplantDetected
    case decompressionOrAuthenticationFailed
}

// 跨网远程证明 DTO（SealedUnsealAttestationDTO）已统一归口至 L0 LunarBreezeModels。

/// 单个持片高管的非拷贝 Shamir 分片投递载荷（Swift 6.4 严禁使用 borrowing [SecureBuffer]，改为两位高管分步独立投递）。
public struct ShamirShareSubmission: ~Copyable, Sendable {
    public let executiveUserID: Int64
    public let shareIndex: UInt8                       // 1..3
    public let ceremonyNonce: Data
    /// 经服务端一次性 EphemeralUnsealPQKeyPair 解封入锁页内存的单高管 Shamir 分片明文。
    public let shareBytes: SecureBuffer
    /// 高管在各自终端用硬件 MasterSigningPrivateKey 对 (ceremonyNonce || ephemeralPub.fingerprintSHA384 || tpmQuoteSignature || shareIndex || resealDualAnchors) 的 Ed25519 签名。
    public let executiveMasterSignature: Data
    public let resealDualAnchors: Bool

    public init(
        executiveUserID: Int64,
        shareIndex: UInt8,
        ceremonyNonce: Data,
        shareBytes: consuming SecureBuffer,
        executiveMasterSignature: Data,
        resealDualAnchors: Bool
    )
}

// 跨网异机换锚 DTO（HardwareReanchorAuthorizationDTO）已统一归口至 L0 LunarBreezeModels。

public protocol DualAnchorVaultBootstrapping: Sendable {
    var vaultState: ServerVaultState { get async }

    /// 生产环境（--env prod）双机锚点自动自举：同时核验本机 TPM PCR 0,2,4,7,8,9 + PCR 15 TPM2_PolicyAuthorize（绑定企业发布签名公钥）恢复 K_tpm，
    /// 并经钉死 JWK SHA-384 指纹的内网盲哨兵恢复 K_anchor，合成 K_root = K_tpm ⊕ K_anchor 解封本地 vault_keyring.envelope（历代 mk_v1..mk_vN）；任一失配立即停留在 .sealed！
    func attemptProductionDualAnchorAutoUnseal() async -> ServerVaultState

    /// GET /api/admin/vault/unseal/attestation：返回锁页内存一次性临时 PQ 公钥与本机硬件 TPM2_Quote。
    func fetchSealedUnsealAttestation() async throws(L4CipherError) -> SealedUnsealAttestationDTO

    /// POST /api/admin/vault/unseal/share：两位不同高管分步签名投递 Shamir 2-of-3 分片；凑齐 2 片合法分片即合成 K_root、解封/更新写入 vault_keyring.envelope 并可选重封双机锚点。
    func submitShamirUnsealShare(
        _ submission: borrowing ShamirShareSubmission
    ) async throws(L4CipherError) -> ServerVaultState

    /// POST /api/admin/vault/reanchor：主板损毁异机恢复时核验两位不同高管硬件主钥交叉签认新机 EK -> AK 换锚，挂载导入的 vault_keyring.envelope。
    func authorizeHardwareReanchor(
        _ authorization: HardwareReanchorAuthorizationDTO
    ) async throws(L4CipherError)
}

public protocol L4ColumnSealing: Sendable {
    /// 加密 L4 列：当 compressStructuredJSON == true 时，通过 LunarBreezeCrypto.SecurePayloadCompressing (.structuredL4JSONColumn)
    /// 得到 CompressedSecurePayload（锁页 zstd level 3 -> 256B/1024B 分桶填充），再绑定静态 DBSchema tableName|columnName|rowPrimaryKey AAD 加密。
    func encryptColumn(
        plaintext: borrowing SecureBuffer,
        tableName: String,
        columnName: String,
        rowPrimaryKey: String,
        compressStructuredJSON: Bool
    ) async throws(L4CipherError) -> Data

    /// 按密文头记录的 mk_v* 版本号从 vault_keyring.envelope 内存密钥环取键验签解密，若含压缩标志则按 16MiB 硬上限流式去填充解压回 SecureBuffer。
    func decryptColumn(
        blob: Data,
        tableName: String,
        columnName: String,
        rowPrimaryKey: String
    ) async throws(L4CipherError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **`4-Pro` 双机锚点与常规发版平滑重启不变量**：`--env prod` 硬性钉死 `LB_TANG_JWK_THUMBPRINT_SHA384` 与企业镜像签名公钥；`PCR 15` 通过 `TPM2_PolicyAuthorize` 授权企业发布公钥签名的二进制度量值（合法签名升级重启 `< 30ms` 无感自动解封，篡改二进制、拔盘克隆、整机搬离机房或伪造未钉死哨兵 100% 退守 `.sealed` 返回 HTTP `503 LB-VAULT-503`）。
- **分步双高管零 SQL 依赖签名解锁与 `vault_keyring.envelope` 不变量**：持片高管法定仲裁根公钥集 `[ExecutiveQuorumPublicKeyPinDTO]` 同时钉扎于受 `PCR 15 TPM2_PolicyAuthorize` 保护的只读配置与 `vault_keyring.envelope` AEAD `AAD` 认证头中（在 `SEALED` 或异机空库未恢复 PG 时无需查询 `sys_user` 表即可离线完成双高管 Ed25519 验签）；`submitShamirUnsealShare` 强校验第二次提交的 `executiveUserID != firstExecutiveUserID` 且签名覆盖本机 `tpmQuoteSignature`；历代主密钥 `mk_v1..mk_vN` 统一由 `K_root` AEAD 封装于 `vault_keyring.envelope`（轮换 `mk_v{N+1}` 无需全库重加密历史冷数据）。
- **大 JSON 列「锁页压缩 -> 分桶填充 -> AAD 加密」顺序不变量**：Wiki `blocks_json`、多维表 `cells_json`、审批 `form_data_json` 必须先经 `CompressedSecurePayload` 锁页 `zstd` 压缩并补齐 `256B(<=4KB)/1024B(>4KB)` 边界后再执行 `tableName|columnName|rowPrimaryKey` AAD 加密，彻底封死公开表单长度预言机与跨行移植（失配必抛 `.crossRowTransplantDetected`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`K_tpm`、`K_anchor`、首片暂存锁页槽位、`ShamirShareSubmission.shareBytes` 及一次性 `EphemeralUnsealPQKeyPair` 私钥在合成 `K_root` 或仪式超时（`300s`）的同一栈帧 `defer` 内立即 `zeroizeNow()`；`ServiceGroup` 收到 `SIGTERM` `< 5ms` 全量清零 `MasterKeyVaultActor`。
- **测试注入边界**：注入 Mock TPM2 ESYS 驱动与 Mock `AsyncHTTPClient` 哨兵端点，验证 ① 合法企业签名新版本 `PCR 15` 自动解封通过、JWK 指纹篡改 1 bit 退守 `.sealed`；② 同一高管连投 2 片抛 `.executiveSignatureInvalidOrDuplicateSigner`、两位高管分步投递成功恢复 `vault_keyring.envelope`；③ 异机双高管交叉签认 `authorizeHardwareReanchor` 完整闭环。
