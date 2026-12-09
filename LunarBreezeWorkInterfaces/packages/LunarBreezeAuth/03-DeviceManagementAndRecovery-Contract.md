# `03-DeviceManagementAndRecovery` · 设备吊销与 24 词冷恢复契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Stores/`、`Views/`）
- `Stores/DeviceManagementStore.swift`、`Views/DeviceListView.swift`
- `Stores/ColdRecoveryStore.swift`、`Views/ColdRecoveryInputView.swift`

## Swift 6 公开接口契约
```swift
@MainActor
public protocol DeviceManaging {
    func refreshAuthorizedDevices() async throws -> [DeviceDTO]
    /// 单设备秒级无损吊销：服务端置 revoked_at、断 WS，并触发关联会话推进 epoch + 1。
    func revokeDevice(id: Int64) async throws
}

@MainActor
public protocol ColdKeyRecovering {
    /// 丢机换新：拉取 sys_user.encrypted_key_backup，用 24 词端侧解封并回写 iCloud Keychain。
    func recoverRootKeys(using24Words words: [String]) async throws
}
```
