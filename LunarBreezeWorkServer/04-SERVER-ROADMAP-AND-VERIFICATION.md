# 04 · 服务端五阶段实施路线图与后端红队验收门禁

> **范围**：纯服务端侧（`LunarBreezeServer` Hummingbird 2 + `SQLKit` + PostgreSQL 16 + Redis 7 + 双机 TPM/哨兵锚点 + 本地加密 POSIX 卷）分阶段交付计划、红队验收门禁与长远演进路线。

---

## 1. 服务端五阶段里程碑（与客户端五阶段严格对齐接口）

| 阶段 | 服务端核心交付模块 | 服务端阶段放行门禁 |
| :--- | :--- | :--- |
| **Phase 1**<br>`Hummingbird 2` 网关、纯 `SQLKit` 41 表、双机硬件锚点与 `Auth/Org` | 1. 在 `/Xcode/LunarBreezePackages/{Shared,Server}` 接入 L0 三包（含 `06-SecureCompressionPipeline`），打通 Linux `CCryptoBoringSSL` `ML-KEM-1024`、`Argon2id`、`SecureZstd` 与 `SecureBuffer`；<br>2. 完成 `ServerPersistence` 纯 `SQLKit` **41 张表**双模 `MigrationRunner`（封禁裸 `String` SQL、静态 `DBSchema`、预分配主键单条原子 `INSERT`）；<br>3. 落地 `ServerCryptoGateway`（**生产强制 `TPM 2.0 四层 PCR 半片 ⊕ 机房内网盲哨兵半片` 双机锚点 + Shamir `2-of-3` 0-RTT 解锁**、大 JSON 列锁页 `zstd` 压缩加密）、`ServerAuth`、`ServerOrg`。 | ① **双机锚点熔断测试**：`prod` 模式下拔除内网盲哨兵或篡改 `PCR 15` 二进制哈希，进程 100% 停留在 `SEALED` 拒绝自动解封；双锚点齐备 `< 30ms` 自动恢复；<br>② 编译期审计业务包 0 处裸 `String` SQL；跨行移植密文列 100% 拦截；<br>③ 非超管越权矩阵测试 100% 返回 `403`。 |
| **Phase 2**<br>`ServerMessaging` 盲发件人 + 独立临时聊天、档位 A `ServerBlindPush` 与单二进制 `ServerSFrameMedia` | 1. 落地 `/ws/im` 枢纽、Sealed Sender 无 `sender_id` 落库、`256B` 桶门禁、`32B recall_commitment` 零知识撤回、群纪元禁合并 `409` CAS，以及**对标 GPT/Gemini 的独立临时无痕聊天（`TEMPORARY_*`，点击结束或闲置 `24h` 整会话连根覆写物理删除）**；<br>2. 落地 `ServerBlindPush` **档位 A**（客户端带纪元盲化授权票据 + 系统助手第 2 盲槽，预留长远 B+A 接口）；<br>3. 落地 `ServerSFrameMedia`（`SwiftNIO` 单二进制 `UDP + TLS-443` 盲转发 + **全站默认强制 `forcedRandomTwoRelay`** 承载 `AAC-ELD 320kbps`）。 | ① **零社交图谱与临时聊天销毁盲检**：PG `im_message` 0 `sender_id`；点击结束临时会话后查询 PG 四张 IM 表与 `IM_EPHEMERAL_ATTACHMENT` 磁盘文件 **100% 物理归零，且持久会话与正式云盘 0 误伤**；<br>② 踢出群成员推进 `epoch` 后，前成员持旧盲推票据请求唤醒 100% 拒绝；<br>③ 通话信令抓包 0 个 `host/srflx` 直连候选透出。 |
| **Phase 3**<br>`ServerApproval`、`Attendance`、`Calendar`、本地 POSIX `ServerDrive` 与 `Workspace` | 1. 落地 `ServerApproval`（16 层分支、PG `FOR UPDATE` 行锁、`BRANCH_SEQ_BUCKET = 100_000`、Savepoint 联动、大表单 `zstd` 压缩）与 `ServerOutboundGuard`（连接期 IP 钉死 `SsrfGuard`）；<br>2. 落地 `ServerAttendance` 与 `ServerCalendar`；<br>3. 落地 `ServerDrive`（**仅本地加密 POSIX 挂载卷**、6 隔离空间、白名单源文件分块 `zstd`、IM/个人盘强制 `X-LB-Blind-*` 盲签、OnlyOffice 回调）与 `ServerWorkspace`（先裁剪 `dataScope` ID 再内存解密检索）。 | ① 50 并发会签/加签/退回压测：0 死锁、0 状态覆盖；<br>② `SsrfGuard` 对私网、CGNAT、云元数据、IPv6 ULA 与 DNS Rebinding 拦截率 100%；<br>③ `2GB` `.lbvault` 流式上传内存增量 `< 16MB`；喂入 `1KB -> 100MB` `zstd` 压缩炸弹毫秒级拦截。 |
| **Phase 4**<br>`ServerBitable`、`ServerWiki`、`ServerCRM` 与离线重压缩冷备 `ServerSettings` | 1. 落地 `ServerBitable`（`cells_json` 锁页 `zstd`、共享 `FormulaEvaluator` 22 函数、跨表 `LINK/LOOKUP/ROLLUP`、`MiniXLSX`、0-RTT 公开表单）；<br>2. 落地 `ServerWiki`（空间 ACL、双轨 `zstd`+L4 密文、Redis `45s` 心跳锁、乐观锁 `409`、`WIKI_MEDIA` 穿透鉴权）；<br>3. 落地 `ServerCRM` 与 `ServerSettings`（换标、插槽脱敏、临时聊天全局开关、内网 `/metrics`、**`PG 快照 + 本地 POSIX 硬链 + zstd --ultra / LZMA2 重压缩`离线冷备包导出**）。 | ① `cells_json` / `blocks_json` 落盘体积实测缩减 `>= 65%` 且磁盘 0 明文；<br>② 公网访问 `/metrics` 100% `403/404`，内网指标与日志 0 PII；<br>③ 离线 `LZMA2 / zstd --ultra` 冷备包在全新空库一键完整恢复验签全绿。 |
| **Phase 5**<br>全 7 端矩阵联调、`swift:6.4-noble-slim` 容器编排与 `SIGTERM` 清零验收 | 1. 完成与全部 7 端客户端的端到端回归；<br>2. 封装 `stage_linux_build.sh` 与生产 `docker-compose.yml`（含 `/dev/tpmrm0`、`lb-tang-sentinel`、`jemalloc` 与热备脚本）。 | ① 容器冷启至 `healthy` `< 3s`，空载常驻内存 **`20~35MB`**；<br>② 发送 `SIGTERM` 信号 `< 5ms` 确定性完成 `MasterKeyVaultActor` 全量内存清零。 |

---

## 2. 长远演进路线（Future Architecture Roadmap · 接口已预留）

1. **盲槽推送「档位 B + 档位 A 按需混合路由」（对应 `BlindPushRoutingTier.tierBPlusAHybridEphemeralHMAC` 预留接口）**：
   - 当前 Phase 1~5 仅实现**档位 A（客户端带纪元盲票 + 系统助手第 2 盲槽，极致零内存图谱）**；
   - 当企业团队规模扩张至数百人大群高频发言场景时，无需修改第 11 表 `push_blind_subscription` 物理 Schema，直接激活已预留的 `EphemeralBlindRouteHintReservedDTO` 扩展点：**常规大群默认走档位 B（纯内存无 RDB/AOF 持久化的进程随机盐 `HMAC(ephemeral_salt, userID:deviceID) -> blind_slot_id`，精准跳过 `/ws/im` 在线设备防重复空推），而高管 1v1 私聊与独立临时无痕会话继续走档位 A（客户端点对点带票，连服务端瞬时内存都不挂路由）**。
