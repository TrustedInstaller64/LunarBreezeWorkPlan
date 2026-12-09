# `02-L4ColumnEnvelopeCipher` · L4 生产强制双机硬件锚点、Shamir 兜底与 `zstd+AAD` 列加密契约

## 对应未来源码文件（`Sources/ServerCryptoGateway/L4ColumnCipher/`）
- `TPM2PCRHalfKeySealer.swift` — `/dev/tpmrm0` (`libtss2-esys`) 硬件 SRK 封存与四层 PCR（`PCR 0,2,4,7,8,9,15`）度量解封器
- `TangBlindSentinelClient.swift` — 机房独立内网盲哨兵 McCallum-Relyea 盲化椭圆曲线半片恢复客户端
- `ShamirZeroRTTUnsealService.swift` — Shamir `2-of-3` 离线门限分片合成与 L2 0-RTT 远程手动 `Unseal & Re-seal` 服务
- `MasterKeyVaultActor.swift` — 遵循 `ServiceLifecycle.Service` 的多版本（`mk_vN`）受保护内存密钥环（收到 `SIGTERM` `< 5ms` 全清零）
- `L4ColumnEnvelopeCipher.swift` — 集成可选锁页 `SecureZstd`（大 JSON 列）+ 静态表列名主键 `AAD` 硬件 `AES-256-GCM` 加解密器

## Swift 6 公开接口契约
```swift
public enum ServerVaultState: Sendable, Equatable {
    case sealed(reason: String)
    case unsealedDualAnchor(activeKeyVersion: String)
    case unsealedShamirManual(activeKeyVersion: String)
}

public enum L4CipherError: Error, Sendable, Equatable {
    case serverVaultSealed
    case missingDualHardwareAnchor(detail: String)
    case tpmPCRMeasurementMismatch
    case invalidShamirThresholdShares
    case unknownMasterKeyVersion(String)
    case crossRowTransplantDetected
    case decompressionOrAuthenticationFailed
}

public protocol DualAnchorVaultBootstrapping: Sendable {
    var vaultState: ServerVaultState { get async }
    /// 生产环境（prod）强制双机锚点自动自举：必须同时解开本机 TPM 2.0 四层 PCR 半片 K_tpm 且内网盲哨兵成功盲算恢复 K_anchor，合并 K_tpm ⊕ K_anchor 直入 SecureBuffer；
    /// 任一锚点缺失或 PCR 失配绝不降级解锁，立即保持 .sealed 等待管理员 Shamir 2-of-3 手动解锁！
    func attemptProductionDualAnchorAutoUnseal() async -> ServerVaultState
    func manualUnsealWithShamirShares(_ shares: borrowing [SecureBuffer], resealDualAnchors: Bool) async throws(L4CipherError) -> ServerVaultState
}

public protocol L4ColumnSealing: Sendable {
    func encryptColumn(
        plaintext: borrowing SecureBuffer,
        tableName: String,
        columnName: String,
        rowPrimaryKey: String,
        compressStructuredJSON: Bool
    ) async throws(L4CipherError) -> Data

    func decryptColumn(
        blob: Data,
        tableName: String,
        columnName: String,
        rowPrimaryKey: String
    ) async throws(L4CipherError) -> SecureBuffer
}
```

## 前置条件与安全不变量
- **生产强制双机锚点不变量**：`--env prod` 下，单机缺少 `LB_TANG_SENTINEL_URL`、盲哨兵不可达（整机被抱出机房）、或本机 TPM `PCR 0,2,4,7,8,9,15` 任一度量变化，均 100% 停留在 `.sealed` 态，拒绝一切 L4 解密请求（HTTP `503 Vault Sealed`）。
- **压缩先于加密与防跨行移植不变量**：当 `compressStructuredJSON == true`（Wiki `blocks_json`、多维表 `cells_json`、审批 `form_data_json`）时，先在锁页内存执行 `SecureZstd (level 3, maxDecompress: 16MiB)`，再绑定 `tableName|columnName|rowPrimaryKey` `AAD` 加密；跨行跨列复制密文必抛 `.crossRowTransplantDetected`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`K_tpm`、`K_anchor` 与 Shamir 分片在异或合成 `MasterKey` 后同一栈帧立即 `zeroizeNow()`；`ServiceGroup` 触发 `SIGTERM` 关停钩子时 `< 5ms` 清零 `MasterKeyVaultActor`。
- **测试注入边界**：注入 Mock TPM 设备与 Mock 盲哨兵端点，验证 ① 双锚点在线 `< 30ms` 自动恢复；② 关停哨兵或翻转 1 bit `PCR 15` 必退守 `.sealed`；③ 推入任意 2 片合法 `2-of-3` Shamir 分片可成功解锁并 `Re-seal`。
