# `ServerMessaging` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：`/ws/im` 加密长连接枢纽、**Sealed Sender 无 `sender_id` 盲发件人落库**、`256B`（及合并转发 `1KB/4KB` 粗桶）密文长度门禁、`32B recall_commitment` 零知识 120s 本人撤回、**群组纪元严禁合并原子 CAS（并发返 `409`）**、4 槽位补齐洗牌 + `2B` 密钥指示符信封托管、**对标 ChatGPT / Gemini 的独立临时无痕聊天（`TEMPORARY_DIRECT / TEMPORARY_GROUP`，普通持久会话 100% 不启用阅后即焚，主动结束或闲置 `24h` 整会话连根覆写物理删除）**、以及内置审批助手 `BotKeyPair` E2EE 卡片投递。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ✅ 必须勾选`
- **并发与编译设置**：`// swift-tools-version: 6.4` | 默认 `nonisolated` | 开启 `MemberImportVisibility`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerBlindPush`、`ServerSFrameMedia`。
- **硬性红线**：严禁向 `im_message` 写入任何明文 `sender_id`、`mentions` 或 `reactions`；严禁对普通持久会话（`DIRECT / GROUP / BOT_APPROVAL`）设置任何自动过期销毁（0% 历史办公记录误删风险）；严禁服务端合并冲突的群组纪元信封。

## 本包内分模块契约文件
1. `01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md` — 盲发件人 WebSocket 枢纽、`256B` 桶门禁与零知识撤回契约
2. `02-NoMergeEpochCASAndDisappearingCleaner-Contract.md` — 群纪元禁合并 `409` CAS、4 槽位信封与独立临时无痕会话连根销毁契约
3. `03-ApprovalBotEnvelopeDelivery-Contract.md` — 审批助手机器人 `BotKeyPair` 4 槽位加密投递契约
