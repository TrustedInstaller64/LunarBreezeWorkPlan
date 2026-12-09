# 02 · 服务端数据库模型全景（41 张物理表 · 零社交图谱基线）与密文落盘规范

> **核实基线**：完整继承原版 `<legacy-office-server.jar>` 经解包核实的 **36 张物理业务表**（Flyway `V1` 28 张 + `V2` 8 张），升级后量子公钥、`.lbvault`（本地加密 POSIX 卷）、`VOICE`（`AAC-LC 48kHz 256kbps`）、锁页 `zstd` 压缩 JSON 列及 **Sealed Sender 零 `sender_id` 盲发件人 + 独立临时无痕会话结构**，并配套 **5 张认证、多设备 4 槽位后量子信封、扫码配对与零外键档位 A 盲槽加密推送安全底座表**，服务端持久化物理表总计 **41 张**（外加纯 `SQLKit` 双模迁移器维护的 `_lb_schema_migrations`，彻底弃用 Fluent `@Model` 引用对象反射），同时兼容 **PostgreSQL 16（`PostgresNIO` 生产模式）** 与 **SQLite（`SQLiteNIO` 单机评估模式）**。

---

## 1. 密文等级与索引标注约定

- **`[L3 E2EE]`**：客户端端到端加密落库，**服务端进程与 DBA 100% 零明文**；
- **`[L4 Enc]`**：服务端进程内存按 RBAC `dataScope` 瞬时计算，落盘前由 `LB_SERVER_MASTER_KEY` 绑定 `table|column|pk` AAD 执行硬件 `AES-256-GCM` 加密，**数据库磁盘、WAL 与备份全密文**；
- **`[Plain/Idx]`**：仅保留用于主键、外键关联、状态枚举、乐观锁版本号与复合查询索引的无敏感业务正文元数据。

---

## 2. 服务端 41 张持久化物理表分域定义

### 2.1 系统、组织、审计与 CRM（6 张 · `01`~`06` · 继承并升级）
| # | 表名 | 主键 / 关键唯一索引 | 核心字段与 `[L3/L4]` 密文列规范 |
| :---: | :--- | :--- | :--- |
| 01 | `sys_role` | `id`, `UNIQUE(code)` | `code` (`ADMIN/MANAGER/MEMBER`/自定义), `name`, `data_scope` (`ALL/DEPT_AND_SUB/DEPT/SELF`), `permissions_json` |
| 02 | `sys_dept` | `id` | `name`, `parent_id`, `leader_user_id`, `sort_order`, `created_at` |
| 03 | `sys_user` | `id`, `UNIQUE(username)` | `username`, `display_name`, `dept_id`, `role_code`, `status`, `token_version`, `shift_id`, `invite_code_hash`, `invite_expires_at`, `activated_at`, `master_pub_fingerprint`, `master_x25519_pub (32B)`, `master_mlkem1024_pub (1568B)`, **`encrypted_key_backup BYTEA` (`[L3 E2EE]` 24 词 `Argon2id` 冷备块)**, `email` `[L4 Enc]`, `phone` `[L4 Enc]` |
| 04 | `sys_audit_log` | `id`, `IDX(created_at DESC)` | `user_id`, `user_name`, `action`, `target_type`, `target_id`, `detail` `[L4 Enc]`, `created_at` |
| 05 | `sys_setting` | `PK(setting_key)` | `setting_key`, `setting_value` `[L4 Enc]`（保护 SMTP/Webhook/OnlyOffice 密钥、阅后即焚企业合规开关与换标配置）, `updated_at` |
| 06 | `crm_contact` | `id`, `IDX(owner_id, stage)` | `company_name`, `contact_name`, `stage`, `owner_id`, `owner_name`, `phone` `[L4 Enc]`, `email` `[L4 Enc]`, `notes` `[L4 Enc]`, `updated_at` |

### 2.2 认证、Passkey、4 槽位后量子信封与零外键盲槽推送底座（5 张 · `07`~`11` · 全新设计）
| # | 表名 | 主键 / 关键唯一索引 | 核心字段与零元数据生命周期规范 |
| :---: | :--- | :--- | :--- |
| 07 | `auth_passkey_credential` | `id`, `UNIQUE(credential_id)` | `user_id`, `credential_id`, `public_key_cose BYTEA`, `sign_count`, `transports_json`, `aaguid`, `label`, `created_at`, `last_used_at` |
| 08 | `auth_user_device` | `id`, `UNIQUE(device_uuid)` | `user_id`, `platform` (9 端枚举), `device_name`, `x25519_pub (32B)`, **`mlkem1024_pub (1568B)`**, **`sender_signing_pub BYTEA`**（群内 Sealed Sender 发言防伪验签公钥）, `master_signature BYTEA`, `token_version`, `last_seen_at`, `revoked_at`, `created_at` *(已彻底剥离 `push_token_enc`，切断主库 `user_id <-> APNs/FCM` 映射)* |
| 09 | `im_conversation_key_envelope` | `id`, `UNIQUE(conversation_id, epoch, recipient_user_id, slot_index)` | `conversation_id`, `epoch`, `recipient_user_id`, **`slot_index SMALLINT`**（按 4 的倍数随机补齐洗牌槽位，隐藏员工真实设备数）, **`key_indicator SMALLINT`**（`2B` 加密密钥指示符，跳过 `99.998%` 无关解封装）, **`pq_envelope_blob BYTEA` (`[L3 E2EE]` 恒定 `1.65KB`)**, `created_at` |
| 10 | `auth_device_pairing` | `id`, `UNIQUE(pairing_code_hash)` | `temp_x25519_pub (32B)`, `temp_mlkem1024_pub (1568B)`, `sender_signing_pub BYTEA`, `transcript_sha384 BYTEA`（绑定双端 `Argon2id` 7-Emoji SAS）, `device_meta_json`, `approved_by_user_id`, `approved_by_device_id`, `pq_key_bundle_ciphertext BYTEA` `[L3 E2EE]`, `status` (`PENDING/APPROVED/CONSUMED/EXPIRED`), `expires_at`（TTL `120s` 硬擦除） |
| 11 | `push_blind_subscription` | `PK(blind_slot_id UUID)` | **零 `user_id` / 零 `device_id` 外键关联！** `slot_kind` (`IM_PEER_TICKET / SYSTEM_BOT_DEDICATED`), `push_channel` (`APNS/FCM`), `device_token_enc` `[L4 Enc]`, `payload_key_enc` `[L4 Enc]`（客户端 `32B push_payload_key`）, `trigger_hmac_verifier BYTEA`, `expires_at`, `updated_at` |

### 2.3 公告与通知中心（2 张 · `12`~`13`）
- **12. `sys_announcement`**：`id`, `title`, `content` `[L4 Enc]`, `level` (`IMPORTANT/INFO`), `pinned`, `author_id`, `read_user_ids_json`, `created_at`。
- **13. `sys_notification`**：`id`, `IDX(user_id, read_flag)`, `category`, `title` `[L4 Enc]`, `summary` `[L4 Enc]`, `link_tab`, `link_payload_json` `[L4 Enc]`, `read_flag`, `created_at`。

### 2.4 即时通讯 IM（3 张 · `14`~`16` · 全量 `[L3 E2EE]` + Sealed Sender + 独立临时无痕会话物理隔离）
- **14. `im_conversation`**：`id`, `type` (`DIRECT / GROUP / BOT_APPROVAL / TEMPORARY_DIRECT / TEMPORARY_GROUP` —— **普通持久会话 100% 不启用阅后即焚，零历史误删风险**；仅 `TEMPORARY_*` 独立临时会话含闲置自动销毁时间戳), `name`, `owner_user_id`, `current_epoch DEFAULT 1`（**严禁合并，仅支持原子 CAS 递增**）, `epoch_blind_ticket_pubkey BYTEA`（用于校验档位 A 纪元绑定盲推票据，踢人推进 `epoch` 后旧票立即失效）, `temporary_idle_timeout_sec INT NULL`（普通会话恒 `NULL`，临时会话默认 `86400`）, `temporary_expires_at TIMESTAMPTZ NULL`（连续无活动满 `24h` 或主动点击结束即整会话级联覆写硬删）, `last_message_preview` `[L3 E2EE]`, `announcement` `[L3 E2EE]`, `last_message_at`, `created_at`。
- **15. `im_member`**：`id`, `UNIQUE(conversation_id, user_id)`, `unread_count`, `last_read_message_id`, `joined_at`。
- **16. `im_message`**：`id`, `UNIQUE(client_msg_uuid)`, `IDX(conversation_id, id DESC)`, `outer_frame_kind` (`SEALED_CONTENT/SEALED_REACTION_DELTA/SYSTEM_EPOCH_NOTICE`), `key_epoch`, `key_indicator SMALLINT`, `ratchet_chain_index INT NULL`（1v1 外层步进序号，消除乱序试错）, **`padded_sealed_envelope BYTEA` `[L3 E2EE]`**（内收真实 `senderUserID`、`senderDeviceUUID`、`isTemporarySessionBound`、`innerMessageType`、`@mentions`、表态增量、正文/引用与发送设备防伪签名；普通短消息直走 `256B` 填充，合并转发包先经锁页 `zstd` 压缩再 `1KB/4KB` 粗桶填充）, **`recall_commitment BYTEA (32B)`**（零知识 `120s` 本人撤回哈希承诺，无需存储 `sender_id`）, `ephemeral_attachment_uuids_json`（仅 `TEMPORARY_*` 会话绑定专属 `IM_EPHEMERAL_ATTACHMENT` 附件 UUID 供整会话连根销毁）, `pinned`, `recalled`, `created_at` *(外层已彻底清除 `sender_id`、`mentions_json`、`reactions_json`)*。

### 2.5 智能审批引擎（6 张 · `17`~`22` · `[L4 Enc]`）
- **17. `approval_template`**：`id`, `name`, `category`, `form_schema_json` `[L4 zstd+Enc]`, `flow_nodes_json` `[L4 zstd+Enc]`, `target_bitable_table_id`, `bitable_mapping_json` `[L4 Enc]`, `timeout_hours`, `timeout_action`, `leave_link_enabled`, `enabled`。
- **18. `approval_instance`**：`id`, `version`（乐观锁）, `UNIQUE(serial_no)`, `IDX(status, created_at DESC)`, `template_id`, `initiator_id`, `initiator_dept_id`, `title` `[L4 Enc]`, `form_data_json` `[L4 zstd+Enc]`, `resolved_steps_json` `[L4 zstd+Enc]`, `current_step_index`, `status`, `cc_user_ids_json`, `created_at`, `finished_at`。
- **19. `approval_task`**：`id`, `version`, `IDX(assignee_id, status)`, `instance_id`, `step_index`, `step_round`, `node_name`, `approve_mode` (`ANY/ALL/SEQUENTIAL/ANY_SEQUENTIAL`), `assignee_id`, `seq_order`（配合 `BRANCH_SEQ_BUCKET = 100_000`）, `status`, `comment_text` `[L4 Enc]`, `reminded_at`, `handled_at`。
- **20. `approval_comment`**：`id`, `instance_id`, `user_id`, `action`, `content` `[L4 Enc]`, `created_at`。
- **21. `approval_delegate`**：`id`, `UNIQUE(user_id)`, `delegate_user_id`, `start_date`, `end_date`, `enabled`, `updated_at`。
- **22. `approval_webhook_log`**：`id`, `instance_id`, `target_url`, `http_status`, `success`, `attempt_count`, `response_snippet` `[L4 Enc]`, `created_at`。

### 2.6 多维表格引擎（4 张 · `23`~`26` · `[L4 Enc]`）
- **23. `bitable_app`**：`id`, `name`, `icon`, `description`, `owner_user_id`, `created_at`, `updated_at`。
- **24. `bitable_table`**：`id`, `app_id`, `name`, `fields_json` `[L4 Enc]`（14 种字段含多选 `USER`）, `views_json` `[L4 Enc]`（6 视图兼容 `STATS/DASHBOARD`）, `edit_policy`, `allowed_user_ids_json`, `public_form_enabled`, `sort_order`。
- **25. `bitable_record`**：`id`, `IDX(table_id, row_order, id)`, `cells_json` `[L4 zstd+Enc]`（落盘前锁页 `zstd` 压缩缩减 `70%~85%` 体积）, `row_order`, `created_by`, `created_at`, `updated_at`。
- **26. `bitable_automation`**：`id`, `table_id`, `name`, `trigger_type`, `condition_field_id`, `condition_op`, `condition_value` `[L4 Enc]`, `action_type`, `action_config_json` `[L4 Enc]`, `enabled`。

### 2.7 协同知识库 Wiki（5 张 · `27`~`31` · `[L4 Enc]`）
- **27. `wiki_space`**：`id`, `name`, `visibility` (`PUBLIC_EDIT/PUBLIC_READ/PRIVATE`), `allowed_dept_ids_json`, `owner_user_id`。
- **28. `wiki_space_acl`**：`id`, `UNIQUE(space_id, user_id)`, `permission` (`READ/EDIT/ADMIN`), `created_at`。
- **29. `wiki_doc`**：`id`, `version`（乐观锁）, `space_id`, `parent_id`, `title` `[L4 Enc]`, `blocks_json` `[L4 zstd+Enc]`, `content_html` `[L4 zstd+Enc]`, `content_text` `[L4 zstd+Enc]`, `sort_order`, `author_id`, `updated_by`, `updated_at`。
- **30. `wiki_revision`**：`id`, `doc_id`, `version_no`, `title` `[L4 Enc]`, `blocks_json` `[L4 zstd+Enc]`, `content_html` `[L4 zstd+Enc]`, `editor_id`, `summary`, `created_at`。
- **31. `wiki_comment`**：`id`, `doc_id`, `user_id`, `content` `[L4 Enc]`, `created_at`。

### 2.8 分级企业云盘与聊天附件隔离空间（4 张 · `32`~`35` · 仅本地加密 POSIX 卷 `.lbvault` 存储）
- **32. `drive_file`**：`id`, `IDX(space_type, trashed, parent_folder_id)`, `file_uuid`, `space_type` (`SHARED / DEPT / PERSONAL / WIKI_MEDIA / IM_ATTACHMENT / IM_EPHEMERAL_ATTACHMENT` —— **6 大物理隔离空间：独立临时聊天仅操作 `IM_EPHEMERAL_ATTACHMENT`，0% 可能误删任何云盘或持久聊天文件**), `dept_id`, `wiki_space_id`, `is_folder`, `storage_key`（恒为本地加密 POSIX 卷两级目录 `blobs/ab/cd/<uuid>.lbvault`）, `size_bytes`, `current_version`, **`encrypted_meta_blob BYTEA`**（`PERSONAL / IM_*` 为 `[L3 E2EE]`，其余为 `[L4 Enc]`；白名单未压缩源文件含分块 `zstd` 标志）, `owner_id`, `trashed`, `updated_at`。
- **33. `drive_file_version`**：`id`, `file_id`, `version_no`, `storage_key` (`UUID.lbvault`), `size_bytes`, `encrypted_meta_blob BYTEA`, `uploader_id`, `created_at`。
- **34. `drive_share_link`**：`id`, `UNIQUE(token)`, `file_id`, `creator_id`, `access_code_hash`, `expires_at`, `download_count`, `created_at`。
- **35. `drive_chunk_upload`**：`id`, `UNIQUE(upload_id)`, `user_id`, `space_type`, `parent_folder_id`, `dept_id`, `total_size`, `total_chunks`, `uploaded_chunks_json`, `encrypted_meta_blob`, `status`, `created_at`。

### 2.9 考勤排班、团队日程与个人待办（6 张 · `36`~`41` · `[L4 Enc]`）
- **36. `att_rule`**：`id`, `name`, `work_start`, `work_end`, `late_tolerance_min`, `office_location`, `office_lat`, `office_lng`, `fence_radius_m` (`1..50000`), `allowed_ip_prefixes`。
- **37. `att_shift`**：`id`, `name`, `work_start`, `work_end`, `late_tolerance_min`, `work_days_json`, `is_default`, `created_at`。
- **38. `att_record`**：`id`, `UNIQUE(user_id, work_date)`, `IDX(work_date, user_id)`, `check_in_time`, `check_out_time`, `check_in_status`, `check_out_status`, `punch_coords_enc` `[L4 Enc]`, `punch_ip_enc` `[L4 Enc]`, `leave_type`, `shift_name`。
- **39. `att_appeal`**：`id`, `user_id`, `work_date`, `punch_type`, `target_time`, `reason` `[L4 Enc]`, `status`, `reviewer_id`, `review_note` `[L4 Enc]`, `handled_at`。
- **40. `cal_event`**：`id`, `title` `[L4 Enc]`, `start_time`, `end_time`, `room_name`（冲突检测索引列）, `description` `[L4 Enc]`, `recurrence`, `reminded`, `creator_id`, `participant_ids_json`。
- **41. `todo_item`**：`id`, `user_id`, `title` `[L4 Enc]`, `completed`, `priority`, `due_date`, `created_at`。
