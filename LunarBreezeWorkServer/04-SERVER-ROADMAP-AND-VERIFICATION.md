# 04 · 服务端五阶段实施路线图与后端红队验收门禁

> **范围**：纯服务端侧（`LunarBreezeServer` Hummingbird 2 + `SQLKit` + PostgreSQL 16 + Redis 7 + 双机 TPM/哨兵锚点 + 本地加密 POSIX 卷）分阶段交付计划、红队验收门禁与长远演进路线。

---

## 1. 服务端五阶段里程碑（与客户端五阶段严格对齐接口）

| 阶段 | 服务端核心交付模块 | 服务端阶段放行门禁 |
| :--- | :--- | :--- |
| **Phase 1**<br>`Hummingbird 2` 网关、纯 `SQLKit` 43+2 表、`TPM2_Quote` 双锚点与 `Auth/Org` | 1. 在单一顶层 `.git` `LunarBreezePackages/{Shared,Server}` 接入 L0 三包（Slab Arena、`CompressedSecurePayload`、`SecureKeyedBufferBatch`、`EpochBlindTicketCrypto`）；<br>2. 完成 `ServerPersistence` **43 张业务表 + 2 张系统表（`_lb_schema_migrations` / `_lb_transactional_outbox`）**双模迁移、`HLCInt64IDGenerator` 免查库发号与 `ParameterizedSQLSession` 双模 `rowWriteLockClause`；<br>3. 落地 `ServerCryptoGateway`（**`TPM2_PolicyAuthorize` 双机锚点 + 免 L2 `/unseal/attestation` `TPM2_Quote` 临时 PQ 分步 Shamir 解锁 + `vault_keyring.envelope`**、三流独立 `2048` 滑窗、双级限流、大 JSON `zstd + 256B/1KB` 填充）、`ServerAuth`（单事务激活、冷备 CAS、双因子重绑、`lbpair://v1` PoP + 轨道二 ACK 两阶段配对、`<=8` 设备）、`ServerOrg`。 | ① **双机锚点与常规升级测试**：拔除盲哨兵必退守 `SEALED` 并返回有效 `TPM2_Quote`；合法签名新镜像经 `TPM2_PolicyAuthorize` `< 30ms` 免输分片自动恢复；<br>② PG 16 与 SQLite 双模跑通全套事务 0 死锁、0 方言报错；1 人输错码不连坐同 NAT 其他同事；<br>③ 非超管越权矩阵测试 100% 返回 `403`。 |
| **Phase 2**<br>`ServerMessaging` 1v1 子链 + 临时聊天、档位 A `ServerBlindPush` 与 `ServerSFrameMedia` | 1. 落地 `/ws/im` 枢纽、Sealed Sender 全字段签名、1v1 `SEALED_SENDER_CHAIN_INIT` + `2B blindedChainID`（掩码序号）、强验活跃成员完整 **`48B` 盐化 `SHA-384`** 零知识撤回、`rotation_required` 脏纪元写屏障 + 严格 `<` 防并发吊销 `409` CAS、可轮换 `SYSTEM_BOT_ONLY` 受限证书与**独立临时无痕聊天（`24h` 连根抹除 + Outbox 保底擦块）**；<br>2. 落地 `ServerBlindPush` **档位 A**（双轨 `slot_kind` 硬隔离 + 单包去重 + 单槽 `3s` 冷却 + L4 绑第 2 盲槽）；<br>3. 落地 `ServerSFrameMedia`（`SwiftNIO` 双栈 + 房间级双中继锚定 + `forcedRandomTwoRelay` 单机自适应回退 + `.opus48kFallback510k` 协商）。 | ① **零图谱、反放大与临时聊天销毁盲检**：单帧塞 10,000 重复盲票仅触发 1 次唤醒；设备吊销后未旋转纪元前发信 100% `409` 拦截；结束临时会话 PG 与磁盘 100% 物理归零；<br>② 审批机器人证书混入普通群 100% 验签拒绝；<br>③ 单机评估与多节点集群均可零直连 IP 接通通话。 |
| **Phase 3**<br>`ServerApproval`、`Attendance`、`Calendar`、`X-LB-Capability` `ServerDrive` 与 `Workspace` | 1. 落地 `ServerApproval`（逐单批量短事务、间距归 1 重编号、`maxHops=5` 委托判环、**跨 S3 同会话 `ParameterizedSQLSession` 联动考勤/多维表 + Outbox**）与 `ServerOutboundGuard`（IP 直连 SNI Socket + 防 `\r\n\0` 头注入 SMTP）；<br>2. 落地 `ServerAttendance`（含 `dayCutoffHour`）与 `ServerCalendar`（周期展开 + `room_name` 排他锁 + `15min` 提醒）；<br>3. 落地 `ServerDrive`（**全数据面 `X-LB-Capability` Header**、强制消费 `drive_chunk_upload` 租约［`IM_*/WIKI_MEDIA` 转正即置 `CLAIMED`］+ 孤儿块 GC、`.deferred_wipe` 原子隔离 + `st_nlink > 1` 延迟抹零、五类下载流路由、显式 `boundVersionNo` 静态版本分享、`PERSONAL` PR 禁 `ADMIN` 裁决、`WIKI_MEDIA` 读写分权实时 ACL 注入）与 `ServerWorkspace`（**锁页内存 `15min` 热投影 `/api/search`** + `L4SearchProjectionInvalidating`）。 | ① 50 并发会签 + 100 次连续二分前加签 + SQLite 单机审批联动考勤/多维表：0 碰撞、0 自死锁；<br>② **防 IDOR 与热备防花盘测试**：普通员工遍历他人 `PERSONAL` `fileID` 100% `403`；热备期间删除线上文件触发 `.deferred_wipe` + `st_nlink > 1` 保护，备份包验签 100% 完好且卸载后首块补擦归零；<br>③ 并发双订空会议室严格仅 1 笔成功。 |
| **Phase 4**<br>`ServerBitable`、`ServerWiki`、`ServerCRM` `5-Pro` 与密文冷备 `ServerSettings` | 1. 落地 `ServerBitable`（`SecureKeyedBufferBatch<Int64>`、`18` 位 `HALF_UP` + 表时区 + DAG 判环并返回 **`CellRecalcDeltaBatch`**、外部事务热缓存写失效、双级限流白名单公开表单）；<br>2. 落地 `ServerWiki`（统一 `Int64` 乐观锁禁强制覆盖、`releaseHeartbeat`）；<br>3. 落地 `ServerCRM`（严守 `DataScope` `.selfOnly` 调岗隔离 + `owner_dept_id` + 双单列 `HMAC-SHA384` 盲索引脱敏防撞单）与 `ServerSettings`（**先硬链屏障后库快照的密文域外层 `zstd --ultra` 冷备导出/导入，硬排除 `TEMPORARY_*` 四表行与临时附件**、`--env prod` 硬禁 `CONFIRM_RESET`）。 | ① 10 万行多维表过滤与 `/api/search` 依托锁页热投影 P99 `< 80ms`；<br>② `--env prod` 调用 `CONFIRM_RESET` 100% 返回 `403`；<br>③ 经过多次密钥轮换的离线冷备包在异机双高管签认 `EK->AK` 换锚后 100% 恢复历代 `mk_v1..mk_vN` 数据且临时会话复原数为 `0`。 |
| **Phase 5**<br>全 7 端矩阵联调、`swift:6.4-noble-slim` (`IPC_LOCK`) 容器编排与 `SIGTERM` 清零验收 | 1. 完成与全部 7 端客户端的端到端回归；<br>2. 封装生产 `docker-compose.yml`（含 `/dev/tpmrm0`、`IPC_LOCK`、`lb-tang-sentinel`、`jemalloc` 与热备脚本）。 | ① 容器冷启至 `healthy` `< 3s`，空载常驻内存 **`20~35MB`**；<br>② 发送 `SIGTERM` 信号 `< 5ms` 确定性完成 `MasterKeyVaultActor` 全量内存清零。 |

---

## 2. 长远演进路线（Future Architecture Roadmap · 接口已预留）

1. **盲槽推送「档位 B + 档位 A 按需混合路由」（对应 `BlindPushRoutingTier.tierBPlusAHybridEphemeralHMAC` 预留接口）**：
   - 当前 Phase 1~5 仅实现**档位 A（客户端带纪元盲票 + 系统助手第 2 盲槽，极致零内存图谱）**；
   - 当企业团队规模扩张至数百人大群高频发言场景时，无需修改第 11 表 `push_blind_subscription` 物理 Schema，直接激活已预留的 `EphemeralBlindRouteHintReservedDTO` 扩展点：**常规大群默认走档位 B（纯内存无 RDB/AOF 持久化的进程随机盐 `HMAC(ephemeral_salt, userID:deviceID) -> blind_slot_id`，精准跳过 `/ws/im` 在线设备防重复空推），而高管 1v1 私聊与独立临时无痕会话继续走档位 A（客户端点对点带票，连服务端瞬时内存都不挂路由）**。
2. **`.lbvault` `Keyed-FastCDC` 内容寻址密文块池与引用计数 GC（v2 云盘大文件增量同步优化）**：
   - v1 首版采用整文件 `.lbvault` 版本存储（零 GC 复杂度，最快闭环）；v2 针对 `100MB+` 大型 `.pptx` 与归档包高频修订场景，在本地加密 POSIX 卷上引入按空间密钥盲化切分的 `Keyed-FastCDC` 变长密文块池与后台引用计数回收器。
