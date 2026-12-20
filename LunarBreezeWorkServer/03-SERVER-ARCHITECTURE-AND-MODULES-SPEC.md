# 03 · Swift 6.4 + Hummingbird 2 服务端 20 包架构、四大仓拓扑、Linux 构建与双锚点专册

> **目标**：基于 **Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + `SQLKit`（弃用 Vapor 4 与 Fluent ORM）**，以 **3 个同源共享 L0 包 + 17 个服务端专属独立 SwiftPM Packages（收敛于单一顶层 `.git` 组件仓 `LunarBreezePackages/{Shared,Server}`）+ 纯可执行薄壳 `LunarBreezeServer/Package.swift` (`lb-server`)** 完整替代原版 `<legacy.office>.*` 全部 15 个子包（115 个顶层类），空载内存仅 **`20~35MB`**。  
> **逐包详细契约导航**：见 [`05-SERVER-MODULAR-PACKAGES-INDEX.md`](./05-SERVER-MODULAR-PACKAGES-INDEX.md) 及 `./packages/<ServerPackageName>/`。

---

## 1. 服务端 20 包四层单向无环拓扑（DAG）与原版映射

> **铁律**：上层只能依赖下层，**12 个 S3 单一职责业务包之间 0 横向直接 `import`**（跨业务写库协同统一显式透传 `on session: any ParameterizedSQLSession` + 同事务 Outbox 或由宿主 `LunarBreezeServer` 注入协议如 `WikiMediaAccessAuthorizing` 解耦）。

```mermaid
flowchart BT
    subgraph L0["L0 · 跨端零 UI 同源共享核（3 包 · nonisolated · Client & Server 100% 共享）"]
        L01["01. LunarBreezeCrypto（Slab锁页池/线性批容器/填充/1v1子链/Argon2id/zstd）"]
        L02["02. LunarBreezeModels（全栈100%跨网Codable DTO/43表/RBAC纯函数）"]
        L03["03. LunarBreezeEngines（18位HALF_UP 22函数公式/WikiBlock/MiniXLSX）"]
        L02 --> L01
        L03 --> L01 & L02
    end

    subgraph S1["S1 · 服务端安全网关与持久化底座（3 包 · nonisolated / actor）"]
        SP01["04. ServerCryptoGateway（L2 2048滑窗&X-LB-Capability/TPM2_Quote双锚点/双级限流）"]
        SP02["05. ServerPersistence（43表双模迁移/HLCInt64发号/双模rowWriteLockClause/Redis）"]
        SP03["06. ServerOutboundGuard（IP直连SsrfGuard/HMAC Webhook/防CRLF注入SMTP）"]
        SP01 --> L01 & L02
        SP02 --> L01 & L02
        SP03 --> L01 & L02
    end

    subgraph S2["S2 · 零元数据隐私推送与实时媒体基础设施（2 包 · nonisolated / actor）"]
        SP04["07. ServerBlindPush（档位A盲票去重&3s冷却 + L4绑第2盲槽）"]
        SP05["08. ServerSFrameMedia（单二进制双栈SFrame + forcedRandomTwoRelay单机回退）"]
        SP04 --> SP01 & SP02
        SP05 --> SP01 & SP02
    end

    subgraph S3["S3 · 12 个纯粹单一职责服务端业务 Package（平级 0 横向依赖）"]
        SP06["09. ServerAuth"]
        SP07["10. ServerOrg"]
        SP08["11. ServerSettings"]
        SP09["12. ServerWorkspace"]
        SP10["13. ServerMessaging"]
        SP11["14. ServerApproval"]
        SP12["15. ServerBitable"]
        SP13["16. ServerWiki"]
        SP14["17. ServerDrive"]
        SP15["18. ServerAttendance"]
        SP16["19. ServerCalendar"]
        SP17["20. ServerCRM"]
        SP06 & SP07 & SP08 & SP09 & SP10 & SP11 & SP12 & SP13 & SP14 & SP15 & SP16 & SP17 --> SP01 & SP02
        SP10 --> SP04 & SP05
        SP11 --> L03 & SP03 & SP04
        SP12 --> L03 & SP03 & SP04
        SP13 --> L03
        SP15 --> L03
        SP16 --> SP04
        SP08 --> SP03
    end

    App["LunarBreezeServer（纯可执行 Package.swift lb-server：PR_SET_DUMPABLE=0 + 双级限流管线 + 跨包桥接）"] --> SP06 & SP07 & SP08 & SP09 & SP10 & SP11 & SP12 & SP13 & SP14 & SP15 & SP16 & SP17
```

| 层级 | 独立 SwiftPM Package | 对应原版 `<legacy.office>.*` | 单一职责与关键安全/隐私机制 |
| :---: | :--- | :--- | :--- |
| **S1** | `ServerCryptoGateway` | *(新增核心网关)* | `PR_SET_DUMPABLE=0`、L2 三轨流式网关（`2048` 滑窗 + `X-LB-Capability`）、**L4 生产双锚点（`TPM2_PolicyAuthorize` + 钉死指纹盲哨兵 + `TPM2_Quote` 分步 Shamir 解锁 + `vault_keyring.envelope`）+ 大 JSON 锁页 `zstd + 256B/1KB` 填充加密**、解密前后双级限流（含 `async-http-client`） |
| **S1** | `ServerPersistence` | `config` + `bootstrap` | **43 张表**纯 `SQLKit` 双模迁移、`PersistenceError`、**`HLCInt64IDGenerator` 免查库发号**、`ParameterizedSQLSession` 双模 `rowWriteLockClause`、同事务 Outbox、隔离 0-RTT 去重池与 Redis 7 总线 |
| **S1** | `ServerOutboundGuard` | `approval.webhook` + `mail` | `SsrfGuard`（DNS 解析后直接按已审 IP Socket 连接防 DNS Rebinding）、HMAC-SHA256 Webhook、强禁 `\r\n\0` 邮件头注入的受控 SMTP |
| **S2** | `ServerBlindPush` | *(吸收 SPNS v2 新增)* | **档位 A**（单包 `blindSlotID` 去重限额 + **单槽 `3s` 冷却** + `auth_user_device` L4 绑定第 2 盲槽，预留 B+A 接口）、`AsyncHTTPClient` 直推 APNs/FCM |
| **S2** | `ServerSFrameMedia` | *(单二进制双栈媒体核)* | `SwiftNIO` 单二进制 `UDP + TLS-443` SFrame 盲转发（`--role media-relay`）、默认 `forcedRandomTwoRelay`（**单机 `healthyNodes == 1` 自动平滑回退单节点双栈**）、承载 `AAC-ELD 320kbps` 与 `.opus48kFallback510k` |
| **S3** | `ServerAuth` | `auth` | 单事务原子邀请激活（含 `username`）、Passkey、`ColdBackupHybridPublicKey` CAS 追加、**恢复码 + 24 词主钥双因子重绑**、`300s` 两阶段 ACK 扫码配对、`<= 8` 台设备上限与脏纪元吊销 |
| **S3** | `ServerOrg` | `org` | 树形部门、花名册与 CSV 导入、短期恢复码签发、停用/调岗自动置位群与云盘 `rotation_required`、10 权限 + 4 级 `dataScope` 防提权 |
| **S3** | `ServerSettings` | `brand` + `audit` | 换标 CRUD、`SecureKeyedBufferBatch<String>` 插槽配置、审计分页查询、**密文域外层 `zstd --ultra` 离线冷备导出与导入恢复**、**`--env prod` 双层硬禁 `CONFIRM_RESET`** |
| **S3** | `ServerWorkspace` | `notice` + `search` + `todo` | 工作台态势、行锁去重已读公告、通知信箱、待办 CRUD、**基于锁页内存 `15min` 自动清零热投影索引（配解密信号量）的 5 类 L4 资产毫秒级 `/api/search`** |
| **S3** | `ServerMessaging` | `im` | `/ws/im` 枢纽、Sealed Sender 全字段签名、1v1 `SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID`、强验活跃成员零知识撤回、脏纪元写屏障 + `409` CAS、独立临时聊天 `24h` 连根抹除、**可轮换 `SYSTEM_BOT_ONLY` 受限证书审批机器人** |
| **S3** | `ServerApproval` | `approval` | 模板全量 CRUD、16 层分支、4 找人/4 会签、双模 `rowWriteLockClause`、**单步加签间距归 1 自动重编号、`maxHops=5` 委托判环、批量逐单独立短事务、同会话 `ParameterizedSQLSession` 联动请假/多维表 + Outbox**、`MiniXLSX` 导出 |
| **S3** | `ServerBitable` | `bitable` | App/Table/View/Automation 全量 CRUD、`SecureKeyedBufferBatch<Int64>`、`18` 位 `HALF_UP` + 表 `time_zone_id` + DAG 判环重算并返回 **`CellRecalcDeltaBatch`**、`MiniXLSX` 导入导出、双级限流公开表单 |
| **S3** | `ServerWiki` | `wiki` | 三级空间与 ACL、文档树增删移与评论、`45s` 心跳锁获取与 `releaseHeartbeat`、统一 `Int64` 乐观锁（禁强制覆盖，返 `409` 冲突载荷）、版本回滚、`WIKI_MEDIA` 授权校验 |
| **S3** | `ServerDrive` | `drive` | **全三层 `[L3 E2EE]` 零文档解析**、仅本地加密 POSIX 卷、**统一短期 `X-LB-Capability` 流票据（废除 `X-LB-Blind-*`）**、强制事务消费 `drive_chunk_upload` 租约 + 孤儿块 GC、**`st_nlink > 1` 延迟抹零护热备**、历史 Base/PR 候选流路由、静态版本分享链、`PERSONAL` PR 禁 `ADMIN` 裁决、`WikiMediaAccessAuthorizing` 桥接 |
| **S3** | `ServerAttendance` | `attendance` (考勤域) | 规则与多班次 CRUD（含 `dayCutoffHour` 跨零点切日）、围栏+IP 双模打卡、分槽位补卡申诉审核、同会话审批请假回写、`MiniXLSX` 月报导出 |
| **S3** | `ServerCalendar` | `attendance` (日程域) | 含 `color_hex` 的周期日程区间展开、`room_name` 事务级排他锁防双订幻读、统一会前 `15min` `last_reminded_occurrence_at` 盲推提醒 |
| **S3** | `ServerCRM` | `crm` | **严守 `RBAC DataScope`**、固化立项 `owner_dept_id`、非管理新建强绑本人、四阶段流转、**限流 `20 req/min` 的 `HMAC-SHA384` 盲索引脱敏防撞单查询** |

---

## 1.5 四顶层 Git 大仓拓扑（`6A`）、纯可执行 `LunarBreezeServer` 与 Linux 同源构建守则

1. **四顶层 Git 大仓与 37 个独立 `Package.swift` 拓扑**：
   - `<WORKSPACE_ROOT>/LunarBreezePackages/`（**单一顶层 `.git` 组件大仓，子包内 0 `.git` 嵌套**）：承载 `Shared/`（3 包）、`Client/`（17 包）、`Server/`（17 包）共 37 个独立 `Package.swift`；
   - `<WORKSPACE_ROOT>/LunarBreezeServer/`（**纯可执行 `Package.swift` 独立 `.git` 仓**）：定义 `.executable(name: "lb-server", targets: ["LunarBreezeServer"])`，直接以相对 `path: "../LunarBreezePackages/..."` 引用 L0 与 S1~S3 包——Mac Xcode 双击 `Package.swift` 直开断点调试与 Linux `swift build -c release` **100% 同源零 `.xcodeproj` 双重维护**；
   - `<WORKSPACE_ROOT>/LunarBreezeWork/`（Apple 客户端薄壳 `.xcodeproj` 独立 `.git` 仓）与本规划总仓。
2. **Linux 容器构建与跨平台硬性红线**：
   - Docker 构建以 `<WORKSPACE_ROOT>`（或 `stage_linux_build.sh` 同步镜像上下文）使用 **`swift:6.4-noble`**（预装 `libtss2-dev`、`libsqlite3-dev`、`zlib1g-dev`）多阶段编译 `lb-server`，拷入 **`swift:6.4-noble-slim`**（运行时显式安装 `libjemalloc2`、`libtss2-esys-3.0.2-0t64`、`libsqlite3-0`、`zlib1g`、`ca-certificates`）并注入 `LD_PRELOAD=/usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2`、`SWIFT_BACKTRACE=enable=yes`；
   - 严格执行：① `LunarBreezeCrypto` 内置免 GPL BSD `Czstd` C Target（`ZSTD_customMem` 锁页分配器），内部分流 `#if canImport(CryptoKit)` vs `Crypto` 与 `#if os(Linux)` `MADV_DONTDUMP`，`LunarBreezeEngines` 在 Linux 挂载 `CZlib`、`ServerCryptoGateway` 在 Linux 挂载 `CTSS2` SystemLibrary Target；② 清零分流 Darwin `memset_s` vs Linux `explicit_bzero`；③ **L0 与 Server 全量禁引 `URLSession`/`FoundationNetworking`/`ObjectiveC`/`Security`/Apple `Compression`**（出站 HTTP 统一走 `AsyncHTTPClient`）。

---

## 2. 解密前后双级限流与六道请求处理中间件管线

```text
Incoming HTTPS/WSS (TLS 1.3)
  │
  ▼
[1. RealIPGuardMiddleware]       仅信任 127.0.0.1 与 Docker 专网 172.29.0.0/24 的 X-Forwarded-For
  │
  ▼
[2. CoarseIPRateLimitMiddleware] 解密前粗粒度源 IP 速率漏斗（防匿名 PQ 解封装算力洪泛，不因单人输错码误封企业共享 NAT）
  │
  ▼
[3. L2PQCryptoMiddleware]        0-RTT 首包解封 (独立隔离 reqId 池) | 会话 AEAD 解包 ((connEpochNonce,streamKind,seq) 2048位滑窗) | 轨道三短期 X-LB-Capability Header 验票
  │
  ▼
[4. FineTargetRateLimit]         解密后按 (RealIP, targetKey: username/invite/pairing/share/publicForm) 细粒度限流（300s/5次失败锁180s；公开表单按提交频率限流）
  │
  ▼
[5. DeviceAuth & RbacGuard]      核验 user.status == ACTIVE、tokenVersion、device.revokedAt == nil（活跃设备<=8）及 10 权限点 + 4 级 dataScope
  │
  ▼
[6. Business Controller]         HLCInt64 预生主键 -> L4 zstd+256B/1KB填充+AAD 加密写库 -> 交回 [3] 加密响应出站
```

---

## 3. Redis 7 键空间与集群事件契约

| Redis Key / Channel | 数据结构 | 用途与 TTL |
| :--- | :--- | :--- |
| `lb:session:{sid}` | Hash | L2 双向会话密钥、`userId`、`deviceId`、`tokenVersion` |
| `lb:seqwin:{sid}:{connNonce}:{kind}` | Bitmap/Str | 轨道二按连接与流类型隔离的 `2048` 位滑动防重放窗口（随会话 TTL 自动过期） |
| `lb:pq0rtt:replay:{reqId}` | String | **独立隔离 0-RTT 去重池** `reqId` 标记（TTL `120s`，不挤占主会话内存） |
| `lb:push:cooldown:{blindSlotId}` | String | 档位 A 盲槽单槽 `3s` 合并唤醒冷却锁（`NX PX 3000`，阻断万倍 APNs 放大） |
| `lb:ratelimit:{tier}:{scope}:{key}` | Counter | 粗粒度 IP 漏斗与细粒度 `(IP, targetKey)` / CRM 查重（`20/min`）限流桶 |
| `lb:im:events` | Pub/Sub | 跨实例广播总线（`new_message`、`message_updated`、`read_receipt`、`epoch_rotation_required`、`epoch_rotated`、`call_signal`、`disconnect_device`、`disconnect_user`） |
| `lb:im:presence` | Hash | 在线设备与用户映射（心跳 TTL `600s`） |
| `lb:wiki:lock:{docId}` | Hash | Wiki 同屏编辑者心跳表（TTL `45s`，支持 `releaseHeartbeat` 即时 `HDEL`） |
| `lb:cache:org` / `lb:cache:brand` | String | 加密态组织树、角色矩阵与品牌配置热缓存（变更即时 `DEL`） |

---

## 4. 生产 Docker Compose 编排、双机锚点、`IPC_LOCK` 与安全密文热备拓扑

- **核心服务**：
  - `lb-postgres`（`postgres:16-alpine`）+ `lb-redis`（`redis:7-alpine --appendonly yes` + 独立 0-RTT 去重实例/DB）；
  - `lb-server`（`swift:6.4-noble-slim` + `jemalloc`，空载 `20~35MB` RAM，`PR_SET_DUMPABLE=0`，**显式声明 `cap_add: [IPC_LOCK]` 与 `ulimits.memlock: -1`**，透传 `devices: ["/dev/tpmrm0:/dev/tpmrm0"]`，挂载本地 LUKS2 加密 POSIX `.lbvault` 卷与 `vault_keyring.envelope`）；
  - **机房独立内网盲哨兵节点 `lb-tang-sentinel`**（钉死 JWK 公钥指纹，与本机 TPM `TPM2_PolicyAuthorize` 组成双机自动解封锚点；缺一退守 `SEALED` 走 `TPM2_Quote` 分步 Shamir 解锁）；
  - `lb-caddy`（TLS 1.3 反向代理，桥接 `172.29.0.0/24`，硬性阻断外部访问 `/metrics`）；
- **安全一致性热备（`st_nlink > 1` 保护 + 密文域外层压缩）**：定时热备建立 `PG REPEATABLE READ` 密文快照 + `vault_keyring.envelope` + 本地 POSIX `.lbvault` 硬链快照（**显式排除 `IM_EPHEMERAL_ATTACHMENT`**；快照期间线上回收站/清理器检出 `fstat.st_nlink > 1` 严禁原地写零，仅 `unlink` 并转交热备结束延迟擦除队列），**全程在密文域对快照/索引流做外层 `zstd --ultra` 压缩、高熵 `.lbvault` 块零解压直通校验写入**（内存 `0` 明文字典驻留）；
- **可选边缘 Profile**：`--role media-relay`（无状态扩展 SFrame 中继池；单机部署时自动回退单节点双栈热备）；*原 `--profile office` 标为 `[Reserved Option · 不参与实际编码与部署执行]`*。
