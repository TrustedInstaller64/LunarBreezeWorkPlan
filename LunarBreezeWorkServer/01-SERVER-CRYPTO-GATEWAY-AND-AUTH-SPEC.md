# 01 · 服务端后量子加密网关、Passkey 鉴权与 L4 落盘安全专册

> **范围**：纯服务端侧（Linux `x86_64` / `arm64` Swift 6 进程、Redis 7 会话防重放网关、PostgreSQL 16 L4 字段加密、Passkey 服务端验签与机密计算宿主机安全）。

---

## 1. Linux 服务端 `ML-KEM-1024` 硬件加速与内存硬化

1. **同源密码栈实现**：服务端引入共享包 `LunarBreezeCrypto`，在 Linux 下链接 `apple/swift-crypto`（底层 Google BoringSSL 汇编内核，自动启用 Intel/AMD `VAES`/`AES-NI`/`AVX2` 或 ARM64 Crypto 指令集）。若所选发行版顶层未公开 `MLKEM1024` Swift 包装类型，由 `LunarBreezeCrypto/LinuxMLKEMBridge.swift` 薄封装 `CCryptoBoringSSL` 的 `MLKEM1024_generate_key` / `MLKEM1024_encap` / `MLKEM1024_decap`，与 Apple `CryptoKit` 及桌面 `aws-lc-rs` **100% 字节级互通**。
2. **服务端进程反转储与锁页保护**：
   - 启动入口第一时间调用 `ProcessDumpGuard.hardenCurrentProcess`（Linux 执行 `prctl(PR_SET_DUMPABLE, 0)` 并设置 `RLIMIT_CORE = 0`）；
   - 服务端静态后量子私钥、审批机器人 `BotKeyPair`、`LB_SERVER_MASTER_KEY` 及瞬时解密缓冲一律存放于 `LunarBreezeCrypto.SecureBuffer`（`mmap` + `mlock` + `MADV_DONTDUMP` + 前后 `PROT_NONE` 哨兵页），用毕即刻 `memset_s` / `explicit_bzero`。
3. **机密计算宿主机要求**：公网生产部署推荐运行于开启 **AMD SEV-SNP** 或 **Intel TDX** 的机密计算节点（或开启宿主机 BIOS **AMD SME / Intel TME** 物理内存总线 AES 实时加密），防止云宿主机 Hypervisor 内存快照或物理冷启动攻击。

---

## 2. L2 · 服务端三轨后量子加密网关协议

服务端 `L2PQCryptoMiddleware` 强制拦截所有非健康探针流量，拒绝任何未封装明文业务报文：

1. **轨道一 · 未登录 0-RTT 后量子首包解封**：
   - 适用路由：`/api/brand/public`、`/api/auth/invite/verify`、`/api/auth/passkey/register/*`、`/api/auth/passkey/login/*`、`/api/auth/pairing/init`、以及开启开关时的公开收集表单 `/api/bitables/public/*`；
   - 服务端使用静态混合私钥（支持主备双版本 `skid` 平滑轮换）解封请求，验证时间戳 `|now - ts| <= 60s`，并在 Redis 执行 `SET lb:pq0rtt:replay:{reqId} 1 NX EX 120` 原子防重放（若已存在则立即拒绝返回 `403`）；响应体使用请求内嵌的客户端临时公钥封装返回。
2. **轨道二 · 已登录控制面双向防重放会话信封**：
   - 登录或扫码配对成功时，服务端在 Redis `lb:session:{sid}` 存储双向会话密钥 `(C2S_Key, S2C_Key)`、`userId`、`deviceId`、`tokenVersion` 及 **64 位单调序号滑动窗口位图**；
   - 每条 REST 请求与 `/ws/im` WebSocket 帧均强制校验 `AAD = v1|sid|HTTPMethod|NormalizedPath|Seq|Ts` 与序号位图，任何跨路径移植、重放、序号回退或篡改立即阻断并记录安全告警。
3. **轨道三 · `.lbvault` 本地加密 POSIX 卷零缓冲流式校验与分级盲签鉴权**：
   - 物理块存储锁定**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）**；针对 `/api/drive/chunks/*` 与 `/api/drive/files/{id}/download`，服务端采用 `Hummingbird 2` 原生 `AsyncSequence<ByteBuffer>` 零缓冲回压管道核验 `39B "LBVE"` 魔数头与块级元数据长度，禁止整包聚合进内存；
   - **按空间分级盲签**：IM 聊天附件与 `PERSONAL` 个人云盘强制启用 `LunarBreezeCrypto.BlindedUploadAuthenticator` 核验 `X-LB-Blind-Pubkey / X-LB-Blind-Ts / X-LB-Blind-Sig` 三头无状态签名，确保服务端访问日志 **100% 零 `user_id <-> UUID.lbvault` 暴露**；`DEPT / SHARED` 走标准 L2 会话鉴权与企业审计留痕。

---

## 3. L3 零社交图谱盲存储、独立临时无痕聊天、档位 A 纪元盲推与「审批助手」投递

1. **Sealed Sender 盲发件人与零知识撤回（无 `sender_id` 落库）**：
   - 服务端接收 IM 消息时，仅在内存态核验当前 L2 会话所属 `user_id` 是目标 `conversation_id` 的活跃 `im_member`、且外层密文长度符合 `256B`（或合并转发 `1KB/4KB` 粗桶）分桶规范，**落库 `im_message` 时绝不记录 `sender_id`、`mentions_json` 或 `reactions_json`**；
   - **零知识本人 120s 撤回**：发信端在写库时提交 `32B recall_commitment = SHA384(recallPreimage)[0..<32]`；撤回请求仅需在 `created_at <= 120s` 内出示原像 `recallPreimage`，服务端常数时间验证哈希相等即可执行撤回并自动取消置顶。
2. **对标 GPT/Gemini 的独立临时无痕聊天（普通持久会话 100% 不启用阅后即焚）**：
   - 普通会话（`DIRECT / GROUP / BOT_APPROVAL`）恒不设任何过期清理，100% 杜绝办公记录意外丢失；
   - 独立临时聊天（`TEMPORARY_DIRECT / TEMPORARY_GROUP`）与普通会话彻底隔离，附件强制写入专属 `IM_EPHEMERAL_ATTACHMENT` 隔离空间；一旦参与方（1v1 任一方，临时群发起人/群主）点击「结束临时聊天」或连续闲置满 `24h`，服务端单事务**先定长零字节覆写、再整会话连根物理删除（会话 + 成员 + 4 槽位信封 + 全部消息 + `IM_EPHEMERAL_ATTACHMENT` `.lbvault` 块）**并广播全端 `< 5ms` 零残留擦除。
3. **群组纪元严禁合并 CAS 与 4 槽位洗牌信封**：
   - 客户端上传 `im_conversation_key_envelope` 时按每成员 **4 槽位随机诱饵补齐洗牌 + `2B` 加密密钥指示符（`key_indicator`）**批量写入；服务端执行 `SQLKit` 原子 CAS，并发冲突立即返回 `409 Conflict` 驱动败方重生成随机密钥。
4. **档位 A 零内存图谱盲槽加密推送（`ServerBlindPush` · 预留长远 B+A 接口）**：
   - 当前仅实施**档位 A**：服务端连运行内存/Redis 都不建立 `user_id -> IM blind_slot_id` 映射；IM 离线唤醒由发送端随消息提交绑定会话纪元盲化授权的 `BlindPushTriggerTicketDTO`（踢人或吊销设备推进 `epoch` 后前成员持有的旧票立即作废），服务端主动提醒走客户端单独注册的 `SYSTEM_BOT_DEDICATED` 第 2 盲槽；协议层完整预留长远 `tierBPlusAHybridEphemeralHMAC` 接口。
5. **审批助手机器人（`BOT_APPROVAL`）**：服务端持有独立后量子身份 `BotKeyPair`，按 4 槽位洗牌封装 `BOT_APPROVAL` 纪元信封并推送 `256B` 填充的加密互动审批卡片。

---

## 4. L4 · 生产强制「TPM 2.0 ⊕ 机房盲哨兵」双机硬件锚点与结构化列 `zstd` 密文落盘

1. **生产环境（`--env prod`）强制双机硬件锚点启动（防拔盘、防篡改、防整机搬离机房自启）**：
   - 服务器磁盘 **0 明文 `LB_SERVER_MASTER_KEY`**；根主密钥拆为 **`2-of-2` 异或双锚点 `K_master = K_tpm ⊕ K_anchor`**，辅以 **Shamir `2-of-3` 离线门限主权兜底**：
     - **锚点一 · 本机 TPM 2.0 四层 PCR 锁死（`/dev/tpmrm0` + BSD-2-Clause `libtss2-esys`）**：硬绑定 `PCR 0,2`（UEFI 固件）、`PCR 4,7`（Secure Boot 证书链）、`PCR 8,9`（GRUB 与内核参数如 `iommu.strict=1`）、`PCR 15`（`systemd` 拉起前扩展写入的 `lb-server` 容器镜像 SHA-384）；
     - **锚点二 · 机房独立内网盲哨兵节点（McCallum-Relyea 盲化椭圆曲线交换）**：部署于机房独立安全网段微节点，哨兵自身完全不知晓 `K_master` 或 `K_anchor`，仅对盲化椭圆曲线点执行无状态点乘；
   - **刚性门禁与无人值守恢复**：`--env prod` 启动时，**必须本机 TPM 2.0 四层 PCR 校验通过 且 内网盲哨兵在线盲算成功**，方可在 **`< 30ms` 内全自动无人值守合成 `LB_SERVER_MASTER_KEY` 直入 `mlock` `SecureBuffer`**；一旦单机缺少盲哨兵、整机被抱出机房、硬盘被拔/快照被拷、或二进制被篡改，进程**绝不降级解锁**，立即停留在 `SEALED` 锁定态并告警，仅允许两位管理员经 L2 0-RTT 后量子通道推入 **Shamir `2-of-3` 分片**手动 `Unseal`（合法升级内核或换主板时支持一键 `Unseal + Re-seal`）。
2. **结构化大 JSON 列透明锁页 `zstd` 压缩 + `DBSchema` 行列主键 AAD 绑定加密**：
   - **覆盖范围**：审批模板/实例/任务意见、多维表 Schema/单元格/自动化配置、Wiki 文档 `blocks_json`/HTML/评论、`DEPT` & `SHARED` & `WIKI_MEDIA` 云盘物理 `.lbvault` 块、考勤打卡坐标/IP/申诉理由、日程详情、公告通知、CRM 客户联系方式与 `sys_setting` 外部密钥；
   - **压缩后加密流水线**：针对 Wiki `blocks_json`、多维表 `cells_json`、审批大表单 `form_data_json` 等大体积结构化 JSON 列，在 `L4ColumnSealing` 内部先经 **`LunarBreezeCrypto.SecurePayloadCompressing`（锁页 `zstd level 3`，硬解压上限 `16 MiB`）** 缩减 `70%~85%` 体积，再以预分配主键和静态 `DBSchema` 表列名常量派生 `AAD = tableName|columnName|rowPK` 执行硬件 `AES-256-GCM` 单次原子 `INSERT` 落盘；收到 Linux `SIGTERM` 时由 `Hummingbird 2` `ServiceGroup` 逆序在 **`< 5ms` 内清零全部主密钥环**。

---

## 5. 受控邀请、Passkey 验签、扫码配对与限流踢下线

1. **防暴力破解限流（`RateLimitMiddleware`）**：同一账号/目标 + 真实客户端 IP 在 `300s` 窗口内连续失败 `5` 次（覆盖邀请码核验、Passkey 验证、配对码轮询、提取码校验）自动锁定 `180s`（Redis 集群共享 + 内存 `4096` 桶双模实现）。
2. **受控邀请与 Passkey（`swift-server/webauthn-swift`）**：一次性邀请码仅存 `SHA-384` 哈希与过期时间，激活消费事务内原子作废；Passkey 验签严格核验 `RP ID`、`Origin`、`userVerification == required` 与 `sign_count` 单调递增防克隆。
3. **二合一扫码配对与 `Argon2id` SAS 转录锁定（`auth_device_pairing`）**：配对会话硬锁定 `120s` TTL，不可变锁定规范化转录哈希 `transcript_sha384`（供新旧设备双端执行 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 视觉比对防中间人抢注）；消费读取（`CONSUMED`）或过期后立即将 `pq_key_bundle_ciphertext` 覆写清零并硬删除记录。
4. **秒级单设备吊销与全端踢下线**：
   - 单设备吊销：置 `auth_user_device.revoked_at = NOW()`，立即删除 Redis 中属于该 `deviceId` 的所有 `lb:session:*`，并经 `lb:im:events` 广播 `disconnect_device` 切断其全部节点上的 WebSocket；
   - 账号停用（`status != ACTIVE`）：原子递增 `sys_user.token_version`、批量吊销其名下全部设备并广播 `disconnect_user`。
