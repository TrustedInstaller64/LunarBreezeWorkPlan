# `LunarBreezeMessaging` · Package 清单与边界规范

- **层级**：`L3 · 单一职责业务功能层`（与其余 11 个 L3 包 **0 横向 `import`**）
- **单一职责**：全类型 E2EE 会话（`DIRECT` 单聊 / `GROUP` 群聊 / `BOT_APPROVAL` 审批助手）、`1.65KB` 后量子 `im_conversation_key_envelope` 纪元分发与轮换、密文切片时间线、**光栅化即焚气泡**、默认展开本地转写语音气泡、互动审批直审卡片、文件显式确认下载与 WebRTC SFrame 实时多人语音通话面板。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Client/` | `Create Git: ✅ 必须勾选（一包一独立 Git，物理零嵌套）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **开启 `.defaultIsolation(MainActor.self)`** | 开启 `MemberImportVisibility`
- **直接本地依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`LunarBreezeStorage`、`LunarBreezeNetworking`、`LunarBreezeMediaVoice`、`LunarBreezeDesignSystem`

## 本包内分模块契约文件
1. `01-ConversationAndEpoch-Contract.md` — 会话管理与后量子纪元密钥轮换
2. `02-TimelineAndActions-Contract.md` — 密文切片流、光栅化即焚与消息协同动作
3. `03-VoiceApprovalAndLiveCall-Contract.md` — 语音转写气泡、审批卡片与 SFrame 通话
