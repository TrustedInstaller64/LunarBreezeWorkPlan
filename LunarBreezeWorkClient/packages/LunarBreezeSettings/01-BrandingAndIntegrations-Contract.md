# `01-BrandingAndIntegrations` · 企业换标、外部插槽与 CLI 安装契约

## 对应未来源码文件（`Sources/LunarBreezeSettings/Public/`、`Stores/`、`Views/`）
- `Public/SettingsModule.swift` — 实现 `FeatureModuleContract`（`.settings`）
- `Stores/BrandConfigStore.swift`、`Views/BrandSettingsView.swift`
- `Stores/IntegrationsStore.swift`、`Views/IntegrationsSettingsView.swift`
- `Views/TerminalCompanionInstallView.swift`（macOS 一键软链 `lbw` 至 `/usr/local/bin/lbw` 或 `~/.local/bin/lbw`）

## Swift 6 公开接口契约
```swift
public struct IntegrationSlotsDTO: Codable, Sendable, Equatable {
    public var onlyOfficeEnabled: Bool
    public var onlyOfficeURL: String
    public var approvalWebhookURL: String
    public var maskedWebhookSecret: String // 读取时恒脱敏为 "******"
    public var smtpHost: String
    public var smtpPort: Int
    public var attendanceFenceMode: AttendanceFenceMode
    /// 企业全局是否允许成员发起对标 GPT/Gemini 的独立临时无痕聊天（普通持久聊天恒不启用阅后即焚）。
    public var temporaryChatAllowed: Bool
    /// 独立临时聊天连续无活动自动连根销毁阈值（默认 24 小时）。
    public var temporaryChatIdleTimeoutHours: Int
}

@MainActor
public protocol BrandAndIntegrationConfiguring {
    func updateBrand(_ config: BrandSettingsDTO) async throws -> BrandSettingsDTO
    func updateIntegrations(_ slots: IntegrationSlotsDTO, updatedSecrets: [String: String]) async throws
    func sendTestSMTPMail(to recipient: String) async throws
}
```
