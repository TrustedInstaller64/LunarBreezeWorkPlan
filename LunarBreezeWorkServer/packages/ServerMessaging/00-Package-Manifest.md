# `ServerMessaging` · Package 清单与边界规范

- **层级**：`S3 · 纯粹单一职责业务领域层`（与其余 11 个 S3 业务包 **0 横向 `import`**）
- **单一职责**：`/ws/im` 加密长连接枢纽、持久单聊/群聊创建与群成员增删（移除成员同事务置位 `im_conversation.rotation_required = TRUE` 脏纪元写屏障）、发信前脏纪元硬拦截（返 `409 LB-EPOCH-DIRTY-409`）、**Sealed Sender 无 `sender_id` 盲发件人落库**、1v1 每设备自生单向发送子链禁撤回控制帧 `OuterBlindFrameKind.sealedSenderChainInit` 与 `blinded_chain_id SMALLINT` 落库广播、`256B`（及合并转发 `1KB/4KB` 粗桶）密文长度门禁、**强验活跃 `im_member` 且禁撤回控制帧的 `32B recall_commitment` 零知识 120s 本人撤回**、消息置顶与已读回执推进、**群组纪元严禁合并原子 CAS（并发返 `409`，成功后自动清零 `rotation_required = FALSE, dirty_since_epoch_ms = NULL`）**、4/8 槽位补齐洗牌（`K_max = 2`）+ `2B` 密钥指示符信封托管、**强量纲 `DurationSeconds`（默认 `86400s`）独立临时无痕聊天连根销毁（支持 `st_nlink > 1` 热备保护安全删除附件）**、以及 `[L4 Enc]` 持久化并支持创始超管硬件主钥签发与轮换 **`DeviceCertificateKeyUsage.systemBotOnly` 受限证书**的审批助手卡片投递。
- **Xcode 新建参数**：`MultiPlatform -> Library` | `Testing System: Swift Testing` | `Where: <WORKSPACE_ROOT>/LunarBreezePackages/Server/` | `Create Git: ❌ 不勾选（由 LunarBreezePackages 单一顶层 Git 统一纳管）`
- **并发与编译设置**：`// swift-tools-version: 6.4` | **保持默认 `nonisolated`（严禁设默认 `MainActor`）** | 开启 `.enableUpcomingFeature("MemberImportVisibility")`
- **直接依赖**：`LunarBreezeCrypto`、`LunarBreezeModels`、`ServerCryptoGateway`、`ServerPersistence`、`ServerBlindPush`、`ServerSFrameMedia`。
- **硬性红线**：严禁向 `im_message` 写入任何明文 `sender_id`、`mentions` 或 `reactions`；严禁对普通持久会话（`DIRECT / GROUP / BOT_APPROVAL`）设置任何自动过期销毁（0% 历史办公记录误删风险）；严禁允许 `DeviceCertificateKeyUsage.systemBotOnly` 机器人进入任何普通 `DIRECT / GROUP / TEMPORARY_*` 会话；严禁服务端合并冲突的群组纪元信封。

## 本包内分模块契约文件
1. `01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md` — 持久会话/群成员管理、脏纪元写屏障、1v1 单向子链控制帧、盲发件人枢纽与零知识撤回契约
2. `02-NoMergeEpochCASAndDisappearingCleaner-Contract.md` — 群纪元禁合并 `409` CAS（清零脏位）、4/8 槽位信封与强量纲 `DurationSeconds` 独立临时无痕聊天连根销毁契约
3. `03-ApprovalBotEnvelopeDelivery-Contract.md` — 审批助手 `[L4 Enc]` `BotKeyPair` 持久化与创始超管 `systemBotOnly` 受限证书签发/轮换投递契约
