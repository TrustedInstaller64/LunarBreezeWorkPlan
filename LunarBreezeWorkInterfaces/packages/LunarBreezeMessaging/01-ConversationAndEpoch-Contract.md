# `01-ConversationAndEpoch` · 脏纪元屏障、1v1 单向发送子链与强量纲临时会话契约

## 对应未来源码文件（`Sources/LunarBreezeMessaging/Public/`、`Stores/`、`Views/`）
- `Public/MessagingModule.swift` — 实现 `FeatureModuleContract`（`.messaging`）与依赖装配入口（响应 `.messagingConversation` 与通讯录直达 `.messagingDirectWithUser(targetUserID:)` 自动复用或新建 1v1 会话）
- `Public/MessagingEpochError.swift` — 会话纪元旋转、脏纪元写屏障、1v1 子链初始化与单向冷备 CAS 错误枚举
- `Stores/ConversationListStore.swift` — 会话列表、强量纲 `DurationSeconds` 独立临时聊天生命周期与个人置顶/静音偏好（`seqno + SHA384` 状态哈希增量收敛）
- `Stores/EpochKeyCoordinator.swift` — `rotation_required` 脏纪元拦截旋转、4/8 槽位（`K_max = 2`）洗牌分发、`ColdBackupHybridPublicKey` 单向 CAS 冷备追加、严禁合并 CAS（`409` 重生成）与 `ReadOnlyGrace` 擦除协调器
- `Stores/SenderChainRegistryStore.swift` — 1v1 会话每设备自生单向发送链（`SEALED_SENDER_CHAIN_INIT` 广播与按 `2B blindedChainID` 定位接收子链）管理器
- `Views/MessagingSplitView.swift`、`Views/GroupSettingsSheet.swift` — 会话分栏主视图与群聊成员/公告管理弹窗

## Swift 6 公开接口契约
```swift
public enum MessagingEpochError: Error, Sendable, Equatable {
    case temporaryChatDisabledByPolicy
    case invalidDeviceCertificateSignature(deviceUUID: UUID)
    case forbiddenBotCertificateInHumanChat(deviceUUID: UUID)
    case senderChainNotFound(blindedChainID: UInt16)
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// 会话纪元密钥生命周期状态机（严禁像常规 UI 偏好一样执行 Merge）。
public enum EpochKeyLifecycleState: Sendable, Equatable {
    case activeReadWrite(epoch: UInt32)
    /// 被新纪元替代后转入只读宽限态：硬禁止加密任何新发消息，仅解密轮换前离线在途消息，追平或到期后立即 Zeroize。
    case readOnlyGrace(epoch: UInt32, zeroizeDeadline: Date)
    case zeroized(epoch: UInt32)
}

@MainActor
public protocol ConversationEpochManaging {
    func createDirectConversation(targetUserID: Int64) async throws(MessagingEpochError) -> ConversationDTO
    func createGroup(name: String, memberUserIDs: [Int64]) async throws(MessagingEpochError) -> ConversationDTO

    /// 发起独立临时无痕单聊/群聊（普通持久聊天 100% 不启用阅后即焚）：
    /// 闲置超时统一采用强量纲 DurationSeconds（默认 .defaultTemporaryChatIdleTimeout = 86_400s），彻底杜绝小时/秒混用隐患。
    func createTemporaryDirectConversation(
        targetUserID: Int64,
        idleTimeout: DurationSeconds
    ) async throws(MessagingEpochError) -> ConversationDTO

    func createTemporaryGroup(
        name: String,
        memberUserIDs: [Int64],
        idleTimeout: DurationSeconds
    ) async throws(MessagingEpochError) -> ConversationDTO

    /// 主动点击「结束临时聊天」：触发服务端整会话级联物理抹除并向全端广播 < 5ms 6 点连根无痕销毁，侧边栏零残留。
    func terminateAndPurgeTemporaryConversation(conversationID: Int64) async throws(MessagingEpochError)

    /// 发信前必调的脏纪元写屏障检测与 1v1 设备自生单向发送子链就绪门禁：
    /// ① 若检测到 ConversationDTO.rotationRequired == true（或前次发信收到 LB-EPOCH-DIRTY-409），先调用 rotateConversationEpoch 推进 currentEpoch + 1；
    /// ② 若为 1v1 会话且本设备在当前 keyEpoch 尚未初始化发送链，立即生成随机 32B SenderChainSeed 与 16B chainSalt，
    ///    以 EpochKey 直封并签名发送硬禁撤回的控制帧 OuterBlindFrameKind.sealedSenderChainInit（MessageType.senderChainInit）。
    func prepareCleanEpochAndSenderChainBeforeSend(
        conversationID: Int64
    ) async throws(MessagingEpochError) -> UInt32

    /// 推进会话纪元 currentEpoch + 1：
    /// ① 拉取全体在职成员活跃设备（<= 8 台/人）双公钥并强校验 masterSignature（非 BOT_APPROVAL 硬拒 .systemBotOnly）；
    /// ② 按每用户 4 或 8 槽位（K_max = 2）补齐洗牌构造 UserFourSlotEnvelopeBatch 提交服务端 CAS（遇 409 绝不合并，重新 CSPRNG 生成重试下一纪元）；
    /// ③ 新纪元提交成功后（非临时会话），立即用钥匙串只加密公钥 ColdBackupHybridPublicKey 单向封装新 EpochKey，
    ///    构造 ColdBackupAppendCASRequestDTO 静默追加冷备帧（无需 24 词私钥）。
    func rotateConversationEpoch(conversationID: Int64) async throws(MessagingEpochError) -> UInt32

    /// 离线新上线设备按需定向拉取指定 (conversationID, epoch) 的全部 SEALED_SENDER_CHAIN_INIT 子链种子帧（免倒翻万条聊天记录）：
    func fetchEpochChainInitSlices(
        conversationID: Int64,
        epoch: UInt32
    ) async throws(MessagingEpochError) -> [EncryptedMessageSlice]

    func updateGroupAnnouncement(
        conversationID: Int64,
        plaintext: borrowing SecureBuffer
    ) async throws(MessagingEpochError)
}
```

## 前置条件与安全不变量
- **脏纪元写屏障与单向冷备同步不变量**：当成员设备吊销、停用或调岗导致 `ConversationDTO.rotationRequired == true`（或服务端返回 `DomainErrorCode.epochRotationRequired` `LB-EPOCH-DIRTY-409`）时，客户端在完成 `rotateConversationEpoch` 前严禁使用旧脏纪元加密出站任何业务消息；持久会话每次新生成或接收新 `EpochKey` 必须用 `ColdBackupHybridPublicKey` 单向 CAS 追加冷备（独立临时会话硬禁写入冷备与 CloudKit）。
- **1v1 每设备自生单向发送链防 `Chain Fork` 与碰撞只读 `peek` 试解不变量**：1v1 会话废除共享对称双工发送链；每台授权设备拥有独立 `SymmetricChainRatchetState`，首帧必发禁撤回 `SEALED_SENDER_CHAIN_INIT` 分发 `(SenderChainSeed, chainSalt16B)`（离线设备上线可经 `fetchEpochChainInitSlices` `O(1)` 定向补齐），后续消息外层携带动态盲化 `2B blindedChainID = BlindedSenderChainIndicator.computeBlindedChainID(...)` 与掩码序号；当 `16-bit` `blindedChainID` 偶发多候选子链生日碰撞（约 $0.18\%$）时，接收端必须先调用只读 `peekReceivingKey` 验证 AEAD Tag 通过后再调用 `deriveReceivingKey` 推进主棘轮（严禁先推进再验签防误耗无辜子链密钥；iOS NSE 亦仅允许调用 `peekReceivingKey` 只读预览）。
- **No-Merge 密钥旋转不变量**：并发旋转遇 `409` 时严禁执行任何密钥合并算法，旧 `epoch` 转入 `.readOnlyGrace` 瞬间彻底封死加密写路径。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`SenderChainSeed` 在构建完 `SymmetricChainRatchetState` 并封装完 `SEALED_SENDER_CHAIN_INIT` 后同一栈帧立即 `zeroizeNow()`；旧 `EpochKey` 在离线队列追平或到达 `zeroizeDeadline`（以及锁屏 `< 5ms` 抢占零化）时同步销毁。
- **离线单元测试注入边界**：注入双管理员并发旋转 `409`、脏纪元 `LB-EPOCH-DIRTY-409` 拦截与同一账号 Mac + iPhone 双设备同时在 1v1 会话并发连发 50 条消息的测试夹具，断言 ① 脏纪元自动触发先旋转 + 单向冷备 CAS 追加后再发信；② 1v1 多设备并发发信按 `2B blindedChainID` 100% 独立棘轮解封、零 `Chain Fork`；③ `DurationSeconds(hours: 24)` 精确编码 `86_400s`。
