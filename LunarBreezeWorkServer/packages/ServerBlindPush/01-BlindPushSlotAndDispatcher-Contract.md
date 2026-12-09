# `01-BlindPushSlotAndDispatcher` · 档位 A 零内存图谱纪元盲票推送、NSE 自愈与 B+A 预留契约

## 对应未来源码文件（`Sources/ServerBlindPush/`）
- `BlindPushSlotRepository.swift` — 第 11 表 `push_blind_subscription`（双轨 `IM_PEER_TICKET` / `SYSTEM_BOT_DEDICATED`）纯 `SQLKit` 零外键存取与过期擦除器
- `EpochBoundTicketVerifier.swift` — **档位 A 核心防滥用门禁**：核验 `BlindPushTriggerTicketDTO.epochBlindGrantSignature` 匹配会话当前 `current_epoch` 的盲化授权公钥（踢人或设备吊销推进 `epoch` 后旧票立即作废，杜绝前成员恶意空敲钟耗电）
- `PushPayloadSealer.swift` — 使用槽位专属 `32B push_payload_key` 封装 `<= 2.5KB` E2EE 载荷（总 JSON `< 4096B`；独立临时会话强制附加 `ephemeral_desensitized_only = true` 标志）
- `APNsAndFCMBlindDispatcher.swift` — HTTP/2 APNs (`"mutable-content": 1`, 恒定通用 `alert`) 与 FCM High-Priority 盲投递器
- `NSESelfHealingEnvelopeEndpoint.swift` — 供 iOS `NotificationServiceExtension` 在 30s 窗口按 `2B keyIndicator` 拉取最新 4 槽位信封的只读端点
- `HybridEphemeralRouteExtensionPoint.swift` — **长远演进预留协议**（Phase 当前固定返回 `.tierAClientSuppliedTicketsOnly`，为未来大群档位 B + 高管 1v1 档位 A 按需混合预留完整接口）

## Swift 6 公开接口契约
```swift
public enum BlindPushError: Error, Sendable, Equatable {
    case slotNotFoundOrExpired
    case invalidTriggerHMAC
    case staleEpochOrRevokedBlindTicket(ticketEpoch: UInt32, currentEpoch: UInt32)
    case hybridTierReservedNotEnabledYet
    case payloadExceedsPushBudget(byteCount: Int)
    case upstreamGatewayRejected(statusCode: Int)
}

public protocol BlindPushManaging: Sendable {
    var activeRoutingTier: BlindPushRoutingTier { get } // 当前恒为 .tierAClientSuppliedTicketsOnly

    /// 匿名/盲化注册或续期推送槽位（服务端连内存/Redis 都不绑定请求者的 user_id）。
    func registerOrRenewBlindSlot(_ registration: BlindPushSlotRegistrationDTO) async throws(BlindPushError)
    func unregisterBlindSlot(blindSlotID: UUID, hmacAuthToken: Data) async throws(BlindPushError)

    /// 档位 A 轨道一（IM 点对点盲票触发）：强校验 ticket.boundConversationEpoch == currentEpoch 且纪元盲化授权签名有效后推送二次加密载荷。
    func triggerTierAPeerBlindWakeup(
        ticket: BlindPushTriggerTicketDTO,
        conversationID: Int64,
        currentEpoch: UInt32,
        epochBlindVerifyPubkey: Data,
        isTemporarySession: Bool,
        paddedE2EESlice: Data?
    ) async throws(BlindPushError)

    /// 档位 A 轨道二（服务端审批/日程/自动化主动提醒）：推向员工单独注册的 SYSTEM_BOT_DEDICATED 第 2 盲槽。
    func triggerSystemDedicatedBlindSlot(
        systemBlindSlotID: UUID,
        encryptedSystemNotice: Data
    ) async throws(BlindPushError)

    /// 长远演进预留接口（档位 B + A 按需混合路由）：当前默认抛 .hybridTierReservedNotEnabledYet，未来激活后无需改动数据库 Schema。
    func registerEphemeralRouteHintReserved(_ hint: EphemeralBlindRouteHintReservedDTO) async throws(BlindPushError)
}
```

## 前置条件与安全不变量
- **极致零内存图谱不变量（档位 A）**：服务端在 PostgreSQL、Redis 与进程内存中均**不维护 `user_id -> IM_PEER_TICKET blind_slot_id` 映射**；踢出群成员或吊销设备推进 `current_epoch` 的同一时刻，被踢者持有的旧 `BlindPushTriggerTicketDTO` 100% 触发 `.staleEpochOrRevokedBlindTicket` 失效。
- **独立临时会话通知防泄密不变量**：当 `isTemporarySession == true` 时，内层信封显式置位禁止 iOS NSE / Android 将解密正文写入系统通知横幅 `body`（恒展示 `"🔥 收到一条临时会话消息"`）。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：L4 解封出的瞬时 `devicePushToken` 与 `32B push_payload_key` 在构造完 HTTP/2 APNs 帧后立即 `zeroizeNow()`。
- **测试注入边界**：单测验证 ① 会话 `epoch` 从 `1` 升至 `2` 后，持 `epoch = 1` 旧盲票触发推送 100% 抛 `.staleEpochOrRevokedBlindTicket`；② 外层 JSON 零用户名、零正文；③ 调用预留 B+A 接口精准返回 `.hybridTierReservedNotEnabledYet`。
