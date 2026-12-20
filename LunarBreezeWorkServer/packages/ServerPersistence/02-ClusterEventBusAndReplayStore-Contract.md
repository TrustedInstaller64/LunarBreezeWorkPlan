# `02-ClusterEventBusAndReplayStore` · 独立 0-RTT 去重池、`2048` 位滑窗、盲槽 `3s` 冷却与集群广播契约

## 对应未来源码文件（`Sources/ServerPersistence/ClusterBus/`）
- `ClusterRealtimeEvent.swift` — `lb:im:events` 跨节点零明文广播信号定义（含脏纪元旋转屏障与临时会话无痕清零广播）
- `IsolatedZeroRTTDedupStore.swift` — 与主会话 Redis DB / 内存池物理配额隔离的 0-RTT `reqId` 去重池（`lb:pq0rtt:replay:{reqId}`）
- `SlidingWindowAndCooldownStore.swift` — `(sid, connEpochNonce, streamKind)` **`2048` 位滑动防重放位图**（`lb:seqwin:{sid}:{connNonce}:{kind}`）与档位 A **盲槽 `3s` 合并唤醒冷却原子锁**（`lb:push:cooldown:{blindSlotId}`）
- `RedisClusterCoordinator.swift` — 生产环境 Redis 7 Pub/Sub、Lua 原子滑窗位图、在线心跳与 `45s` Wiki 协同锁（含显式 `HDEL` 释放）实现
- `InMemoryStandaloneCoordinator.swift` — `--env standalone` 零外部依赖 Actor 等价实现

## Swift 6 公开接口契约
```swift
public enum ClusterBroadcastSignal: Codable, Sendable, Equatable {
    case blindMessageArrived(conversationID: Int64, slice: EncryptedMessageSlice)
    case blindMessageUpdated(conversationID: Int64, slice: EncryptedMessageSlice)
    case conversationEpochRotationRequired(conversationID: Int64)
    case epochRotated(conversationID: Int64, newEpoch: UInt32)
    case driveSpaceEpochRotationRequired(spaceType: DriveSpaceType, deptID: Int64)
    case readReceiptAdvanced(conversationID: Int64, userID: Int64, lastReadMessageID: Int64)
    case sframeCallSignal(targetUserIDs: [Int64], payload: CallSignalPayload)
    /// 独立临时无痕会话被主动结束或连续闲置满 DurationSeconds(86400) 被连根抹除时广播，驱动全节点在线端 < 5ms 无痕清零。
    case temporaryConversationPurged(conversationID: Int64)
    case disconnectDevice(deviceID: Int64, reason: DomainErrorCode)
    case disconnectUser(userID: Int64, reason: DomainErrorCode)
}

/// 防重放独立去重池、2048 位多流滑窗与盲槽 3s 冷却原子状态存储协议。
public protocol ClusterReplayAndCooldownStoring: Sendable {
    /// 独立隔离 0-RTT 去重池（SET lb:pq0rtt:replay:{reqId} 1 NX EX 120）：独立固定内存配额上限，绝不驱逐主会话 lb:session:* 键。
    func claimIsolatedZeroRTTNonce(
        reqID: String,
        ttlSeconds: Int
    ) async throws(PersistenceError) -> Bool

    /// 按 (sessionID, connEpochNonce 16B, streamKind) 原子校验并推进 2048 位滑动防重放位图（Lua 单脚本完成高低水位推进与置位）。
    func checkAndAdvanceSlidingWindow2048(
        sessionID: String,
        connEpochNonce: Data,
        streamKind: L2StreamKind,
        sequence: UInt64
    ) async throws(PersistenceError) -> Bool

    /// 档位 A 单盲槽 3s 合并唤醒冷却原子锁（SET lb:push:cooldown:{blindSlotId} 1 NX PX 3000）：返回 true 表示获准发推送，false 表示处于冷却期静默合并。
    func tryAcquireBlindPushCooldown(
        blindSlotID: UUID,
        cooldownMilliseconds: Int
    ) async throws(PersistenceError) -> Bool
}

public protocol ClusterCoordinating: Sendable {
    func publish(_ signal: ClusterBroadcastSignal) async throws(PersistenceError)
    func subscribeSignals() -> AsyncStream<ClusterBroadcastSignal>
    func revokeSessionsForDevice(deviceID: Int64) async throws(PersistenceError)
    func revokeSessionsForUser(userID: Int64) async throws(PersistenceError)
    func acquireOrRenewWikiHeartbeat(docID: Int64, userID: Int64, ttlSeconds: Int) async throws(PersistenceError) -> [Int64]
    func releaseWikiHeartbeatImmediately(docID: Int64, userID: Int64) async throws(PersistenceError)
}
```

## 前置条件与安全不变量
- **0-RTT 去重池物理/配额隔离不变量**：生产模式将 `lb:pq0rtt:replay:*` 挂载至独立设置 `maxmemory-policy volatile-ttl` 的专用 Redis 逻辑库/实例（单机模式采用独立固定容量 `65_536` 环形 TTL 池），确保攻击者伪造百万个匿名 0-RTT 包时 **0% 驱逐已登录员工的 `lb:session:{sid}` 会话与 `2048` 位滑窗位图**。
- **秒级断连与零明文总线不变量**：`revokeSessionsForDevice` / `revokeSessionsForUser` 先将对应 `lb:session:*` 双向密钥槽覆写零字节再 `UNLINK`（同步清理关联 `lb:seqwin:*`），随后立即向 `lb:im:events` 广播 `disconnectDevice / disconnectUser`，保证全集群节点 `< 500ms` 切断旧连接；Pub/Sub 总线全程 0 业务明文。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`lb:session:{sid}` 中的双向会话密钥在退登、设备吊销、账号停用或 TTL 到期回收前必须先执行原地零字节覆写再删除键。
- **测试注入边界**：单测直接注入 `InMemoryStandaloneCoordinator`，离线验证 ① 灌入 100,000 个 0-RTT 随机 `reqID` 满额淘汰时活跃会话 `sessionID` 100% 存活；② `2048` 位位图边界（`maxSeq`、`maxSeq - 2047` 放行，`maxSeq - 2048` 与重复序号拦截）；③ 同一 `blindSlotID` 在 `3000ms` 内并发请求 50 次 `tryAcquireBlindPushCooldown` 仅第 1 次返回 `true`。
