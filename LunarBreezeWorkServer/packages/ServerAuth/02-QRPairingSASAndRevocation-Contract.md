# `02-QRPairingSASAndRevocation` · SAS 锁定扫码配对与秒级吊销契约

## 对应未来源码文件（`Sources/ServerAuth/PairingAndDevices/`）
- `PairingStateMachineService.swift` — `auth_device_pairing` `120s` 状态机、`transcript_sha384` 不可变绑定（保障双端 `Argon2id` 7-Emoji SAS 防篡改）与消费即焚擦除器
- `DeviceRevocationService.swift` — 单设备 `revoked_at` 标记、会话删除、WebSocket 广播强踢与关联群组 `current_epoch` 推进触发器
- `DeviceAuthController.swift` — `/api/auth/pairing/*` 与 `/api/auth/devices/*` 路由装配

## Swift 6 公开接口契约
```swift
public protocol PairingAndRevocationManaging: Sendable {
    /// 子设备 0-RTT 发起配对：锁定临时双公钥、发言验签公钥与规范化 transcriptSHA384（TTL = 120s）。
    func initPairingSession(
        tempPublicKey: HybridKEMPublicKey,
        senderSigningPub: Data,
        platform: DevicePlatform,
        deviceName: String,
        transcriptSHA384: Data
    ) async throws(ServerAuthError) -> String // pairingCode

    /// 主设备核对 7-Emoji SAS 并通过生物识别后提交交叉签名子证书与 PQ 加密密钥包（强校验 transcriptSHA384 未被篡改）。
    func approvePairingSession(
        approver: AuthenticatedGatewayContext,
        pairingCode: String,
        expectedTranscriptSHA384: Data,
        masterSignature: Data,
        pqKeyBundleCiphertext: Data
    ) async throws(ServerAuthError)

    /// 子设备单次提取密钥包：事务内原子将 pq_key_bundle_ciphertext 覆写为零并硬删除记录。
    func consumeApprovedBundle(pairingCode: String) async throws(ServerAuthError) -> Data

    /// 单设备秒级吊销：更新 revoked_at -> 清理全部会话 -> 广播 disconnectDevice -> 标记该用户所在会话需推进 epoch。
    func revokeDevice(actorUserID: Int64, targetDeviceID: Int64) async throws
}
```

## 前置条件与安全不变量
- **SAS 转录不可篡改不变量**：`approvePairingSession` 必须常数时间核对 `expectedTranscriptSHA384 == row.transcript_sha384`；任何中间人试图在 `init` 后偷换 `temp_mlkem1024_pub` 均因唯一锁与哈希不匹配直接拒绝。
- **120s 阅后即焚不变量**：`consumeApprovedBundle` 仅允许在 `status == APPROVED && expires_at > NOW()` 时成功读取 1 次，同一事务内先覆写零字节再 `DELETE`；后台清扫器每 `30s` 物理抹除过期残留行。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：转发完 `pqKeyBundleCiphertext` 后立即清零服务端响应缓冲。
- **测试注入边界**：测试双并发 `consumeApprovedBundle` 仅 1 个协程成功、另 1 个必抛 `.pairingSessionExpiredOrTranscriptMismatch`，且吊销后 `< 500ms` 收到集群 `disconnectDevice` 信号。
