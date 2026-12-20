# 01 · 客户端后量子加密、安全芯片保险箱与硬件反 DMA 专册

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android + 公开表单应急页）密码学原语、安全芯片封存、**启动第 0 步硬件反 DMA 强制门禁**、运行态内存密文常驻与「光栅化即焚」管线。  
> *(注：服务端 L2 Redis 防重放网关、L4 `LB_SERVER_MASTER_KEY` 数据库落盘与 SEV-SNP/TDX 机密计算规范已分离至 `../LunarBreezeWorkServer/01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md`。)*

---

## 1. 客户端安全红线与后量子密码学标准（NIST Category 5）

1. **端侧全生命周期零明文暴露**：
   - 采集即加密：文本、结构化请求、云盘文件、语音条、`10.67ms AAC-ELD / 20ms Opus` 实时语音帧在端侧受保护内存中即刻加密后出站；
   - 磁盘全密文（App-Bound Vault）：本地 `.store` / `.db` / `.lbvault` 100% 密文落盘，严禁 `/tmp` 明文临时文件；外部 `sqlite3` / `strings` / Hex 强开仅见高熵乱码；
   - 内存零明文堆常驻：非可视区密文常驻 + `~Copyable SecureBuffer`（`Atomic` 读者计数 + `64B` Slab Arena）+ `nonisolated Mutex` `16KB` 密钥护盾页（`< 5ms` 抢占式清零）+ 分层显示渲染（临时会话与凭据卡 `< 0.5ms` 光栅化即焚，持久会话走无 `String` 堆 `CoreText` 防截屏表面）。
2. **混合后量子密钥封装（Hybrid PQ-KEM）**：统一采用 **`X25519 (32B)` + `ML-KEM-1024 (1568B 公钥 / 1568B 密文)`**（本机 Mac 已实测原生支持 `CryptoKit.MLKEM1024` 与 `SecureEnclave.MLKEM1024.PrivateKey`）：
   $$\text{RootKey} = \text{HKDF-SHA384}\big(\text{IKM}: \text{SS}_{\text{X25519}} \parallel \text{SS}_{\text{ML-KEM-1024}},\ \text{Salt}: \text{Random}_{32\text{B}},\ \text{Info}: \text{"LB-PQ-HYBRID-V1"} \parallel \text{Pub}_{\text{X25519}} \parallel \text{SHA384}(\text{Pub}_{\text{ML-KEM}})\big)$$
3. **一次性子密钥 AEAD 与硅片常数时间禁区**：
   - 每次加密以随机 `32B Salt` 经 `HKDF-SHA384` 派生一次性 `256-bit` 子密钥执行硬件 **`AES-256-GCM`（`0x01`）**（`ChaCha20-Poly1305` `0x02` 兜底）；
   - **严禁调用 GPU / NPU / ANE（Metal / MLX / CUDA / Vulkan）或软件查表法执行加解密**（ANE 仅用于非密码学离线语音转写），100% 走专用密码硅片电路并在用毕后立即内存清零（Zeroize）。

---

## 2. 客户端各平台硬件加速与安全芯片门禁矩阵

| 客户端形态 | PQ-Hybrid 与 AEAD 硬件调用栈 | 本机 `LocalVaultMasterKey` 硬件封存芯片 | 线程与并发要求 |
| :--- | :--- | :--- | :--- |
| **Apple 四端 + macOS `lbw`** | 原生 **`CryptoKit`**（ARMv8/v9 密码电路，`6~12+ GB/s`） | **Apple Secure Enclave**：原生 **`SecureEnclave.MLKEM1024.PrivateKey`**（旧芯片回退 `SecureEnclave.P256`） | `LunarBreezeCrypto` 全量 `nonisolated` 后台执行，UI 主线程 `0ms` 阻塞 |
| **Linux `lbw` CLI** | **`apple/swift-crypto`**（`CCryptoBoringSSL` 硬件 `VAES`/`AES-NI`/ARM64 Crypto） | **TPM 2.0 (`tss-esapi`)** 优先，辅以 `libsecret` + Linux Kernel Keyring (`keyctl`) | Swift 6 Actor 异步流水线 |
| **Windows & Linux GUI (`DesktopShell`)** | Tauri v2 **Rust 原生层 `aws-lc-rs`**（严禁前端 JS 软算，二进制 IPC 桥接） | **Win**：**TPM 2.0 / CNG (`NCrypt`)** + Windows Hello；<br>**Linux**：**TPM 2.0 / `libsecret` + `keyctl`** | Rust `tokio` 工作线程池流式读写 `.lbvault` |
| **Android (`AndroidShell`)** | **JNI `aws-lc` / BoringSSL** 直调 ARMv8 Crypto 指令集 | **Android Keystore（`StrongBox` 独立安全芯片 / TEE）** | Kotlin `Dispatchers.Default` 后台协程 |
| **免安装应急表单页**（`/form/:id`） | 首包 **`Wasm SIMD ML-KEM-1024`** + 载荷 **`WebCrypto (AES-256-GCM)`** | 仅内存态瞬时会话密钥，永不落盘 | Web Worker 异步执行 |

---

## 3. 强制启动双硬门禁：硬件反外设 DMA + 免提权 OS 全盘加密（FDE）自检（零妥协阻断）

客户端在**启动第 0 步——早于解封 `LocalVaultMasterKey`、挂载本地数据库、检出热集及建立任何网络连接前**，强制校验宿主机**外设 DMA 重映射隔离**与**免提权操作系统全盘加密（FDE）状态**（为企业直发 `3B` 桌面受管热集提供冷电拔盘芯片级加密兜底）；**任一未通过直接报错终止，绝不降级放行**：

| 客户端平台 | 底层分级检测机制（零提权、零违规私有 SPI） | 阻断条件 | 强制弹出的报错信息（含错误码与修复指引） |
| :--- | :--- | :--- | :--- |
| **Apple 原生端 + macOS `lbw`** | • **`#if os(macOS)`**：校验 Apple Silicon **DART**（或 Intel VT-d + SIP）且免 root 核验系统数据卷 **APFS FileVault** 已启用；<br>• **`#elseif os(iOS) || os(visionOS)` 真机**：编译期静态确认 ARM64 SoC DART 硬件隔离 + Data Protection 可用性（**禁调 `<sys/ptrace.h>` 或私有 IOKit SPI**）；<br>• **`#if targetEnvironment(simulator)`**：仅限测试 Target 注入宏放行 | macOS 缺 DART/VT-d 隔离，或 **FileVault 未开启** | • **`[LB-DMA-ERR-101]`**：硬件防 DMA 内存隔离未就绪，已拒绝启动。<br>• **`[LB-DMA-ERR-102] 系统卷未启用 FileVault 全盘加密，已拒绝启动`**：检测到当前 macOS 数据卷未开启 FileVault 硬件级全盘加密，无法保护受管云盘热集免受冷盘物理提取，请前往「系统设置 -> 隐私与安全性 -> FileVault」开启后重试。 |
| **Windows 11 GUI** | Rust 调用 `NtQuerySystemInformation(SystemDmaProtectionInformation)`，并通过免管理员 Shell `PKEY_Volume_BitLockerProtection` 校验 `%LOCALAPPDATA%` 与 `%USERPROFILE%` 所在卷保护态 | BIOS 未开 **VT-d / AMD-Vi**、Kernel DMA Protection 关闭，或 **BitLocker 未处于受保护态** | • **`[LB-DMA-ERR-201]`**：未开启硬件 IOMMU 反 DMA 保护，已拒绝启动。<br>• **`[LB-DMA-ERR-202] 当前系统/用户卷未开启 BitLocker 全盘加密，已拒绝启动`**：检测到用户目录所在磁盘未启用 BitLocker 保护，请启用 BitLocker 磁盘加密后重新启动。 |
| **Linux GUI & Linux `lbw`** | 检查 `/sys/class/iommu/` 非空、`/proc/cmdline` 无直通参数，并免 root 回溯挂载点对应块设备 `/sys/block/*/dm/uuid` 前缀为 `CRYPT-LUKS*` | **A**：`/sys/class/iommu` 为空；<br>**B**：含 `iommu=pt / off / passthrough=1`；<br>**C**：数据挂载卷非 `CRYPT-LUKS` 映射 | • **`[LB-DMA-ERR-301]`**：未检测到激活的硬件 IOMMU 单元。<br>• **`[LB-DMA-ERR-302]`**：检测到 IOMMU 处于直通旁路模式（Passthrough）。<br>• **`[LB-DMA-ERR-303] 数据卷未运行于 LUKS 全盘加密映射之上，已拒绝启动`**：请将工作目录置于 LUKS2 加密分区后启动。 |
| **Android** | JNI 校验 `ro.boot.verifiedbootstate == green`、SELinux `Enforcing`、FBE 文件级硬件加密、`StrongBox`/TEE 与 SMMU | 解锁 Bootloader、Root、SELinux `Permissive` 或硬件隔离失效 | **`[LB-DMA-ERR-401] 设备底层内存安全完整性校验失败`**：VerifiedBoot / SELinux / StrongBox 校验未通过，应用已终止运行。 |

---

## 4. 客户端运行态 Slab 锁页内存、抢占式零化与分层防明文显示管线

```text
[阶段 A: 静态/后台驻留态]  ──>  [阶段 B: UTF-8 逻辑明文态]  ──>  [阶段 C: 分层安全渲染态]  ──>  [阶段 D: 屏幕合成帧缓冲]
  .lbvault / AES-GCM 密文      Locked Slab / Atomic 借用页    临时会话<0.5ms位图即焚 | 持久会话无String堆CoreText   防回读受保护窗口表面
```

1. **非可视区 100% 密文常驻与抢占式护盾页**：Store 列表仅持有 `EncryptedMessageSlice`，未进 Viewport 的消息 **0% 解密**；活跃密钥采用 **`nonisolated Mutex` 托管的 `16KB PrekeyShieldPage`** 掩码保存，收到锁屏/休眠/挂起通知时**绕过 Actor 串行邮箱在 `< 5ms` 内同步执行 `memset_s` 并递增零化世代号（Generation Token）**（任何后台流式 `.part` 写出在转正前必复核世代号，失配立即丢弃残片）。
2. **Swift 6 `~Copyable SecureBuffer`（`Atomic` 读者计数 + `64B` Slab Arena）**：
   - `<= 256B` 小尺寸密钥集中分配于预锁定的 **Locked Slab Arena**（每 `16KB` 物理页切分带 Canary 掩码的 `64B` 槽位，彻底消除 512 倍页放大，保住 iOS NSE `24MiB` 与 Linux `RLIMIT_MEMLOCK` 配额）；
   - 大块缓冲采用独立 `mmap` + 前后 `PROT_NONE` 哨兵页 + `mlock` + **`Atomic<Int>` 活跃读者引用计数与 `Synchronization.Mutex` 串行化 `0<->1` `mprotect` 页保护系统调用边界**（锁外多读者完全并发，仅当锁内复核 `readerCount == 0` 时才调 `mprotect(..., PROT_NONE)`，彻底根除多线程并发只读借用触发进程级 `SIGSEGV`）；`MADV_DONTDUMP` 严格以 `#if os(Linux)` 条件编译隔离；配套 L0 线性非拷贝容器 `CompressedSecurePayload` 与 `SecureKeyedBufferBatch<Key>`。
3. **显示期分层渲染定案（兼顾绝对零明文堆与办公效率）**：
   - **独立临时无痕会话与高敏凭据卡片**：**100% 强制 `< 0.5ms` 光栅化即焚（`RasterizeAndZeroizeTextView`）**——在 `SecureBuffer` 内瞬时绘制单气泡位图后 `< 0.5ms` 清零 UTF-8 字节；
   - **普通持久办公会话**：采用**基于 `SecureBuffer` 无 `String` 堆驻留的 `CoreText` / `cosmic-text` 视图（`SecureCoreTextSurfaceView`）**——支持流畅划词（复制强制走 `30s` 自动清空剪贴板控制器），全程 `0` Swift `String` / `NSString` 进入 ARC 普通堆，锁屏 `< 5ms` 同步抹零。
4. **系统显存防回读 + `< 5ms` 睡眠/失焦全清零**：窗口启用 `NSWindow.sharingType = .none` / `WDA_EXCLUDEFROMCAPTURE` / `FLAG_SECURE` / Wayland 隔离；监听合盖、锁屏、`willResignActive`、`protectedDataWillBecomeUnavailable` 与失焦超时，`< 5ms` 清零密钥/索引并销毁全部纹理。

---

## 5. 端侧数据流封装、`.lbvault` `X-LB-Capability` 容器与 `1-Pro` 主从密钥

1. **L1 双 SPKI Pinning + L2 `(connEpochNonce, streamKind, seq)` 防重放封装**：客户端强制 TLS 1.3 并内置主备双 SPKI 哈希；已登录控制面按连接生成随机 `16B connEpochNonce`，按 `REST / WS_C2S / WS_S2C` 独立维护 `seq` 并绑定 `AAD = v1|sid|connEpochNonce|streamKind|Method|Path|seq|ts`（配合服务端 `2048` 位滑窗，彻底消除并发慢请求与 CLI `< 300ms` 接管 `403` 死锁）。
2. **`1-Pro` 单向增量冷备、双因子重绑、两阶段配对与 1v1 设备自生单向发送链**：
   - **单事务原子激活与 `ColdBackupHybridPublicKey` 免助记词增量冷备**：首台设备在单事务内提交 `(username, inviteCode)`、注册 Passkey 并上传 24 词派生的 `(masterSigningPub 32B, coldBackupHybridPub 1600B, encryptedKeyBackup)` 后**立即在内存销毁助记词与 `ColdBackupPriv`**；各设备钥匙串仅留**只加密公钥 `ColdBackupHybridPublicKey`**，每当入新群或轮换云盘 `SpaceEpochKey` 时单向封装新纪元帧，凭 `key_backup_version` 乐观锁 `CAS` 追加上云；全丢机恢复采用**「管理员 `15min` 一次性恢复码 + 24 词 `MasterSigningPrivateKey` 挑战签名」双因子重绑 Passkey**；
   - **`300s` 两阶段 `ACK` 扫码配对与 `<= 8` 台设备上限**：跨端设备生成独立子密钥对与发言签名公钥，经 `Argon2id(16MiB, ops=2)` 7-Emoji SAS 核验后，主设备移交全域压缩密钥归档（含会话 `EpochKey`、云盘历代 `SpaceEpochKey` 与个人盘根包裹键），子设备 0-RTT 拉取 `IssuedSessionBootstrapDTO` 落盘后经**轨道二已登录会话**发送 `POST /api/auth/pairing/ack` 才销毁配对包；单用户活跃设备硬上限 **`8` 台（`K_max = 2`）**；
   - **1v1 设备自生单向发送链、外层序号掩码、`48B` 盐化抗量子撤回承诺 & 全字段内层签名**：1v1 各设备首次发信前先发禁撤回 `SEALED_SENDER_CHAIN_INIT` 控制帧分发 `SenderChainSeed` 与 `chainSalt`（新配对/冷恢复端支持 `fetchEpochChainInitSlices` 一次性补齐当前纪元种子帧），后续帧外层带动态盲化 `2B blindedChainID` 与 `HMAC-SHA384` 异或掩码序号（根除多端并发 `Chain Fork` 且外层零设备聚类）；撤回采用双层域分离盐化的完整 **`48B` `SHA-384` 承诺**（`192-bit` 抗 Grover 量子原像安全）；群与云盘遇 `rotation_required` 脏纪元写屏障先旋转再发信；内层签名覆盖 `SealedInnerMessageEnvelope` 全部字段；iOS NSE 硬禁挂载 SwiftData 且仅只读 `peek` 解密。
3. **`.lbvault` Meta 独立 Nonce、`29B` 物理块 AAD、`X-LB-Capability` 流通道与免专利跨端实时语音**：
   - `.lbvault` 首片头部为 `39B "LBVE" Header || UInt32BE(metaCipherAndTagLen) || MetaCiphertext || 16B MetaTag`（由独立 `"LBVE-META-V1"` 派生 Key/Nonce + `55B` AAD，内嵌 `<= 32KB` `ChunkOffsetTable`），每数据块为 `4B frameLen + Ciphertext + 16B Tag`（确定性 `12B Nonce` 不随块落盘），`29B` 块 AAD 绑定不可变 `(storageBlobUUID 16B || plainChunkLen 4B || chunkIndex 8B || flags 1B)` 解耦逻辑版本号（升版必换全新 `32B FileKey`）；**彻底废除 `X-LB-Blind-*`，全数据面统一凭控制面签发的短期 `X-LB-Capability` Header 访问**（IM 附件在 E2EE 密文内嵌根密钥域持久 `objectProofHMAC` 零查归属换取流票据）；
   - 预览走内存 `CGImage`、仅暴露 `getBytesAtPosition`（`getBytePointer = nil`）直绑 `SecureBuffer` 的 `CGDataProvider` PDF 渲染与 `lbvault://` 流加载；
   - 语音条 Apple 端采用内存环形 `AAC-LC 48kHz @ 256kbps`（跨端 `.opus`）；多人实时通话采用 **SFrame E2EE + 默认 `forcedRandomTwoRelay`（单机节点自动平滑回退）**，Apple 原生端使用硬件 **`AAC-ELD 48kHz 192~320kbps`**，**Linux/Win/Android 及混编多人房间自动协商切换至免专利内置 `.opus48kFallback510k`（零 `libfdk-aac` 专利分发风险）**。
