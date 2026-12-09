# 03 · Swift 6 + Hummingbird 2 服务端 20 包架构、物理零嵌套三目录、Linux 构建与双锚点拓扑专册

> **目标**：严格对标客户端模块化标准——**「单一职责独立 Package 文件夹 + 一包一独立 Git 物理零嵌套 + 一功能一文件 + 四要素接口契约」**，基于 **Swift 6.4 + `Hummingbird 2` + `swift-service-lifecycle` + `SQLKit`（弃用 Vapor 4 与 Fluent ORM）**，以 **3 个同源共享 L0 包 + 17 个服务端专属独立 SwiftPM Packages + 薄壳入口 `LunarBreezeServer`** 完整替代原版 `<legacy.office>.*` 全部 15 个子包（115 个顶层类），空载内存仅 **`20~35MB`**。  
> **逐包详细契约导航**：见 [`05-SERVER-MODULAR-PACKAGES-INDEX.md`](./05-SERVER-MODULAR-PACKAGES-INDEX.md) 及 `./packages/<ServerPackageName>/`。

---

## 1. 服务端 20 包四层单向无环拓扑（DAG）与原版映射

> **铁律**：上层只能依赖下层，**12 个 S3 单一职责业务包之间 0 横向直接 `import`**（跨业务事务协同统一经 `ServerPersistence` 领域事件或薄壳 `LunarBreezeServerApp` 注入协议解耦）。

```mermaid
flowchart BT
    subgraph L0["L0 · 跨端零 UI 同源共享核（3 包 · nonisolated · Client & Server 100% 共享）"]
        L01["01. LunarBreezeCrypto（含 05 填充/2B指示符/Argon2id SAS/棘轮/盲签）"]
        L02["02. LunarBreezeModels（含 SealedSender 盲切片/41表 DTO/RBAC 纯函数）"]
        L03["03. LunarBreezeEngines（22函数 FormulaEvaluator/WikiBlock/MiniXLSX）"]
        L02 --> L01
        L03 --> L02
    end

    subgraph S1["S1 · 服务端安全网关与持久化底座（3 包 · nonisolated / actor）"]
        SP01["04. ServerCryptoGateway（L2 三轨网关/L4 行列 AAD 加密/RealIP/限流）"]
        SP02["05. ServerPersistence（41表 PG16&SQLite 迁移/连接池/Redis7 事件总线）"]
        SP03["06. ServerOutboundGuard（SsrfGuard/HMAC Webhook/受控 SMTP）"]
        SP01 --> L01 & L02
        SP02 --> L01 & L02
        SP03 --> L01 & L02
    end

    subgraph S2["S2 · 零元数据隐私推送与实时媒体基础设施（2 包 · 吸收 Session 设计独立成包）"]
        SP04["07. ServerBlindPush（零 user_id 盲槽加密推送 + iOS NSE 30s 自愈网关）"]
        SP05["08. ServerSFrameMedia（SFrame 盲转发协调 + 随机双选 TURN 强制中继）"]
        SP04 --> SP01 & SP02
        SP05 --> SP01 & SP02
    end

    subgraph S3["S3 · 12 个纯粹单一职责服务端业务 Package（平级 0 横向依赖 · 与客户端 L3 1:1 镜像）"]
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
        SP11 --> SP03 & SP04
        SP12 --> L03 & SP03 & SP04
        SP13 --> L03
        SP08 --> SP03
    end

    App["LunarBreezeServerApp（薄壳可执行 Target：PR_SET_DUMPABLE=0 + 中间件挂载 + 路由装配）"] --> SP06 & SP07 & SP08 & SP09 & SP10 & SP11 & SP12 & SP13 & SP14 & SP15 & SP16 & SP17
```

| 层级 | 独立 SwiftPM Package | 对应原版 `<legacy.office>.*` | 单一职责与关键安全/隐私机制 |
| :---: | :--- | :--- | :--- |
| **S1** | `ServerCryptoGateway` | *(新增核心网关)* | `PR_SET_DUMPABLE=0`、`Hummingbird 2` L2 三轨流式网关、**L4 生产强制「TPM 2.0 ⊕ 机房盲哨兵」双锚点 + Shamir `2-of-3` + 大 JSON 列锁页 `zstd` 压缩加密**、`RealIPGuard`、`RateLimiter` |
| **S1** | `ServerPersistence` | `config` + `bootstrap` | 41 张表纯 `SQLKit`（`PostgresNIO`/`SQLiteNIO`）双模 `MigrationRunner`、**封禁裸 `String` SQL 仅受 `SQLQueryString`**、静态 `DBSchema`、预分配主键单条原子 `INSERT`、Redis 7 事件总线 |
| **S1** | `ServerOutboundGuard` | `approval.webhook` + `mail` | `SsrfGuard`（阻断私网/CGNAT/云元数据/IPv6 ULA/DNS Rebinding 二次钉死）、HMAC-SHA256 Webhook、受控 SMTP |
| **S2** | `ServerBlindPush` | *(吸收 SPNS v2 新增)* | **当前仅实施档位 A**（客户端带纪元盲化授权票据 + 系统助手专用第 2 盲槽，预留长远 B+A 混合接口）、`<= 2.5KB` 双层密文直推 APNs/FCM、NSE 30s 自愈 |
| **S2** | `ServerSFrameMedia` | *(单二进制双栈媒体核)* | **`SwiftNIO` 内置单二进制 `UDP + TLS-443` SFrame 盲转发核（支持 `--role media-relay`）**、**全站默认强制 `forcedRandomTwoRelay`**、透明承载 `AAC-ELD 48kHz 320kbps` |
| **S3** | `ServerAuth` | `auth` | 受控邀请激活、`webauthn-swift` Passkey、`120s` 扫码配对与 `Argon2id` SAS 转录锁定、单设备/全账号秒级踢下线 |
| **S3** | `ServerOrg` | `org` | 树形部门、花名册与 CSV 导入、10 项 RBAC + 4 级 `dataScope` 防提权、员工主公钥与子设备交叉证书目录 |
| **S3** | `ServerSettings` | `brand` + `audit` | 企业换标、插槽密钥 `******` 脱敏、独立临时聊天全局开关、审计检索、**`PG 快照 + 本地 POSIX 硬链 + zstd --ultra / LZMA2 重压缩`离线冷备导出**与 `CONFIRM_RESET` |
| **S3** | `ServerWorkspace` | `notice` + `search` + `todo` | 工作台四合一态势、企业置顶公告、站内通知信箱、个人待办、按 `dataScope` 先裁剪 ID 再内存解密的 5 类受控资产 `/api/search` |
| **S3** | `ServerMessaging` | `im` | `/ws/im` 枢纽、Sealed Sender 无 `sender_id` 落库、`256B` 填充、`recall_commitment` 零知识撤回、群纪元禁合并 `409` CAS、**对标 GPT/Gemini 独立临时无痕聊天（结束或闲置 `24h` 整会话连根无痕抹除）**、`BotKeyPair` 投递 |
| **S3** | `ServerApproval` | `approval` | 16 层条件分支、4 种找人、4 种会签、`BRANCH_SEQ_BUCKET = 100_000`、PG `FOR UPDATE` 行锁、Savepoint 联动、大表单锁页 `zstd` 压缩 |
| **S3** | `ServerBitable` | `bitable` | 14 字段与 6 视图、`cells_json` 锁页 `zstd` 压缩、共享 `FormulaEvaluator` 22 函数复算、跨表 `LINK/LOOKUP/ROLLUP`、`MiniXLSX` 导入导出、0-RTT 公开收集表单 |
| **S3** | `ServerWiki` | `wiki` | 三级空间与 ACL、`blocks_json`/HTML 净化双轨锁页 `zstd` + L4 密文、Redis `45s` 心跳锁、乐观锁 `409`、版本回滚、`WIKI_MEDIA` 穿透鉴权 |
| **S3** | `ServerDrive` | `drive` | **仅本地加密 POSIX 挂载卷（`LocalPOSIXBlobBackend`）**、6 隔离空间、`2GB/4096` 片流式存储、白名单源文件分块 `zstd`、**IM/个人盘强制 `X-LB-Blind-*` 盲签**、OnlyOffice 回调 |
| **S3** | `ServerAttendance` | `attendance` (考勤域) | 多班次匹配、Haversine 围栏（`1..50,000m`）+ IP 白名单软/硬双模打卡、补卡申诉与审核修正、月报导出 |
| **S3** | `ServerCalendar` | `attendance` (日程域) | 团队周期日程、实体会议室时段重叠冲突硬阻断、5 分钟定时会前提醒 |
| **S3** | `ServerCRM` | `crm` | 客户台账四阶段流转、负责人与 `crm:manage` 严格编辑边界、联系方式 L4 密文存取 |

---

## 1.5 物理零嵌套 39 独立 Git 三目录拓扑、Xcode 27.2 新建模板与 Linux `swift:6.4-noble` 构建守则

1. **物理三目录与 39 个互不嵌套独立 `.git` 仓库拓扑**：
   - `<WORKSPACE_ROOT>/LunarBreezePackages/`（**普通分类容器文件夹，严禁在此层执行 `git init`**）：
     - `Shared/`（3 个 L0 共享包，各带独立 `.git`）
     - `Client/`（17 个客户端 L1~L3 包，各带独立 `.git`）
     - `Server/`（17 个服务端 S1~S3 包，各带独立 `.git`）
   - `<WORKSPACE_ROOT>/LunarBreezeWork/`（客户端薄壳 `.xcodeproj`，独立 `.git`）
   - `<WORKSPACE_ROOT>/LunarBreezeServer/`（服务端薄壳 `.xcodeproj` + `Deploy/LinuxBuild/`，独立 `.git`）
2. **Xcode 27.2 手动新建服务端主工程精确参数**：
   - 菜单：`File -> New -> Project...`（`⇧⌘N`，**严禁选 `New -> Package...`**） -> 顶部选 **`macOS`** -> `Application` -> **`Command Line Tool`**（不带连字符）；
   - `Product Name = LunarBreezeServer` | `Organization Identifier = <ORG_IDENTIFIER>` | `Where = <WORKSPACE_ROOT>/` | **✅ 勾选 `Create Git repository on my Mac`**；
   - **关键 Build Setting**：必须确认 **`SWIFT_DEFAULT_ACTOR_ISOLATION` 保持默认 `nonisolated`（严禁设为 `MainActor`）**，开启 `SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES`；新建 17 个 Server Package 时统一选 `MultiPlatform -> Library`、`Swift Testing`、`Where = .../LunarBreezePackages/Server/`、**✅ 必须勾选 `Create Git repository on my Mac`**。
3. **Linux 容器构建与 6 条跨平台硬性红线**：
   - `Deploy/LinuxBuild/stage_linux_build.sh` 自动将 `../LunarBreezePackages/{Shared,Server}` 预聚合进 `.build-stage/`（绕开裸 `docker build` 禁止 `../` 上下文越界），使用 **`swift:6.4-noble`** 多阶段编译 Release 二进制，拷入 **`swift:6.4-noble-slim`** 并注入 `LD_PRELOAD=/usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2` 与 `SWIFT_BACKTRACE=enable=yes`；
   - 严格执行：① 仅 `LunarBreezeCrypto` 内部分流 `#if canImport(CryptoKit)` vs `Crypto`；② 清零分流 Darwin `memset_s` vs Linux `explicit_bzero`；③ **L0 与 Server 全量禁引 `URLSession`/`FoundationNetworking`/`ObjectiveC`/`Security`/Apple `Compression`**（出站 HTTP 统一走 `ServerOutboundGuard` `AsyncHTTPClient`）。

---

## 2. 六道请求处理中间件管线

```text
Incoming HTTPS/WSS (TLS 1.3)
  │
  ▼
[1. RealIPGuardMiddleware]      仅信任 127.0.0.1 与 Docker 专网 172.29.0.0/24 的 X-Forwarded-For
  │
  ▼
[2. RateLimitMiddleware]        IP + 账号滑动窗口限流（300s / 5次失败 -> 锁 180s）
  │
  ▼
[3. L2PQCryptoMiddleware]       0-RTT 首包解封 (去重 reqId) | 会话 AEAD 解包 (64位 seq 位图) | .lbvault 帧头流式校验 & X-LB-Blind-* 盲签校验
  │
  ▼
[4. DeviceAuthMiddleware]       核验 user.status == ACTIVE、user.tokenVersion 一致、device.revokedAt == nil（盲槽订阅与盲签直传路由按盲凭证豁免用户会话绑定）
  │
  ▼
[5. RbacPermissionGuard]        调用 LunarBreezeModels.RBACPolicyEvaluator 强校验 10 权限点与 4 级 dataScope
  │
  ▼
[6. Business Controller]        瞬时解密 L4 列计算 -> L4 绑定 AAD 重新加密写库 -> 交回 [3] 加密响应出站
```

---

## 3. Redis 7 键空间与集群事件契约

| Redis Key / Channel | 数据结构 | 用途与 TTL |
| :--- | :--- | :--- |
| `lb:session:{sid}` | Hash | L2 双向会话密钥、`userId`、`deviceId`、`tokenVersion`、64 位 `seq` 防重放位图（滑动续期） |
| `lb:pq0rtt:replay:{reqId}` | String | 0-RTT 后量子首包 `reqId` 去重标记（TTL `120s`） |
| `lb:ratelimit:{scope}:{key}` | Counter | 防爆破计数与 `180s` 封锁期标记 |
| `lb:im:events` | Pub/Sub | 跨实例 WebSocket 广播总线（`new_message`、`message_updated`、`read_receipt`、`epoch_rotated`、`call_signal`、`disconnect_device`、`disconnect_user`） |
| `lb:im:presence` | Hash | 在线设备与用户映射（心跳 TTL `600s`） |
| `lb:wiki:lock:{docId}` | Hash | Wiki 同屏编辑者心跳表（TTL `45s` 自动过期） |
| `lb:cache:org` / `lb:cache:brand` | String | 加密态组织树、角色矩阵与品牌配置热缓存（变更即时 `DEL`） |

---

## 4. 生产 Docker Compose 编排、双机硬件锚点、脱敏监控与热备拓扑

- **核心服务**：
  - `lb-postgres`（`postgres:16-alpine`）+ `lb-redis`（`redis:7-alpine --appendonly yes`）；
  - `lb-server`（`swift:6.4-noble-slim` + `jemalloc`，空载 `20~35MB` RAM，`PR_SET_DUMPABLE=0`，透传 `devices: ["/dev/tpmrm0:/dev/tpmrm0"]`，挂载本地 LUKS2 加密 POSIX `.lbvault` 数据卷，内置 `SwiftNIO` `UDP + TLS-443` SFrame 盲转发核）；
  - **机房独立内网盲哨兵节点 `lb-tang-sentinel`**（部署于机房独立安全微服务器，与本机 TPM 2.0 组成生产强制双机解封锚点；无哨兵或整机搬离机房必退守 `SEALED`）；
  - `lb-caddy`（TLS 1.3 自动证书与反向代理，桥接专网 `172.29.0.0/24`，**硬性阻断外部访问 `/metrics`**）；
- **脱敏可观测性与离线重压缩热备**：结构化日志 100% 零 PII / 零载荷；Prometheus `/metrics` 仅绑定内网暴露无业务标签计数器；定时热备执行 `PG REPEATABLE READ 快照 + 本地 POSIX .lbvault 硬链增量归档 -> zstd --ultra / LZMA2 (7z) 重压缩 -> 单文件加密冷备包`；
- **可选边缘/协同 Profile**：`--role media-relay`（在多地域边缘小机单二进制无状态拉起第 2+ 个 SFrame 中继端点支撑 `forcedRandomTwoRelay`）、`--profile office`（内网隔离 OnlyOffice，仅限 `DEPT/SHARED`）。
