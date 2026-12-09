# LunarBreezeWork · 服务端产品重新设计总纲（Server Master Plan）

> **文档角色**：服务端最高层架构总纲、服务端决策决议（Server ADR）与服务端专项深度讨论看板。  
> **服务端规划目录**：`./`（即 `LunarBreezeWorkServer/`）  
> **客户端规划目录**：`../LunarBreezeWorkClient/`（客户端 7 端 UI/UX、反 DMA 门禁、光栅化即焚、SwiftData 双库与 20 个客户端 Package 已分离至此）  
> **跨端与前后端接口目录**：`../LunarBreezeWorkInterfaces/`（单独导出的共享 L0 三包 Swift 6 接口契约与前后端 L2/REST/WS/分片通信契约）  
> **基线参照**：100% 覆盖并超越原版 `<legacy-office-server.jar>`（Spring Boot 3.4.3 / Java 21 / 36 张物理表 / 15 个子包 115 个顶层类 / R6 终审 99 分安全门禁），并以纯 Swift 6 洁净室方式吸收开源隐私通讯项目 Session 公开协议规范的抗元数据侧信道与多设备状态机精髓。

---

## 1. 服务端核心定位、五大架构铁律与「非 Session 节点」三条硬边界

### 1.1 五大服务端架构铁律
1. **公网专属受控准入 + 纯 Swift 6 `Hummingbird 2` 微内核（空载 `20~35MB`）**：
   - 基于 **Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + `SQLKit`（`PostgresNIO` 生产模式 / `SQLiteNIO` 单机评估模式，彻底弃用 Vapor 4 与 Fluent ORM 引用类型反射）+ `RediStack`（Redis 7）+ `swift-server/webauthn-swift`** 构建；
   - 请求/响应体原生为 `AsyncSequence<ByteBuffer>` 零缓冲回压流；依托 `ServiceGroup` 结构化并发树，收到 Linux `SIGTERM` 时按逆序排空连接并在 **`< 5ms` 内确定性触发内存主密钥环全量清零**；
   - 服务端自身拆分为 **17 个纯粹单一职责独立 SwiftPM Packages + 同源复用 3 个 L0 共享 Packages（全栈 37 个包 + 2 个薄壳 `.xcodeproj` 主工程共 39 个互不嵌套的独立 `.git` 仓库）**，Linux 容器挂载 `jemalloc` 后空载内存仅 **`20~35MB`**。
2. **与客户端 100% 同源共享 L0 核心三包（零双栈翻译、零序列化漂移）**：
   - 直接依赖 `<WORKSPACE_ROOT>/LunarBreezePackages/Shared/` 中的 **`LunarBreezeCrypto`**、**`LunarBreezeModels`**、**`LunarBreezeEngines`**（契约副本见 `../LunarBreezeWorkInterfaces/packages/`），同源共享 PQ-Hybrid、`256B` 填充、`2B` 密钥指示符、`Argon2id` SAS、锁页 `zstd / LZMA2` 安全压缩管线、41 表 DTO、RBAC 纯函数、22 函数 `FormulaEvaluator` 与 `MiniXLSX`。
3. **L2 后量子网关防重放 + L3 零社交图谱盲存储（含独立临时聊天）+ L4 生产强制双机硬件锚点密文落盘**：
   - **L2 网关层**：统一拦截处理 0-RTT 后量子首包、已登录双向 AEAD 信封（64 位滑动位图）与 `.lbvault` 本地加密 POSIX 卷分块流帧（IM 附件与个人盘强制启用 `X-LB-Blind-*` 零 `user_id` 日志盲签）；
   - **L3 零社交图谱盲存储与独立临时无痕聊天**：`im_message` 采用 **Sealed Sender 无 `sender_id` 落库 + `256B` 填充 + `recall_commitment` 零知识撤回**；推送采用**档位 A 纪元授权盲票 + 系统助手专用第 2 盲槽**（服务端连内存都不建立 `user_id -> IM Token` 映射，并预留长远 B+A 混合接口）；普通持久会话 100% 不启用阅后即焚，阅后即焚以**对标 GPT/Gemini 的独立临时聊天（`TEMPORARY_DIRECT / TEMPORARY_GROUP`，结束或闲置 `24h` 整会话连根无痕抹除）**运行；
   - **L4 生产强制双机锚点与锁页 `zstd` 密文落盘**：`--env prod` 生产环境**硬性要求「本机 TPM 2.0 四层 PCR（`0,2,4,7,8,9,15`）半片 ⊕ 机房独立内网盲哨兵半片」双机锚点同时就绪**才允许断电 `< 30ms` 自动恢复主密钥，**单机缺哨兵或任何度量失配一律保持 `SEALED` 等待管理员 Shamir `2-of-3` 0-RTT 手动解锁**；Wiki/多维表/审批大 JSON 列在落盘前先经锁页 `zstd` 压缩再绑定 `DBSchema` 行列主键 AAD 加密。
4. **机密计算宿主机、进程内存硬化与单二进制强制双中继实时语音**：
   - 启动首步开启 `prctl(PR_SET_DUMPABLE, 0)`、`RLIMIT_CORE = 0` 与 `SecureBuffer` 锁页；推荐宿主机开启 **AMD SEV-SNP / SME** 或 **Intel TDX / TME**；
   - `ServerSFrameMedia` 采用 **`SwiftNIO` 内置单二进制双栈（`UDP + TLS-443`，支持 `--role media-relay`）盲转发核**，全站默认强制锁定 `forcedRandomTwoRelay` 承载 **`AAC-ELD 48kHz 320kbps`** 广播级加密语音流。
5. **纯 `SQLKit` 编译级防注入、企业级并发锁与出站安全零回归**：
   - 数据库读写 100% 锁定 `SQLKit.SQLQueryString` 参数化查询（封禁裸 `String` SQL）+ 静态 `DBSchema` 表列名常量 + 预分配主键单次原子 `INSERT`；完整继承 PG `SELECT ... FOR UPDATE` 行锁、`BRANCH_SEQ_BUCKET = 100_000`、Savepoint 隔离与 `ServerOutboundGuard` IP 钉死 `SsrfGuard`。

### 1.2 反向边界声明：为什么 `LunarBreezeServer` **不是** Session 服务端节点
1. **绝不采用去中心化 PoS 公链目录或公网三跳洋葱路由**：Session 依赖 Oxen PoS 公链维护 Swarm 节点视图并走三跳 Onion 封装，既存在外部账本共识日蚀风险（`IACR ePrint 2026/773`），也会因三跳延迟税拖垮企业 `2GB` 云盘与实时审批事务。`LunarBreezeServer` 是**企业自有受控专属服务器**，坚持 TLS 1.3 双 SPKI Pinning + L2 后量子网关直连。
2. **绝不链接或复制任何 `libsession` 代码（GPL-3.0 隔离红线）**：`session-foundation/libsession` 为 GPL-3.0 强传染许可且为 C++ 裸内存模型；我方全栈坚持 **100% 纯 Swift 6 洁净室原生实现**。
3. **绝不降级后量子安全余量**：Session Protocol v2 为迁就公网 Swarm 包体选用 `ML-KEM-768`（Category 3）；我方坚定锁死 **NIST Category 5 `ML-KEM-1024`（`1568B` 公钥 / `1568B` 密文）+ `X25519` + `HKDF-SHA384`** 基线。

---

## 2. 从 Session 调研拆解并入本规划的 8 大模块化设计矩阵

| # | 借鉴自 Session 的核心隐私/并发机制 | 拆解落地的 L0 / 服务端独立 Package | 拆解落地的客户端 Package | 解决的企业安全痛点 |
| :---: | :--- | :--- | :--- | :--- |
| **01** | **盲发件人（Sealed Sender）+ `@提及`/表态内收 + 内层设备防伪签名 + `recall_commitment` 零知识撤回** | `LunarBreezeModels` + `ServerMessaging`（`01-SealedSenderHubAndZeroKnowledgeRecall-Contract.md`） | `LunarBreezeMessaging`（`02-TimelineAndActions-Contract.md`） | `im_message` 表彻底剔除明文 `sender_id`、`mentions_json`、`reactions_json`，数据库快照泄露亦无法还原高管/研发沟通图谱，同时保留 120s 严格本人撤回与防群内冒充 |
| **02** | **ISO/IEC 7816-4（`0x80` + `0x00*`）`256B` 确定性分桶填充** | `LunarBreezeCrypto`（`05-MetadataPrivacyAndRatchet-Contract.md`）+ `ServerMessaging` | `LunarBreezeMessaging` | 抹平 `"好"`、`"同意"`、表情点赞与普通短消息的字节体积侧信道 |
| **03** | **扫码配对 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 双端视觉核验** | `LunarBreezeCrypto` + `ServerAuth`（`02-QRPairingSASAndRevocation-Contract.md`） | `LunarBreezeAuth`（`02-PasskeyAndQRPairing-Contract.md`） | 封死 `120s` 扫码配对窗口内攻击者用 GPU 暴力碰撞快哈希短认证串替换设备公钥的可能 |
| **04** | **群组 `EpochKey` 严禁合并（`409` CAS 重生成）+ `ReadOnlyGrace` 只读宽限擦除** | `ServerMessaging`（`02-NoMergeEpochCASAndDisappearingCleaner-Contract.md`） | `LunarBreezeMessaging`（`01-ConversationAndEpoch-Contract.md`） | 消除多管理员并发改群成员导致密钥分叉，保障离线在途旧消息平滑解密后立即物理清零 |
| **05** | **零社交图谱盲槽加密推送（当前实施档位 A 纪元盲票 + 预留 B+A 接口）+ NSE 30s 自愈** | **独立包 `ServerBlindPush`**（`01-BlindPushSlotAndDispatcher-Contract.md`）+ 第 11 表 `push_blind_subscription` | `LunarBreezeNotificationService`（NSE Target）+ `LunarBreezeNetworking` | 服务端连内存都不存 `user_id -> IM Token` 映射，绑定纪元授权防被踢成员恶意敲钟，同时为长远大群 B+A 混合路由预留好完整契约 |
| **06** | **`2-Byte` 加密密钥指示符（`ki`）+ 4 槽位随机诱饵补齐洗牌** | `LunarBreezeCrypto` + `ServerMessaging` | `LunarBreezeMessaging` | 接收端离线重连跳过 `99.998%` 无关 `ML-KEM-1024` 解封装，且向 DBA 隐藏员工名下真实挂载设备数量（1~4 台等长） |
| **07** | **1v1 纪元内 `HKDF-SHA384` 对称链棘轮 + `1 - u^N` 统计掩蔽周期轮换** | `LunarBreezeCrypto`（`05-MetadataPrivacyAndRatchet-Contract.md`） | `LunarBreezeMessaging` | 零网络往返获得逐条前向保密（Per-Message PFS），外置 `ratchetChainIndex` 无试错快进，且 $N$ 台设备的后台轮换间隔与单设备严格同分布 |
| **08** | **本地加密 POSIX 卷盲签通道 + `SwiftNIO` 单二进制全站强制双中继（`forcedRandomTwoRelay`）+ 对标 GPT/Gemini 独立临时聊天** | `ServerDrive` + **独立包 `ServerSFrameMedia`** + `ServerMessaging` | `LunarBreezeNetworking` + `LunarBreezeMediaVoice` + `LunarBreezeMessaging` | 个人/IM 附件零 `user_id` 访问日志；100% 隐藏员工家庭/差旅通话公网 IP 并承载 `AAC-ELD 320kbps`；临时无痕聊天结束或闲置 `24h` 整会话连根灰飞烟灭且普通聊天 0% 误删风险 |

---

## 3. 服务端规划专册导航索引（`00` ~ `05` + `packages/`）

| 编号 | 文件名 | 核心涵盖内容 |
| :--- | :--- | :--- |
| **00** | `00-SERVER-MASTER-PLAN.md` | 本文件：服务端五大铁律、非 Session 节点三边界、8 大模块化借鉴矩阵、Server ADR 与 **7 大核心架构议题拍板定案总表** |
| **01** | `01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md` | Linux `CCryptoBoringSSL` `ML-KEM-1024`、L2 三轨网关、L3 盲发件人/零知识撤回/盲槽推送、L4 主密钥落盘、SAS 配对与 SEV-SNP/TDX |
| **02** | `02-SERVER-DATABASE-SCHEMA-SPEC.md` | **服务端 41 张持久化物理表全景**（36 张业务表 + 5 张后量子/配对/零外键盲槽推送底座表，含无 `sender_id` 的 `im_message`） |
| **03** | `03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md` | **`Hummingbird 2 + SQLKit` 20 包四层无环 DAG**、物理零嵌套三目录与 Xcode 27.2 新建参数、Linux 容器 `jemalloc` 构建、中间件管线与双锚点编排拓扑 |
| **04** | `04-SERVER-ROADMAP-AND-VERIFICATION.md` | 服务端五阶段交付路线图与红队攻防验收门禁（含零社交图谱盲检、`256B` 填充断言、纪元 `409` 并发锁压测） |
| **05** | `05-SERVER-MODULAR-PACKAGES-INDEX.md` | 本目录 `./packages/` 下全部 **17 个服务端专属独立 Package 文件夹（41 份分模块 Swift 6 接口契约 `.md` 文件）** 总导航地图 |

---

## 4. 服务端核心架构决策记录（Server ADR）

- **S-ADR-01（Linux `ML-KEM-1024` BoringSSL 汇编内核直通）**：Linux 服务端通过 `apple/swift-crypto` 底层 `CCryptoBoringSSL` C 接口直调 `VAES`/`AES-NI`/ARM64 Crypto 硬件指令执行 `ML-KEM-1024`，与 Apple `CryptoKit` 及桌面 `aws-lc-rs` 100% 字节级互通。
- **S-ADR-02（41 张物理表双模兼容架构）**：生产环境运行 PostgreSQL 16 + Redis 7；单机评估/开发联调模式（`--env standalone`）无缝切换 SQLite + 进程内 Actor 缓存与事件广播总线。
- **S-ADR-03（`.lbvault` 仅本地加密 POSIX 挂载卷 + 个人/IM 分级盲签通道）**：物理块存储确定为**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）**，不引入 S3 / MinIO / RustFS 外部对象存储容器；同时保留 `ServerDrive` 边缘流式验签层——IM 附件与 `PERSONAL` 个人云盘强制走 `X-LB-Blind-Pubkey / Ts / Sig` 零 `user_id` 日志盲签通道，`DEPT / SHARED` 走 L2 会话鉴权与审计留痕。
- **S-ADR-04（`SwiftNIO` 单二进制双栈 SFrame 盲转发 + 全站默认强制 `forcedRandomTwoRelay` + `AAC-ELD 320kbps`）**：无需外挂 `coturn`/开源 SFU 容器，`ServerSFrameMedia` 直接内置 `SwiftNIO` `UDP + TLS 1.3 TCP 443` 双栈盲转发核（支持 `--role media-relay` 独立无状态边缘扩展）；全站通话默认强制锁定 `forcedRandomTwoRelay`（随机双选节点 + 信令层硬剥离一切直连 IP 候选），原生透明承载端侧 `AAC-ELD 48kHz 192~320kbps` 加密帧。
- **S-ADR-05（Docker 专网 Real-IP 收敛与内网专属脱敏 `/metrics`）**：容器编排固定 `172.29.0.0/24` 桥接网段，`RealIPGuardMiddleware` 仅信任 `127.0.0.1` 与网关容器 IP；结构化日志 100% 零 PII，Prometheus `/metrics` 仅绑定内网且零业务标识标签。
- **S-ADR-06（服务端 17 个纯粹单一职责独立 SwiftPM Packages + 39 独立 Git 物理零嵌套三目录拓扑）**：全栈 37 个 Package（`Shared` 3 + `Client` 17 + `Server` 17，每个包均勾选独立 `.git`）统一归入非 Git 文件夹 `<WORKSPACE_ROOT>/LunarBreezePackages/`，配合 `LunarBreezeServer.xcodeproj`（`macOS -> Command Line Tool`，默认 `nonisolated`）与 `Deploy/LinuxBuild/stage_linux_build.sh`（`swift:6.4-noble` -> `swift:6.4-noble-slim` + `libjemalloc`）实现 Mac 原生断点调试与 Linux 零越界编译。
- **S-ADR-07（零社交图谱盲发件人 `im_message`、禁合并纪元 CAS 与档位 A 纪元盲票推送）**：移除 `im_message` 外层明文 `sender_id/mentions/reactions` 改用 `256B` 填充密文与 `32B recall_commitment` 零知识撤回；群纪元更新强制数据库原子 CAS（并发返 `409`）；`ServerBlindPush` 当前仅实施**档位 A（客户端附带纪元授权盲票 + 系统助手专用第 2 盲槽，踢人推进 `epoch` 后旧盲票立即作废）**，并在协议层预留长远「档位 B + A 按需混合」扩展接口。
- **S-ADR-08（`Hummingbird 2 + swift-service-lifecycle + SQLKit` 替代 Vapor 4 与 Fluent ORM）**：弃用 Vapor 4 的旧 `EventLoopFuture` 桥接与 Fluent `@Model final class` 引用类型反射，全工程采用 100% `Sendable struct` 值类型、零缓冲 `AsyncSequence<ByteBuffer>` 流、编译级仅接受 `SQLQueryString` 参数化查询、静态 `DBSchema` 表列名常量同源绑定 L4 `AAD`，以及预分配主键单次原子 `INSERT`，彻底消除明文在 ARC 堆上的不可控滞留与 `SELECT *` 越权解密。
- **S-ADR-09（生产强制「本机 TPM 2.0 四层 PCR 半片 ⊕ 机房独立内网盲哨兵半片」双机硬件锚点 + Shamir `2-of-3` 0-RTT 熔断兜底）**：`--env prod` 生产环境硬性要求本机 `/dev/tpmrm0`（校验 `PCR 0,2,4,7,8,9,15`）与机房独立内网盲哨兵（McCallum-Relyea 盲化密钥交换）双机锚点同时通过才允许 `< 30ms` 断电无人值守自动恢复主密钥；单机缺哨兵、整机被抱出机房、拔盘克隆或篡改二进制一律退守 `SEALED` 锁定态，等待管理员 Shamir `2-of-3` 0-RTT 解锁与 `Re-seal`。
- **S-ADR-10（对标 GPT/Gemini 的独立临时无痕聊天 `TEMPORARY_*` 与分层锁页 `zstd / LZMA2` 安全压缩 & 一致性重压缩热备）**：普通持久聊天 100% 不启用阅后即焚（0% 办公历史误删风险）；阅后即焚作为独立临时会话运行（专属 `IM_EPHEMERAL_ATTACHMENT` 附件隔离空间，点击结束或连续闲置 `24h` 整会话连根覆写物理删除）；Wiki/多维表/审批大 JSON 列与云盘白名单未压缩源文件采用锁页 `zstd` 压缩，在线一致性热备（PG 快照 + 本地 POSIX 卷硬链增量）采用 `zstd --ultra / LZMA2 (7z)` 极限重压缩导出单文件加密离线冷备包。

---

## 5. 服务端 7 大核心架构议题拍板定案总表与长远演进路线

> **状态**：经过 `/grill-me` 决策树逐层对齐，全部 7 大服务端议题（及实时分层压缩新需求）**均已 100% 拍板定案并同步落入三域契约**。

| 议题编号 | 最终锁定方案摘要 | 落地契约位置 |
| :---: | :--- | :--- |
| **议题 1** | **Swift 6.4 + `Hummingbird 2`** + 39 独立 Git 物理零嵌套三目录（`/Xcode/LunarBreezePackages/{Shared,Client,Server}` + `LunarBreezeServer.xcodeproj` `macOS Command Line Tool` + `swift:6.4-noble-slim` `jemalloc`） | `03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md` |
| **议题 2** | **方案 B**：弃用 Fluent ORM 引用对象，100% 走 `SQLKit.SQLQueryString` 参数化查询 + `Sendable struct` + `DBSchema` 静态列名绑定 AAD + 预分配主键单条原子 `INSERT` | `packages/ServerPersistence/01-DatabaseMigrationsAndPool-Contract.md` |
| **议题 3** | **生产强制双机锚点（C+B 强化版）**：`prod` 必须同时具备「本机 TPM 2.0 四层 PCR 半片 ⊕ 机房独立内网盲哨兵半片」才自动恢复，缺一即 `SEALED` 等待 Shamir `2-of-3` 0-RTT 手动解锁 | `01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md`、`packages/ServerCryptoGateway/02-*` |
| **议题 4** | **当前只实现档位 A**（客户端带纪元盲化授权票据防被踢成员空敲钟 + 系统助手第 2 盲槽）；**长远规划预留「档位 B+A 按需混合」接口**（大群易失内存 HMAC 混淆路由 + 绝密 1v1 档位 A） | `packages/ServerBlindPush/01-*`、`04-SERVER-ROADMAP-AND-VERIFICATION.md` |
| **议题 5** | **仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）** + IM/个人盘强制 `X-LB-Blind-*` 盲签流式通道 + 云盘白名单源文件透明分块 `zstd` 压缩 | `packages/ServerDrive/01-*`、`LunarBreezeCrypto/04-*` & `06-*` |
| **议题 6** | **`SwiftNIO` 内置单二进制双栈（`UDP + TLS-443`、`--role media-relay`）盲转发 + 全站默认强制 `forcedRandomTwoRelay` + `AAC-ELD 48kHz 192~320kbps` / 语音条 `AAC-LC 256kbps`** | `packages/ServerSFrameMedia/01-*`、`LunarBreezeMediaVoice/02-*` & `03-*` |
| **议题 7 & 压缩** | **独立临时无痕聊天**（普通聊天恒不启用，点击结束或闲置 `24h` 整会话连根无痕抹除）+ 锁页 `zstd` 实时压缩（合并转发/Wiki/多维表/审批 JSON）+ 零 PII 日志/内网 `/metrics` + `PG + POSIX 硬链` 经 `zstd --ultra / LZMA2` 重压缩离线冷备 | `packages/ServerMessaging/*`、`packages/ServerSettings/01-*`、`LunarBreezeCrypto/06-*` |
