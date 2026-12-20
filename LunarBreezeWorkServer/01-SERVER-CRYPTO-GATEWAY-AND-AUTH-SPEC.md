# 01 · 服务端后量子加密网关、Passkey 鉴权与 L4 落盘安全专册

> **范围**：纯服务端侧（Linux `x86_64` / `arm64` Swift 6 进程、Redis 7 会话防重放网关、PostgreSQL 16 L4 字段加密、Passkey 服务端验签与机密计算宿主机安全）。

---

## 1. Linux 服务端 `ML-KEM-1024` 硬件加速与内存硬化

1. **同源密码栈实现**：服务端引入共享包 `LunarBreezeCrypto`，在 Linux 下链接 `apple/swift-crypto`（底层 Google BoringSSL 汇编内核，自动启用 Intel/AMD `VAES`/`AES-NI`/`AVX2` 或 ARM64 Crypto 指令集）。若所选发行版顶层未公开 `MLKEM1024` Swift 包装类型，由 `LunarBreezeCrypto/LinuxMLKEMBridge.swift` 薄封装 `CCryptoBoringSSL` 的 `MLKEM1024_generate_key` / `MLKEM1024_encap` / `MLKEM1024_decap`，与 Apple `CryptoKit` 及桌面 `aws-lc-rs` **100% 字节级互通**。
2. **服务端进程反转储与锁页保护**：
   - 启动入口第一时间调用 `ProcessDumpGuard.hardenCurrentProcess`（Linux 执行 `prctl(PR_SET_DUMPABLE, 0)` 并设置 `RLIMIT_CORE = 0`）；
   - 服务端静态后量子私钥、L4 持久化的审批机器人 `BotKeyPair`（带超管硬件主钥签发的可轮换 `SYSTEM_BOT_ONLY` 受限证书）、`LB_SERVER_MASTER_KEY`、锁页内存 `15min` L4 热投影索引及瞬时解密缓冲一律存放于 `LunarBreezeCrypto.SecureBuffer`（`Atomic<Int>` 读者计数 + `64B` Canary 掩码 Locked Slab Arena + `#if os(Linux)` `MADV_DONTDUMP`），用毕即刻 `memset_s` / `explicit_bzero`（容器编排显式声明 `cap_add: [IPC_LOCK]` 与 `ulimits.memlock: -1`）。
3. **机密计算宿主机要求**：公网生产部署推荐运行于开启 **AMD SEV-SNP** 或 **Intel TDX** 的机密计算节点（或开启宿主机 BIOS **AMD SME / Intel TME** 物理内存总线 AES 实时加密），防止云宿主机 Hypervisor 内存快照或物理冷启动攻击。

---

## 2. L2 · 服务端三轨后量子加密网关协议

服务端 `L2PQCryptoMiddleware` 强制拦截所有非豁免流量，仅对 `/api/health`、内网 `/metrics` 与零机密硬件远程证明只读端点 `GET /api/admin/vault/unseal/attestation`（受 TLS 1.3 双 SPKI Pinning 保护，解决客户端获取 `EphemeralUnsealPQPublicKey` 前的首包先有鸡先有蛋自举问题）放行免 L2 请求封装，拒绝任何其他未封装明文业务报文：

1. **轨道一 · 未登录 0-RTT 后量子首包解封（完整白名单与独立去重池）**：
   - 适用路由：`/api/brand/public`、`/api/auth/invite/activate`、`/api/auth/passkey/assertion/*`、`/api/auth/pairing/init`、`/api/auth/pairing/consume`、`/api/auth/recovery/*`、`/api/push/blind-slots/*`、`POST /api/admin/vault/unseal/share`、`POST /api/admin/vault/reanchor` 以及开启开关时的公开收集表单 `/api/bitables/public/*`（注：`POST /api/auth/pairing/ack` 必须在子设备拿到 `sid` 后走**轨道二**强校验 `caller.deviceID`，防第三方匿名抢先擦除配对密钥包）；
   - 服务端使用静态混合私钥解封请求（**`SEALED` 态下 `POST /api/admin/vault/unseal/share` 与 `POST /api/admin/vault/reanchor` 统一由锁页内存现生不落盘的一次性 `EphemeralUnsealPQKeyPair` 解封首包**），验证时间戳 `|now - ts| <= 60s`，并在**与主会话隔离的独立 0-RTT 去重池**执行 `SET lb:pq0rtt:replay:{reqId} 1 NX EX 120` 原子防重放（防止恶意洪泛驱逐主会话 Redis 内存）；响应体使用请求内嵌的客户端临时公钥封装返回。
2. **轨道二 · 已登录控制面 `(connEpochNonce, streamKind, seq)` `2048` 位滑窗会话信封**：
   - 登录或两阶段扫码配对成功时，服务端在 Redis `lb:session:{sid}` 存储双向会话密钥 `(C2S_Key, S2C_Key)`、`userId`、`deviceId`、`tokenVersion`，并按 `(sid, connEpochNonce 16B, streamKind: REST|WS_C2S|WS_S2C)` 独立维护 **`2048` 位单调序号滑动窗口**（WS 帧 `HTTPMethod` 固定填 `"WS"`）；
   - 新连接或 CLI `< 300ms` 双活接管自动生成新 `connEpochNonce`，彻底根除并发慢 REST 请求与高频 WS 帧争抢 `64` 位窗口导致的误判 `403` 及进程崩溃回退死锁。
3. **轨道三 · `.lbvault` 本地加密 POSIX 卷零缓冲流式校验与统一 `X-LB-Capability` 鉴权（废止伪盲签）**：
   - 物理块存储锁定**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）**；针对 `PUT /api/drive/chunks/{uploadId}/{idx}` 及当前/历史版本/PR 候选/分享下载流，采用 `Hummingbird 2` `AsyncSequence<ByteBuffer>` 零缓冲回压管道校验 `4B frameLen`、`X-LB-Chunk-SHA384` 与块级长度，禁止整包聚合进内存；
   - **彻底废除 `X-LB-Blind-*` 伪盲签，全数据面统一采用 `X-LB-Capability` Header 短期票据**（`exp <= 300s`，严禁入 URL Query）：云盘控制面核验对象归属/空间权限与第 35 表 `drive_chunk_upload` 租约后签发（`PERSONAL` 盘访问日志 0 `user_id` 落盘且 100% 阻断跨用户 `fileID` IDOR 拖库）；IM 附件在 `chunks/init` 返回由根密钥 `K_root` 稳定域密钥 `K_im_obj_proof` 计算的 `objectProofHMAC` 直嵌 E2EE 消息密文，转正即置空第 35 表 `user_id`，接收端凭 `objectProofHMAC` 零查归属表换取 `300s` 下载流票据。

---

## 3. L3 零社交图谱盲存储、1v1 单向子链、独立临时聊天、档位 A 盲推与受限 Bot 证书

1. **Sealed Sender 全字段签名、1v1 单向子链与零知识撤回（无 `sender_id` 落库）**：
   - 服务端接收 IM 消息时，核验活跃 `im_member`、未命中 `im_conversation.rotation_required` 脏纪元写屏障且外层密文符合 `256B`（转发包 `1KB/4KB`）分桶规范；1v1 会话支持禁撤回控制帧 `SEALED_SENDER_CHAIN_INIT` 与外层动态盲化 `2B blinded_chain_id`；内层设备防伪签名强制覆盖 `SealedInnerMessageEnvelope` 全字段 Canonical Transcript；
   - **零知识本人 120s 撤回**：撤回时强制校验调用者仍属当前会话活跃 `im_member`、`outer_frame_kind != 'SEALED_SENDER_CHAIN_INIT'`、`created_at <= 120s` 且常数时间匹配完整 **`48B` 盐化 `SHA-384` 承诺** `SHA384("LB-RECALL-COMMIT-V1" || conversation_id || client_msg_uuid || recallPreimage) == recall_commitment`（`192-bit` 抗 Grover 量子原像安全，1v1 外层 `ratchet_chain_index` 经 `HMAC-SHA384` 异或掩码落库防多设备聚类）。
2. **对标 GPT/Gemini 的独立临时无痕聊天（普通持久会话 100% 不启用阅后即焚）**：
   - 普通会话恒不设过期清理；独立临时聊天（`TEMPORARY_DIRECT / TEMPORARY_GROUP`，强量纲 `DurationSeconds` 默认 `86400s`）附件写入专属 `IM_EPHEMERAL_ATTACHMENT` 空间（离线热备硬性排除该空间）；点击结束或闲置满 `24h` 即单事务级联覆写硬删并广播全端 `< 5ms` 清零。
3. **群/云盘持久化脏纪元写屏障与禁合并 CAS（`K_max = 2`）**：
   - 单用户活跃未吊销设备硬上限 `<= 8` 台（`4` 或 `8` 洗牌槽位 + `2B key_indicator`）；一旦发生设备吊销、员工停用或跨部门调岗，服务端原子置位关联群（第 14 表）与云盘空间（第 42 表）`rotation_required = TRUE`，强制首个发信/传文件在线端先完成 `409` CAS 纪元旋转后方可写入。
4. **档位 A 盲槽推送（去重 + `3s` 冷却）与第 2 盲槽 L4 绑定**：
   - 第 11 表 `push_blind_subscription` 保持零 `user_id/device_id`；服务端对单帧 `offlineBlindPushTickets` 按 `blindSlotID` 去重限额并设 **单槽 `3s` 合并唤醒冷却窗口**（彻底阻断万倍 APNs 放大轰炸）；客户端在轨道二将 `SYSTEM_BOT_DEDICATED` 第 2 盲槽凭证经 `[L4 Enc]` 绑定至 `auth_user_device.system_blind_slot_envelope`（吊销即清空），闭合审批/催办/会议提醒寻址。
5. **可轮换受限审批机器人证书链（`SYSTEM_BOT_ONLY`）**：`BotKeyPair` 经 L4 持久化，企业初始化时由创始超管硬件主钥交叉签发 `KeyUsage = SYSTEM_BOT_ONLY` 受限证书（支持轮换；客户端仅在 `BOT_APPROVAL` 会话接受该证书，硬禁入任何普通 `DIRECT / GROUP` 会话）。
6. **全三层企业云盘 `[L3 E2EE]` 盲存、租约消费与冲突 PR 协同**：`sync-cas` 与创建 PR 强制在事务内通过双模 `session.rowWriteLockClause` 消费第 35 表 `drive_chunk_upload` 租约（防跨空间块嫁接）并由 `OrphanBlobLeaseReaperActor` 清扫孤儿块；分享绑静态版本；`PERSONAL` 盘 PR 硬限 `author_user_id` 本人裁决；宿主注入 `WikiMediaAccessAuthorizing` 实时核验 `wiki_space_acl` 签发 `WIKI_MEDIA` 流票据。

---

## 4. L4 · 生产双机硬件锚点（`4-Pro`）、`TPM2_Quote` 分步解锁、填充压缩与热投影索引

1. **生产环境（`--env prod`）双机锚点、`TPM2_PolicyAuthorize` 与 `TPM2_Quote` 分步解锁**：
   - 根主密钥拆为 `K_root = K_tpm ⊕ K_anchor`：**锚点一**本机 `/dev/tpmrm0` 校验 `PCR 0,2,4,7,8,9` 且 **`PCR 15` 采用 `TPM2_PolicyAuthorize` 绑定企业发布签名公钥**（合法签名镜像常规发版免人工输分片平滑重启）；**锚点二**机房独立内网盲哨兵（**强制钉死 Tang 签名公钥 JWK 指纹**）；本地维护由 `K_root` AEAD 封装历代 `mk_v1..mk_vN` 的 **`vault_keyring.envelope`** 并随冷备归档；
   - **零自举死锁 `SEALED` 解锁、高管信任根双钉扎与异机双签换锚**：缺任一锚点退守 `SEALED` 时，进程在 `mlock` 内存现生不落盘的一次性 `EphemeralUnsealPQKeyPair` 并经免 L2 封装只读端点 `GET /api/admin/vault/unseal/attestation` 暴露该临时公钥与本机硬件 **`TPM2_Quote`** 防 MITM；持片高管法定仲裁根公钥集 `[(executiveUserID, ed25519Pub32B)]` 同时钉扎于受 `PCR 15 TPM2_PolicyAuthorize` 保护的镜像只读配置与 `vault_keyring.envelope` 的 AEAD `AAD` 认证头中（零业务库 SQL 依赖、免疫空库恢复死锁与 `sys_user` 明文表篡改）；两位持片高管在各自终端用硬件主私钥签名分步独立投递 Shamir `2-of-3` 分片合成 `K_root`（原机主板损毁异机恢复时，先经临时 PQ 通道执行**双高管硬件主钥交叉签认新机 `EK -> AK` 换锚仪式**并导入冷备 `vault_keyring.envelope`）。
2. **结构化大 JSON 列「锁页 `zstd` -> `256B/1024B` 填充 -> AAD 加密」与锁页热投影索引**：
   - Wiki `blocks_json`、多维表 `cells_json`、审批 `form_data_json` 先经锁页 `zstd level 3`（硬上限 `16 MiB`）压缩，**再统一执行 `256B / 1024B` 分桶填充（消除公开表单输入长度侧信道）**，最后以 `HLCInt64IDGenerator` 免查库预生成的 `Int64` 主键绑定 `AAD = tableName|columnName|rowPK` 硬件 `AES-256-GCM` 落盘；
   - 服务端在锁页内存按需维护活跃租户 **L4 轻量倒排/列投影热缓存（空闲 `15min` 自动清零驱逐 + 全局解密并发信号量）**，彻底消除 `/api/search` 与多维表跨页过滤的 `O(N)` 全表解密风暴。

---

## 5. 双级限流、单事务原子激活、两阶段扫码配对与脏纪元踢下线

1. **解密前后双级防爆破限流**：`L2PQCryptoMiddleware` 之前设**粗粒度源 IP 速率漏斗**防算力洪泛；解密拿到业务载荷之后按 **`(RealIP, targetKey: username/inviteHash/pairingHash/shareToken)` 细粒度窗口**执行 `300s` 连续失败 `5` 次锁 `180s`（彻底避免 1 人输错码连坐封死整栋办公大楼共享企业 NAT IP）。
2. **单事务原子激活、冷备 CAS 与双因子重绑**：激活接口在单事务内原子校验 `(username, inviteCode)`、绑定 Passkey 并落盘 `(master_signing_pub, cold_backup_kem_pub, encrypted_key_backup)`；后续增量冷备走 `key_backup_version` 乐观锁 CAS；全丢机重绑强制双验「管理员 `15min` 一次性恢复码 + 24 词 `MasterSigningPrivateKey` 挑战签名」。
3. **`300s` 两阶段 `ACK` 扫码配对（`auth_device_pairing`）**：TTL 升级为 `300s`，锁定 `transcript_sha384`（7-Emoji SAS）；子设备 `consume` 写入 `auth_user_device`（强校验同 `user_id` 活跃设备 `<= 8`）并签发 `sid` 后记录暂标 `CLAIMED`，待子设备落盘密钥回传 `POST /api/auth/pairing/ack`（或到期）才覆写硬删密文，根除弱网断流半残设备。
4. **秒级吊销与持久化脏纪元置位**：单设备吊销或员工停用/调岗时，在同事务内设置 `revoked_at`、清空 `system_blind_slot_envelope`、置位关联群（第 14 表）与关联云盘空间（第 42 表）`rotation_required = TRUE`，随后删除 Redis 会话并广播切断活跃连接。
