# `01-BrandingAndIntegrations` · 企业换标、零明文堆插槽配置与 CLI 安装契约

## 对应未来源码文件（`Sources/LunarBreezeSettings/Public/`、`Stores/`、`Views/`）
- `Public/SettingsModule.swift` — 实现 `FeatureModuleContract`（`.settings`）与依赖装配入口
- `Public/SettingsConfigError.swift` — 企业换标、插槽密钥校验、SMTP 防注入与 CLI 引导安装错误枚举
- `Stores/BrandConfigStore.swift`、`Views/BrandSettingsView.swift` — 企业品牌视觉与 6 套 `OpticalAccentPreset` 换标状态机与视图
- `Stores/IntegrationsStore.swift`、`Views/IntegrationsSettingsView.swift` — 外部服务插槽（引用 L0 `IntegrationSlotsDTO`）与锁页 `SecureKeyedBufferBatch<String>` 密钥提交通道
- `Views/TerminalCompanionInstallView.swift` — `#if os(macOS)` 企业直发 `3B` 非沙盒 `Hardened Runtime` 受控引导授权安装或免提权写入 `~/.local/bin/lbw` 向导

## Swift 6 公开接口契约
```swift
public enum SettingsConfigError: Error, Sendable, Equatable {
    case insufficientPermission(RBACPermission) // 需 brand:manage 或 ADMIN
    case smtpHeaderInjectionBlocked             // 检出 \r, \n 或 \0 控制字符
    case invalidTemporaryChatTimeout(DurationSeconds)
    case cliHelperSignatureVerificationFailed
    case cliCompanionInstallFailed(detail: String)
    case cryptoFailure(CryptoError)
    case networkFailure(NetworkError)
}

/// macOS 企业直发 3B（非沙盒 Hardened Runtime + Developer ID 公证）下同核终端伴侣 lbw 的受控安装路径策略。
public enum TerminalCompanionInstallTarget: Sendable, Equatable {
    /// 免提权用户级安装：校验主包 Contents/Helpers/lbw 同 Team ID (<APPLE_TEAM_ID>) 公证签名后原子建立或更新 ~/.local/bin/lbw。
    case userLocalBin
    /// 企业直发 3B 受控引导授权安装：经 macOS 系统管理员授权引导将同核公证签名的 lbw 软链注册至 /usr/local/bin/lbw。
    case enterpriseGuidedUsrLocalBin
}

@MainActor
public protocol BrandAndIntegrationConfiguring {
    func updateBrand(_ config: BrandSettingsDTO) async throws(SettingsConfigError) -> BrandSettingsDTO

    /// 更新外部集成插槽（直接引用 L0 LunarBreezeModels.IntegrationSlotsDTO，采用强量纲 DurationSeconds，本包零重复定义）：
    /// 待更新的 Webhook Secret / SMTP 密码全程封装于 ~Copyable 线性批容器 SecureKeyedBufferBatch<String> 中以 borrowing 传递，
    /// 彻底消灭旧版 [String: String] 字典在普通 ARC 堆上残留不可控明文副本的安全隐患。
    func updateIntegrations(
        _ slots: IntegrationSlotsDTO,
        updatedSecrets: borrowing SecureKeyedBufferBatch<String>
    ) async throws(SettingsConfigError)

    /// 发送测试邮件验证 IP 直连 SMTP 通道：收件人地址以 borrowing SecureBuffer 传入，前置强拦截 \r / \n / \0 防邮件头注入。
    func sendTestSMTPMail(
        to recipientEmail: borrowing SecureBuffer
    ) async throws(SettingsConfigError)

    #if os(macOS)
    /// 安装同核签名终端伴侣 lbw（支持写入 ~/.local/bin/lbw 或企业直发 3B 受控引导授权安装至 /usr/local/bin/lbw）。
    func installTerminalCompanion(
        target: TerminalCompanionInstallTarget
    ) async throws(SettingsConfigError) -> URL
    #endif
}
```

## 前置条件与安全不变量
- **零跨网 DTO 私定与强量纲超时不变量**：`BrandSettingsDTO`、`OpticalAccentPreset` 与 `IntegrationSlotsDTO` 100% 引用自 `nonisolated` L0 `LunarBreezeModels`；临时聊天超时统一使用 `IntegrationSlotsDTO.temporaryChatIdleTimeout: DurationSeconds`（默认 `86_400s`），`onlyOfficeEnabled / onlyOfficeURL` 仅作为 `[Reserved Option · 保留备选方案]` 兼容字段静态透传、不触发任何执行逻辑。
- **零 `String` 密钥字典与防 SMTP 头注入不变量**：严禁在任何 Store 属性或入参中使用 `[String: String]` 承载插槽密钥；`sendTestSMTPMail` 必须在 `withUnsafeReadableBytes` 中扫描 `0x0D (\r)`、`0x0A (\n)` 与 `0x00 (\0)`，命中任一字节立即抛出 `.smtpHeaderInjectionBlocked` 阻断出站。
- **同核签名校验不变量**：`#if os(macOS)` 执行 `installTerminalCompanion` 前，必须通过 `SecStaticCodeCheckValidity` 验证内嵌 `lbw` 二进制具备同 `DEVELOPMENT_TEAM = <APPLE_TEAM_ID>` 与 `Hardened Runtime` 有效签名，失配立即抛 `.cliHelperSignatureVerificationFailed`。

## 零明文清零责任与可测试注入点
- **Zeroize 时机**：`updatedSecrets: borrowing SecureKeyedBufferBatch<String>` 与 `recipientEmail: borrowing SecureBuffer` 在序列化进轨道二 AEAD 请求帧的瞬间即由调用方栈帧 `defer { batch.zeroizeAll() }` 擦除，全程 `0` Swift `String` 堆分配。
- **离线单元测试注入边界**：注入 `EncryptedTransporting` Mock 与临时目录文件系统闭包，断言 ① 含 `\r\nBcc:` 的恶意邮箱字节流 100% 在本地被 `.smtpHeaderInjectionBlocked` 拦截且 `0` 网络发包；② `updateIntegrations` 序列化后调用 `zeroizeAll()` 物理槽位全归零；③ `.userLocalBin` 策略在隔离临时 HOME 目录精准创建指向公证 Helper 的符号链接。
