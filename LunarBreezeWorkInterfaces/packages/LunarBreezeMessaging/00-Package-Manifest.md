# `LunarBreezeMessaging` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 业务包 **0 横向 `import`**，**0 跨网 `Codable` 定义**）
- **单一职责**：全类型 Sealed Sender 盲发件人 E2EE 会话（`DIRECT` / `GROUP` / `BOT_APPROVAL` 及强量纲 `DurationSeconds` 独立临时无痕会话 `TEMPORARY_DIRECT` / `TEMPORARY_GROUP`）、`rotation_required` 脏纪元写屏障自动旋转与 `ColdBackupHybridPublicKey` 单向 CAS 冷备追加、1v1 每设备自生单向发送链（`SEALED_SENDER_CHAIN_INIT` 禁撤回帧 + `2B blindedChainID` 子链棘轮）、分层安全渲染（临时会话 `< 0.5ms` `RasterizeAndZeroizeTextView` 即焚 vs 持久会话无 `String` 堆 `SecureCoreTextSurfaceView`）、全字段内层签名、免步进表态键、账号级种子确定性 `recallPreimage` 零知识撤回、`imObjectProofHMAC` 零查归属换取 `300s` `X-LB-Capability`、`SYSTEM_BOT_ONLY` 受限证书会话隔离、成员 `identityGeneration` 身份重置黄牌告警、以及 SFrame 强制双中继与跨端免专利 `.opus48kFallback510k` 动态热重协商语音通话。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | `platforms: [.macOS(.v27), .iOS(.v27)]` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`（0 横向 L3 依赖；全部跨网 `Codable` DTO 100% 引用自 `nonisolated` L0 `LunarBreezeModels`）

## 本包内分模块契约文件
1. `01-ConversationAndEpoch-Contract.md` — 脏纪元屏障、单向 CAS 冷备、1v1 设备自生单向发送链与强量纲临时聊天
2. `02-TimelineAndActions-Contract.md` — 全字段内层签名、免步进表态、确定性撤回、会话分层渲染与 `objectProofHMAC` 附件能力换票
3. `03-VoiceApprovalAndLiveCall-Contract.md` — `SYSTEM_BOT_ONLY` 证书隔离、身份重置黄牌、离线语音转写与 SFrame 免专利动态重协商通话
