# `03-DeviceManagementAndRecovery` · `<= 8` 台设备吊销、双因子重绑与黄牌重置契约

## 对应未来源码文件（`Sources/LunarBreezeAuth/Stores/`、`Views/`）
- `Public/DeviceRecoveryError.swift` — 设备配额、单向冷备 CAS 与双因子恢复错误枚举
- `Stores/DeviceManagementStore.swift` — 已授权设备列表、根签名核验（`<= 8` 台配额监控）与单设备秒级吊销状态机
- `Views/DeviceListView.swift` — 活跃设备清单、平台徽章与吊销确认视图
- `Stores/ColdRecoveryStore.swift` — 「管理员 `15min` 一次性恢复码 + 24 词主钥挑战签名」双因子重绑 Passkey 与无 24 词黄牌重置状态机
- `Views/ColdRecoveryInputView.swift` — 一次性恢复码 + 24 词输入核验及无助记词强制重置风险确认向导

## Swift 6 公开接口契约
```swift
public enum DeviceRecoveryError: Error, Sendable, Equatable {
    case activeDeviceQuotaExceeded(limit: Int) // 硬上限 limit = 8 (K_max = 2)
    case invalidMnemonicChecksum
    case expiredOrInvalidAdminRecoveryCode
    case coldBackupVersionConflict             // key_backup_version 乐观锁冲突
    case explicitYellowBannerConsentRequired
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

@MainActor
public protocol DeviceManaging {
    /// 单用户活跃未吊销设备硬上限锁死为 8 台（对应 4/8 洗牌槽位 K_max = 2）。
    static var maxActiveDevicesPerUser: Int { get } // 恒等于 8

    /// 拉取名下设备列表并在端侧强校验每台设备的 masterSignature（剔除任何未授权或 keyUsage == .systemBotOnly 异常项）。
    func refreshAuthorizedDevices() async throws(DeviceRecoveryError) -> [DeviceDTO]

    /// 单设备秒级无损吊销：服务端置位 revoked_at、清空第 2 盲槽 system_blind_slot_envelope、断开 WS，
    /// 并自动将关联群聊与云盘空间置位 rotation_required = true 持久化脏纪元写屏障。
    func revokeDevice(id: Int64) async throws(DeviceRecoveryError)
}

@MainActor
public protocol ColdKeyRecovering {
    /// 日常入新群或轮换云盘 SpaceEpochKey 时，使用钥匙串只加密公钥 ColdBackupHybridPublicKey 单向封装新纪元帧，
    /// 凭 expectedKeyBackupVersion 乐观锁 CAS 静默追加（遇 409 自动拉取增量帧头去重合并重试，全程无需 24 词）。
    func appendColdBackupFrameCAS(
        _ request: ColdBackupAppendCASRequestDTO
    ) async throws(DeviceRecoveryError) -> Int

    /// 全丢机恢复第 1 步（POST /api/auth/recovery/init-challenge）：
    /// 经轨道一 0-RTT 提交 username 与锁页借用的管理员 15min 一次性恢复码，获取绑定挑战 ID、主钥签名转录与新 Passkey 注册选项。
    func initColdRecoveryChallenge(
        username: String,
        recoveryCode: borrowing SecureBuffer,
        serverBaseURL: URL
    ) async throws(DeviceRecoveryError) -> ColdRecoveryChallengeInfo

    /// 全丢机有 24 词恢复第 2 步（「管理员 15min 一次性恢复码 + 24 词 MasterSigningPrivateKey 挑战签名」双因子重绑新 Passkey）：
    /// ① 衔接 `initColdRecoveryChallenge` 返回的挑战；② 在锁页内存读取 `words24UTF8`（UTF-8 空格分隔 24 词）派生 MasterSigningPrivateKey 签名挑战并校验 request；
    /// ③ 提交 rebind-passkey 重绑新 Passkey 与新主设备（消费服务端回包 IssuedSessionBootstrapDTO 自举轨道二会话），拉取并解封 encrypted_key_backup 全量冷备帧回写同步钥匙串；
    /// ④ 返回前在锁页作用域立即清零临时派生密钥与 ColdBackupPriv（identityGeneration 保持不变，历史密文 100% 无损恢复）。
    func rebindPasskeyWithDualFactor(
        words24UTF8: borrowing SecureBuffer,
        request: ColdRecoveryRebindRequestDTO
    ) async throws(DeviceRecoveryError)

    /// 全丢机且无 24 词强制身份重置（POST /api/auth/recovery/force-reset-identity）：
    /// 提交 L0 ColdRecoveryForceResetRequestDTO（携带 init-challenge 签发的 challengeID、管理员 15min 一次性恢复码及全新根身份公钥组），吊销全部旧设备与旧 Passkey、使服务端 UserDTO.identityGeneration 递增 +1 并触发全群身份变更黄牌告警；返回全新一代 24 词待抄写确认。
    func forceResetIdentityWithYellowBanner(
        _ request: ColdRecoveryForceResetRequestDTO,
        userAcknowledgedHistoryLossAndBanner: Bool
    ) async throws(DeviceRecoveryError) -> [String]
}
```

## 前置条件与安全不变量
- **`<= 8` 台活跃设备硬配额不变量**：同一用户下 `DeviceDTO.isActive == true` 的设备数恒 `<= 8`（`EncryptedKeyIndicatorCodec.maxActiveDevicesPerUser == 8`，`K_max = 2`）；达到 8 台时必须先调用 `revokeDevice(id:)` 吊销旧设备方可配对新设备（服务端与客户端双重拦截 `LB-DEV-422`）。
- **双因子互锁防单点夺号不变量**：`rebindPasskeyWithDualFactor` 同时要求服务端签发的 `15min` 一次性管理员恢复码（防外部泄露助记词离线撞库夺号）与 24 词派生的 `MasterSigningPrivateKey` 挑战签名（防恶意管理员单独签发恢复码接管员工 E2EE 历史密钥），缺一不可。
- **身份世代递增黄牌不变量**：凡调用 `forceResetIdentityWithYellowBanner`，`userAcknowledgedHistoryLossAndBanner` 必须为 `true`，且重置后 `UserDTO.identityGeneration` 必严格单调递增 `+1`，历史 E2EE 密文不可逆放弃。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`initColdRecoveryChallenge` 的 `recoveryCode` 与 `rebindPasskeyWithDualFactor` 的 `words24UTF8` 均以 `borrowing SecureBuffer` 传入（全程零明文 `[String]` 堆驻留）；调用方在签发或解封完历史冷备包并将密钥导入受保护存储后立即对对应 `SecureBuffer` 调用 `zeroizeNow()`，同时方法内 `defer` 擦除 `MasterSigningPrivateKey` 临时派生页、`ColdBackupPriv` 及 `adminOneTimeRecoveryCode` 传输输入缓冲。
- **离线单元测试注入边界**：注入模拟第 9 台设备的 `DeviceDTO` 夹具、过期恢复码响应与并发 `409` 冷备版本号冲突的 `EncryptedTransporting` Mock，断言 ① 超 8 台配额精准抛出 `.activeDeviceQuotaExceeded(limit: 8)`；② 仅持恢复码无合法 24 词主钥签名 100% 拒绝重绑；③ 双端并发 `appendColdBackupFrameCAS` 遇 `409` 可无损去重合并收敛至最新 `keyBackupVersion`。
