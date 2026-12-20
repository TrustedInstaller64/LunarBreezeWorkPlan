# `03-ApprovalBotEnvelopeDelivery` · 审批助手 `[L4 Enc]` 密钥托管与 `systemBotOnly` 受限证书契约

## 对应未来源码文件（`Sources/ServerMessaging/ApprovalBot/`）
- `ApprovalBotIdentityActor.swift` — 服务端内置审批助手 `HybridKEMKeyPair` + Ed25519 发言签名密钥对锁页内存持有者、`sys_setting` `[L4 Enc]` 持久化，以及创始超管硬件主钥签发与轮换 `DeviceCertificateKeyUsage.systemBotOnly` 受限证书状态机（单文件 `<= 300` 行）
- `BotEncryptedCardDeliverer.swift` — 专向 `ConversationType.botApproval` 独立会话封装 4/8 槽位洗牌信封与 `256B` 分桶填充互动卡片（含或签状态回刷）并触发第 2 盲槽 `SYSTEM_BOT_DEDICATED` 提醒（单文件 `<= 280` 行）

## Swift 6 公开接口契约
```swift
// 跨网审批机器人受限证书 CSR DTO（SystemBotCertificateCSRDTO）已统一归口至 L0 LunarBreezeModels。

public protocol SystemBotCertificateManaging: Sendable {
    /// 生成全新（或轮换候选）BotKeyPair（X25519 + ML-KEM-1024 + Ed25519），将其私钥以 L4ColumnSealing（绑定 sys_setting|setting_value|approval_bot_keypair_pending AAD）持久化落库，返回待创始超管硬件主钥签名的 CSR。
    func generateCandidateBotKeyPairForSigning(
        superAdminCaller: AuthenticatedGatewayContext,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> SystemBotCertificateCSRDTO

    /// 校验创始超管 sys_user.master_signing_pub 对 canonicalSigningTranscript（强制 keyUsage == .systemBotOnly）的 Ed25519 签名；
    /// 验签通过后原子切换当前活跃 [L4 Enc] BotKeyPair 槽位（填充 signedByUserID = superAdminCaller.userID）、擦除旧代机器人私钥，并自动唤醒 _lb_transactional_outbox 中暂存为 PENDING_BOT_CERT 的待投递审批卡片。
    func activateOrRotateSystemBotCertificate(
        superAdminCaller: AuthenticatedGatewayContext,
        botDeviceUUID: UUID,
        superAdminMasterSignature: Data,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> DeviceDTO

    /// 读取当前已激活的审批机器人受限证书（供客户端在 BOT_APPROVAL 会话内用创始超管根公钥离线验签）。
    func currentActiveBotCertificate() async throws(ServerMessagingError) -> DeviceDTO
}

public protocol ApprovalBotCardDelivering: Sendable {
    /// 由 TransactionalOutbox 异步消费者触发：仅向目标用户的专属 BOT_APPROVAL 会话投递 256B 分桶填充 + 4/8 槽位洗牌加密审批卡或云盘 PR 卡，并唤醒目标活跃设备的第 2 盲槽（SYSTEM_BOT_DEDICATED）。
    func deliverEncryptedApprovalCard(
        targetAssigneeUserID: Int64,
        cardPayloadJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> EncryptedMessageSlice

    /// 或签（ANY / ANY_SEQUENTIAL）已被某位审批人率先处理后，按由 (instanceID, taskID, targetAssigneeUserID) 确定性派生的卡片 client_msg_uuid 定位同节点其余审批人的 BOT_APPROVAL 卡片消息并推送加密状态回刷切片（免除 im_message 新增业务外键列；若首装机器人证书尚未签发则抛 .botCertificateNotYetActivated 留驻 Outbox PENDING_BOT_CERT）。
    func refreshEncryptedApprovalCardState(
        targetAssigneeUserID: Int64,
        instanceID: Int64,
        taskID: Int64,
        updatedCardPayloadJSON: borrowing SecureBuffer,
        epochMillis: Int64
    ) async throws(ServerMessagingError) -> EncryptedMessageSlice
}
```

## 前置条件与安全不变量
- **`[L4 Enc]` 持久化与 `SEALED` 熔断不变量**：`ApprovalBotIdentityActor` 绝不将 `BotKeyPair` 私钥硬编码在镜像、环境变量或明文磁盘中；生成与轮换后一律通过 `L4ColumnSealing` 绑定 `sys_setting` 主键 AAD 加密落库，当服务端处于 `ServerVaultState.sealed` 时立即抛出 `ServerMessagingError.vaultSealed`（HTTP `503`）。
- **`DeviceCertificateKeyUsage.systemBotOnly` 会话硬隔离不变量**：机器人证书的 `keyUsage` 字段在签发 Transcript 与公开 `DeviceDTO` 中双层锁死为 `.systemBotOnly`；服务端建群/加人接口拒绝将机器人加入任何 `DIRECT / GROUP / TEMPORARY_*` 会话（抛 `.botCertificateForbiddenInStandardConversation`），客户端在非 `BOT_APPROVAL` 会话见到 `.systemBotOnly` 证书亦直接按伪造帧丢弃，彻底断绝高危服务端被攻破后利用机器人证书潜入高管私聊监听的可能。
- **全表零明文一致性不变量**：写入 `BOT_APPROVAL` 的互动卡片同样遵循 `DeterministicBucketPadder.pad(..., 256)`、4/8 槽位设备信封洗牌与 `SealedInnerMessageEnvelope` 全字段机器人内层签名，确保 `im_message` 表全局零明文例外。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`ApprovalBotIdentityActor` 在进程收到 `SIGTERM` 或保险库重锁时 `< 5ms` 清零锁页内存中的活跃 `BotKeyPair`；证书轮换激活新代密钥的同一栈帧内立即 `zeroizeNow()` 旧代私钥并覆写数据库候选槽；单次 `cardPayloadJSON` 封装落库后立即清零。
- **离线单元测试注入边界**：注入测试创始超管 Ed25519 主密钥对与接收端 `HybridKEMKeyPair`，验证 ① 篡改 `keyUsage` 为 `.standardMemberDevice` 激活证书 100% 抛 `.invalidSuperAdminBotCertificateSignature`；② 尝试将机器人拉入 `GROUP` 会话 100% 抛 `.botCertificateForbiddenInStandardConversation`；③ 轮换机器人证书后新投递卡片可被客户端无缝验签解密。
