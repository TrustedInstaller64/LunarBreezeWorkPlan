# 01 · 客户端 ↔ 服务端跨网通信协议与 REST / WebSocket 接口总契约

> **定位**：连接 `LunarBreezeWorkClient`（7 端客户端）与 `LunarBreezeWorkServer`（Swift 6.4 + `Hummingbird 2` + `SQLKit` 服务端）的线级（Wire-Level）通信契约总表。

---

## 1. L2 三轨线级帧协议契约

| 轨道 | 请求头标识 `X-LB-Env` | 适用端点 | 载荷二进制 / JSON 结构与 `AAD` 绑定 |
| :--- | :--- | :--- | :--- |
| **轨道一 · 匿名 0-RTT** | `v1; mode=pq0rtt; skid=<keyVer>`<br>*(特例：零机密只读证明 `GET /api/admin/vault/unseal/attestation` 经 TLS 1.3 Pinning 免 L2 请求封装返回临时 PQ 公钥与 `TPM2_Quote`)* | `/api/brand/public`<br>`/api/auth/invite/*`<br>`/api/auth/passkey/assertion/*`<br>`/api/auth/pairing/init`<br>`/api/auth/pairing/consume`<br>`/api/auth/recovery/*`<br>`/api/push/blind-slots/*`<br>`POST /api/admin/vault/unseal/share`<br>`POST /api/admin/vault/reanchor`<br>`/api/bitables/public/*` | `{ reqId, ts, encX25519(32B), encMLKEM(1568B), salt(32B), clientReplyPub(1600B), nonce(12B), ct, tag(16B) }`（`SEALED` 态 `/unseal/share` 与 `/reanchor` 统一由内存一次性临时 PQ 私钥解封）<br>`AAD = v1|pq0rtt|skid|Method|Path|reqId|ts`（`±60s` + 独立隔离 0-RTT Redis `reqId` 去重池 + 解密前粗粒度 IP / 解密后 `(IP, targetKey)` 双级限流） |
| **轨道二 · 会话 AEAD** | `v1; mode=session; sid=<sid>` | 全部已登录 JSON `/api/*`（含 `POST /api/auth/pairing/ack`）与 `/ws/im` WebSocket 帧 | `{ connEpochNonce(16B), streamKind(1B: REST=0x01|WS_C2S=0x02|WS_S2C=0x03), seq(UInt64), ts(Int64), salt(32B), nonce(12B), ct, tag(16B) }`（WS 帧 `Method` 固定填 `"WS"`）<br>`AAD = v1|sid|connEpochNonce|streamKind|Method|Path|seq|ts`（按 `(sid, connEpochNonce, streamKind)` 独立维护 **`2048` 位**滑动窗口，彻底消除 REST/WS 争抢与 CLI `<300ms` 接管/重启回退 `403` 死锁） |
| **轨道三 · `.lbvault` 流帧** | `v1; mode=vault-stream`<br>`X-LB-Capability: <hmac-token>`<br>`X-LB-Chunk-SHA384: <hex>` *(PUT 分片必填)*<br>*(已彻底废除 `X-LB-Blind-*` 伪盲签头；票据严禁拼入 URL Query)* | `PUT /api/drive/chunks/{uploadId}/{idx}`<br>`GET /api/drive/files/{id}/download`<br>`GET /api/drive/files/{id}/versions/{versionNo}/download`<br>`GET /api/drive/prs/{prId}/candidate/download`<br>`GET /api/drive/share/{token}/download`<br>`GET /api/drive/blobs/{storageBlobUUID}/download` | 原始 `AsyncSequence<ByteBuffer>` 流（无 Base64，仅写本地加密 POSIX 卷）：由轨道二控制面校验对象归属/第 35 表租约（或 IM 附件 `objectProofHMAC`）后签发 `exp <= 300s` `X-LB-Capability`（绑定 `storageBlobUUID + method + chunkOrByteRange + jti`，`PERSONAL` 与 `IM_*` 访问日志 0 `user_id` 落盘）；首片前缀为 `39B "LBVE" Header || UInt32BE(metaCipherAndTagLen) || MetaCiphertext || 16B MetaTag`（独立 `"LBVE-META-V1"` HKDF Key/Nonce + `55B` AAD，内嵌定长 `totalChunks * 8B UInt64BE` `ChunkOffsetTable` `<= 32KB`），每数据块为 `4B UInt32BE(chunkCipherAndTagLen) + Ciphertext + 16B Tag`（`4B` 前缀含 `16B Tag`，确定性 `12B Nonce` 由 `"LBVE-CHUNK-V1"` 算出不落盘，`29B` 块 AAD 解耦逻辑版本号） |

---

## 2. 服务端 16 大 REST 路由域（含 `TPM2_Quote` 分步解锁、双因子重绑、`X-LB-Capability` 与全栈闭环）与 `/ws/im` 契约清单

| 业务域 | 核心路由前缀 | 关键端点与安全/零元数据契约 |
| :--- | :--- | :--- |
| **健康、内网监控与公共品牌** | `/api/health`, `/metrics`, `/api/brand/public` | `/api/health` 存活探针（含 `vaultState: UNSEALED|SEALED`）；`/metrics` 仅允许 `127.0.0.1 / 172.29.0.0/24` 内网抓取零 PII 聚合指标；0-RTT 获取换标配置 |
| **L4 主密钥 `TPM2_Quote` 分步解锁与异机换锚** | `/api/admin/vault/unseal/*`, `/api/admin/vault/reanchor` | `SEALED` 态 `GET .../unseal/attestation`（TLS 1.3 Pinning 免 L2 请求封装白名单）返回内存一次性临时 PQ 公钥 + 本机 `TPM2_Quote`；两位高管经 0-RTT（临时 PQ 私钥解封）`POST .../unseal/share` 用各自硬件主私钥签名分步独立投递 Shamir `2-of-3` 分片（验签公钥集双钉扎于 `PCR 15` 只读配置与 `vault_keyring.envelope` AAD 头）解锁并写入 `vault_keyring.envelope`；主板损毁异机恢复经临时 PQ 0-RTT `POST .../reanchor` 验证双高管硬件主钥交叉签认新机 `EK -> AK` |
| **单事务原子激活、冷备 CAS 与双因子重绑** | `/api/auth/invite/activate`, `/api/auth/passkey/*`, `/api/auth/recovery/*`, `/api/auth/cold-backup/append-cas` | 单事务原子校验 `(username, inviteCode)`、注册 Passkey 并写入 `(master_signing_pub, cold_backup_kem_pub, encrypted_key_backup)` 返回 `IssuedSessionBootstrapDTO`；日常入新群/轮换云盘纪元凭 `ColdBackupHybridPublicKey` 调 `append-cas`（校验 `key_backup_version` 乐观锁）；全丢机走 `init-challenge -> rebind-passkey` 强验「管理员 `15min` 一次性恢复码 + 24 词 `MasterSigningPrivateKey` 挑战签名」（无 24 词走 `force-reset-identity` 递增 `identity_generation` 触发全群黄牌） |
| **两阶段 ACK 扫码配对与 `<=8` 设备管理** | `/api/auth/pairing/*`, `/api/auth/devices/*` | 子设备 `300s` 配对物理分离长期 `devicePublicKey` 与即焚 `tempPublicKey`，二维码采用 `~110B` `lbpair://v1?code=&th=` 光通道哈希钉扎（兼容 CLI 终端打印）并绑定 `Argon2id` 7-Emoji SAS 转录；主设备拉取公钥重算核验批准移交全域压缩密钥归档，子设备 0-RTT `consume` 强验 `senderSigningPrivateKey` Ed25519 PoP 签名获取仅放行 `/pairing/ack` 的受限 `IssuedSessionBootstrapDTO`，落盘后经**轨道二会话鉴权**调 `POST .../pairing/ack` 两阶段确认转正销毁；单用户活跃未吊销设备硬锁 `<= 8` 台（`K_max = 2`），吊销设备即置位第 14/42 表 `rotation_required` 脏纪元写屏障并清空第 2 盲槽 |
| **档位 A 盲槽推送与第 2 盲槽 L4 绑定** | `/api/push/blind-slots/*`, `/api/push/system-slot/bind` | 0-RTT 注册 `IM_PEER_TICKET` 与 `SYSTEM_BOT_DEDICATED` 盲槽（第 11 表零 `user_id`）；已登录轨道二调 `system-slot/bind` 将第 2 盲槽投递凭证以 `[L4 Enc]` 写入 `auth_user_device.system_blind_slot_envelope`；服务端对单包盲票去重限额并设单槽 `3s` 合并冷却；iOS NSE 仅只读 `peek` 解密（硬禁挂 SwiftData 与推进持久棘轮） |
| **组织架构与 RBAC** | `/api/org/depts`, `/api/org/users`, `/api/org/roles` | 部门树 CRUD、花名册与 CSV 导入、签发邀请码/恢复码、员工停用与跨部门调岗自动置位关联群与原部门云盘 `rotation_required = TRUE`、`RBACPolicyEvaluator` 防提权矩阵 |
| **工作台、公告与信箱** | `/api/workspace/*`, `/api/notices/*`, `/api/todos/*` | 四合一聚合态势、企业置顶公告与行锁原子去重已读回写、站内通知信箱已读、个人待办 CRUD |
| **盲发件人 IM、1v1 单向子链与独立临时聊天** | `/api/im/*`, `/api/im/temporary/*`, `WSS /ws/im` | 持久单聊/群聊创建、**独立临时无痕会话创建与一键连根销毁（`DELETE /api/im/temporary/{id}`，强量纲 `DurationSeconds` 默认 `86400s` 闲置抹除）**、脏纪元写屏障 + 禁合并 CAS（`409`）、4/8 槽位洗牌、1v1 `SEALED_SENDER_CHAIN_INIT`（禁撤回）+ `2B blindedChainID` 子链棘轮、`SealedInnerMessageEnvelope` 全字段签名、`recallPreimage` 零知识撤回（强验活跃 `im_member`）、可轮换 `SYSTEM_BOT_ONLY` 审批机器人卡片、**SFrame 双栈通话信令（`forcedRandomTwoRelay` 单机自适应回退 + Apple `AAC-ELD 320kbps` / 跨端混编免专利 `.opus48kFallback510k` 动态重协商）** |
| **智能审批引擎** | `/api/approvals/*` | 模板 CRUD（`approval:template`）、`preview-flow`、发起/同意/批量同意（**逐单独立短事务**返回明细）/驳回（终止或 `PREVIOUS`）/前后加签（间距归 1 自动等距重编号）/转交/撤回/催办/评论、`maxHops = 5` 多跳判环委托代理、同会话 `ParameterizedSQLSession` 联动考勤/多维表 + Outbox 异步发卡、统计与导出 |
| **多维表格引擎** | `/api/bitables/*` | App/Table/View/Automation 全量 CRUD、14 字段与 6 视图持久化、`18` 位 `HALF_UP` + 表 `time_zone_id` + DAG 判环公式重算（**`PATCH .../cells` 直接返回 `CellRecalcDeltaBatch` 增量脏格集**供轻端免重拉直接渲染）、`.xlsx/.csv` 导入导出、双级限流公开表单提交（L4 `zstd + 256B/1KB` 填充） |
| **协同知识库 Wiki** | `/api/wiki/*` | 三级空间与 ACL、文档树增删移与评论、`45s` 心跳锁获取与显式释放（`DELETE /api/wiki/docs/{id}/lock`）、统一 `Int64` `expectedVersion` 乐观锁保存（**删除 `forceOverwrite`**，`409` 返回冲突载荷驱动端侧 `WikiBlock.id` 块级三路合并）、历史快照回滚、`WIKI_MEDIA` 经实时 `wiki_space_acl` 校验签发 `X-LB-Capability` 流票据并返回 `(fileID, storageUUID, sizeBytes)` |
| **全 `[L3 E2EE]` 云盘、`X-LB-Capability` 与冲突 PR** | `/api/drive/*`, `/api/drive/space-epochs/*`, `/api/drive/prs/*` | `SHARED/DEPT/PERSONAL` 全零明文列表、空间纪元 `rotation_required` 门禁与 4/8 槽位 CAS（`409`）、`chunks/init -> complete` 签发 `X-LB-Capability`（IM 附件返回根密钥域 `objectProofHMAC` 并置空上传者 `user_id`，凭 `objectProofHMAC` 换票经 `GET /api/drive/blobs/{storageBlobUUID}/download` 流下载）、**`sync-cas` 与创建 PR 强制事务消费 `uploadSessionID` 租约 + 孤儿块 GC**、补齐历史版本与 PR 候选流能力票据签发、列表/裁决 PR（`PERSONAL` 硬限本人裁决）、绑定静态 `(bound_version_no, bound_space_epoch)` 的 `#fileKey` 分享口令（升版必换新 `FileKey`）。（*OnlyOffice 标 `Reserved Option` 不执行*） |
| **考勤与共享日程** | `/api/attendance/*`, `/api/calendar/*` | 多班次（含跨零点 `dayCutoffHour` 切日线）、围栏+IP 双模打卡、分槽位补卡申诉审核、月报导出；周期日程（含 `color_hex`、`recurrence_until`）区间展开 + `room_name` 事务级排他锁防双订幻读 + 统一会前 `15min` `last_reminded_occurrence_at` 去重提醒 |
| **轻量 CRM（`5-Pro`）** | `/api/crm/contacts/*`, `/api/crm/contacts/check-duplicate` | 严守 `RBAC DataScope`（固化立项 `owner_dept_id`，非管理员新建强绑本人）、四阶段流转，以及限流 `20 req/min` 的 `HMAC-SHA384` 盲索引（`company_norm_hmac / phone_e164_hmac`）脱敏防撞单查询 |
| **企业设置、冷备归档与审计** | `/api/settings/*`, `/api/audit-logs` | 换标保存、外部插槽与防 `\r\n\0` 头注入 IP 直连 SMTP 测试发信、审计分页检索、密文域外层 `zstd --ultra` 离线冷备导出与灾难恢复导入（含 `vault_keyring.envelope`）、`CONFIRM_RESET` 净库（**`--env prod` 双层硬锁恒返 `403`**） |
| **服务端 L4 热投影检索** | `/api/search` | 基于锁页内存 `15min` 自动清零驱逐热投影索引（配单用户搜索取消与全局解密信号量），按 `dataScope` 毫秒级检索 5 类 L4 资产并与客户端本地全云盘/聊天内存索引联邦合并 |

---

## 3. 跨 WebShell / 公开表单 `63-bit HLC Int64` JSON 精度安全契约

- 全栈主键由 `HLCInt64IDGenerator` 生成正数 `63-bit Int64`（数值 `> 2^53 - 1`）。Apple / Linux 原生 Swift 端与服务端以原生 `Int64` 编解码；面向浏览器引擎（公开收集表单 `/form/:tableId` 与 `DesktopShell` Tauri WebView TS 层）的 JSON 解析器**严禁使用 `JSON.parse` 默认 `number` 转换 64 位 ID**，必须使用自定义 Reviver / `lossless-json` 转为 `BigInt` 或十进制字符串，服务端 `Codable` 入参解码器对 `Int64` 主键字段同时兼容 JSON 整数与十进制数字字符串双格式输入。

---

## 4. 全栈统一已知架构能力边界与威胁模型范围总表（`CB-01 ~ CB-10` · Non-Bug / By Design）

> **跨端治理准则**：下表汇总端云同源锁定的 **10 项客观物理、操作系统与密码学威胁模型边界**（与 Client / Server 总纲第 6 节一一对应）。所有研发与审查活动严禁将下列已知边界误判为实现缺陷（Bug）而破坏五大锁死基线；若后续演进识别出新边界，须及时向操作者说明并增补入表。

| 编号 | 能力边界域 | 固有表现（By Design，非 Bug） | 决定性物理 / OS / 密码学原因与闭环配套 |
| :---: | :--- | :--- | :--- |
| **`CB-01`** | 全云盘与 IM `[L3 E2EE]` 零服务端检索与预览 | `/api/search` 不含聊天与云盘命中；服务端无 Office 转码预览（OnlyOffice 标 `Reserved Option` 不执行）。 | 服务端 0 文件密钥、0 文档解析代码以根除服务端 RCE 与拖库泄密；由端侧锁页 `ProtectedMemorySearchIndex` 与服务端 L4 热投影联邦合并检索。 |
| **`CB-02`** | `.7z` 固实包与 `>= 20 MiB` 大型 Office 文档合并边界 | 并发 `409` 时不做端侧内存重打包/内联块合并，自动转 Mode ② 整版 PR。 | 规避 `.7z` 固实大字典内存尖峰与移动端 `mlock` 配额耗尽；`.7z` 仅用 `<= 4 MiB` 锁页流式读头判冲，交审核人 `O(1)` 切换物理块指针。 |
| **`CB-03`** | 档位 A 零图谱盲槽配额与 `3s` 合并冷却 | 单用户 `<= 8` 台活跃设备（`4/8` 洗牌槽位）、单帧 `<= 512` 张盲票、单槽 `3s` 合并唤醒。 | 隐藏真实设备数并阻断零社交图谱前提下恶意客户端发起万倍 APNs/FCM 放大轰炸（长远已预留 `B+A` 混合扩展协议）。 |
| **`CB-04`** | iOS `NSE` `30s / 24 MiB` 只读 `peek` 隔离 | 通知扩展仅只读 `peek` 预览，不挂载 SwiftData、不推进持久化 1v1 棘轮。 | 严守 iOS 扩展内存/超时硬红线，从根源杜绝跨进程 SQLite 文件锁触发系统 `0xdead10cc` 强杀崩溃与棘轮错位。 |
| **`CB-05`** | 桌面受管热集（`<= 2GiB/30min`）与 Win 句柄补删 | `~/LunarBreezeDrive/` 不做 TB 级全盘常驻明文镜像；Win 独占句柄锁文件在下次启动第 0 步强清。 | 最小化落盘明文暴露窗口；兼容 Windows NTFS 独占句柄语义，退登即刻抹零内存密钥并由持久化墓碑队列启动首步清场。 |
| **`CB-06`** | `SEALED` 冷启动 3 条免 L2 请求封装白名单 | `/api/health`、内网 `/metrics` 与 `/api/admin/vault/unseal/attestation` 免 L2 会话信封。 | 受 TLS 1.3 双 SPKI Pinning 保护，零业务机密下发 `TPM2_Quote` 与内存一次性临时后量子公钥以完成冷启动 Shamir 分片密码学自举。 |
| **`CB-07`** | SFrame 通话在单机部署下的单跳自适应回退 | `healthyDistinctNodes == 1` 时置 `isSingleNodeRelayFallback = true` 经单节点双栈中继接通。 | 仍 100% 剥离客户端 `host/srflx` 直连 IP 保隐私，但在单机物理拓扑下客观无第 2 跳隔离节点，保障单机可用性。 |
| **`CB-08`** | `.lbvault` `29B` 物理块 AAD 解耦逻辑版本号 | 数据块 `29B` AAD 绑不可变 `storageBlobUUID`（版本号绑 `55B` 元头部），支撑 `O(1)` 回滚与整版 PR。 | 配合「每次升版必换全新随机 `32B FileKey` + 新 `storageBlobUUID` + 分享绑定静态 `bound_version_no`」完整保障前后向版本隔离。 |
| **`CB-09`** | L4 业务域服务端锁页瞬时解密与 CRM 摘要分级 | 审批/多维表/Wiki/考勤/日程/CRM 在服务端锁页内存按 `DataScope` 瞬时解密计算与 `15min` 热投影；CRM 摘要列支持 `20 req/min` 盲索引查重。 | 服务端执行规则路由与公式重算的必要条件；`prod` 靠「TPM 2.0 + 盲哨兵」（推荐 SEV-SNP/TDX）防护，但不包含宿主机 Linux Ring-0 内核失陷或物理内存总线探针（绝密内容应入 L3 E2EE）。 |
| **`CB-10`** | 终端反截屏/锁页渲染 vs Ring-0 与物理相机拍屏 | 防截屏表面与 `< 0.5ms` 光栅化即焚无法物理阻止外部相机对着屏幕拍照或终端 Ring-0 Rootkit。 | 受人眼可见光学物理定律与宿主 OS 特权级边界制约；端侧软件模型聚焦防御冷盘失窃、外设 DMA、Swap 落盘与未提权恶意进程。 |
