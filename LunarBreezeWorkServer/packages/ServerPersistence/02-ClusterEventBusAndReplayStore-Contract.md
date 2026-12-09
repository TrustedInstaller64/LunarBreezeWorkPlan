# `02-ClusterEventBusAndReplayStore` · 集群广播总线、防重放与协同锁契约

## 对应未来源码文件（`Sources/ServerPersistence/ClusterBus/`）
- `ClusterRealtimeEvent.swift` — `lb:im:events` 跨节点广播帧定义（不含任何业务明文）
- `RedisClusterCoordinator.swift` — 生产环境 Redis 7 Pub/Sub、64 位位图会话、在线心跳与 `45s` Wiki 协同锁实现
- `InMemoryStandaloneCoordinator.swift` — `--env standalone` 零外部依赖 Actor 等价实现

## Swift 6 公开接口契约
```swift
public enum ClusterBroadcastSignal: Codable, Sendable, Equatable {
    case blindMessageArrived(conversationID: Int64, slice: EncryptedMessageSlice)
    case blindMessageUpdated(conversationID: Int64, slice: EncryptedMessageSlice)
    case epochRotated(conversationID: Int64, newEpoch: UInt32)
    case readReceiptAdvanced(conversationID: Int64, userID: Int64, lastReadMessageID: Int64)
    case sframeCallSignal(targetUserIDs: [Int64], payload: CallSignalPayload)
    /// 独立临时无痕会话被主动结束或连续闲置 24h 被连根抹除时跨节点广播，驱动全节点在线客户端 < 5ms 无痕清零。
    case temporaryConversationPurged(conversationID: Int64)
    case disconnectDevice(deviceID: Int64, reason: DomainErrorCode)
    case disconnectUser(userID: Int64, reason: DomainErrorCode)
}

public protocol ClusterCoordinating: Sendable {
    func publish(_ signal: ClusterBroadcastSignal) async throws
    func subscribeSignals() -> AsyncStream<ClusterBroadcastSignal>
    func revokeSessionsForDevice(deviceID: Int64) async throws
    func revokeSessionsForUser(userID: Int64) async throws
    func acquireOrRenewWikiHeartbeat(docID: Int64, userID: Int64, ttlSeconds: Int) async throws -> [Int64]
}
```

## 前置条件与安全不变量
- **秒级断连不变量**：`revokeSessionsForDevice` / `revokeSessionsForUser` 必须先原子删除对应 `lb:session:*` 键，再立刻向 `lb:im:events` 推送 `disconnect_*`，保证全集群节点 `< 500ms` 切断旧连接。
- **零明文总线不变量**：Redis 缓存与 Pub/Sub 通道中流转的消息切片仅限 `[L3 E2EE]` 填充密文，缓存的组织/品牌快照统一经 L4 密钥封装。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`lb:session:{sid}` 中的双向会话密钥在退登、吊销或过期清理前先覆写零字节再 `UNLINK`。
- **测试注入边界**：业务包仅依赖 `ClusterCoordinating` 协议，单测直接注入 `InMemoryStandaloneCoordinator` 实现毫秒级无 Redis 并发测试。
