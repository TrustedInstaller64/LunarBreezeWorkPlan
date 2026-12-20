# `ServerSFrameMedia` · Package 清单与边界规范

- **层级**：`S2 · 零元数据隐私推送与实时媒体基础设施层`（吸收 Session WebRTC 隐私中继与 SFrame 盲转发独立成包，`nonisolated` / `actor`）
- **单一职责**：**`SwiftNIO` 原生单二进制双栈（`UDP` 低延迟 + `TLS 1.3 over TCP 443` 防火墙穿透，零第三方 `coturn`/开源 SFU 容器，支持 `--role media-relay` 无状态边缘扩展）** SFrame（RFC 9605）盲转发核、默认锁定 `forcedRandomTwoRelay`（`healthyDistinctNodes >= 2` 无放回双选 2 节点，**`healthyDistinctNodes == 1` 单机评估/单机 Compose/维护期自动平滑回退单节点双栈中继并置 `isSingleNodeRelayFallback = true`**，全程硬剥离一切客户端直连 IP）、以及透明承载端侧 Apple **`AAC-ELD 48kHz 192~320kbps`** 与跨端中途入会动态热重协商至免专利 **`RealtimeVoiceCodecProfile.opus48kFallback510k`** 实时加密语音流。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`。
- **硬性红线**：严禁服务端生成、托管或索要房间 `MediaEpochKey`（`MediaEpochKey` 100% 由参与成员端侧通过后量子会话信封协商）；盲转发层绝不解包 RTP/SFrame 音频载荷。

## 本包内分模块契约文件
1. `01-SFrameBlindRelayAndTurnPool-Contract.md` — 单二进制双栈 SFrame 盲转发、`forcedRandomTwoRelay` 单机自适应回退与免专利编码热重协商契约
