# `01-BlindPushSlotAndDispatcher` · 档位 A 盲票去重与 `3s` 冷却、第 2 盲槽 L4 解封系统唤醒及 NSE 自愈契约

## 对应未来源码文件（`Sources/ServerBlindPush/`）
- `BlindPushSlotRepository.swift` — 第 11 表 `push_blind_subscription`（双轨 `IM_PEER_TICKET` / `SYSTEM_BOT_DEDICATED`）纯 `SQLKit` 零外键存取与过期擦除器
- `EpochBoundTicketVerifier.swift` — **档位 A 核心防滥用门禁**：核验单包 `offlineBlindPushTickets`（`<= 512`）按 `blindSlotID` 原地去重、`boundConversationEpoch == currentEpoch` 纪元盲化授权签名与单槽 `3s` 合并唤醒冷却（`NX PX 3000`）
- `SystemDedicatedSlotResolver.swift` — 按 `targetUserID` 查询第 08 表 `auth_user_device` 未吊销设备的 `system_blind_slot_envelope` `[L4 Enc]`、瞬时解封 `SystemBlindSlotBindingDTO` 并投递第 2 盲槽的寻址闭环器
- `PushPayloadSealer.swift` — 使用槽位专属 `32B push_payload_key` 封装 `<= 2.5KB` E2EE 载荷（总 JSON `< 4096B`；独立临时会话强制置位 `ephemeral_desensitized_only = true`）
- `APNsAndFCMBlindDispatcher.swift` — 基于 **`AsyncHTTPClient`**（Linux 零 `URLSession`）的 HTTP/2 APNs (`"mutable-content": 1`, 恒定通用 `alert`) 与 FCM High-Priority 盲投递器
- `NSESelfHealingEnvelopeEndpoint.swift` — 供 iOS `NotificationServiceExtension` 在 30s 窗口按 `2B keyIndicator` 只读拉取最新 4/8 槽位信封的自愈端点（NSE 端仅 `peekReceivingKey` 解密，硬禁挂 SwiftData 与推进持久棘轮）
- `HybridEphemeralRouteExtensionPoint.swift` — **长远演进预留协议**（当前固定返回 `.tierAClientSuppliedTicketsOnly`）

## Swift 6 公开接口契约
```swift
public enum BlindPushError: Error, Sendable, Equatable {
    case slotNotFoundOrExpired
    case slotKindCrossTrackMismatch(expected: BlindPushSlotKind, actual: BlindPushSlotKind)
    case invalidTriggerHMAC
    case ticketBatchQuotaExceeded(count: Int, maxAllowed: Int)
    case staleEpochOrRevokedBlindTicket(ticketEpoch: UInt32, currentEpoch: UInt32)
    case hybridTierReservedNotEnabledYet
    case payloadExceedsPushBudget(byteCount: Int)
    case upstreamGatewayRejected(statusCode: Int)
    case vaultSealed
    case persistence(PersistenceError)
}

public struct BlindPushBatchDispatchReport: Sendable, Equatable {
    public let uniqueValidTickets: Int
    public let dispatchedCount: Int
    public let coalescedByCooldownCount: Int
}

public protocol BlindPushManaging: Sendable {
    static var maxOfflineTicketsPerFrame: Int { get }       // 512
    static var perSlotCooldownMilliseconds: Int { get }     // 3_000
    var activeRoutingTier: BlindPushRoutingTier { get }     // 当前恒为 .tierAClientSuppliedTicketsOnly

    /// 0-RTT 匿名注册或续期盲槽（第 11 表 push_blind_subscription 零 user_id / 零 device_id 外键）。
    func registerOrRenewBlindSlot(_ registration: BlindPushSlotRegistrationDTO) async throws(BlindPushError)
    func unregisterBlindSlot(blindSlotID: UUID, hmacAuthToken: Data) async throws(BlindPushError)

    /// 档位 A 轨道一（IM 批量离线盲票触发）：
    /// 1) 强校验 offlineBlindPushTickets.count <= 512（超限抛 .ticketBatchQuotaExceeded）；
    /// 2) 按 ticket.blindSlotID 原地去重，逐张核验 boundConversationEpoch == currentEpoch 与 epochBlindGrantSignature；
    /// 3) 对每个唯一 blindSlotID 申请 Redis/内存单槽 3s 原子冷却锁（NX PX 3000），冷却期内重复敲钟静默合并跳过，彻底阻断万倍 APNs 放大轰炸！
    func dispatchDeduplicatedPeerBlindTickets(
        offlineBlindPushTickets: [BlindPushTriggerTicketDTO],
        conversationID: Int64,
        currentEpoch: UInt32,
        epochBlindVerifyPubkey: Data,
        isTemporarySession: Bool,
        paddedE2EESlice: Data?
    ) async throws(BlindPushError) -> BlindPushBatchDispatchReport

    /// 档位 A 轨道二（服务端审批待办/催办/日程会前 15min/多维表自动化完整唤醒闭环）：
    /// 查询 auth_user_device 表中 targetUserID 名下全部未吊销（revoked_at IS NULL）且 system_blind_slot_envelope 非空的行（<= 8 台），
    /// 逐台经 L4ColumnSealing 解封出 SystemBlindSlotBindingDTO（含 systemBlindSlotID 与 systemTriggerHMACToken），
    /// 配合单盲槽 3s 冷却锁向对应 SYSTEM_BOT_DEDICATED 第 2 盲槽推送二次加密提醒（第 11 表全程保持零 user_id 外键，设备吊销清空列即刻断流）。
    @discardableResult
    func enqueueSystemWakeupForUser(
        targetUserID: Int64,
        encryptedSystemNotice: Data,
        on session: (any ParameterizedSQLSession)?
    ) async throws(BlindPushError) -> Int

    /// 长远演进预留接口（档位 B + A 按需混合路由）：当前恒抛 .hybridTierReservedNotEnabledYet。
    func registerEphemeralRouteHintReserved(_ hint: EphemeralBlindRouteHintReservedDTO) async throws(BlindPushError)
}
```

## 前置条件与安全不变量
- **零社交图谱与物理双槽硬隔离不变量**：服务端在 PostgreSQL、Redis 与进程内存中均**不维护 `user_id -> IM_PEER_TICKET blind_slot_id` 映射**；轨道一 `dispatchDeduplicatedPeerBlindTickets` 必须强制校验第 11 表 `row.slot_kind == .imPeerTicketSlot`（失配抛 `.slotKindCrossTrackMismatch`）且 `epochBlindGrantSignature` 签名原文显式绑定 `(conversationID, boundConversationEpoch, blindSlotID)`；轨道二 `enqueueSystemWakeupForUser` 必须强制校验 `row.slot_kind == .systemBotDedicatedSlot`；踢出成员或吊销设备推进 `current_epoch` 后旧盲票 100% 触发 `.staleEpochOrRevokedBlindTicket` 作废，`auth_user_device.system_blind_slot_envelope` 在设备吊销同事务置 `NULL`。
- **防放大轰炸去重与 `3s` 冷却不变量**：单帧携带超过 `512` 张盲票直接拒绝；恶意客户端在单帧塞入 500 张相同 `blindSlotID` 或每秒连发 100 条消息时，经 `Set<UUID>` 去重与 `lb:push:cooldown:{blindSlotId}` (`NX PX 3000`) 原子锁过滤后，3 秒窗口内对同一物理设备至多发出 **1 次** APNs/FCM 请求。
- **独立临时会话通知防泄密不变量**：当 `isTemporarySession == true` 时，推送内层标志强制禁止端侧 NSE / Android 将解密正文写入系统通知中心横幅（恒显示脱敏提醒 `"收到一条临时会话消息"`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`enqueueSystemWakeupForUser` 解封出的瞬时 `SystemBlindSlotBindingDTO` `SecureBuffer`、以及从第 11 表 L4 解封出的 `devicePushToken` 与 `32B push_payload_key`，在构造完 `AsyncHTTPClient` HTTP/2 请求帧的同一栈帧 `defer` 内立即 `zeroizeNow()`。
- **测试注入边界**：注入 Mock `AsyncHTTPClient` 与内存 `ClusterReplayAndCooldownStoring`，验证 ① 单帧传入 500 个重复 `blindSlotID` 仅触发 1 次上游推送且 `coalescedByCooldownCount` 准确统计后续 3s 内并发包；② 传入 513 张票据抛 `.ticketBatchQuotaExceeded`；③ 用户拥有 3 台活跃设备 + 1 台已吊销设备时，`enqueueSystemWakeupForUser` 精准只唤醒 3 台未吊销设备的第 2 盲槽。
