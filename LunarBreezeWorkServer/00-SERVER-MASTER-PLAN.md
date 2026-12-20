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
   - 服务端自身拆分为 **17 个纯粹单一职责独立 SwiftPM Packages + 同源复用 3 个 L0 共享 Packages（全栈 37 个独立 `Package.swift` 收敛于单一顶层 `.git` 组件仓 `LunarBreezePackages/{Shared,Client,Server}`，服务端主仓为纯可执行 `Package.swift` `LunarBreezeServer`）**，Linux 容器挂载 `jemalloc`（配置 `cap_add: [IPC_LOCK]` 与 `ulimits.memlock: -1`）后空载内存仅 **`20~35MB`**。
2. **与客户端 100% 同源共享 L0 核心三包（零双栈翻译、零序列化漂移）**：
   - 直接依赖 `<WORKSPACE_ROOT>/LunarBreezePackages/Shared/` 中的 **`LunarBreezeCrypto`**、**`LunarBreezeModels`**、**`LunarBreezeEngines`**（契约副本见 `../LunarBreezeWorkInterfaces/packages/`），同源共享 PQ-Hybrid、`CompressedSecurePayload`、`SecureKeyedBufferBatch`、`256B/1024B` 填充、`2B` 密钥指示符、`Argon2id` SAS、锁页 `zstd` 安全压缩管线、**全栈 100% 跨网 `Codable` DTO（43 表）**、RBAC 纯函数、`18` 位 `HALF_UP` 22 函数 `FormulaEvaluator` 与 `MiniXLSX`（四类文档三路合并核在客户端执行，服务端对云盘零文档解析）。
3. **L2 后量子网关防重放 + L3 全云盘与 IM 零明文盲存储（含独立临时聊天与云盘冲突 PR）+ L4 生产双机硬件锚点密文落盘**：
   - **L2 网关层**：统一拦截处理 0-RTT 后量子首包（独立去重池 + 解密前后双级限流）、已登录双向 AEAD 信封（`(connEpochNonce, streamKind, seq)` `2048` 位滑动位图）与 `.lbvault` 本地加密 POSIX 卷分块流帧（**彻底废除 `X-LB-Blind-*` 伪盲签，全数据面统一采用控制面签发的短期 `X-LB-Capability` Header 票据**；`PERSONAL` 盘与 `IM_*` 强制零 `user_id` 访问日志，IM 附件凭 E2EE 内嵌的根密钥派生 `objectProofHMAC` 零查归属表换取流票据）；
   - **L3 零社交图谱与全云盘 `[L3 E2EE]` 盲存储**：`im_message` 采用 Sealed Sender 零 `sender_id` 落库 + 全字段内层签名 + `256B` 填充 + `recall_commitment` 零知识撤回 + 1v1 每设备自生单向发送链（`SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID`）；**全三层企业云盘（`PERSONAL / DEPT / SHARED`）、空间纪元信封（`drive_space_key_envelope`）与冲突合并请求（`drive_pull_request`）100% 为服务端零明文 `[L3 E2EE]`**（第 14/42 表启用持久化 `rotation_required` 脏纪元写屏障，强制事务消费第 35 表 `drive_chunk_upload` + 孤儿块租约 GC，分享绑静态版本，`PERSONAL` PR 硬限本人裁决，OnlyOffice 标 `Reserved Option` 不执行）；推送采用可轮换 `SYSTEM_BOT_ONLY` 受限证书 + L4 绑定第 2 盲槽 + 档位 A 纪元盲票（去重 + 单槽 `3s` 冷却）；独立临时聊天（`TEMPORARY_*`）结束或闲置 `24h` 整会话连根无痕抹除；
   - **L4 生产强制双机锚点、锁页 `zstd` 填充落盘与按需热投影索引**：`--env prod` 生产硬性要求「本机 TPM 2.0 四层 PCR（`PCR 15` 走 `TPM2_PolicyAuthorize`）半片 ⊕ 机房内网盲哨兵（钉死 JWK 指纹）半片」双锚点与 `vault_keyring.envelope` 自动恢复，缺一即 `SEALED` 生成内存临时 PQ 公钥 + `TPM2_Quote`（异机双高管签认 `EK->AK` 换锚）等待双高管分步签名投递 Shamir `2-of-3` 解锁；审批/多维表/Wiki/大 JSON 列经 `<= 128KB` 锁页 `zstd` 压缩 + `256B/1024B` 填充后加密落盘，并在服务端锁页内存维护 `15min` 按需热投影索引消除 `/api/search` 与多维表过滤 `O(N)` 解密风暴。
4. **机密计算宿主机、进程内存硬化与单二进制自适应双中继实时语音**：
   - 启动首步开启 `prctl(PR_SET_DUMPABLE, 0)`、`RLIMIT_CORE = 0` 与 `SecureBuffer` Slab 锁页池；推荐宿主机开启 **AMD SEV-SNP / SME** 或 **Intel TDX / TME**；
   - `ServerSFrameMedia` 采用 **`SwiftNIO` 内置单二进制双栈（`UDP + TLS-443`，支持 `--role media-relay`）盲转发核**，默认锁定 `forcedRandomTwoRelay`（当 `healthyDistinctNodes == 1` 单机评估或单节点维护时自动平滑回退单节点双栈热备），承载 Apple `AAC-ELD 48kHz 320kbps` 与跨端免专利 `.opus48kFallback510k` 动态重协商加密流。
5. **纯 `SQLKit` 编译级防注入、`HLCInt64` 免查库发号、跨 S3 同会话事务与出站安全零回归**：
   - 数据库读写 100% 锁定 `SQLKit.SQLQueryString` 参数化查询 + 静态 `DBSchema` 表列名常量 + **内存 `O(1)` `HLCInt64IDGenerator` 免查库预生成 `Int64` 主键计算 L4 AAD** + `ParameterizedSQLSession` 双模 `rowWriteLockClause`（消除 SQLite 写事务重入自死锁与 PG 方言报错）；跨 S3 联动统一显式透传 `on session:` + 同事务 Outbox；`ServerOutboundGuard` 落实 IP 钉死直连 Socket 与 SMTP `\r\n\0` 头注入硬拦截。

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
| **03** | **扫码配对 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 双端视觉核验** | `LunarBreezeCrypto` + `ServerAuth`（`02-QRPairingSASAndRevocation-Contract.md`） | `LunarBreezeAuth`（`02-PasskeyAndQRPairing-Contract.md`） | 封死 `300s` 扫码配对窗口内攻击者用 GPU 暴力碰撞快哈希短认证串替换设备公钥的可能 |
| **04** | **群组 `EpochKey` 严禁合并（`409` CAS 重生成）+ `ReadOnlyGrace` 只读宽限擦除** | `ServerMessaging`（`02-NoMergeEpochCASAndDisappearingCleaner-Contract.md`） | `LunarBreezeMessaging`（`01-ConversationAndEpoch-Contract.md`） | 消除多管理员并发改群成员导致密钥分叉，保障离线在途旧消息平滑解密后立即物理清零 |
| **05** | **零社交图谱盲槽加密推送（当前实施档位 A 纪元盲票 + 预留 B+A 接口）+ NSE 30s 自愈** | **独立包 `ServerBlindPush`**（`01-BlindPushSlotAndDispatcher-Contract.md`）+ 第 11 表 `push_blind_subscription` | `LunarBreezeNotificationService`（NSE Target）+ `LunarBreezeNetworking` | 服务端连内存都不存 `user_id -> IM Token` 映射，绑定纪元授权防被踢成员恶意敲钟，同时为长远大群 B+A 混合路由预留好完整契约 |
| **06** | **`2-Byte` 加密密钥指示符（`ki`）+ 4/8 槽位随机诱饵补齐洗牌** | `LunarBreezeCrypto` + `ServerMessaging` | `LunarBreezeMessaging` | 接收端离线重连跳过 `99.998%` 无关 `ML-KEM-1024` 解封装，且向 DBA 隐藏员工名下真实挂载设备数量（1~8 台补齐为 4 或 8 槽位等长） |
| **07** | **1v1 纪元内设备自生单向发送链（`SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID`）+ `1 - u^N` 统计掩蔽周期轮换** | `LunarBreezeCrypto`（`05-MetadataPrivacyAndRatchet-Contract.md`） | `LunarBreezeMessaging` | 根除多端并发发信 `Chain Fork` 死锁，外层不可跨消息聚类设备，零往返获逐条 PFS，且 $N$ 台设备的后台轮换间隔与单设备同分布 |
| **08** | **本地加密 POSIX 卷 `X-LB-Capability` 零日志流鉴权 + `SwiftNIO` 单二进制双栈中继（`forcedRandomTwoRelay` 单机回退）+ 对标 GPT/Gemini 独立临时聊天** | `ServerDrive` + **独立包 `ServerSFrameMedia`** + `ServerMessaging` | `LunarBreezeNetworking` + `LunarBreezeMediaVoice` + `LunarBreezeMessaging` | 个人盘防 IDOR 越权且 IM 附件零 `user_id` 归属日志；100% 隐藏员工通话公网 IP 并承载 `AAC-ELD 320kbps` / `.opus48kFallback510k`；临时无痕聊天结束或闲置 `24h` 连根抹除 |

---

## 3. 服务端规划专册导航索引（`00` ~ `05` + `packages/`）

| 编号 | 文件名 | 核心涵盖内容 |
| :--- | :--- | :--- |
| **00** | `00-SERVER-MASTER-PLAN.md` | 本文件：服务端五大铁律、非 Session 节点三边界、8 大模块化借鉴矩阵、Server ADR、**7 大核心架构议题拍板定案总表**与**已知架构能力边界与威胁模型范围（第 6 节）** |
| **01** | `01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md` | Linux `CCryptoBoringSSL` `ML-KEM-1024`、L2 三轨网关、L3 盲发件人/零知识撤回/盲槽推送、L4 主密钥落盘、SAS 配对与 SEV-SNP/TDX |
| **02** | `02-SERVER-DATABASE-SCHEMA-SPEC.md` | **服务端 43 张持久化物理表全景**（36 张业务表 + 7 张后量子/配对/盲槽推送/云盘空间纪元信封/云盘冲突 PR 表） |
| **03** | `03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md` | **`Hummingbird 2 + SQLKit` 20 包四层无环 DAG**、物理零嵌套三目录与 Xcode 27.2 新建参数、Linux 容器 `jemalloc` 构建、中间件管线与双锚点编排拓扑 |
| **04** | `04-SERVER-ROADMAP-AND-VERIFICATION.md` | 服务端 51 阶段原子交付映射（全栈总纲见 `../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`）、红队攻防验收门禁与长远演进（B+A 混合盲推、`Keyed-FastCDC` 增量去重） |
| **05** | `05-SERVER-MODULAR-PACKAGES-INDEX.md` | 本目录 `./packages/` 下全部 **17 个服务端专属独立 Package 文件夹（42 份分模块 Swift 6 接口契约 `.md` 文件）** 总导航地图 |

---

## 4. 服务端核心架构决策记录（Server ADR）

- **S-ADR-01（Linux `ML-KEM-1024` BoringSSL 汇编内核直通）**：Linux 服务端通过 `apple/swift-crypto` 底层 `CCryptoBoringSSL` C 接口直调 `VAES`/`AES-NI`/ARM64 Crypto 硬件指令执行 `ML-KEM-1024`，与 Apple `CryptoKit` 及桌面 `aws-lc-rs` 100% 字节级互通。
- **S-ADR-02（43 张物理表双模兼容架构）**：生产环境运行 PostgreSQL 16 + Redis 7；单机评估/开发联调模式（`--env standalone`）无缝切换 SQLite + 进程内 Actor 缓存与事件广播总线。
- **S-ADR-03（`.lbvault` 仅本地加密 POSIX 挂载卷 · *原 `X-LB-Blind-*` 盲签条款已由 `S-ADR-12` 统一 `X-LB-Capability` 取代*）**：物理块存储确定为**仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）**，不引入 S3 / MinIO / RustFS 外部对象存储容器；流式读写鉴权已由 `S-ADR-12` 统一收敛为短期 `X-LB-Capability` Header 票据（`PERSONAL` 盘与 `IM_*` 访问日志保持 0 `user_id` 落盘）。
- **S-ADR-04（`SwiftNIO` 单二进制双栈 SFrame 盲转发 + 默认 `forcedRandomTwoRelay` 单机回退 + `AAC-ELD` / 免专利 `Opus` · *Upgraded by S-ADR-13*）**：无需外挂 `coturn`/开源 SFU 容器，`ServerSFrameMedia` 直接内置 `SwiftNIO` `UDP + TLS 1.3 TCP 443` 双栈盲转发核（支持 `--role media-relay` 独立扩展）；默认锁定 `forcedRandomTwoRelay`（单机 `healthyDistinctNodes == 1` 时自动平滑回退单节点双栈热备），透明承载 `AAC-ELD 48kHz 192~320kbps` 与跨端 `.opus48kFallback510k` 加密帧。
- **S-ADR-05（Docker 专网 Real-IP 收敛与内网专属脱敏 `/metrics`）**：容器编排固定 `172.29.0.0/24` 桥接网段，`RealIPGuardMiddleware` 仅信任 `127.0.0.1` 与网关容器 IP；结构化日志 100% 零 PII，Prometheus `/metrics` 仅绑定内网且零业务标识标签。
- **S-ADR-06（服务端 17 个纯粹单一职责独立 SwiftPM Packages · *原 39 独立 `.git` 与 `.xcodeproj` 条款已由 `S-ADR-14` 四大仓 + 纯可执行 `Package.swift` 取代*）**：全栈 37 个独立 `Package.swift`（`Shared` 3 + `Client` 17 + `Server` 17）统一归入单一 `.git` 组件仓 `<WORKSPACE_ROOT>/LunarBreezePackages/`，配合纯可执行 `LunarBreezeServer/Package.swift` 实现 Mac Xcode 直开调试与 Linux `swift:6.4-noble-slim` + `libjemalloc` 100% 同源构建。
- **S-ADR-07（零社交图谱盲发件人 `im_message`、禁合并纪元 CAS 与档位 A 纪元盲票推送 · *Upgraded by S-ADR-13/15*）**：移除 `im_message` 外层明文 `sender_id/mentions/reactions` 改用 `256B` 填充密文与 `48B recall_commitment` 零知识撤回；群纪元更新强制数据库原子 CAS（并发返 `409`）；`ServerBlindPush` 当前仅实施**档位 A（客户端附带纪元授权盲票 + 系统助手专用第 2 盲槽，踢人推进 `epoch` 后旧盲票立即作废）**，并在协议层预留长远「档位 B + A 按需混合」扩展接口。
- **S-ADR-08（`Hummingbird 2 + swift-service-lifecycle + SQLKit` 替代 Vapor 4 与 Fluent ORM）**：弃用 Vapor 4 的旧 `EventLoopFuture` 桥接与 Fluent `@Model final class` 引用类型反射，全工程采用 100% `Sendable struct` 值类型、零缓冲 `AsyncSequence<ByteBuffer>` 流、编译级仅接受 `SQLQueryString` 参数化查询、静态 `DBSchema` 表列名常量同源绑定 L4 `AAD`，以及预分配主键单次原子 `INSERT`，彻底消除明文在 ARC 堆上的不可控滞留与 `SELECT *` 越权解密。
- **S-ADR-09（生产强制「本机 TPM 2.0 四层 PCR 半片 ⊕ 机房独立内网盲哨兵半片」双机硬件锚点 + Shamir `2-of-3` 0-RTT 熔断兜底 · *Upgraded by S-ADR-13/15*）**：`--env prod` 生产环境硬性要求本机 `/dev/tpmrm0`（校验 `PCR 0,2,4,7,8,9,15`）与机房独立内网盲哨兵（McCallum-Relyea 盲化密钥交换）双机锚点同时通过才允许 `< 30ms` 断电无人值守自动恢复主密钥；单机缺哨兵、整机被抱出机房、拔盘克隆或篡改二进制一律退守 `SEALED` 锁定态，等待管理员 Shamir `2-of-3` 0-RTT 解锁与 `Re-seal`。
- **S-ADR-10（对标 GPT/Gemini 的独立临时无痕聊天 `TEMPORARY_*` 与分层锁页 `zstd` 安全压缩 & 密文域外层冷备 · *Upgraded by S-ADR-13/15*）**：普通持久聊天 100% 不启用阅后即焚（0% 办公历史误删风险）；阅后即焚作为独立临时会话运行（专属 `IM_EPHEMERAL_ATTACHMENT` 附件隔离空间，点击结束或连续闲置 `24h` 整会话连根覆写物理删除）；Wiki/多维表/审批大 JSON 列与云盘白名单未压缩源文件采用锁页 `zstd` 压缩，在线一致性热备（PG 快照 + 本地 POSIX 卷硬链增量）采用密文域外层 `zstd --ultra` 极限压缩导出单文件加密离线冷备包。
- **S-ADR-11（全三层企业云盘统一 `[L3 E2EE]` 零文档解析、空间纪元 CAS 与冲突 PR 盲存协同 · OnlyOffice 保留备选不执行 · *Upgraded by S-ADR-13*）**：将 `DEPT`（部门盘）与 `SHARED`（公司公共盘）连同 `PERSONAL` 统一升级为服务端 100% 零明文的 `[L3 E2EE]`；新增第 42 表 `drive_space_key_envelope`（4/8 槽位洗牌空间纪元信封［*Upgraded by S-ADR-13*：已由原 4 槽位扩展为 4/8 槽位，支持 `<= 8` 台设备］，封装每文件独立 `FileKey` 实现调岗/离职免重传懒轮换）与第 43 表 `drive_pull_request`（总表数锁死 **`43` 张**）；服务端不解析任何 `md / xlsx / docx / pptx / 7z / zip` 格式，仅执行 `expected_base_version` 原子 `CAS`（并发返 `409` 驱动客户端本机无感三路合并或转交有空间权限的管理人员 PR 审核）；原 OnlyOffice 方案与 `--profile office` 统一标注为 `Reserved Option`（保留归档，不参与实际编码、测试与部署执行）。
- **S-ADR-12（全数据面 `X-LB-Capability` 统一鉴权、持久脏纪元写屏障与 `WIKI_MEDIA` 实时 ACL 桥接 · *Supersedes S-ADR-03 盲签条款 & Upgrades S-ADR-11*）**：
  1. **废止 `X-LB-Blind-*` 伪盲签，统一 `X-LB-Capability` Header**：控制面核验对象归属/空间权限与第 35 表 `drive_chunk_upload` 租约后，签发绑定 `(storageBlobUUID, allowedMethod, chunkOrByteRange, exp <= 300s, jti)` 的短期网关 HMAC 票据访问轨道三（禁入 URL Query；`PERSONAL` 盘访问日志 0 `user_id` 落盘且 100% 阻断跨用户 `fileID` IDOR 遍历）；IM 附件在 `chunks/init` 时返回由根密钥 `K_root` HKDF 稳定域密钥 `K_im_obj_proof` 计算的持久 `objectProofHMAC` 嵌入 E2EE 消息，转正即置空第 35 表 `user_id`，接收端凭 `objectProofHMAC` 零查归属表换取 `300s` 下载票据；配套 `OrphanBlobLeaseReaperActor` 清扫超时未认领及 `409`/驳回淘汰孤儿块。
  2. **历史/候选块流路由、静态版本分享与个人 PR 保护**：新增 `/api/drive/files/{id}/versions/{versionNo}/download` 与 `/api/drive/prs/{prId}/candidate/download`；`drive_share_link` 强制绑定静态 `(bound_version_no, bound_space_epoch)` 且文件升版必换全新 `32B FileKey`；`PERSONAL` 盘冲突 PR 硬限 `author_user_id` 本人裁决（禁止 `ADMIN` 越权介入）。
  3. **持久化脏纪元写屏障与 `WIKI_MEDIA` 实时桥接**：设备吊销或员工停用/调岗时原子置位第 14 表 `im_conversation.rotation_required = TRUE` 与第 42 表 `drive_space_key_envelope.rotation_required = TRUE`，阻断旧纪元新写入直至在线端完成纪元旋转；宿主向 `ServerDrive` 注入 `WikiMediaAccessAuthorizing` 实时核验 `wiki_space_acl` 后签发 `WIKI_MEDIA` 解密流。
- **S-ADR-13（`TPM2_Quote` 内存临时 PQ 解锁、`TPM2_PolicyAuthorize`、`st_nlink` 热备保护与可轮换受限 Bot 证书链 · *Upgrades S-ADR-04/07/09/10*）**：
  1. **零自举死锁硬件远程证明解锁**：`SEALED` 态在锁页内存现生不落盘的 `EphemeralUnsealPQKeyPair` 并附本机 `TPM2_Quote` 防 MITM（主板损毁异机恢复走**双高管硬件主钥交叉签认新机 `EK -> AK` 换锚仪式**），由两位持片高管分步签名独立投递 Shamir `2-of-3` 分片；钉死 Tang JWK 公钥指纹；`PCR 15` 改用 `TPM2_PolicyAuthorize` 绑定企业发布签名公钥（常规签名升级免人工输分片）；本地维护 `K_root` AEAD 封装的 `vault_keyring.envelope`（保存历代 `mk_v1..mk_vN`）打入冷备归档。
  2. **密文域外层冷备、`st_nlink > 1` 热备保护与生产净库硬锁**：离线冷备全程在密文域打包，对结构化快照/索引流做外层 `zstd --ultra` 压缩、高熵 `.lbvault` 块零解压直通校验（免 `mlock` 百兆明文字典，排除 `IM_EPHEMERAL_ATTACHMENT`）；`secureHeaderOverwriteAndUnlink` 先检 `fstat.st_nlink`，若 `st_nlink > 1`（正被活跃热备硬链引用）严禁原地写零，仅 `unlink` 线上路径并转交热备结束延迟擦除队列；`--env prod` 双层硬禁 `CONFIRM_RESET`（恒返 `403`）。
  3. **受限 Bot 证书链、第 2 盲槽 L4 绑定与网关双级防护**：L4 持久化 `BotKeyPair`，由超管硬件主钥签发可轮换 `KeyUsage = SYSTEM_BOT_ONLY` 受限证书（客户端仅在 `BOT_APPROVAL` 会话接受，硬禁入普通群）；第 2 盲槽投递凭证经 L4 加密存于 `auth_user_device.system_blind_slot_envelope`（吊销即清空）；档位 A 盲票单帧按 `blindSlotID` 去重限额并设 `3s` 单槽冷却窗口；轨道二升级 `(connEpochNonce, streamKind, seq)` `2048` 位滑窗与「解密前粗粒度 IP + 解密后 `(IP, targetKey)`」双级限流（隔离 0-RTT 去重池）；SFrame 中继池在 `healthyDistinctNodes == 1` 时自动平滑回退单节点双栈热备。
- **S-ADR-14（纯可执行 `Package.swift`、`HLCInt64` 免查库发号、跨 S3 同会话事务、L4 热投影与 CRM `5-Pro` · *Upgrades S-ADR-02/06/08*）**：
  1. **纯可执行服务端仓与免查库主键**：`LunarBreezeServer` 锁定为纯可执行 `Package.swift`（`.executable(name: "lb-server", targets: ["LunarBreezeServer"])`，废除服务端 `.xcodeproj` 双重维护）；全栈采用内存 `O(1)` **`HLCInt64IDGenerator`（48-bit 单调毫秒 HLC + 6-bit 节点号 + 9-bit 序列 = 正数 `63-bit Int64`）**预生成主键计算 L4 AAD，彻底废除跨连接查库的 `nextPrimaryKey`。
  2. **双模同会话事务与 L4 锁页热投影**：跨 S3 写库（如审批联动请假与多维表）统一显式透传 `on session: any ParameterizedSQLSession` + 同事务 Outbox 异步发卡，批量审批拆为逐单独立短事务；`ParameterizedSQLSession` 封装双模 `rowWriteLockClause`（PG `"FOR UPDATE"` / SQLite `""`）并以 `epochMillis: Int64` 替代 `NOW()`；L4 压缩列在 `zstd` 后统一补 `256B/1024B` 填充；服务端在锁页内存按需建立 `15min` 自动清零驱逐的热投影缓存（配全局解密信号量）支撑 `/api/search` 与多维表跨页过滤。
  3. **CRM `5-Pro` 与业务闭环**：CRM 严守 `RBAC DataScope`、固化立项 `owner_dept_id`、非管理新建强绑本人，并提供限流 `20 req/min` 的 `HMAC-SHA384` 盲索引（`company_norm_hmac / phone_e164_hmac`）脱敏防撞单接口。
- **S-ADR-15（双盲严格规划审查服务端加固：`SEALED` 态零自举死锁与高管信任根钉扎、第 42 表 `BIGINT`、`_lb_transactional_outbox` 系统表、`48B` 盐化撤回承诺与 S3 读写全闭合）**：
  1. **`SEALED` 态免 L2 证明白名单与高管信任根双钉扎**：`GET /api/admin/vault/unseal/attestation` 纳入 TLS 1.3（双 SPKI Pinning）免 L2 请求封装白名单直接返回 `SealedUnsealAttestationDTO`；`SEALED` 态下 `POST /api/admin/vault/unseal/share` 与 `POST /api/admin/vault/reanchor` 统一由内存一次性 `EphemeralUnsealPQKeyPair` 解封 0-RTT 首包；持片高管法定仲裁根公钥集 `[(executiveUserID, ed25519Pub32B)]` 同时钉扎于受 `PCR 15 TPM2_PolicyAuthorize` 保护的镜像只读配置与 `vault_keyring.envelope` 的 AEAD `AAD` 头（根除异机空库恢复 SQL 死锁与明文表篡改旁路）。
  2. **Schema 64 位对齐、系统 Outbox 表与密钥流闭环**：第 42 表 `drive_space_key_envelope.dept_id` 修正为 `BIGINT NOT NULL DEFAULT 0`；第 43 表补入 `pr_encrypted_meta_blob BYTEA NOT NULL`；第 16 表 `recall_commitment` 升级为完整 `48B` 盐化 `SHA-384` 且 `ratchet_chain_index` 异或掩码反聚类；与 `_lb_schema_migrations` 并列登记系统表 `_lb_transactional_outbox`；`/api/auth/pairing/ack` 移归轨道二强验 `caller.deviceID`；`WIKI_MEDIA` 经 L4 封存 `fileKey` 并在授权换票回传；补齐 `ServerCRM / ServerApproval / ServerWiki / ServerBitable / ServerAttendance / ServerWorkspace / ServerDrive` 对称查询与鉴权参数及 `noble-slim` 运行时动态库清单。
- **S-ADR-16（16 路并行三阶工程与安全推演服务端终审闭环：配对 `consume` PoP 验签、盲槽旋转时间戳防吊销 TOCTOU、离线冷备物理过滤临时会话四表、`.deferred_wipe` 原子隔离擦除与 CRM `.selfOnly` 调岗隔离）**：
  1. **配对 `consume` PoP、脏纪元旋转防 TOCTOU 与 1v1 幂等去重**：第 10 表分离长期设备双公钥与一次性配对公钥并补 `claimed_device_id`，`consume` 强制核验子设备 `sender_signing_pub` Ed25519 PoP 签名（封死偷拍二维码劫持会话与抢发 `ACK`），未 `ACK` 会话仅放行 `/pairing/ack`；第 42 表补 `dirty_since_epoch_ms`，`rotateEpochCAS` / `rotateDriveSpaceEpochCAS` 强验 `dirty_since_epoch_ms <= directorySnapshotEpochMs` 防并发吊销被盲槽旋转误清零，调岗/缩权反查第 42 表批量置脏；第 14 表补 `direct_pair_key` 实现 1v1 单聊幂等复用。
  2. **离线冷备排除临时会话四表、`.deferred_wipe` 原子硬链擦除与静态分享 `boundVersionNo`**：`exportEncryptedColdBackupStream` 先建 `.lbvault` 硬链屏障再开 PG `REPEATABLE READ`，并在 SQL 转储中硬性排除 `TEMPORARY_*` 会话在表 `09/14/15/16` 的全部行（防历史冷备磁带复原临时聊天）；`secureHeaderOverwriteAndUnlink` 先同卷原子 `rename(2)` 至 `blobs/.deferred_wipe/` 阻断并发 `link(2)` TOCTOU 并保留受控路径，待 `st_nlink == 1` 覆写首部后 `unlink`；`createShareLink` 补入 `boundVersionNo: Int` 并硬禁 `.wikiMedia/.im*`；第 35 表补 `wiki_space_id` 且 `WIKI_MEDIA` 上传强验 `canUserEditWikiSpace`。
  3. **CRM `.selfOnly` 部门锁定与业务边界精修**：CRM `DataScope.selfOnly` 收紧为 `owner_id == caller AND owner_dept_id == callerDeptID`（封死销售调岗后解封原部门未改派客户底牌），第 06 表拆为双单列盲索引并对空手机号写主键绑定哨兵；公开表单写库前按 `writableFields` 白名单过滤并触发公式初算与热投影同步（外部 `session != nil` 采用写失效）；`ServerBlindPush` 锁死跨轨 `slot_kind` 隔离，3+ 中继节点按 `roomID` 锚定主备双中继。
- **S-ADR-17（跨层契约深挖与专册旧口径清零终审：PG `UInt16` 无损 `INT` 扩容、表 `08/32/33/36` 列边界与 `IM_*/WIKI_MEDIA` 租约转正防误删、轨道一/三路由闭环、严格 `<` 脏纪元防同毫秒 TOCTOU、`ServerMessaging` 群操作补全与 `ServerCRM` `.selfOnly` 部门锁定）**：
  1. **Schema 64/32 位无损对齐、补列与表 33 边界**：第 09/16/42 表 `key_indicator` 与第 16 表 `blinded_chain_id` 由 `SMALLINT` 扩容为 `INT`（无损承载 L0 `UInt16` `0...65535`，消除 PG `INT2 >= 32768` 有符号溢出崩溃）；第 08 表补齐 `key_usage` 与 `signed_by_user_id BIGINT NULL`、第 32 表补齐 `parent_folder_id BIGINT NULL`、第 36 表补齐 `fence_mode VARCHAR(24) NOT NULL DEFAULT 'soft_gps_wifi'`；第 33 表 `drive_file_version` 硬锁定仅归档 `PERSONAL / DEPT / SHARED` 三层正式云盘历史版本，严禁写入 `WIKI_MEDIA` 与 `IM_*` 不可变附件。
  2. **轨道一/三路由闭环、停用/吊销阻断与租约防 Reaper 误删**：轨道一 0-RTT 白名单从 `/api/auth/passkey/*` 收敛为 `/api/auth/passkey/assertion/*`（凭证管理 `/api/auth/passkey/credentials*` 归轨道二），`verifyAssertionAndIssueSession` 强校验 `user.status == .active && device.revoked_at == nil`；轨道三流帧与 Wire 总契约补齐 IM 免归属下载端点 `GET /api/drive/blobs/{storageBlobUUID}/download`（凭 `objectProofHMAC` 换票）；第 35 表锁定 `status` 状态机约束（`'UPLOADING' | 'COMPLETED' | 'CLAIMED' | 'EXPIRED'`），`IM_*` 与 `WIKI_MEDIA` 在 `completeChunkUpload` 同事务置 `status = 'CLAIMED', claimed_at = epochMillis` 防 `OrphanBlobLeaseReaperActor` 误删已转正块；PR 模式 ② 整版采纳同步调 `LocalPOSIXBlobStoring.blobByteSize` 更新表 32/33 `size_bytes`，`createShareLink` 补全 `caller` 空间读权与 `trashed == false` 校验。
  3. **严格 `<` 脏纪元防同毫秒 TOCTOU、`revokeDevice` 置脏、群闭环与 `.selfOnly` 部门锁定**：`OrgAndDirectoryManaging.listActiveVerifiedDevices` 的 `snapshotEpochMs` 取自只读事务提交可见后的单调毫秒时间戳，与 `rotateEpochCAS`、`addGroupMembers`、`rotateDriveSpaceEpochCAS` 统一强校验严格小于 `dirty_since_epoch_ms < directorySnapshotEpochMs`；`revokeDevice` 显式接收 `epochMillis` 并同事务原子置位第 14/42 表 `rotation_required = TRUE, dirty_since_epoch_ms = epochMillis`；`ServerMessaging` 补全 `addGroupMembers`（接 `directorySnapshotEpochMs` + CAS 清脏位）与 `updateGroupAnnouncement`（干净纪元 CAS 更新 `[L3 E2EE]` 群公告），并新增 `.invalidEphemeralAttachmentBinding` 校验 `IM_EPHEMERAL_ATTACHMENT` 仅唯一归属当前临时 `conversationID`；`ServerCRM` `updateContact` / `transitionContactStage` / `deleteContact` 补全 `callerDeptID`，写锁强验 `.selfOnly` 与 `.deptOnly` 均满足 `row.owner_dept_id == callerDeptID` 调岗隔离；同步清零 `00`/`01` 专册旧口径与裸 `FOR UPDATE` 表述。

- **S-ADR-18（服务端 S1/S2 拆阶与 S3 逐域先后端焊死 51 阶段串行路线 · *Upgrades `04-SERVER-ROADMAP-AND-VERIFICATION.md`*）**：
  - 将服务端交付从原粗粒度 5 阶段拆细重构至全栈 **第 01 ~ 51 阶段** 原子级路线（总纲见 `../LunarBreezeWorkInterfaces/02-FULLSTACK-STAGED-EXECUTION-ROADMAP.md`）：① **重型底座先分阶焊死**：L0 `Crypto/Models/Engines`（01~07 阶段）、S1 `ServerPersistence`（08 阶段）-> `ServerCryptoGateway` 拆 L4 双机锚点（09 阶段）与 L2 三轨网关/双级限流（10 阶段）-> `ServerOutboundGuard`（11 阶段）-> S2 `ServerBlindPush`（12 阶段）与 `ServerSFrameMedia`（13 阶段）；② **12 个 S3 业务包逐个独立成阶先于客户端 L3 真机联调**：`ServerAuth`+最小 `lb-server`（22）-> `ServerOrg`（24）-> `ServerSettings`（26）-> `ServerMessaging`（28）-> `ServerDrive`（32，同步实装 `ServerMessaging` 附件清理桥接）-> `ServerWiki`（35，同步实装 `WikiMediaAccessAuthorizing`）-> `ServerAttendance`（37）-> `ServerCalendar`（39）-> `ServerBitable`（41）-> `ServerApproval`（43，零假桩同会话联动已焊死的考勤/多维表及 Bot/Webhook）-> `ServerCRM`（45）-> `ServerWorkspace`（47，覆盖全部 5 类已就绪 L4 资产）-> 生产 `noble-slim` 双机锚点混沌终验（51）。

---

## 5. 服务端 7 大核心架构议题拍板定案总表与长远演进路线

> **状态**：经过 `/grill-me` 决策树与全域交叉核验审计复核，全部服务端核心议题均已 **100% 拍板定案并同步落入三域契约**。

| 议题编号 | 最终锁定方案摘要 | 落地契约位置 |
| :---: | :--- | :--- |
| **议题 1** | **Swift 6.4 + `Hummingbird 2`** + 37 个独立 `Package.swift` 单一顶层 `.git` `LunarBreezePackages/{Shared,Client,Server}` + 纯可执行 `LunarBreezeServer/Package.swift` (`lb-server`) + `swift:6.4-noble-slim` `jemalloc` (`IPC_LOCK`) | `03-SERVER-ARCHITECTURE-AND-MODULES-SPEC.md` |
| **议题 2** | **纯 `SQLKit` + `HLCInt64` 同会话事务**：弃用 Fluent ORM，100% `SQLQueryString` + `Sendable struct` + `HLCInt64IDGenerator` 免查库预生主键绑 AAD + `ParameterizedSQLSession` 双模 `rowWriteLockClause` | `packages/ServerPersistence/01-DatabaseMigrationsAndPool-Contract.md` |
| **议题 3** | **生产双机锚点（`4-Pro` 强化版）**：`prod` 强制「TPM 2.0 `TPM2_PolicyAuthorize` 半片 ⊕ 钉死指纹盲哨兵半片」+ `vault_keyring.envelope`，`SEALED` 走内存临时 PQ + `TPM2_Quote`（异机双签换锚）+ 分步投递 Shamir `2-of-3` | `01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md`、`packages/ServerCryptoGateway/02-*` |
| **议题 4** | **当前实现档位 A（去重 + 单槽 `3s` 冷却）+ L4 绑第 2 盲槽 + 可轮换 `SYSTEM_BOT_ONLY` 受限证书**；预留长远「档位 B+A 按需混合」接口 | `packages/ServerBlindPush/01-*`、`packages/ServerMessaging/03-*` |
| **议题 5** | **仅本地加密 POSIX 卷（`LocalPOSIXBlobBackend`）** + 全数据面统一短期 `X-LB-Capability` Header（废除 `X-LB-Blind-*`，消费第 35 表租约 + 孤儿块 GC）+ `29B` 物理块 AAD 解耦版本号 + `32KB` 偏移表 | `packages/ServerDrive/01..02-*`、`LunarBreezeCrypto/04-*` & `06-*` |
| **议题 6** | **`SwiftNIO` 单二进制双栈（`UDP + TLS-443`、`--role media-relay`）盲转发 + 默认 `forcedRandomTwoRelay`（单机自动回退）+ Apple `AAC-ELD 320kbps` / 跨端免专利 `.opus48kFallback510k`** | `packages/ServerSFrameMedia/01-*`、`LunarBreezeMediaVoice/02-*` & `03-*` |
| **议题 7 & 压缩** | **独立临时无痕聊天**（结束或闲置 `24h` 连根抹除）+ 锁页 `zstd` + `256B/1KB` 填充（转发/Wiki/多维表/审批 JSON）+ `st_nlink > 1` 延迟抹零护热备 + 密文域外层 `zstd --ultra` 冷备 + `--env prod` 硬禁 `CONFIRM_RESET` | `packages/ServerMessaging/*`、`packages/ServerSettings/01-*`、`LunarBreezeCrypto/06-*` |

---

## 6. 已知架构能力边界与威胁模型范围（`CB-01 ~ CB-10` 服务端对齐备案）

> **边界声明原则**：本节明示既定架构取舍、物理/OS 资源上限与密码学威胁模型边界，与客户端总纲（`00-CLIENT-MASTER-PLAN.md`）及跨网总契约（`../LunarBreezeWorkInterfaces/01-CLIENT-SERVER-WIRE-API-CONTRACT.md` 第 4 节）保持端云同源编号对齐；以下各项属于**有意为之的设计边界而非工程缺陷**，禁止将其混同为 Bug 进行破坏性架构魔改。

1. **`[CB-01]` 全三层云盘与 IM `[L3 E2EE]` 零服务端文档解析、全文搜索与预览边界**：
   - `PERSONAL / DEPT / SHARED` 云盘与 `im_message` 100% 为服务端盲存密文，服务端故意不提供服务器侧全文检索、OCR、Office 在线转码或文档内容预览（原 OnlyOffice 方案已标注为 `Reserved Option` 不参与执行），彻底消除服务端明文文档攻击面；云盘与 IM 全文检索由客户端锁页内存 `ProtectedMemorySearchIndex` 与服务端 L4 热投影索引联邦完成。
2. **`[CB-02 / CB-04 / CB-05]` 端侧三路合并、受管热集与 iOS NSE 资源上限对齐边界**：
   - 与客户端总纲对齐，端侧 `.7z` 仅执行 `<= 4 MiB` 锁页流式读头判冲、`>= 20 MiB` 额外工作集阈值的重型 OOXML 不做端侧内存重打包而直接转交 Mode ② 整版 PR；桌面端仅同步 `<= 2GiB / 30min` 受管热集；iOS `NotificationServiceExtension` 受系统 `24 MiB` / `30s` 限制仅执行只读 `peek` 解密预览，硬禁挂载 `SwiftData` 或推进持久化棘轮（由主端唤醒后补齐同步）。
3. **`[CB-03]` 档位 A 盲槽推送与 `4/8` 槽位防放大边界**：
   - 单用户活跃设备硬上限 `<= 8` 台（`K_max = 2`），密钥信封统一按 `4` 或 `8` 槽位补齐洗牌以向 DBA 隐藏真实设备数且避免多设备空间线性放大；档位 A 单帧 `offlineBlindPushTickets` 硬限 `<= 512` 张并实施单盲槽 `3s` 合并冷却（`NX PX 3000`），主动在万人级超大群瞬时广播吞吐与防止万倍 APNs 放大轰炸之间选择防放大优先（长远已预留「档位 B+A 按需混合」扩展协议）。
4. **`[CB-06]` `SEALED` 态 TLS 双 SPKI 钉扎白名单自举边界**：
   - `GET /api/admin/vault/unseal/attestation`、`/api/health` 与内网专属 `/metrics` 免 L2 请求封装属显式白名单，受 TLS 1.3 双 SPKI Pinning（与内网隔离）保护；`attestation` 仅返回硬件远程证明 `TPM2_Quote` 与内存一次性 `EphemeralUnsealPQPublicKey`，不暴露任何业务密文或密钥，用于解决 `SEALED` 态首包密码学自举死锁。
5. **`[CB-07]` `ServerSFrameMedia` `forcedRandomTwoRelay` 单机自适应回退边界**：
   - 默认锁定房间级锚定双节点随机盲转发以隐藏员工通话公网 IP；当处于单机评估模式或节点维护导致 `healthyDistinctNodes == 1` 时自动平滑回退为单节点双栈（`UDP + TLS-443`）热备（依然 100% 剥离客户端直连 IP），保证通话连续可用，此单机回退模式下不提供物理双跳拓扑隔离。
6. **`[CB-08]` `29B` 物理块 AAD 解耦版本号与 `O(1)` 历史版本回滚边界**：
   - `.lbvault` 块级 `29B` AAD 绑定不可变 `(storageBlobUUID, plainChunkLen, chunkIndex, flags)` 而不绑定逻辑 `fileVersion`，支持历史版本回滚与 PR 模式 ② 整版采纳免重传 `O(1)` 切换 `storage_key`；该边界严格依赖「每次升版必换全新随机 `32B FileKey`、独立 `"LBVE-META-V1"` 头部及分享链接固化静态 `(bound_version_no, bound_space_epoch)`」组合不变量维持前向/后向隔离。
7. **`[CB-09 / CB-10]` L4 `15min` 锁页热投影与硬件双锚点/机密计算 vs Ring-0/物理攻击边界**：
   - L4 域资产（审批、多维表、Wiki、考勤、日程、CRM）在服务端受控运行时按 RBAC `DataScope` 瞬时加解密，并在锁页内存按需维护 `15min` 自动清零驱逐热投影缓存以消除 `/api/search` 与跨页过滤的 `O(N)` 解密风暴；`--env prod` 依靠「TPM 2.0 `TPM2_PolicyAuthorize` + 机房内网盲哨兵」防御离线拔盘、偷机与镜像篡改，推荐宿主机开启 AMD SEV-SNP / Intel TDX 对抗 Hypervisor 内存快照，**但 L4 威胁模型明示不包含已被攻破的运行期 Linux Ring-0 内核态 Rootkit、无硬件内存加密（SEV-SNP/TDX）条件下的在线物理总线探测或终端屏幕外部相机物理拍屏**（极高敏沟通与文件应存放于服务端零密钥的 `[L3 E2EE]` IM 与全三层云盘）。
8. **`[CB-09 细化]` CRM 摘要列分级与脱敏查重边界**：
   - 第 06 表 `crm_contact` 中 `company_name`、`contact_name`、`owner_name`、`stage`、`owner_id`、`owner_dept_id` 与双单列盲索引 `company_norm_hmac`、`phone_e164_hmac` 为支撑立项防撞单与列表筛选的有意设计元数据列，仅 `phone`、`email`、`notes` 执行 `[L4 Enc]`；跨部门 `checkDuplicateContact`（限流 `20 req/min`）有意仅返回 `exists` 与归属人姓名且 `0` 明文泄露手机号、邮箱或跟进备注，属于既定业务防撞单与 RBAC 隔离取舍。
