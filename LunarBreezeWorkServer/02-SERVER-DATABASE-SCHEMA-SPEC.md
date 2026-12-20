# 02 · 服务端数据库模型全景（43 张物理表 · 零社交图谱与全云盘 E2EE 基线）与密文落盘规范

> **核实基线**：完整继承原版 `<legacy-office-server.jar>` 经解包核实的 **36 张物理业务表**（Flyway `V1` 28 张 + `V2` 8 张），升级后量子公钥、`.lbvault`（本地加密 POSIX 卷）、`VOICE`（`AAC-LC 48kHz 256kbps`）、锁页 `zstd` 压缩 JSON 列及 **Sealed Sender 零 `sender_id` 盲发件人 + 独立临时无痕会话 + 全三层企业云盘 `[L3 E2EE]`**，并配套 **7 张认证、多设备 4/8 槽位后量子信封（`K_max = 2`，`<= 8` 台设备）、扫码配对、零外键档位 A 盲槽推送、云盘空间纪元信封与云盘冲突 PR 底座/协同表**，服务端领域业务物理表严格锁死 **43 张**（另配纯 `SQLKit` 双模基础设施系统表 `_lb_schema_migrations` 与同事务可靠事件投递表 `_lb_transactional_outbox`：`event_id BIGINT PK, topic VARCHAR(64), aggregate_id BIGINT, encrypted_payload_blob BYTEA [L4 Enc], status VARCHAR(24), attempt_count INT, next_retry_at BIGINT, last_error_code VARCHAR(64) NULL, created_at BIGINT`），同时兼容 **PostgreSQL 16（`PostgresNIO` 生产模式）** 与 **SQLite（`SQLiteNIO` 单机评估模式）**。

---

## 1. 密文等级与索引标注约定

- **`[L3 E2EE]`**：客户端端到端加密落库，**服务端进程与 DBA 100% 零明文**；
- **`[L4 Enc]`**：服务端进程内存按 RBAC `dataScope` 瞬时计算，落盘前（大 JSON 列先经锁页 `zstd` 压缩 + `256B/1024B` 填充）由 `LB_SERVER_MASTER_KEY` 绑定 `HLCInt64IDGenerator` 免查库预生成的确定性 `Int64` 主键 `table|column|pk` AAD 执行硬件 `AES-256-GCM` 加密（历代 `mk_v1..mk_vN` 由 `K_root` 封装于本地 `vault_keyring.envelope` 随冷备归档），**数据库磁盘、WAL 与备份全密文**；
- **`[Plain/Idx]`**：仅保留用于 `HLC Int64` 主键、外键关联、状态枚举、乐观锁版本号、毫秒时间戳 `BIGINT`（统一替代方言 `NOW()`）与脱敏 HMAC 盲索引的无敏感业务正文元数据。

---

## 2. 服务端 43 张持久化物理表分域定义（表总数严格锁死 43 张）

### 2.1 系统、组织、审计与 CRM（6 张 · `01`~`06` · 继承并升级）
| # | 表名 | 主键 / 关键唯一索引 | 核心字段与 `[L3/L4]` 密文列规范 |
| :---: | :--- | :--- | :--- |
| 01 | `sys_role` | `id`, `UNIQUE(code)` | `code` (`ADMIN/MANAGER/MEMBER`/自定义), `name`, `data_scope` (`ALL/DEPT_AND_SUB/DEPT/SELF`), `permissions_json` |
| 02 | `sys_dept` | `id` | `name`, `parent_id`, `leader_user_id`, `sort_order`, `created_at` |
| 03 | `sys_user` | `id`, `UNIQUE(username)` | `username`, `display_name`, `dept_id`, `role_code`, `status`, `token_version`, `shift_id`, `invite_code_hash`, `invite_expires_at`, **`recovery_code_hash TEXT NULL`, `recovery_expires_at BIGINT NULL`**（`15min` 双因子重绑一次性恢复码）, `activated_at`, `master_pub_fingerprint`, **`master_signing_pub BYTEA (32B)`**, `master_x25519_pub (32B)`, `master_mlkem1024_pub (1568B)`, **`cold_backup_kem_pub BYTEA (1600B)`**（只加密单向增量冷备混合公钥）, **`key_backup_version INT NOT NULL DEFAULT 1`**（CAS 防并发追加覆盖）, **`identity_generation INT NOT NULL DEFAULT 1`**（无 24 词强制重置触发全群黄牌）, **`encrypted_key_backup BYTEA` `[L3 E2EE]`**, `email` `[L4 Enc]`, `phone` `[L4 Enc]` |
| 04 | `sys_audit_log` | `id`, `IDX(created_at DESC)` | `user_id`, `user_name`, `action`, `target_type`, `target_id`, `detail` `[L4 Enc]`, `created_at` |
| 05 | `sys_setting` | `PK(setting_key)` | `setting_key`, `setting_value` `[L4 Enc]`（保护 SMTP/Webhook/OnlyOffice 密钥、临时聊天强量纲 `DurationSeconds` 与换标配置）, `updated_at` |
| 06 | `crm_contact` | `id`, `IDX(owner_dept_id, owner_id, stage)`, `IDX(company_norm_hmac)`, `IDX(phone_e164_hmac)` | `company_name`, `contact_name`, `stage`, `owner_id`, **`owner_dept_id BIGINT NOT NULL`**（固化立项归属部门防调岗带走商机，严守 `RBAC DataScope` 含 `SELF` 同时校验 `owner_dept_id`）, `owner_name`, **`company_norm_hmac BYTEA NOT NULL`, `phone_e164_hmac BYTEA NOT NULL`**（双独立单列 `HMAC-SHA384` 盲索引支撑单手机号或 `OR` `O(1)` 脱敏查重；未填手机号写 `HMAC(K, "EMPTY_PHONE|" || id)` 唯一哨兵防空号伪撞单）, `phone` `[L4 Enc]`, `email` `[L4 Enc]`, `notes` `[L4 Enc]`, `updated_at` |

### 2.2 认证、Passkey、4/8 槽位后量子信封（`K_max = 2`，`<= 8` 台设备）与零外键盲槽推送底座（5 张 · `07`~`11` · 全新设计）
| # | 表名 | 主键 / 关键唯一索引 | 核心字段与零元数据生命周期规范 |
| :---: | :--- | :--- | :--- |
| 07 | `auth_passkey_credential` | `id`, `UNIQUE(credential_id)` | `user_id`, `credential_id`, `public_key_cose BYTEA`, `sign_count`, `transports_json`, `aaguid`, `label`, `created_at`, `last_used_at` |
| 08 | `auth_user_device` | `id`, `UNIQUE(device_uuid)` | `user_id`（**业务事务强约束同 `user_id` 活跃未吊销设备数 `<= 8`，即 `K_max = 2`**）, `platform` (7 端枚举), `device_name`, **`key_usage VARCHAR(24) NOT NULL DEFAULT 'MEMBER_DEVICE'`**（`MEMBER_DEVICE / SYSTEM_BOT_ONLY`）, `x25519_pub (32B)`, `mlkem1024_pub (1568B)`, `sender_signing_pub BYTEA`, `master_signature BYTEA`, **`signed_by_user_id BIGINT NULL`**（签发根身份用户 ID；`SYSTEM_BOT_ONLY` 供客户端对照已钉扎法定高管公钥集离线验签）, **`system_blind_slot_envelope BYTEA NULL` `[L4 Enc]`**（封装第 2 盲槽 `SYSTEM_BOT_DEDICATED` 投递凭证，与第 11 表物理分离，吊销即清空）, `token_version`, `last_seen_at`, `revoked_at`, `created_at` |
| 09 | `im_conversation_key_envelope` | `id`, `UNIQUE(conversation_id, epoch, recipient_user_id, slot_index)` | `conversation_id`, `epoch`, `recipient_user_id`, `slot_index SMALLINT`（`4` 或 `8` 槽位补齐洗牌）, **`key_indicator INT`**（`2B` 加密密钥指示符，无损容纳 L0 `UInt16` 全值域 `0...65535`，消除 PG `INT2 >= 32768` 有符号溢出崩溃）, `pq_envelope_blob BYTEA` (`[L3 E2EE]` 恒定 `1.65KB`), `created_at` |
| 10 | `auth_device_pairing` | `id`, `UNIQUE(pairing_code_hash)` | `device_uuid UUID NOT NULL`, `device_x25519_pub (32B)`, `device_mlkem1024_pub (1568B)`（长期设备收信双公钥）, `temp_x25519_pub (32B)`, `temp_mlkem1024_pub (1568B)`（一次性配对封装公钥，`ACK` 后即焚）, `sender_signing_pub BYTEA`, `transcript_sha384 BYTEA`（绑定轻量光通道二维码与 7-Emoji SAS）, `device_meta_json`, `approved_by_user_id`, `approved_by_device_id`, `claimed_device_id BIGINT NULL`, `pq_key_bundle_ciphertext BYTEA` `[L3 E2EE]`（含全会话、全云盘密钥与 `accountRecallMasterSeed` 归档）, `status` (`PENDING/APPROVED/CLAIMED/CONSUMED/EXPIRED`), `expires_at`（TTL `300s`，`consume` 验子设备 PoP 签名，`ACK` 确认后覆写硬删） |
| 11 | `push_blind_subscription` | `PK(blind_slot_id UUID)` | **零 `user_id` / 零 `device_id` 外键关联！** `slot_kind` (`IM_PEER_TICKET / SYSTEM_BOT_DEDICATED`), `push_channel` (`APNS/FCM`), `device_token_enc` `[L4 Enc]`, `payload_key_enc` `[L4 Enc]`, `trigger_hmac_verifier BYTEA`, `expires_at`, `updated_at` |

### 2.3 公告与通知中心（2 张 · `12`~`13`）
- **12. `sys_announcement`**：`id`, `title`, `content` `[L4 Enc]`, `level` (`IMPORTANT/INFO`), `pinned`, `author_id`, `read_user_ids_json`（更新强制加 `rowWriteLockClause` 原子去重合并防并发丢失）, `created_at`。
- **13. `sys_notification`**：`id`, `IDX(user_id, read_flag)`, `category`, `title` `[L4 Enc]`, `summary` `[L4 Enc]`, `link_tab`, `link_payload_json` `[L4 Enc]`, `read_flag`, `created_at`。

### 2.4 即时通讯 IM（3 张 · `14`~`16` · 全量 `[L3 E2EE]` + Sealed Sender + 1v1 单向子链 + 独立临时会话隔离）
- **14. `im_conversation`**：`id`, `type` (`DIRECT / GROUP / BOT_APPROVAL / TEMPORARY_DIRECT / TEMPORARY_GROUP`), `direct_pair_key VARCHAR(48) UNIQUE NULL`（仅持久 `DIRECT` 单聊存规范化 `'minUserID:maxUserID'` 防并发重复建单聊）, `name`, `owner_user_id`, `current_epoch DEFAULT 1`（禁合并原子 CAS 递增）, **`rotation_required BOOLEAN NOT NULL DEFAULT FALSE`, `dirty_since_epoch_ms BIGINT NULL`**（设备吊销/成员离职持久化脏纪元写屏障，旋转校验快照时间戳通过后自动清零）, `epoch_blind_ticket_pubkey BYTEA`, `temporary_idle_timeout_sec INT NULL`（默认 `86400`）, `temporary_expires_at BIGINT NULL`, `last_message_preview` `[L3 E2EE]`, `announcement` `[L3 E2EE]`, `last_message_at`, `created_at`。
- **15. `im_member`**：`id`, `UNIQUE(conversation_id, user_id)`, `unread_count`, `last_read_message_id`, `joined_at`。
- **16. `im_message`**：`id`, `UNIQUE(client_msg_uuid)`, `IDX(conversation_id, id DESC)`, `IDX(conversation_id, key_epoch, outer_frame_kind)`, `outer_frame_kind` (`SEALED_CONTENT / SEALED_REACTION_DELTA / SEALED_SENDER_CHAIN_INIT / SYSTEM_EPOCH_NOTICE` —— **`SEALED_SENDER_CHAIN_INIT` 禁撤回**), `key_epoch`, **`key_indicator INT`**（无损容纳 L0 `UInt16` 全值域 `0...65535`，消除 PG `INT2 >= 32768` 有符号溢出崩溃）, **`blinded_chain_id INT NULL`**（1v1 设备自生单向发送子链 `2B` `UInt16` `0...65535` 动态盲化指示符，外层零设备聚类且免 PG `INT2` 溢出）, **`ratchet_chain_index BIGINT NULL`**（1v1 零扩展存储无符号 `UInt32` `rawIndex ^ Truncate32(HMAC-SHA384(EpochKey, "LB-CHAIN-IDX-MASK" || client_msg_uuid))` 异或掩码值，防 PG `INT4` 符号溢出并阻断 DBA 按单调序号聚类设备）, **`padded_sealed_envelope BYTEA` `[L3 E2EE]`**（内收全字段签名 `SealedInnerMessageEnvelope`、同伴盲推票据与 IM 附件 `AttachmentCapabilityEmbed`）, **`recall_commitment BYTEA (48B)`**（完整零截断 `SHA384("LB-RECALL-COMMIT-V1" || conversation_id || client_msg_uuid || recallPreimage)`，`192-bit` 抗 Grover 量子原像强度）, `ephemeral_attachment_uuids_json`, `pinned`, `recalled`, `created_at`。

### 2.5 智能审批引擎（6 张 · `17`~`22` · `[L4 Enc]`）
- **17. `approval_template`**：`id`, `name`, `category`, `form_schema_json` `[L4 zstd+Enc]`, `flow_nodes_json` `[L4 zstd+Enc]`, `target_bitable_table_id`, `bitable_mapping_json` `[L4 Enc]`, `timeout_hours`, `timeout_action`, `leave_link_enabled`, `enabled`。
- **18. `approval_instance`**：`id`, `version`（乐观锁）, `UNIQUE(serial_no)`, `IDX(status, created_at DESC)`, `template_id`, `initiator_id`, `initiator_dept_id`, `title` `[L4 Enc]`, `form_data_json` `[L4 zstd+Enc]`, `resolved_steps_json` `[L4 zstd+Enc]`, `current_step_index`, `status`, `cc_user_ids_json`, `created_at`, `finished_at`。
- **19. `approval_task`**：`id`, `version`, `IDX(assignee_id, status)`, `instance_id`, `step_index`, `step_round`, `node_name`, `approve_mode` (`ANY/ALL/SEQUENTIAL/ANY_SEQUENTIAL`), `assignee_id`, `seq_order`（配合 `BRANCH_SEQ_BUCKET = 100_000`）, `status`, `comment_text` `[L4 Enc]`, `reminded_at`, `handled_at`。
- **20. `approval_comment`**：`id`, `instance_id`, `user_id`, `action`, `content` `[L4 Enc]`, `created_at`。
- **21. `approval_delegate`**：`id`, `UNIQUE(user_id)`, `delegate_user_id`, `start_date`, `end_date`, `enabled`, `updated_at`。
- **22. `approval_webhook_log`**：`id`, `instance_id`, `target_url`, `http_status`, `success`, `attempt_count`, `response_snippet` `[L4 Enc]`, `created_at`。

### 2.6 多维表格引擎（4 张 · `23`~`26` · `[L4 Enc]`）
- **23. `bitable_app`**：`id`, `name`, `icon`, `description`, `owner_user_id`, `created_at`, `updated_at`。
- **24. `bitable_table`**：`id`, `app_id`, `name`, `fields_json` `[L4 Enc]`（14 种字段含多选 `USER`）, `views_json` `[L4 Enc]`（6 视图兼容 `STATS/DASHBOARD`）, **`time_zone_id VARCHAR(64) NOT NULL DEFAULT 'Asia/Shanghai'`**（锁死跨端日期公式求值时区）, `edit_policy`, `allowed_user_ids_json`, `public_form_enabled`, `sort_order`。
- **25. `bitable_record`**：`id`, `IDX(table_id, row_order, id)`, `cells_json` `[L4 zstd+Pad+Enc]`（锁页 `zstd` 压缩 + `256B/1024B` 填充后加密）, `row_order`, `created_by`, `created_at`, `updated_at`。
- **26. `bitable_automation`**：`id`, `table_id`, `name`, `trigger_type`, `condition_field_id`, `condition_op`, `condition_value` `[L4 Enc]`, `action_type`, `action_config_json` `[L4 Enc]`, `enabled`。

### 2.7 协同知识库 Wiki（5 张 · `27`~`31` · `[L4 Enc]`）
- **27. `wiki_space`**：`id`, `name`, `visibility` (`PUBLIC_EDIT/PUBLIC_READ/PRIVATE`), `allowed_dept_ids_json`, `owner_user_id`。
- **28. `wiki_space_acl`**：`id`, `UNIQUE(space_id, user_id)`, `permission` (`READ/EDIT/ADMIN`), `created_at`。
- **29. `wiki_doc`**：`id`, `version BIGINT NOT NULL DEFAULT 1`（统一 `Int64` 乐观锁）, `space_id`, `parent_id`, `title` `[L4 Enc]`, `blocks_json` `[L4 zstd+Pad+Enc]`, `content_html` `[L4 zstd+Pad+Enc]`, `content_text` `[L4 zstd+Pad+Enc]`, `sort_order`, `author_id`, `updated_by`, `updated_at`。
- **30. `wiki_revision`**：`id`, `doc_id`, `version_no BIGINT NOT NULL`, `title` `[L4 Enc]`, `blocks_json` `[L4 zstd+Pad+Enc]`, `content_html` `[L4 zstd+Pad+Enc]`, `editor_id`, `summary`, `created_at`。
- **31. `wiki_comment`**：`id`, `doc_id`, `user_id`, `content` `[L4 Enc]`, `created_at`。

### 2.8 全 `[L3 E2EE]` 企业云盘、空间纪元信封与冲突 PR 协同（6 张 · `32`~`35` + `42`~`43` · 仅本地加密 POSIX 卷）
- **32. `drive_file`**：`id`, `IDX(space_type, trashed, parent_folder_id)`, `file_uuid`, `space_type` (`SHARED / DEPT / PERSONAL / WIKI_MEDIA / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT`), **`parent_folder_id BIGINT NULL`**, `dept_id`, `wiki_space_id`, `is_folder`, `storage_key` (`blobs/ab/cd/<uuid>.lbvault`), `size_bytes`, `current_version`, `space_epoch DEFAULT 1`, **`encrypted_meta_blob BYTEA`**（`SHARED / DEPT / PERSONAL / IM_*` 全量 `[L3 E2EE]`，仅 `WIKI_MEDIA` 为 `[L4 Enc]`；文件升版必换全新随机 `32B FileKey`）, `owner_id`（`IM_*` 空间置 `0` 零发送者归属）, `trashed`, `updated_at`。
- **33. `drive_file_version`**：`id`, `UNIQUE(file_id, version_no)`, `file_id`, `version_no`, `space_epoch`, `storage_key` (`UUID.lbvault`), `size_bytes`, `encrypted_meta_blob BYTEA` `[L3 E2EE]`, `uploader_id`, `created_at`（**仅用于 `PERSONAL / DEPT / SHARED` 三层正式云盘历史版本归档；`WIKI_MEDIA` 与 `IM_*` 不可变附件严禁写入表 33**）。
- **34. `drive_share_link`**：`id`, `UNIQUE(token)`, `file_id`, **`bound_version_no INT NOT NULL`, `bound_space_epoch INT NOT NULL`**（绑定静态历史版本，杜绝调岗员工凭旧 `#fileKey` 访问后续新版本）, `creator_id`, `access_code_hash`, `expires_at`, **`revoked_at BIGINT NULL`**, `download_count`, `created_at`。
- **35. `drive_chunk_upload`**：`id`, `UNIQUE(upload_id)`, **`user_id BIGINT NULL`**（`IM_*` 附件 `complete` 转正瞬间置 `NULL` 抹除上传者关联）, `space_type`, `parent_folder_id`, `dept_id`, `wiki_space_id BIGINT NULL`, `expected_base_version INT NULL`, `total_size`, `total_chunks`, `uploaded_chunks_json`, `encrypted_meta_blob`, **`status VARCHAR(24) NOT NULL`**（租约状态机约束：`'UPLOADING' | 'COMPLETED' | 'CLAIMED' | 'EXPIRED'`）, **`lease_expires_at BIGINT NOT NULL`, `claimed_at BIGINT NULL`**（`PERSONAL / DEPT / SHARED` 强制事务内以双模 `session.rowWriteLockClause` 认领消费置 `claimed_at = epochMillis, status = 'CLAIMED'`；`IM_*` 与 `WIKI_MEDIA` 须在 `completeChunkUpload` 时同事务置 `claimed_at = epochMillis, status = 'CLAIMED'` 防止 `OrphanBlobLeaseReaperActor` 误删已转正块；超时未认领由 Reaper 置 `'EXPIRED'` 回收孤儿块）, `created_at`。
- **42. `drive_space_key_envelope` *(全云盘 E2EE 空间纪元信封表)***：`id`, `UNIQUE(space_type, dept_id, space_epoch, recipient_user_id, slot_index)`, `space_type` (`SHARED / DEPT`), **`dept_id BIGINT NOT NULL DEFAULT 0`**（与 `sys_dept.id` `63-bit HLCInt64` 严格同宽，`SHARED` 公共盘固定存 `0`）, `space_epoch INT NOT NULL`（禁合并原子 CAS 递增）, **`rotation_required BOOLEAN NOT NULL DEFAULT FALSE`, `dirty_since_epoch_ms BIGINT NULL`**（员工离职/调岗/缩权或设备吊销触发部门/公共云盘旋转门禁，旋转时强验目录快照时间戳防并发吊销 TOCTOU）, `recipient_user_id`, `slot_index SMALLINT`, **`key_indicator INT`**（无损容纳 L0 `UInt16` 全值域 `0...65535`，消除 PG `INT2 >= 32768` 有符号溢出崩溃）, `pq_envelope_blob BYTEA` `[L3 E2EE]` (`1.65KB`), `created_at`。
- **43. `drive_pull_request` *(云盘并发冲突合并请求与管理层裁决表)***：`id`, `IDX(file_id, status)`, `file_id`, `space_type` (`SHARED / DEPT / PERSONAL`), `dept_id`, `author_user_id`, `base_version INT`, `target_head_version INT`, `pr_head_storage_key` (`UUID.lbvault`), `space_epoch INT`, **`pr_encrypted_meta_blob BYTEA NOT NULL` `[L3 E2EE]`**（认领第 35 表租约时拷入候选版封装 `32B FileKey` 的加密元数据，供审核端解密候选流及模式 ② 整版采纳重封最新纪元）, `encrypted_conflict_manifest BYTEA` `[L3 E2EE]`, `selected_reviewer_ids_json`（**锁死不变量：`space_type == 'PERSONAL'` 时恒为 `[author_user_id]`，硬禁 `ADMIN` 介入裁决**）, `status` (`OPEN / MERGED / REJECTED / CLOSED`), `resolution_mode` (`ITEM_CHERRY_PICK / WHOLE_DECISION / EXTERNAL_FINALIZED`), `resolved_by_user_id`, `encrypted_review_note BYTEA` `[L3 E2EE]`, `created_at`, `resolved_at`。

### 2.9 考勤排班、团队日程与个人待办（6 张 · `36`~`41` · `[L4 Enc]`）
- **36. `att_rule`**：`id`, `name`, `work_start`, `work_end`, `late_tolerance_min` *(全局兜底默认时间，当员工已匹配 `att_shift` 时由 `att_shift` 同名字段优先覆盖)*, `office_location`, `office_lat`, `office_lng`, `fence_radius_m` (`1..50000`), `allowed_ip_prefixes`, **`fence_mode VARCHAR(24) NOT NULL DEFAULT 'soft_gps_wifi'`**（`soft_gps_wifi / strict_geo`）。
- **37. `att_shift`**：`id`, `name`, `work_start`, `work_end`, `late_tolerance_min`, **`day_cutoff_hour SMALLINT NOT NULL DEFAULT 4`**（跨零点夜班切日线，防凌晨签退错绑次日）, `work_days_json`, `is_default`, `created_at`。
- **38. `att_record`**：`id`, `UNIQUE(user_id, work_date)`, `IDX(work_date, user_id)`, `check_in_time`, `check_out_time`, `check_in_status`, `check_out_status`, `punch_coords_enc` `[L4 Enc]`, `punch_ip_enc` `[L4 Enc]`, `leave_type`, `shift_name`。
- **39. `att_appeal`**：`id`, `user_id`, `work_date`, `punch_type`（审核通过仅独立修正对应上/下班槽位，不盲目洗白另一槽位异常）, `target_time`, `reason` `[L4 Enc]`, `status`, `reviewer_id`, `review_note` `[L4 Enc]`, `handled_at`。
- **40. `cal_event`**：`id`, `title` `[L4 Enc]`, `start_time`, `end_time`, `room_name`（预订时按规范化 `room_name` 加事务级排他锁防双订幻读）, **`color_hex VARCHAR(16) NOT NULL DEFAULT '#3B82F6'`**, `description` `[L4 Enc]`, `recurrence`, **`recurrence_until BIGINT NULL`, `last_reminded_occurrence_at BIGINT NULL`**（支撑周期日程区间冲突展开与统一会前 `15min` 逐周期精准提醒）, `reminded`, `creator_id`, `participant_ids_json`。
- **41. `todo_item`**：`id`, `user_id`, `title` `[L4 Enc]`, `completed`, `priority`, `due_date`, `created_at`。
