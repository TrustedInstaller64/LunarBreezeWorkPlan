# 01 · 客户端 ↔ 服务端跨网通信协议与 REST / WebSocket 接口总契约

> **定位**：连接 `LunarBreezeWorkClient`（7 端客户端）与 `LunarBreezeWorkServer`（Swift 6.4 + `Hummingbird 2` + `SQLKit` 服务端）的线级（Wire-Level）通信契约总表。

---

## 1. L2 三轨线级帧协议契约

| 轨道 | 请求头标识 `X-LB-Env` | 适用端点 | 载荷二进制 / JSON 结构与 `AAD` 绑定 |
| :--- | :--- | :--- | :--- |
| **轨道一 · 匿名 0-RTT** | `v1; mode=pq0rtt; skid=<keyVer>` | `/api/brand/public`<br>`/api/auth/invite/*`<br>`/api/auth/passkey/*`<br>`/api/auth/pairing/init`<br>`/api/push/blind-slots/*`<br>`/api/admin/vault/unseal`<br>`/api/bitables/public/*` | `{ reqId, ts, encX25519(32B), encMLKEM(1568B), salt(32B), clientReplyPub(1600B), nonce(12B), ct, tag(16B) }`<br>`AAD = v1|pq0rtt|skid|Method|Path|reqId|ts`（`±60s` + Redis `reqId` 去重） |
| **轨道二 · 会话 AEAD** | `v1; mode=session; sid=<sid>` | 全部已登录 JSON `/api/*` 与 `/ws/im` WebSocket 帧 | `{ seq(UInt64), ts(Int64), salt(32B), nonce(12B), ct, tag(16B) }`<br>`AAD = v1|sid|Method|Path|seq|ts`（Redis 64 位滑动窗口防重放） |
| **轨道三 · `.lbvault` 流帧** | `v1; mode=vault-stream; sid=<sid>`<br>*(IM 附件与 `PERSONAL` 个人盘强制切换无 `sid` 盲签头 `X-LB-Blind-Pubkey / Ts / Sig`)* | `/api/drive/chunks/*`<br>`/api/drive/files/{id}/download`<br>`/api/drive/share/{token}/download` | 原始 `AsyncSequence<ByteBuffer>` 流（无 Base64，仅写本地加密 POSIX 卷）：首片带 `39B "LBVE"` 头 + `EncryptedFileMeta`（白名单源文件含分块 `zstd` 标志）；每块 `DeterministicNonce + <=4MB Ciphertext + 16B Tag` |

---

## 2. 服务端 15 大 REST 路由域（含档位 A 盲推、双锚点 Unseal 与独立临时聊天）与 `/ws/im` 契约清单

| 业务域 | 核心路由前缀 | 关键端点与安全/零元数据契约 |
| :--- | :--- | :--- |
| **健康、内网监控与公共品牌** | `/api/health`, `/metrics`, `/api/brand/public` | `/api/health` 存活探针；`/metrics` 仅允许 `127.0.0.1 / 172.29.0.0/24` 内网抓取零 PII 聚合指标；0-RTT 获取换标配置 |
| **L4 主密钥 Shamir 熔断解锁** | `/api/admin/vault/unseal` | 当生产双机硬件锚点（本机 TPM 2.0 四层 PCR + 机房内网盲哨兵）任一缺失熔断为 `SEALED` 时，超管经 0-RTT 推入 Shamir `2-of-3` 分片手动 `Unseal & Re-seal` |
| **受控激活与 Passkey** | `/api/auth/invite/*`, `/api/auth/passkey/*` | 校验一次性邀请码、WebAuthn 注册/登录 Challenge 与验签、上传 `encrypted_key_backup`（`Argon2id` 24 词冷备） |
| **扫码配对与设备管理** | `/api/auth/pairing/*`, `/api/auth/devices/*` | 子设备 `120s` 配对码与规范化转录绑定（双端 `Argon2id` 7-Emoji SAS 视觉核验）、主设备交叉签名批准与移交 `EpochKey`、单设备秒级吊销 |
| **档位 A 盲槽加密推送** | `/api/push/blind-slots/*` | 0-RTT 注册双轨盲槽（`IM_PEER_TICKET` + `SYSTEM_BOT_DEDICATED`，预留 B+A 混合接口）；iOS NSE 30s 窗口按 `2B keyIndicator` 拉取最新 4 槽位信封自愈 |
| **组织架构与 RBAC** | `/api/org/depts`, `/api/org/users`, `/api/org/roles` | 部门树 CRUD、花名册与 CSV 导入、签发邀请码、`RBACPolicyEvaluator` 防提权角色矩阵 |
| **工作台、公告与信箱** | `/api/workspace/*`, `/api/notices/*`, `/api/todos/*` | 四合一聚合态势、企业置顶公告与已读回写、站内通知信箱已读、个人待办 CRUD |
| **盲发件人 IM 与独立临时聊天** | `/api/im/*`, `/api/im/temporary/*`, `WSS /ws/im` | 持久单聊/群聊创建、**独立临时无痕会话创建与一键连根结束销毁（`DELETE /api/im/temporary/{id}`，闲置 `24h` 自动连根擦除）**、群纪元禁合并 CAS（`409`）、4 槽位洗牌信封、Sealed Sender 无 `sender_id` 落库、`recallPreimage` 零知识撤回、锁页 `zstd` 合并转发（仅持久会话）、**全站默认强制 `forcedRandomTwoRelay` `AAC-ELD 320kbps` 单二进制双栈通话信令** |
| **智能审批引擎** | `/api/approvals/*` | 模板设计（`approval:template`）、`preview-flow` 动态路由预览、发起/同意/批量同意/驳回（终止或 `PREVIOUS`）/前后加签/转交/撤回/催办、委托代理、统计与导出（`approval:export`） |
| **多维表格引擎** | `/api/bitables/*` | 应用与表 CRUD、14 字段与 6 视图持久化、单元格变更触发服务端 22 函数重算、自动化规则、`.xlsx/.csv` 导入导出、受控公开表单提交 |
| **协同知识库 Wiki** | `/api/wiki/*` | 三级空间与 ACL 管理、文档树、心跳编辑锁（`45s`）、乐观锁 `expectedVersion` 保存（冲突返 `409`）、历史快照回滚、Markdown 导入、`WIKI_MEDIA` 私有图片上传 |
| **分级企业云盘** | `/api/drive/*`, `/api/onlyoffice/*` | `SHARED/DEPT/PERSONAL` 列表、防环移动、回收站还原/硬删、`chunks/init -> {idx} -> complete`、多版本回溯、分享口令、`DEPT/SHARED` OnlyOffice 短期票据与回调 |
| **考勤与共享日程** | `/api/attendance/*`, `/api/calendar/*` | 多班次（`attendance:manage`）、围栏+IP 双模打卡、补卡申诉与审核、月报导出、周期日程与实体会议室冲突检测 |
| **轻量 CRM** | `/api/crm/contacts/*` | 客户台账 CRUD 与四阶段流转（仅负责人、`crm:manage` 或 `ADMIN` 可改删） |
| **企业设置与审计** | `/api/settings/*`, `/api/audit-logs` | 换标保存（`brand:manage`）、外部插槽与 SMTP 测试发信、审计检索、加密全库快照导出、`CONFIRM_RESET` 生产净库 |
| **服务端检索** | `/api/search` | 按 `dataScope` 与空间 ACL 检索 5 类可控资产，供客户端与本地内存索引执行双路联邦合并 |
