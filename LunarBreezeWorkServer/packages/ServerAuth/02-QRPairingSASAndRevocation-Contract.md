# `02-QRPairingSASAndRevocation` · `300s` 两阶段 ACK 扫码配对、`<=8` 设备上限、第 2 盲槽绑定与脏纪元吊销契约

## 对应未来源码文件（`Sources/ServerAuth/PairingAndDevices/`）
- `PairingTwoPhaseACKService.swift` — 第 10 表 `auth_device_pairing` **`300s` 两阶段 `ACK` 状态机（`PENDING -> APPROVED -> CLAIMED -> CONSUMED`）**、`transcript_sha384`（7-Emoji SAS）防篡改锁定、同用户活跃设备 `<= 8`（`K_max = 2`）硬门禁与 `30s` 半残回收清扫器
- `DeviceBlindSlotAndRevocationService.swift` — 第 08 表 `auth_user_device.system_blind_slot_envelope` `[L4 Enc]` 第 2 盲槽绑定、活跃设备列表、以及**单事务设备吊销同步置位第 14 表 `im_conversation` 与第 42 表 `drive_space_key_envelope` `rotation_required = TRUE`** 服务
- `DeviceAuthController.swift` — `/api/auth/pairing/*`、`/api/push/system-slot/bind` 与 `/api/auth/devices/*` 路由装配

## Swift 6 公开接口契约
```swift
public protocol PairingAndRevocationManaging: Sendable {
    static var pairingSessionTTLSeconds: Int { get } // 300
    static var maxActiveDevicesPerUser: Int { get }  // 8 (对应 K_max = 2，即 4 或 8 洗牌槽位)

    /// 阶段 1（子设备 0-RTT 发起）：锁定物理分离的长期设备公钥 devicePublicKey、一次性配对封装公钥 tempPublicKey、发言验签公钥 senderSigningPublicKey 与规范化 transcriptSHA384（TTL = 300s；屏幕仅展示 ~110B lbpair://v1 哈希钉扎二维码）。
    func initPairingSession(
        _ request: PairingInitRequestDTO,
        transcriptSHA384: Data
    ) async throws(ServerAuthError) -> PairingSessionDTO

    /// 阶段 1.5（主设备扫 lbpair://v1 二维码后经轨道二拉取待审公钥组）：主设备在本地独立重算 canonicalTranscript SHA-384 并与光通道扫码所得 th 常数时间比对，再展示 Argon2id 7-Emoji SAS。
    func getPairingInitPayload(
        caller: AuthenticatedGatewayContext,
        pairingCode: String
    ) async throws(ServerAuthError) -> PairingInitRequestDTO

    /// 阶段 2（主设备核对 Argon2id 7-Emoji SAS 后批准）：常数时间核对 expectedTranscriptSHA384 == row.transcript_sha384，
    /// 使用 sys_user.master_signing_pub 验签 subDevice.masterSignature（绑定长期 devicePublicKey），预检活跃设备数 < 8 后写入向 tempPublicKey 封装的全域密钥归档 pqKeyBundleCiphertext 并置 APPROVED。
    func approvePairingSession(
        approver: AuthenticatedGatewayContext,
        pairingCode: String,
        expectedTranscriptSHA384: Data,
        subDevice: DeviceDTO,
        pqKeyBundleCiphertext: Data
    ) async throws(ServerAuthError)

    /// 阶段 3（子设备 0-RTT 持私钥 PoP 提取并占坑 -> CLAIMED）：强制使用阶段 1 锁定的 sender_signing_pub 验签 request.senderPoPSignature（绑定域分离前缀 "LB-PAIR-CONSUME-V1" || pairingCode || clientReplyPubSHA384 || timestampEpochMs，100% 封死被动偷拍二维码抢调 consume 劫持会话！）；
    /// 在事务内以 rowWriteLockClause 锁定 sys_user 行，强校验活跃未吊销设备数 < 8（满 8 台抛 .activeDeviceQuotaExceeded(maxAllowed: 8)），
    /// 插入（或对同一 CLAIMED 重试幂等复用）auth_user_device、签发在阶段 4 ACK 前仅放行 /api/auth/pairing/ack 的受限 IssuedSessionBootstrapDTO 并将状态置为 CLAIMED。
    func consumeApprovedPairingBundle(
        _ request: PairingConsumeRequestDTO,
        clientReplyPubSHA384: Data
    ) async throws(ServerAuthError) -> PairingSessionDTO

    /// 阶段 4（子设备落盘全域密钥后经**轨道二已登录会话**回传 POST /api/auth/pairing/ack 两阶段确认销毁）：
    /// 强验 caller.userID == row.user_id && caller.deviceID == row.claimed_device_id 一致（封死匿名第三方抢发 ACK 恶意抹除密文 DoS），事务内原子将 pq_key_bundle_ciphertext 原地覆写全零字节并硬删除/置 CONSUMED。
    func acknowledgePairingBundlePersisted(
        caller: AuthenticatedGatewayContext,
        pairingCode: String
    ) async throws(ServerAuthError)

    /// 轨道二已登录态绑定第 2 盲槽（POST /api/push/system-slot/bind）：
    /// 将 SystemBlindSlotBindingDTO（SYSTEM_BOT_DEDICATED 凭证）在 SecureBuffer 内经 L4ColumnSealing 绑定 auth_user_device|system_blind_slot_envelope|<deviceID> AAD 落盘。
    func bindSystemBlindSlotEnvelope(
        caller: AuthenticatedGatewayContext,
        binding: SystemBlindSlotBindingDTO
    ) async throws(ServerAuthError)

    /// 查询当前用户全部历史与活跃设备记录。
    func listMyDevices(caller: AuthenticatedGatewayContext) async throws(ServerAuthError) -> [DeviceDTO]

    /// 单设备秒级吊销与脏纪元联动：
    /// 1) 同一数据库事务内设置 auth_user_device.revoked_at = epochMillis 并清空 system_blind_slot_envelope = NULL；
    /// 2) 同事务原子置位该用户所属全部会话第 14 表 im_conversation.rotation_required = TRUE, dirty_since_epoch_ms = epochMillis；
    /// 3) 同事务原子置位该用户所属部门云盘及公共云盘第 42 表 drive_space_key_envelope.rotation_required = TRUE, dirty_since_epoch_ms = epochMillis；
    /// 4) 提交后立即调用 ClusterCoordinating.revokeSessionsForDevice 并全集群广播 .disconnectDevice 与脏纪元旋转信号（< 500ms 断连）。
    func revokeDevice(
        caller: AuthenticatedGatewayContext,
        targetDeviceID: Int64,
        epochMillis: Int64
    ) async throws(ServerAuthError)
}
```

## 前置条件与安全不变量
- **SAS 转录不可篡改与 `<= 8` 台设备硬上限不变量**：`approvePairingSession` 常数时间核对 `transcript_sha384`；`consumeApprovedPairingBundle` 在 `sys_user` 行级排他锁保护下强校验同 `user_id` 的 `revoked_at IS NULL` 设备总数恒 `<= 8`（且 `keyUsage` 必须为 `.standardMemberDevice`，严禁配对签发 `.systemBotOnly`），保障 4/8 槽位洗牌 `K_max = 2` 全局上界。
- **`300s` 两阶段 `ACK` 防半残与 PoP 防偷拍不变量**：`consumeApprovedPairingBundle` 必须校验子设备 `senderSigningPrivateKey` 的 Ed25519 PoP 签名，且签发的过渡会话在 `acknowledgePairingBundlePersisted` 完成前被 L2 网关限制为仅可调用 `POST /api/auth/pairing/ack`；子设备在 `CLAIMED` 态遇弱网可在 `300s` 内幂等重试 `consume`，一旦 `ACK` 完成立即覆写零字节硬删并解除会话受限态；若满 `300s` 仍未 `ACK`，清扫器自动回滚吊销该半残设备、同步调用 `revokeSessionsForDevice` 并置位关联第 14/42 表 `rotation_required = TRUE` 与 `dirty_since_epoch_ms = nowMs`。
- **吊销即置脏纪元写屏障不变量**：`revokeDevice` 绝不允许异步漏标脏纪元——更新 `revoked_at = epochMillis`、清空 `system_blind_slot_envelope` 与置位第 14/42 表 `rotation_required = TRUE, dirty_since_epoch_ms = epochMillis` 处于同一 ACID 事务内，确保被吊销旧设备自下一毫秒起既收不到系统盲推，也无法获取旋转后的新群/新云盘纪元密钥。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`bindSystemBlindSlotEnvelope` 序列化缓冲与转发完 `pqKeyBundleCiphertext` 的出站缓冲均在 `defer` 内立即 `zeroizeNow()`；数据库 `auth_device_pairing` 在 `ACK` 或超时回收前必先覆写全零字节再 `DELETE`。
- **测试注入边界**：单测验证 ① 已拥有 8 台活跃设备时第 9 台扫码 `consume` 100% 抛 `.activeDeviceQuotaExceeded(maxAllowed: 8)`；② `consume` 后模拟网络断开未 `ack`，重试 `consume` 可恢复、超时 `300s` 未 `ack` 自动清理半残设备与密文；③ 吊销设备后同事务内关联 `im_conversation` 与 `drive_space_key_envelope` 的 `rotation_required` 100% 变为 `true` 且 `system_blind_slot_envelope` 变为 `NULL`。
