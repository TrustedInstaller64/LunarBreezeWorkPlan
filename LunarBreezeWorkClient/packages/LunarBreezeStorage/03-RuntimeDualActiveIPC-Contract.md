# `03-RuntimeDualActiveIPC` · GUI 与 `lbw` CLI 双活零锁冲突及接管纪元轮换契约

## 对应未来源码文件（`Sources/LunarBreezeStorage/IPCAndExport/`）
- `RuntimeCoordinating.swift` — 双活附着模式枚举、接管事件与协调协议
- `EngineRuntimeCoordinator.swift` — macOS App Group（`group.<ORG_IDENTIFIER>.LunarBreezeWork/runtime/engine.sock`）与 Linux `$XDG_RUNTIME_DIR/lunarbreeze/engine.sock`（`tmpfs` `0o600`）单写锁仲裁与 `< 300ms` 故障转移控制器
- `UnixSocketIPCChannel.swift` — 同 UID 校验（`LOCAL_PEERCRED` / `SO_PEERCRED`）的本地二进制/JSON-RPC over UDS 传输通道

## Swift 6 公开接口契约
```swift
public enum RuntimeAttachmentMode: Sendable, Equatable {
    /// 模式 A（GUI 未运行或已退出）：当前进程独立持有本地密文数据库写锁与网络长连接，绑定全新 16B connEpochNonce。
    case standaloneDirect(connEpochNonce16B: Data)
    /// 模式 B（GUI 运行中）：lbw CLI 经 UDS 零延迟附着至单实例宿主，杜绝 SQLite BUSY 写锁冲突。
    case attachedToHost(socketPath: String, hostPID: Int32)
}

public enum DualActiveIPCEvent: Sendable, Equatable {
    case hostDisconnecting
    /// 宿主退出后附着态 lbw CLI 在 < 300ms 内完成接管升级为模式 A，并已完成网络层全新 16B connEpochNonce 轮换。
    case promotedToStandaloneDirect(newConnEpochNonce16B: Data)
    /// 独立临时聊天结束或闲置 24h 连根销毁时，宿主实时通知附着态 lbw CLI 擦除当前终端临时会话上下文与 ANSI 滚屏缓冲。
    case temporaryConversationPurged(conversationID: Int64)
}

public protocol EngineRuntimeCoordinating: Sendable {
    /// 申请运行模式：若直接取得模式 A 或后续宿主断连在 < 300ms 内平滑接管为模式 A，
    /// 必须自动回调 rotateConnectionEpochNonce 生成全新 16B connEpochNonce，防止轨道二序号回退触发服务端 403 防重放死锁。
    func acquireRuntimeMode(
        preferHostRole: Bool,
        rotateConnectionEpochNonce: @escaping @Sendable () async -> Data
    ) async throws(StorageError) -> RuntimeAttachmentMode

    func observeIPCEvents() -> AsyncStream<DualActiveIPCEvent>
    func broadcastTemporaryConversationPurged(conversationID: Int64) async
    func releaseLockGracefully() async
}
```

## 前置条件与安全不变量
- **单写锁与 `< 300ms` 接管轮换 `connEpochNonce` 不变量**：任何时刻同一台设备对同一 `<tenantHash>_<userId>` 密文库仅允许 **1 个进程**处于 `.standaloneDirect` 写锁态；当 GUI 宿主退出或崩溃释放 `flock` 时，附着态 `lbw` CLI 在 `< 300ms` 内抢锁升级为模式 A，且在发出首个 REST/WS 包前**必先触发 `rotateConnectionEpochNonce()` 轮换全新 `16B connEpochNonce`**（确保服务端 `2048` 滑窗开启独立新连接纪元，零 `403` 序号冲突）。
- **同 UID 对等进程鉴权不变量**：`UnixSocketIPCChannel` 在 `accept` 时强制通过 Darwin `LOCAL_PEERCRED` / Linux `SO_PEERCRED` 核验连接方 `uid == geteuid()` 且套接字父目录权限严格锁定为 `0o700`（套接字文件 `0o600`），跨用户连接立即断开。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：通过 UDS 传输的本地 IPC 帧缓冲在消息派发完毕后立即原地清零；收到 `.temporaryConversationPurged` 或宿主广播锁屏零化时，附着态 CLI 立即清空本地内存缓冲与终端行缓存。
- **离线单元测试注入边界**：`RuntimeDualActiveIPCTests` 在临时目录创建隔离 `.sock` 与锁文件，模拟宿主进程与伴侣 CLI 并发启动、宿主突然关闭触发故障转移，断言 CLI 在 `< 300ms` 内收到 `.promotedToStandaloneDirect` 且新 `newConnEpochNonce16B`（`count == 16`）与旧宿主纪元绝不相同。
