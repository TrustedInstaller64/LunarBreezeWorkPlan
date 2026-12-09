# 01 · 客户端后量子加密、安全芯片保险箱与硬件反 DMA 专册

> **范围**：纯客户端侧（Apple 四端 + macOS `lbw` + Windows/Linux `DesktopShell` + Linux `lbw` + Android + 公开表单应急页）密码学原语、安全芯片封存、**启动第 0 步硬件反 DMA 强制门禁**、运行态内存密文常驻与「光栅化即焚」管线。  
> *(注：服务端 L2 Redis 防重放网关、L4 `LB_SERVER_MASTER_KEY` 数据库落盘与 SEV-SNP/TDX 机密计算规范已分离至 `../LunarBreezeWorkServer/01-SERVER-CRYPTO-GATEWAY-AND-AUTH-SPEC.md`。)*

---

## 1. 客户端安全红线与后量子密码学标准（NIST Category 5）

1. **端侧全生命周期零明文暴露**：
   - 采集即加密：文本、结构化请求、云盘文件、语音条、20ms 实时语音帧在端侧受保护内存中即刻加密后出站；
   - 磁盘全密文（App-Bound Vault）：本地 `.store` / `.db` / `.lbvault` 100% 密文落盘，严禁 `/tmp` 明文临时文件；外部 `sqlite3` / `strings` / Hex 强开仅见高熵乱码；
   - 内存非常驻明文：非可视区密文常驻 + `~Copyable SecureBuffer` + `16KB` 密钥护盾页 + `< 0.5ms` 光栅化即焚 + `< 5ms` 睡眠/失焦全清零。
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

## 3. 强制启动门禁：硬件反外设 DMA 自检（零妥协阻断）

客户端在**启动第 0 步——早于解封 `LocalVaultMasterKey`、挂载本地数据库及建立任何网络连接前**，强制检测宿主机外设 DMA 重映射隔离（抵御 Thunderbolt / USB4 / PCIe / M.2 物理 DMA 偷内存）；**不支持或处于直通旁路时直接报错终止，绝不降级放行**：

| 客户端平台 | 底层检测机制 | 阻断条件 | 强制弹出的报错信息（含错误码与修复指引） |
| :--- | :--- | :--- | :--- |
| **Apple 四端 + macOS `lbw`** | 检测 Apple Silicon **DART**（或 Intel T2 / VT-d + SIP 完整性） | 非 Apple Silicon 且无有效内核 VT-d DMA 隔离，或内核保护被关闭 | **`[LB-DMA-ERR-101] 硬件防 DMA 内存隔离未就绪，已拒绝启动`**<br>`检测到当前设备缺少 Apple DART 或有效的 Intel VT-d 内核 DMA 重映射保护。为防止外部 Thunderbolt / PCIe 接口直接读取内存明文，应用已拒绝解封本地密钥并终止运行。请更换搭载 Apple Silicon 的受信任设备，或恢复系统完整性保护后重试。` |
| **Windows 11 GUI** | Rust 调用 `NtQuerySystemInformation(SystemDmaProtectionInformation)` 与 `Win32_DeviceGuard` | BIOS 未开启 **Intel VT-d / AMD-Vi**，或 **Kernel DMA Protection** 为关闭/旁路态 | **`[LB-DMA-ERR-201] 未开启硬件 IOMMU 反 DMA 保护，已拒绝启动`**<br>`硬件安全自检未通过：当前主机未启用内核 DMA 保护（Kernel DMA Protection: Disabled；未检测到激活的 Intel VT-d 或 AMD-Vi IOMMU 重映射单元）。外部高速接口存在直接读取物理内存风险，本地安全保险箱已锁定。请进入主板 UEFI/BIOS 开启「Intel VT-d」或「AMD IOMMU」，并在「Windows 安全中心 -> 设备安全性 -> 内核隔离」中确认开启内核 DMA 保护后重新启动。` |
| **Linux GUI & Linux `lbw`** | 检查 `/sys/class/iommu/` 非空、`/sys/kernel/iommu_groups/` 有效分组，扫描 `/proc/cmdline` | **场景 A**：`/sys/class/iommu` 为空<br>**场景 B**：含 `iommu=pt` / `iommu=off` / `iommu.passthrough=1` | **场景 A**：**`[LB-DMA-ERR-301] 致命安全阻断：未检测到激活的硬件 IOMMU 单元`**<br>`/sys/class/iommu 为空，当前主机未启用 Intel VT-d / AMD-Vi / ARM SMMU 反 DMA 内存隔离，已拒绝解封密钥并退出。请在 BIOS 中开启 VT-d / IOMMU，并配置内核启动参数 intel_iommu=on 或 amd_iommu=force_enable（配合 iommu.strict=1）。`<br>**场景 B**：**`[LB-DMA-ERR-302] 致命安全阻断：检测到 IOMMU 处于直通旁路模式（Passthrough）`**<br>`内核启动参数包含 iommu=pt 或 iommu.passthrough=1，外部 PCIe/Thunderbolt 设备可绕过页表隔离直接访问物理内存。请移除旁路参数并启用严格 DMA 隔离后重启系统。` |
| **Android** | JNI 校验 `ro.boot.verifiedbootstate == green`、SELinux `Enforcing`、`StrongBox`/TEE 与 SMMU | 解锁 Bootloader、Root、SELinux `Permissive` 或硬件隔离失效 | **`[LB-DMA-ERR-401] 设备底层内存安全完整性校验失败`**<br>`检测到设备 Bootloader 已解锁、SELinux 非强制模式或硬件级密钥与内存隔离异常（VerifiedBoot / StrongBox 校验未通过），无法保障运行内存免受底层提取，应用已终止运行。` |

---

## 4. 客户端运行态内存密文常驻与「光栅化即焚」管线

```text
[阶段 A: 静态/后台驻留态]  ──>  [阶段 B: UTF-8 逻辑明文态]  ──>  [阶段 C: 字形光栅位图态]  ──>  [阶段 D: 屏幕合成帧缓冲]
  .lbvault / AES-GCM 密文        < 0.5ms 瞬时 SecureBuffer        CGImage / 纹理像素             防回读受保护窗口表面
```

1. **非可视区 100% 密文常驻**：Store 列表仅持有 `EncryptedMessageSlice`，未进 Viewport 的消息 **0% 解密**；活跃 `EpochKey` 采用 **OpenSSH 式 `16KB Prekey Shield Page`** 掩码保存。
2. **Swift 6 `~Copyable SecureBuffer`**：`mmap` 独立匿名页 + 前后 `PROT_NONE` 哨兵页 + `mlock` / `VirtualLock` 锁死物理页禁 Swap/休眠镜像 + 反调试反转储（`PT_DENY_ATTACH` / `MADV_DONTDUMP` + `PR_SET_DUMPABLE=0`）+ 闲置 `mprotect(..., PROT_NONE)` + `deinit` 强制 `memset_s` / `explicit_bzero`。
3. **显示期「光栅化即焚（Rasterize-and-Zeroize）」**：在 `SecureBuffer` 内瞬时解密 UTF-8 -> `CFStringCreateWithBytesNoCopy` 零拷贝直调 `CoreText`（Win/Linux 调 Rust `cosmic-text`）绘成单气泡位图 -> **`< 0.5ms` 返回前立即 `memset_s` 清零 UTF-8 字节**，堆内存 0 明文字符串（复制走 30s 自动清空剪贴板按钮）。
4. **系统显存防回读 + `< 5ms` 睡眠/失焦全清零**：窗口启用 `NSWindow.sharingType = .none` / `WDA_EXCLUDEFROMCAPTURE` / `FLAG_SECURE` / Wayland 隔离；监听合盖、锁屏、`PrepareForSleep` 与失焦超时，`< 5ms` 清零密钥/索引并销毁全部气泡纹理。

---

## 5. 端侧数据流封装、`.lbvault` 容器与主从设备密钥

1. **L1 双 SPKI Pinning + L2 请求封装**：客户端强制 TLS 1.3 并内置主用 + 离线冷备双 SPKI 哈希；未登录请求针对服务端静态混合公钥做 0-RTT 封装，已登录请求绑定 `v1|sid|Method|Path|Seq|Ts` AAD 与本地 64 位单调序号。
2. **L3 盲发件人消息、多设备 4 槽位洗牌信封与主从密钥生命周期**：
   - 首台 Apple 设备凭一次性邀请码绑定 Passkey，生成 `MasterKeyPair (X25519 + ML-KEM-1024)` + `BackupKey`，以 `kSecUseDataProtectionKeychain: true` + `kSecAttrSynchronizable: true` 存入共享钥匙串；同步强制生成 **24 词恢复码**（端侧 `Argon2id + HKDF-SHA384` 加密冷备包上传）；
   - Windows / Linux（含 SSH UTF-8 二维码）/ Android 生成独立子设备双密钥对与内层发言验签密钥对，新旧设备同步运行 **`Argon2id(16MiB, ops=2)` 派生 7-Emoji SAS 双端视觉核验**，确认一致后由 iPhone 一次刷脸完成「登录授权 + 主密钥交叉签发子证书 + PQ-Hybrid 移交活跃 `EpochKey`」；
   - 发送端校验全体成员活跃设备 `master_signature`，按每用户 **4 槽位随机诱饵补齐洗牌并附 `2B` 加密密钥指示符**封装后量子信封；群组 `EpochKey` **严禁合并**（遇 `409` 并发旋转直接重生成随机密钥，旧密钥转入 **`ReadOnlyGrace` 只读宽限态**解密在途消息后物理清零）；1v1 私聊叠加**逐条 `HKDF-SHA384` 对称链棘轮 + `12h + ε`（`1 - u^N` 统计掩蔽）周期轮换**；所有 IM 消息内收真实 `sender_id`/`@提及`/表态并执行 **ISO/IEC 7816-4 `256B` 分桶填充** + 内层设备签名防群内伪造。
3. **`.lbvault` 透明压缩容器、盲签流式通道、内存媒体与 `AAC-ELD 320kbps` 强制双中继实时语音**：
   - 文件/图片/语音条统一封装为 `.lbvault`（`39B "LBVE"` 魔数头 + `EncryptedFileMeta` + 确定性 Nonce 与块级 AAD 分块流；云盘上传 `.log / .csv / .json / .txt / .wav / .bmp` 等白名单未压缩源文件自动先在 `SecureBuffer` 执行分块 `zstd` 透明压缩后再块级加密），本地缓存仅存 `UUID.lbvault`；IM 附件与 `PERSONAL` 个人盘强制启用 `X-LB-Blind-Pubkey / Ts / Sig` 盲签流式通道；
   - 预览走内存 `CGImage` 与自定义 `AVAssetResourceLoaderDelegate`（`lbvault://`），显式确认后经四道护栏导出至 `~/Downloads`（独立临时会话硬禁导出）；
   - 语音条采用**内存环形缓冲区 `AAC-LC 48kHz @ 256kbps`**（`Opus` 备用）直封 `.lbvault`；多人实时语音通话采用 **SFrame（RFC 9605）端侧加密 + `AAC-ELD 48kHz` 最高码率（单声道 `192kbps` / 立体声 `320kbps`，戴耳机 Hi-Fi 直通 + 弱网 `N+(N-1)` 双帧冗余）**，并**全站默认强制开启 `forcedRandomTwoRelay`（随机双选 2 个 `SwiftNIO` 中继端点 + 硬禁直连 IP 出站）**，100% 隐藏员工住宅/差旅真实公网 IP。
