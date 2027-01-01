<h1 align="center"><img src="docs/images/app-icon.png" width="56" height="56" align="absmiddle" alt="Shark-zn"> Shark-zn</h1>

<p align="center"><b>面向多款 Android 设备的一键临时 root 与管理器切换工具</b></p>

> [!CAUTION]
> ### 追加验证仅限原有五个设备系列
>
> **今后的内核更新与追加验证仅限原有清单：OnePlus 12、OnePlus 13、OnePlus 15、OnePlus 16 与 Find X9 Ultra**

> [!IMPORTANT]
> **支持以配置（profile）为准，不接受新的设备系列。**
>
> - 应用将完整的内核版本号（`uname -r`）精确匹配到已知配置（profile）。下表记录的是经过测试的配置，**不是白名单**。
> - 其他共享已映射内核的设备或地区版本可以**自行承担风险**尝试。它们未经验证、不受支持，可能出现崩溃、重启、数据丢失或设备无法开机。
> - 已知的未测试冲突会显示 **Untested device profile** 警告，并要求在一键 root 前确认。未知内核版本号仍然不受支持。
> - 不提供新设备系列/配置（profile）与逐设备验证。新设备支持请求将被关闭。通过 Telegram 发送的请求会被忽略并删除。
> - 今后的内核更新与追加验证仅限原有清单：**OnePlus 12、OnePlus 13、OnePlus 15、OnePlus 16 与 Find X9 Ultra**。针对这些系列在未映射内核上的报告不算新设备请求。如果报告者愿意测试专用构建并提供完整的干净启动日志，可以考虑提供测试构建。不承诺成功、兼容性、支持或时间表。其他设备不会加入验证。
>
> 详见 [基于配置（profile）的准入与自担风险政策](docs/profile-policy.md)。

> [!WARNING]
> **已知不稳定 —— Find X9 Ultra 17.0.2.300 / CPH2841（以及内核匹配的 PMA110 / PMA120）**
>
> Shark-zn 2.6.8 包含针对内核
> `6.12.69-android16-6-gb1d12d482d76-ab16966461-4k` 的 CPH2841 配置（profile），并作为
> Stable 发布，但 CVE-2026-99491 路径仍然存在间歇性、原因不明的
> 整机重启。该问题在 KernelSU Next、后续的 7 次重试
> 实验，以及上游 realcred 参考实现中均复现过。20625 KernelSU 路径
> 完成了 6/6 干净启动，但不保证稳定性。一次尝试失败后不要在
> 同一次开机内重试；请先冷启动。只在你拥有且可以承受损失的
> 硬件上使用。
>
> PMA120 是 PMA110 的卫星通信版。对于确切的
> `PMA120_17.0.2.300(CN01)` OTA，其 payload 清单的 boot SHA-256 与本地
> PMA110 `.300` boot 镜像一致，且 PMA110/CPH2841 `.300` 内核
> 具有相同的 SHA-256 和上述版本字符串。因此应用会把报告该确切内核的
> PMA120 映射到 CPH2841 引擎。PMA120 仍是
> 未经验证的设备变体；卫星版特有的差异未经测试，
> 不提供成功或稳定性保证。

> [!WARNING]
> **已知不稳定 —— vivo X300 Pro OriginOS 17.1.13.12 / V2502W**
>
> Shark-zn 2.6.8 包含 vivo X300 Pro 在内核
> `6.12.81-android16-6-g653286294e02-abogki584972954-4k`（OriginOS
> 17.1.13.12.W10）上的 V2502W 链。验证总计完成 25/28 次冷启动，并非
> 3/3 全净；一次 SukiSU Ultra 尝试在 wacom 写入竞争中 panic。任何
> 一次运行都可能 panic 或重启。不要在同一次开机内重试；请先冷启动。
> 只在你拥有且可以承受损失的硬件上使用。

> [!WARNING]
> **已知不稳定 —— OnePlus 13（PJZ110）17.0.2.300**
>
> `6.6.118-android15-8-ge10635625ae9-abogki577807702-4k` 配置（profile）
> 已包含在 Shark-zn 2.6.8 中。它使用 20606 构建测试：
> 6 次干净启动尝试中 5 次成功；run3 在
> `fake_uid` 阶段自动重启，runs4–6 成功。机主于
> 2026-12-21 接受了这一汇总结果。这不是干净的
> 3/3 验证，不保证稳定性。一次尝试失败后不要
> 在同一次开机内重试；请先冷启动。
> 只在你拥有且可以承受损失的硬件上使用。

> [!WARNING]
> **已知不稳定 —— OnePlus 13（CPH2649）17.0.2.300**
>
> `6.6.118-android15-8-gcfe96e1b603c-ab16683816-4k` 配置（profile）
> 已包含在 Shark-zn 2.6.8 中。它在转换的
> CPH2649 上使用 20608 构建测试：6 次干净启动尝试中 5 次成功；
> run1 在 `fake_uid` 阶段自动重启，runs2–6 成功。
> 机主于 2026-12-21 接受了这一汇总结果。这不是
> 干净的 3/3 验证，不保证稳定性。一次尝试失败后
> 不要在同一次开机内重试；请先冷启动。
> 只在你拥有且可以承受损失的硬件上使用。

<p align="center">
  <a href="https://github.com/Mosota/shark-zn/releases"><img src="docs/badges/release-2.6.20.svg" alt="Release"></a>
  <a href="LICENSE"><img src="docs/badges/license.svg" alt="License"></a>
  <img src="docs/badges/android.svg" alt="Android">
  <img src="docs/badges/kotlin.svg" alt="Kotlin">
  <img src="docs/badges/compose.svg" alt="Compose">
  <img src="docs/badges/kernel-2.6.0.svg" alt="Kernel">
</p>

> **基于 [kpgc10kai/Shark-en](https://github.com/kpgc10kai/Shark-en) 的中文分支 Shark-zn。**
> 上游于 2026 年 11 月删除了其源码仓库，目前只在
> [Yunnijian/Shark-Releases](https://github.com/Yunnijian/Shark-Releases)
> 发布二进制和更新说明（仅发布，无源码）。
> 本分支从最后一次同步的源码（v2.5.1）继续，
> 并跟进该发布页：应用功能与新的内核配置（profile）
> 从已发布的 APK 移植，每个分支发布版会说明
> 它跟进的上游版本。与上游的
> 源码级同步已不再
> 可能。
>
> 不提供任何保证。只在你拥有的设备上使用，安装前请阅读
> [在上游与本分支之间切换](#在上游与本分支之间切换)。
>
> **本分支以 `Shark-zn` 名义发布，包名 `com.shark.zn`（可与上游 Shark-en 并存）。
> 上游项目仍是 [Yunnijian/Shark](https://github.com/Yunnijian/Shark)；
> Shark-zn 是独立的衍生项目，不是官方上游构建。**

Shark-zn 支持 OnePlus、OPPO、Realme 等设备，无需解锁 BL；
开始只需要 adb shell。通过 Stellar 或 Shizuku，应用驱动设备上的漏洞利用，
获得临时内核权限，然后为所选管理器加载 LKM，
最终提供 KernelSU、KernelSU Next、BakaSU、
SukiSU Ultra、SukiSU Nova、YukiSU 或 FinaSU 的 root 环境。

## 界面

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/app-home.jpg" width="180" alt="Home"><br><sub><b>主页</b></sub></td>
    <td align="center"><img src="docs/screenshots/app-manager-dropdown.jpg" width="180" alt="Root manager"><br><sub><b>Root 管理器</b></sub></td>
    <td align="center"><img src="docs/screenshots/app-extras.jpg" width="180" alt="Extras"><br><sub><b>附加选项</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/kernelsu-manager.jpg" width="180" alt="KernelSU manager"><br><sub><b>KernelSU</b></sub></td>
    <td align="center"><img src="docs/screenshots/app-about.jpg" width="180" alt="About"><br><sub><b>关于</b></sub></td>
    <td align="center"><img src="docs/screenshots/app-manual.jpg" width="180" alt="Manual"><br><sub><b>手册</b></sub></td>
  </tr>
</table>

## 当前稳定版（2.6.21）

`Shark-zn_2.6.21` 是当前稳定版。已验证设备与确切的
内核字符串见[已验证设备](#已验证设备)；标记为已验证的配置（profile）
是稳定的。Shark-zn 2.6.21 在 2.6.20 基础上把应用名改为 Shark-zn、包名改为 `com.shark.zn`，并包含 2.6.21 的更新提醒修复（关闭更新弹窗后同一版本不再反复全屏提示）。2.6.20 改进了无线 ADB 重连与自动配对，并保留了 2.6.19 的管理器警告修复、2.6.18 的 Untested device 警告门控、2.6.17 的开机自动 root 修复，以及所有更早的修复。

- **无线 ADB 无需新配对码即可重连**：配对成功后，应用会先重试已保存的
  本地 ADB 端口，包括旧的内存连接看起来仍然连接的情况。如果该端口
  已失效，它会通过 mDNS 发现
  当前的 `_adb-tls-connect._tcp` 服务，
  用存储的 ADB 密钥认证，并保存新端口。如果
  五秒内没有找到已授权连接，则回退到现有
  配对流程。配对码不会被存储。
- **自动配对端口等待**：当无障碍辅助程序在 mDNS 解析出新配对端口之前
  提交配对码时，辅助程序现在会等待该服务最多五秒，
  然后才回退到本地候选端口扫描。这避免了使用无关端口。
- **未测试管理器警告修复 —— Note15 4G 6.12.69 配置（profile）**：KernelSU
  是 `CVE61269_NOTE15` 唯一经过验证的管理器。自 2.6.19 起，
  其他真实管理器对该配置仍可选择，但会显示
  **Untested manager**，要求显式确认，并跳过开机自动 root。
  这不增加任何管理器验证，也不改变其他配置（profile）。
- **未测试设备警告修复 —— 共享 Note15 4G 6.12.69
  内核的设备**：验证只适用于 `spinel`（Redmi Note 15 4G）在
  `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k` 上。自 2.6.18 起，
  共享该内核的其他设备（例如 HyperOS 4 上的
  Redmi Note 14 4G `tanzanite`，见
  [#95](https://github.com/kpgc10kai/Shark-en/issues/95)）
  会收到 Untested device profile 警告并要求确认。该报告
  不会把 tanzanite 加入已验证表，也不会为其验证任何
  管理器；不承诺支持。
- **后端已就绪时开机自动 root 的修复**：如果活动从开机广播创建时
  Shizuku 或 Stellar 已经可用并已授权，其 sticky binder 回调可能在
  `autoRootRequested` 尚未设置时就运行
  `refreshAuth()` / `maybeStartAutoRoot()`。现在该请求会在配置（profile）、管理器和
  漏洞利用状态初始化完成后评估一次，
  并在权限结果变为已授权时重试。配置（profile）、
  原生 runner、管理器选择，以及
  未测试选择的安全门控均未改变。
- **未测试设备警告修复 —— 6.1.141 内核上的 OnePlus 12 变体**：
  验证只适用于确切的 CPH2573 / OP595DL1 /
  CPH2573IN 配置。自 2.6.16 起，共享
  `6.1.141-android14-11-o-g9bf0b7a7c4cb` 的其他型号或产品（例如
  [#273](https://github.com/kpgc10kai/Shark-en/issues/273) 中的 CPH2583）会收到
  Untested device profile 警告并要求确认。报告者用 FinaSU 1.8.3 + Shizuku 的
  单次成功不会把该变体加入已验证表；它仍是用户自担风险的
  未跟踪设备冲突，且 FinaSU 对该配置仍是未测试管理器。
  配置（profile）、原生 runner 和管理器选择均未改变。
- **未测试设备警告修复 —— FLOURITE 内核冲突**：对于
  `6.1.157-android14-11-g14047afecd8b-ab16012876`
  （`CVE61157_FLOURITE`）和
  `6.1.157-android14-11-g78a0a76cd7b7-ab15497637`
  （`CVE61157_FLOURITE_308`），除非设备是该内核
  已验证的 POCO M8 Pro 5G 产品
  （前者为 `flourite_p_eea`，后者为 `flourite_p_global`，品牌 POCO），
  否则现在会显示 Untested device profile
  警告并要求确认。这覆盖未跟踪的冲突，
  包括小米 14 Pro `shennong`（[#275](https://github.com/kpgc10kai/Shark-en/issues/275)）、
  Redmi Turbo 3 `peridot`、POCO F7 Pro `zorn`、Redmi Note 15 Pro+ 5G 以及
  其他地区产品。未跟踪设备的成功报告
  不会把其中任何设备加入已验证表，也不承诺支持。
  配置（profile）、原生 runner 与已验证的管理器选择均未改变。
- **新验证配置（profile）—— OnePlus 12 CPH2573，Android 16 /
  `CPH2573_16.0.10.501(EX01)`**，内核
  `6.1.141-android14-11-o-g9bf0b7a7c4cb`。**KernelSU v3.3.1 (32680-5) +
  Shizuku-Next**：3/3 全新启动成功，每次开机一次尝试（6285 /
  6144 / 6122ms），每次都有 uid0、`u:r:ksu:s0`、Enforcing，以及
  `kernelsu` 模块 Live。**KernelSU Next v3.4.2 (33355-5) + Shizuku-Next**：
  最后六次尝试连续成功；最初的 3 次系列为 2/3，
  完整的十次尝试数据集为 **8/10**，含两次失败
  （一次在 fake-cred 期间重启，
  一次 fake-euid 突发未命中超时）。机主接受了该汇总结果，两个管理器
  均针对该确切内核完成验证。其他五个真实管理器仅在
  Untested manager 警告与确认下可选。
  全新安装默认 KernelSU；该配置禁用 SUSFS。
  失败后不要在同一次开机内重试；先重启。
  [证据与完整测试数据](docs/op12-16.0.10.501-6141-stable.md)。
- **trace 缓冲区清理修复 —— 6.12.69 内核**：K61269 runner 的
  trace 缓冲区增长改动已经在稳定版附带的库中，
  但 2.6.12 的清理豁免被错误地限制在 versionNames 含
  `tracebuf-preview` 的情况。因此成功后的通用清理可能
  用 1 KiB 的请求（内核最小值 7）覆盖原生 runner 恢复的
  1410 KiB 环形缓冲区。2.6.13 把原生恢复豁免应用到每个
  `6.12.69-android16-6-*` 内核。内核 runner 与
  处理器未变。这是清理缺陷修复，不表示
  K61269 预览已通过待定的 3/3 验证；#267 仍然
  开启，且不做出任何新的 K61269 稳定性或支持声明。
- **已验证管理器修复 —— OnePlus 12 CPH2573，内核
  `6.1.157-android14-11-o-g8d67660c4543`**：**SukiSU Nova v3.0.0
  (35000-6) + Shizuku-Next** 现在加载 Nova 自己的 `liblaapkjdiji.so`，
  报告 Working / LKM / 内核完整版本 `v3.0.0-a900f6d8@release`。
  测试构建 20628 上的三次连续新启动运行在 JST
  06:56:26（8.8s）、07:05:46（6.3s）与
  07:07:53（10.1s）成功。第一次
  使用完整关机再开机；另外两次使用 `adb reboot`，
  机主接受了该系列的这种做法。
  三次都达到 uid0、模块驻留、`exploit exit=0`；该修复拒绝
  过期的共享 `/data/adb` 回退。Nova **仅对该确切内核**完成验证，
  在那里不再显示 Untested manager 警告。已处于活动状态的
  Verify/root 操作会跳过原生漏洞利用，也不添加 History 行。

- **新验证配置（profile）—— OnePlus 12 CPH2581 EU，Android 16 /
  `CPH2581_16.0.1.300(EX01)`**，内核
  `6.1.118-android14-11-o-gac2e718ebee6`。测试构建 20626 上的
  三次连续冷启动（18:10:58 / 18:19:59 / 18:23:03 JST）以
  **KernelSU Next v3.4.2 (33355-5) + Shizuku** 成功：全新延迟加载
  rc=0、uid 0、模块驻留、`exploit exit=0`，
  KernelSU-Next Working / LKM (GKI2)。
  **KernelSU Next 是该配置（profile）的已验证管理器**；其他六个
  真实管理器仅在 Untested manager 警告与确认下可选。
  全新安装默认 KernelSU Next。该配置仍禁用 SUSFS。
  电源菜单的重启不是冷启动：请完全关机，
  然后开机，每次开机只做一次尝试。
- **新验证配置（profile）—— OnePlus 12 CPH2581 GLO，Android 16 /
  `CPH2581_16.0.3.500(EX01)`**，内核
  `6.1.118-android14-11-o-g64180ab070e5`。测试构建 20620 上的
  三次连续干净启动（09:44:28 / 10:15:40 / 10:19:19）以
  **KernelSU Next v3.4.2 (33355-5) + Shizuku** 成功：全新延迟加载
  rc=0、uid 0、模块驻留、`exploit exit=0`，
  KernelSU-Next Working / LKM (GKI2)。
  **KernelSU Next 是该配置（profile）的已验证管理器**；其他六个
  真实管理器仅在 Untested manager 警告与确认下可选。
  全新安装默认 KernelSU Next。该配置仍禁用 SUSFS。
- 2.6.9 的管理器感知修复仍然有效：九个设备特定的 CVE61157
  变体对非 KernelSU 选择使用其管理器感知 runner；
  FinaSU 仅在 `CVE61157_FLOURITE` 上验证，CPH2841 限于其
  已验证的 KernelSU/KernelSU Next 选择，较旧的
  `CVE61258_X300PRO` 链仍仅支持捆绑的 KernelSU-Next。动态切换
  仍限于受支持的内核。
- 一种管理器/配置（profile）组合只有在带日志的三次连续干净启动成功之后才会被采纳（见[该政策](docs/profile-policy.md)）。
  2.6.7 的设备配置自担风险政策、警告与已知风险仍然有效。

稳定版下载：

<https://github.com/Mosota/shark-zn/releases/tag/Shark-zn_2.6.21>

稳定版 2.6.21 使用 versionCode **20621**。这是新包名 `com.shark.zn`
的首个版本，与上游 Shark-en（`com.shark.kty`）可同时安装，不共享数据。

不要把以下设备当作稳定版：Xiaomi Pad 8、POCO X8 Pro Max 与
OnePlus Pad Go 2。不要把一个设备的 runner 或偏移复用到
另一个内核配置（profile）上。

## 已验证设备

本表记录经过测试的设备配置；它**不是白名单**。
其他确切内核与已映射配置（profile）匹配的设备或地区版本
可以自行承担风险尝试。它们未经验证，
已知的未测试冲突会在应用内显示警告并要求确认。
未知内核版本号仍然不受支持。

> 按品牌分组，再按每个品牌内的设备名排列。

| 品牌 | 设备 | 系统 | 完整内核版本 |
| --- | --- | --- | --- |
| OnePlus | OnePlus 12 (CPH2573) | ColorOS 17 | `6.1.157-android14-11-o-g3d5d51510424` — 3/3 干净启动已验证（[说明](ports/op12-61157/README.md)）；BakaSU 管理器选项于 2.6.5 加入（3/3 应用内 UI，基础 CVE61157 变体）<br>`6.1.157-android14-11-o-g8d67660c4543`（17.0.2.300）— **4/4 干净启动已验证，使用 KernelSU 3.3.1 + Shizuku-Next 14.0.47-next；推荐 KernelSU**。**SukiSU Nova v3.0.0 (35000-6) + Shizuku-Next 在测试构建 20628 上验证 3/3 新启动运行**（一次完整关机再开机 + 两次 adb 重启；[#254](https://github.com/kpgc10kai/Shark-en/issues/254)、[说明](docs/op12-61157-nova-ksud-candidate.md)）。BakaSU 未在该内核上验证（5/9；不推荐）（[说明](docs/op12-17.0.2.300-profile-candidate.md)） |
| OnePlus | OnePlus 12 (CPH2573) | Android 16 / `CPH2573_16.0.10.501(EX01)` | `6.1.141-android14-11-o-g9bf0b7a7c4cb` — **在 CPH2573/OP595DL1/CPH2573IN 上验证，使用 KernelSU v3.3.1（3/3 全新启动）与 KernelSU Next v3.4.2（连续 6 次成功；累计 8/10，含两次已披露的失败）**；共享该内核的其他变体（如 CPH2583）收到 Untested device 警告（[证据](docs/op12-16.0.10.501-6141-stable.md)） |
| OnePlus | OnePlus 12 (PJD110, CN) | ColorOS 17 | `6.1.157-android14-11-o-ge6e1b4945763` — 与 CPH2573 相同配置（profile）；所有推导的偏移/位置/符号一致；2.5.25 中映射，3/3 待定 |
| OnePlus | OnePlus 12 (CPH2581 GLO) | Android 16 / `CPH2581_16.0.3.500(EX01)` | `6.1.118-android14-11-o-g64180ab070e5` — 在测试构建 20620 上使用 KernelSU Next v3.4.2 (33355-5) + Shizuku **验证 3/3，稳定**；全新延迟加载、uid0、模块驻留、Working/LKM。KernelSU Next 是唯一已验证管理器（[证据](docs/op12-16.0.3.500-61118-candidate.md)） |
| OnePlus | OnePlus 12 (CPH2581 EU) | Android 16 / `CPH2581_16.0.1.300(EX01)` | `6.1.118-android14-11-o-gac2e718ebee6` — 在测试构建 20626 上使用 KernelSU Next v3.4.2 (33355-5) + Shizuku **验证 3/3，稳定**；全新延迟加载、uid0、模块驻留、Working/LKM。KernelSU Next 是唯一已验证管理器；冷启动需要完整关机再开机（[证据](docs/op12-16.0.1.300-61118-eu-candidate.md)、[#269](https://github.com/kpgc10kai/Shark-en/issues/269)） |
| OnePlus | OnePlus 13 (CPH2649, CPH2653) | ColorOS 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` — 设备上已验证（[说明](ports/op13-66118/README.md)）<br>`6.6.118-android15-8-gcfe96e1b603c-ab16683816-4k`（17.0.2.300）— 配置可用（CVE66118）；机主于 2026-12-21 接受：6 次干净启动成功 5 次，含一次自动重启（不是干净的 3/3 结果） |
| OnePlus | OnePlus 13 (PJZ110, CN) | ColorOS 17 | `6.6.118-android15-8-gb1422e39c313-abogki552867473-4k`（17.0.1.202）— **官方 2.6.4 验证 3/3**（KernelSU 3.3.1、Shizuku；2026-12-20）<br>`6.6.118-android15-8-ge10635625ae9-abogki577807702-4k`（17.0.2.300）— 配置可用（CVE66118）；机主于 2026-12-21 接受：6 次干净启动成功 5 次，含一次自动重启（不是干净的 3/3 结果） |
| OnePlus | OnePlus 13R (CPH2691) | ColorOS 17 | `6.1.157-android14-11-o-gaf313efe1149`（17.0.0.105）— **验证 3/3，稳定**<br>`6.1.157-android14-11-o-gf068d80bf43b`（17.0.1.200）— 映射到通用 OP12 `k61157` 配置（profile）；**2.6.7 上的首个用户报告成功：一次成功（10229ms）与一次失败尝试（自动软重启）；不是 3/3。另有用户截图报告同一内核上 KernelSU Working。Untested device profile，自担风险**（[说明](docs/op13r-17.0.1.200-profile-candidate.md)、[#217](https://github.com/kpgc10kai/Shark-en/issues/217)、[#230](https://github.com/kpgc10kai/Shark-en/issues/230)） |
| OnePlus | OnePlus 15 (PLK110, CPH2745, CPH2747 GLO/EU) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k`<br>`6.12.58-android16-6-g925a103d123c-ab15898589-4k` — 配置可用；3/3 待定 |
| OnePlus | OnePlus 15T (PLZ110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OnePlus | OnePlus 16 (PYB110) | ColorOS 17 | `6.18.21-android17-5-gf957accaf563-ab15926176-4k`<br>`6.18.21-android17-5-g7fcbffcad3e1-ab16353812-4k` — 配置可用；3/3 待定<br>`6.18.21-android17-5-g5489049a8442-ab16881216-4k` — **验证 3/3，稳定**（2.6.1） |
| OnePlus | OnePlus Ace5 (PKG110, `PKG110_17.0.0.105`) | ColorOS 17 | `6.1.157-android14-11-o-g7cdd565ce1ed` — **验证 3/3，稳定** |
| OnePlus | OnePlus Ace5 Pro (PKR110) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` |
| OnePlus | OnePlus Ace6 (PLQ110) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k`<br>`6.6.118-android15-8-gb1422e39c313-abogki552867473-4k` |
| OnePlus | OnePlus Ace6 Ultra (PMB110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OnePlus | OnePlus Ace6T (PLR110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k`<br>`6.12.38-android16-5-g844001fb8721-ab14552068-4k` |
| OnePlus | OnePlus Ace7 (PYF110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OnePlus | OnePlus Ace7 Pro (PMS110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OnePlus | OnePlus Pad Go 2 (OPD2504) | ColorOS 16 / Android 16 | `6.1.157-android14-11-o-g0d62917f9b14` — **实验性 1/3**，测试构建 9026；不要当作稳定版 |
| OnePlus | OnePlus Pad2 Pro (OPD2413) | ColorOS 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` |
| OnePlus | OnePlus Pad3 Pro (OPD2513) | ColorOS 16/17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k`<br>`6.12.58-android16-6-g7704a1ae279b-ab15213644-4k` |
| OPPO | OPPO Find N5 (PKH110) | ColorOS 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` |
| OPPO | OPPO Find X10 (PMW110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OPPO | OPPO Find X10 Pro Max (PMX110) | ColorOS 17 | `6.18.21-android17-5-gf957accaf563-ab15926176-4k` |
| OPPO | OPPO Find X8 Ultra (PKJ110) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` |
| OPPO | OPPO Find X9 (OPG07, JP au `OPG07_16.0.10.601(EX01)`) | ColorOS 16 | `6.12.58-android16-6-g925a103d123c-ab15898589-4k` — **验证 3/3，稳定**；常量来自设备自身的 16.0.10.601 boot 镜像（[说明](ports/opg07-61258/README.md)） |
| OPPO | OPPO Find X9 (PLJ110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OPPO | OPPO Find X9 Pro (PLG110) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OPPO | OPPO Find X9 Ultra (PMA110, CPH2841 IN/MY) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` — 配置可用；3/3 待定 |
| OPPO | OPPO Find X9 Ultra (CPH2841, 17.0.2.300) | ColorOS 17 | `6.12.69-android16-6-gb1d12d482d76-ab16966461-4k` — **随 2.6.3 发布；CVE-2026-99491 存在已知的间歇性重启** |
| OPPO | OPPO Find X9 Ultra (PMA120 卫星版) | ColorOS 17 | `6.12.69-android16-6-gb1d12d482d76-ab16966461-4k`（PMA120_17.0.2.300(CN01)) — **未验证的卫星变体**；`.300` boot 与 PMA110 `.300` 字节一致，内核与 CPH2841 `.300` 字节一致，因此映射到 CPH2841 引擎；受同样的间歇性重启警告约束 |
| OPPO | OPPO Find X9s Pro (PME110EX) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OPPO | OPPO K13 Turbo Pro (PLE110) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` |
| OPPO | OPPO K15 Pro+ (PMG110) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` |
| OPPO | OPPO Pad 5 Pro (OPD2511) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| OPPO | OPPO Pad Mini (OPD2515) | ColorOS 16/17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k`<br>`6.12.58-android16-6-g7704a1ae279b-ab15213644-4k` |
| OPPO | OPPO Pad4 Pro (OPD2409) | ColorOS 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` |
| OPPO | OPPO Reno15 5G (CPH2825) | ColorOS 16 / 17 beta | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` |
| Realme | Realme 15 Pro 5G (RMX5101) | ColorOS 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` — **验证 3/3，稳定** |
| Realme | Realme GT8 (RMX6699) | ColorOS 17 | `6.6.118-android15-8-g9bc34d5b0c79-abogki537459655-4k` |
| Realme | Realme GT8 Pro (RMX5200) | ColorOS 17 | `6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| Realme | Realme Neo8 (RMX8899) | ColorOS 16/17 | `6.12.38-android16-5-g844001fb8721-ab14552068-4k`<br>`6.12.69-android16-6-g242e1a07f878-ab15865446-4k`<br>`6.12.69-android16-6-g5fd39602326e-ab16372235-4k` |
| HONOR | HONOR 600 (VKJ-NX9) | MagicOS 11 / Android 17 | `6.6.118-android15-8-gc901ea41aa32-ab15981388-4k` |
| vivo | vivo X300 Pro (PD2502 / V2502A) | OriginOS 7 / Android 17 | `6.12.58-android16-6-g7dd0640b94c9-abogki583693127-4k` — 合并 runner 上**验证 3/3，稳定**（规范 `8614b7d4…`；PD2502_A_17.1.13.6.W10）（[说明](ports/v2502/README.md)） |
| vivo | vivo X300 Pro (PD2502 / V2502A) | OriginOS 17.1.13.12 / Android 16 | `6.12.81-android16-6-g653286294e02-abogki584972954-4k` — **2.6.4 新增；冷启动运行 25/28**，已知 wacom UAF 竞争；不是 3/3 全净（[说明](docs/v2502w-17.1.13.12-manager-coldboot.md)） |
| vivo | vivo X300 Ultra (V2562) | OriginOS 16 / 17 | `6.12.58-android16-6-g09eda8c8505a-ab15950084-4k`（17.1.6.41）— **CVE-2026-99491 链，验证 3/3 次冷启动**<br>`6.12.58-android16-6-ga0924fec0959-ab16880834-4k`（17.1.7.6）— 同一链，**应用驱动的冷启动验证 7/7**（[说明](ports/v2562/README.md)）；共享该版本号的非 V2562 设备（如 V2514）对该引擎未验证，会收到自担风险警告 |
| POCO | POCO F7 (onyx) | HyperOS 4 | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` — 与 X7 Pro 内核字符串相同，**独立设备；验证 3/3，稳定** |
| POCO | POCO F8 Pro (annibale) | HyperOS 4 | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` — **验证 3/3，稳定** |
| POCO | POCO M8 5G (kunzite) | HyperOS 4 / Android 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` — **在 OS4.0.8.0.XPQMIXM 上验证 3/3，稳定**；`kunzite_p_global`（品牌 POCO）在 OS4.0.9.0.XPQMIXM 上有调试构建的**用户报告 3/3 干净启动日志**（[#210](https://github.com/kpgc10kai/Shark-en/issues/210)）。其他 kunzite 变体（包括 `kunzite_p_eea`）未验证，仅在未测试 profile 警告下自担风险允许；据报告 Redmi Note 15 5G 在该内核上卡顿/重启。 |
| POCO | POCO M8 Pro 5G (flourite, OS3.0.308) | HyperOS 3 / Android 16 | `6.1.157-android14-11-g78a0a76cd7b7-ab15497637` — **验证 3/3，稳定**（[说明](ports/flourite-308-61157/README.md)） |
| POCO | POCO M8 Pro 5G (flourite) | HyperOS 4 / Android 17 | `6.1.157-android14-11-g14047afecd8b-ab16012876` — **验证 3/3，稳定**（[说明](ports/flourite-61157/README.md)） |
| POCO | POCO X7 Pro | HyperOS 4 | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` — **验证 3/3，稳定**（[说明](ports/xiaomi-hyperos4-66118/README.md)）；应用按内核匹配，而非 EEA/Global 地区（[#186](https://github.com/kpgc10kai/Shark-en/issues/186)） |
| POCO | POCO X8 Pro Max | HyperOS 4 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` — 与 OP13 内核字符串相同，**独立设备；实验性**（[说明](ports/pocox8max-66118/README.md)） |
| Redmi | Redmi K80 (zorn) | HyperOS 4 / Android 17 | `6.1.157-android14-11-g2de7246565ac-mi` — **验证 3/3，稳定**（OS4.0.3.0.XOKCNXM）（[说明](ports/k80-61157/README.md)） |
| Redmi | Redmi Note 14 4G (tanzanite) | HyperOS 3 / Android 16 | `6.12.30-android16-5-g6e872b4863d6-ab13847919-4k` — **验证 3/3，稳定**（OS3.0.303.0.WOGMIXM）（[说明](ports/tanzanite-61230/README.md)） |
| Redmi | Redmi Note 14 Pro 5G / POCO X7 (malachite) | HyperOS 4 / Android 16 | `6.1.157-android14-11-g22bc711aead3-ab15897457` — **验证 3/3，稳定**；开机后等待约 2 分钟再一键 root（[说明](ports/note14pro-61157/README.md)） |
| Redmi | Redmi Note 15 4G | HyperOS 4 | `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k` — **验证 3/3，稳定**（OS4.0.8.0.XPGMIXM）（[说明](ports/redmi-note15-61269/README.md)） |
| Redmi | Redmi Note 15 Pro 5G (lapis) | HyperOS 4 / Android 17 | `6.1.157-android14-11-gb3d4cdadf339-ab16160610` — **验证 3/3，稳定** |
| Redmi | Redmi Turbo 5 Max (dash) | HyperOS 4 | `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k` — **验证 3/3，稳定**（OS4.0.4.0.XPLCNXM） |
| Xiaomi | Xiaomi 14T Pro (rothko) | HyperOS 4 / Android 17 | `6.1.157-android14-11-g0baf70f2581d-ab15659624` — **验证 3/3，稳定** |
| Xiaomi | Xiaomi 15 (dada) | HyperOS 3 / Android 16 | `6.6.118-android15-8-ge56cf6b09cca-ab15511674-4k` — 与 POCO C75 内核字符串相同，**独立设备；验证 3/3，稳定**（[说明](ports/xiaomi15-66118/README.md)） |
| Xiaomi | Xiaomi 17T (chagall) | HyperOS 4 / Android 17 | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` — 与 OnePlus 13 内核字符串相同，**独立设备；用户报告 3/3 干净启动日志，在 OS4.0.6.0.XPTCNXM.D02 上稳定**（Shark-en 2.6.1、KernelSU 3.3.2、Shizuku；[#162](https://github.com/kpgc10kai/Shark-en/issues/162)）。该报告还提到一次更早的内核 panic 重启与一次开机内重试；每次干净开机只做一次尝试。 |
| Xiaomi | Xiaomi 18 Fold (lhasa) | HyperOS 4 / Android 17 | `6.18.21-android17-5-g805aa6adea19-abogki576585092-4k` |
| Xiaomi | Xiaomi 18 Pro (M610BB) | HyperOS 4 / Android 17 | `6.18.21-android17-5-g1d099fcb35e0-abogki540753930-4k` |
| Xiaomi | Xiaomi 18 Pro Max (2611FPNFAG, madrid) | HyperOS 4 / Android 17 | `6.18.21-android17-5-g73d8f0bd19e0-ab16191870-4k` — 设备上已验证（[说明](ports/xiaomi18promax-61821/README.md)） |
| Xiaomi | Xiaomi Pad 7S Pro (violin) | HyperOS 4 / Android 17 | `6.18.21-android17-5-g284297031c53-abogki553682993-4k` |
| Xiaomi | Xiaomi Pad 8 | HyperOS 4 | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` — 与 X7/F7 相同配置（profile），**独立平板；实验性**（[说明](ports/xiaomi-pad8-66118/README.md)） |
| Xiaomi | Xiaomi Pad 9 Pro Max (yingtian) | HyperOS 4 / Android 17 | `6.18.21-android17-5-g805aa6adea19-abogki565292102-4k` |
| REDMAGIC | REDMAGIC 12 Pro (NX819J) | RedMagic OS / Android 17 | `6.18.21-android17-5-gedb80646c73d-ab16663371-4k` — **验证 6/6，稳定** |
> **型号/内核说明：** Find X10 是 `PMW110`（MT6993，6.12 内核家族）；
> Find X10 Pro Max 是 `PMX110`（MT6995，已验证 `6.18.21-android17-5-gf957accaf563-ab15926176-4k`）。
> 上游的 `Find X10（PMX110）` 条目把标准名称与
> Pro Max 代号混在了一起。现在两者分开列出；确切的 PMW110 构建仍
> 需要设备转储来确认。

### 贡献者

感谢提供干净启动结果、日志、
固件与配置（profile）工作的测试者和报告者：

| 贡献者 | 贡献 |
| --- | --- |
| [@tandoelijahmiguel10-hue](https://github.com/tandoelijahmiguel10-hue) | Redmi Note 15 4G — 3/3 干净启动验证（[#33](https://github.com/kpgc10kai/Shark-en/issues/33)） |
| [@pppoplata-cpu](https://github.com/pppoplata-cpu) | POCO F8 Pro — 3/3 干净启动验证（[#49](https://github.com/kpgc10kai/Shark-en/issues/49)） |
| [@kaungpyer2026-create](https://github.com/kaungpyer2026-create) | Redmi Turbo 5 Max — 3/3 干净启动验证（[#47](https://github.com/kpgc10kai/Shark-en/issues/47)） |
| [@forcitadel11-bot](https://github.com/forcitadel11-bot) | POCO M8 Pro 5G — 3/3 干净启动验证（[#30](https://github.com/kpgc10kai/Shark-en/issues/30)） |
| [@HieuTrungMc](https://github.com/HieuTrungMc) | vivo X300 Pro (V2502) — 合并 runner 复测 3/3 带日志（[gist](https://gist.github.com/HieuTrungMc/058e4846ebb160929a9b0d00feec884c)） |
| [@spiteful-fox](https://github.com/spiteful-fox) | REDMAGIC 12 Pro — 6.18.21 配置（profile）与原厂 boot 镜像（[#42](https://github.com/kpgc10kai/Shark-en/issues/42)） |
| [@Script-jpg-commits-sucidie](https://github.com/Script-jpg-commits-sucidie) | Redmi Note 14 Pro 5G — 测试与失败日志（[#41](https://github.com/kpgc10kai/Shark-en/issues/41)） |
| [@lichtlichtlicht](https://github.com/lichtlichtlicht) | Lenovo Legion Y70 — 测试与日志（[#45](https://github.com/kpgc10kai/Shark-en/issues/45)） |
| [@vogenia](https://github.com/vogenia) | OPPO Reno 14 5G — 完整 OTA / boot 镜像（[#43](https://github.com/kpgc10kai/Shark-en/issues/43)） |
| [@RAZYAHAHAHAHA](https://github.com/RAZYAHAHAHAHA) | OPPO A5 Pro 5G — 固件标识与报告（[#50](https://github.com/kpgc10kai/Shark-en/issues/50)） |
| [@huanhoahongso3-collab](https://github.com/huanhoahongso3-collab) | OPPO Reno15 5G — SukiSU Nova 可用报告（[#8](https://github.com/kpgc10kai/Shark-en/issues/8)） |
| 社区报告 | Xiaomi 18 Pro Max — 设备上验证（[说明](ports/xiaomi18promax-61821/README.md)） |
| [@aragonesmj551-byte](https://github.com/aragonesmj551-byte) | Xiaomi Pad 8 / Realme 15 Pro — 报告与测试 |
| [@dgbg-h](https://github.com/dgbg-h) | Xiaomi 14T Pro — OTA 与日志（[#39](https://github.com/kpgc10kai/Shark-en/issues/39)） |
| [@cramqin](https://github.com/cramqin) | Xiaomi 17 — 测试（[#34](https://github.com/kpgc10kai/Shark-en/issues/34)） |
| [@chunz19](https://github.com/chunz19) | iQOO 15 — 设备报告（[#26](https://github.com/kpgc10kai/Shark-en/issues/26)） |
| [@Windroid234](https://github.com/Windroid234) | HONOR 600 — 设备上验证 |
| [@nestchao](https://github.com/nestchao) | Redmi Pad SE 8.7 — 社区验证（[#6](https://github.com/kpgc10kai/Shark-en/issues/6)） |
| [@nakajimegame](https://x.com/nakajimegame/status/2124641337920348587) | OPPO K15 Pro+ — 可用报告 |
| [@cciccicu](https://github.com/cciccicu) | Xiaomi 17T (chagall) — 3/3 干净启动验证（[#162](https://github.com/kpgc10kai/Shark-en/issues/162)） |
| [@LK7U](https://github.com/LK7U) | POCO M8 5G OS4.0.9.0 — 3/3 干净启动日志（[#210](https://github.com/kpgc10kai/Shark-en/issues/210)） |
| [@radmirrangulov30-rgb](https://github.com/radmirrangulov30-rgb) | Xiaomi 17T Pro — 3/3 用户报告（[#215](https://github.com/kpgc10kai/Shark-en/issues/215)） |
| [@hanslauch325-eng](https://github.com/hanslauch325-eng) | Find X9 Ultra — SukiSU Nova 可用报告（[#184](https://github.com/kpgc10kai/Shark-en/issues/184)） |

## 部分成功的实验性设备

> [!WARNING]
> 这些设备**不稳定**。1/3 或 2/3 的结果不足以作为稳定
> 支持。如果你选择测试，那是**自担风险**；请预期
> 重启、卡死或 root 失败。3/3 干净启动门槛仍然适用。
>
> 实验性构建作为 **pre-release** 资产发布，不是稳定版。
> 从下面的链接下载 APK，安装前请核对 SHA-256。
> 这些 tag 永远不会被标为 Latest。

| 设备 | 内核 | 最佳结果 | 测试构建 |
| --- | --- | --- | --- |
| OnePlus Pad Go 2 (OPD2504) | `6.1.157-android14-11-g0d62917f9b14` | 1/3 | [APK](https://github.com/kpgc10kai/Shark-en/releases/download/exp-9026-46888782736/Shark-en_2.5.17-exp.apk) — `2.5.17-exp` / 9026<br>`47E4F5AA668044C803D1C67FB7465FBD247A13E3715A61CFA2F5D95D7CB02464` |
| Xiaomi Pad 8 (yupei) | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` | 1/3 | [APK](https://github.com/kpgc10kai/Shark-en/releases/download/exp-1055-46192360824/Shark-en_2.5.7-exp1.apk) — `2.5.7-exp1`<br>`cbdb49ccc1c3c6fa80ee9d552e22db521a90594ff0aed9f4fdbbf9b1a0355955` |
| OPPO Reno16F (CPH2859) | `6.1.157-android14-11-o-g480d2ac7ac4f` | 1/3，运行后崩溃 | [APK](https://github.com/kpgc10kai/Shark-en/releases/download/exp-9016-46866432337/Shark-en_2.5.16-exp.apk) — `2.5.16-exp` / 9016<br>`E811518C2F7E0FED8998423DDE4550A044458F80A321CE36F8084A6C2C962BCF` |
| Xiaomi 18 Pro (M610BB) | `6.18.21-android17-5-g805aa6adea19-abogki576585092-4k` | 2/3；第三次开机崩溃，已关闭 | [APK](https://github.com/kpgc10kai/Shark-en/releases/download/exp-9027-47332238410/Shark-en_2.5.22-exp.apk) — `2.5.22-exp` / 9027<br>`F56E81966A46DCEA3A7E274B046DF518D09FF58A58411F3B87946EF5B8B6FCC8` |
| HONOR Magic7 Pro (PTP-N49) | `6.6.118-android15-8-gc901ea41aa32-ab15981388-4k` | 1/3（用户报告；无日志） | 无记录的测试构建 — 未提供运行记录/SHA |

### 用户报告的成功（未经维护者验证）

这些是用户报告的 root 成功。它们没有在
维护者自有设备上验证，上面的警告原样适用。

| 设备 | 内核 | 报告 | 版本 |
| --- | --- | --- | --- |
| HONOR Magic7 Pro (PTP-N49) | `6.6.118-android15-8-gc901ea41aa32-ab15981388-4k` | 报告 1 次成功开机；无完整日志 | [稳定版 2.5.22](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.22) |
| Xiaomi 17 (pudding) | `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k` | 3 次成功 / 14 次开机；从未连续 3 次 | [稳定版 2.5.22](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.22) |
| Redmi Note 15 5G (kunzite) | `6.6.118-android15-8-gc4127a25dcf3-ab15863337-4k` | 带日志报告 3/3；按新请求政策未提升 | [稳定版 2.5.23](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.5.23) |
| Xiaomi 17T Pro (warhol_global) | `6.12.69-android16-6-g0a1dc0413ec7-ab16271006-4k` | 用户带截图与汇总时长报告 3/3；未提供完整日志（[#215](https://github.com/kpgc10kai/Shark-en/issues/215)） | [稳定版 2.6.3](https://github.com/kpgc10kai/Shark-en/releases/tag/Shark-en_2.6.3) |

## 支持的管理器

应用有七个管理器选项：KernelSU、KernelSU Next、BakaSU、SukiSU Ultra、
SukiSU Nova、YukiSU 与 FinaSU。**只有当该确切配置（profile）的
原生交接确实会使用所选包时，该选项才可用。**

- 通用 OnePlus 12 `CVE61157`：与 KernelSU、FinaSU 和 BakaSU 一起验证。
  其包感知辅助程序还把 KernelSU Next、SukiSU Ultra、SukiSU
  Nova 与 YukiSU 作为未测试选项暴露出来。
- 其他 CVE61157 变体：仅与 KernelSU 一起验证，**但
  `CVE61157_FLOURITE` 除外，它在 20616 上三次连续干净启动成功后
  也与 FinaSU 一起验证**（19559 / 19535 / 22352 ms，
  uid0、Enforcing、模块驻留、FinaSU Working/LKM）。其余
  管理器选项可通过独立的管理器感知 runner
  作为未测试项选择。原有的已验证 KernelSU runner 保持不变。
  旧的 2.6.8 库硬编码了
  `PKG=me.weishu.kernelsu`，因此那些选择在该版本中未被遵循
  （[#232](https://github.com/kpgc10kai/Shark-en/issues/232)）。
- CPH2841：仅 KernelSU 与 KernelSU Next。2.6.8 中暴露的
  额外选项已撤回，等待会使用它们的原生交接。
- `CVE61258_X300PRO`（较旧的 X300 Pro 链）：只保留捆绑的 KernelSU-Next
  镜像，因此那里不提供其他管理器。
- `Dynamic Switching` 是通用 LKM 功能，不是普通管理器，
  仍限于 `supportsUniversal()` 支持的内核。

未测试的管理器/配置（profile）组合会在主页显示 **Untested manager**，
在一键 root 前要求显式确认，并跳过开机自动 root。这是自担风险，
不承诺支持。一种组合只有在针对该配置/管理器报告了
**三次连续干净启动成功**（带日志、管理器版本/后端与
Shark-zn 版本/versionCode）之后，
才会正式提升为已验证（并移除警告）。在此之前警告保留。
这适用于管理器验证，
不适用于上面单独的设备配置政策。

社区管理器报告：SukiSU Nova 在 Find X9 Ultra（CPH2841）`gb1d12d482d76`
构建上用 Shark-zn 2.6.2 完成了一次成功 root
（uid0、Enforcing、管理器启动；
[#184](https://github.com/kpgc10kai/Shark-en/issues/184)）。
这是单一用户报告，不是 3/3 验证，也不改变该配置的已测试管理器集合。

用户报告的 BakaSU 时长序列：OnePlus 12 `.300` 用 Shark-zn
2.6.7，六次尝试中四次成功、两次失败
（[#228](https://github.com/kpgc10kai/Shark-en/issues/228)）。两次失败
都是 SELinux 阶段的 `burst hit=0` 超时（120216ms 与 120746ms）；
其中一次在重启后不久启动。
报告者认为开机后更长的静置时间有帮助，
但等待时间未经测量或控制，因此这是未经证实的观察，不是验证。
**仍推荐 KernelSU；BakaSU 对该内核仍不推荐。**

管理器 APK 不随 Shark-zn 分发。普通模式使用已安装管理器 APK 内的 `ksud`，
因此**请先安装你打算使用的管理器**。

自定义管理器的添加需要可验证的来源：官方仓库或
发布页、源码 commit/tag，以及 APK 签名证书。不明来源的上传与
重新打包的 APK 不被接受。见
[docs/manager-handoff.md](docs/manager-handoff.md)。

## 它能做什么

- **一键 root**：打开应用后无需手动选择漏洞利用；它用 `uname -r`
  自动匹配受支持的链：6.18.21 /
  6.12.69 / 6.12.38 / 6.12.58 / 6.6.118，外加 vivo 6.12.81 构建。
  三个 vivo 构建有各自的链：6.12.58 上的 X300 Pro（PD2502）`v2502` 链、
  6.12.81 上的 X300 Pro `v2502w` 链（OriginOS 17.1.13.12），
  以及 6.12.58 上的 X300 Ultra（V2562）`v2562` 链——
  后者运行 CVE-2026-99491，因为 17.1.7.6 OTA 修补了
  98260 timer 链，且厂商阻止 `ksud late-load`。
  6.12.58 Pro 路径加载其捆绑的
  KernelSU-Next LKM；
  Ultra 加载从所选管理器提取的 LKM，包括 FinaSU，
  而 KernelSU-Next 与 YukiSU 使用固定的捆绑镜像。
  6.12.81 `v2502w` 链加载所选管理器的原厂 LKM。
  全部七个管理器都在运行 17.1.7.6 的 Ultra 与运行 17.1.13.12 的
  Pro 上完成验证（25/28 次冷启动运行）。
  点按**一键 root**即可完成提权、模块安装与管理器启动。
  临时 root 在重启后消失；下次开机再运行一次即可。
- **无线 ADB 配对，无需电脑**：通过 Android 的无线调试配对，并在回环
  ADB 连接上运行 root 流程。启用可选的无障碍辅助程序后，
  Shark-zn 从设置中读取六位配对码并自动提交；
  否则可以从配对通知中输入配对码。
- **有线 ADB 激活**：连接 USB 并运行 `tools/wired-adb.sh`，通过 ADB 启动
  特权 shell。Shark-zn 会把它识别为 Shizuku 后端，因此无需
  无线调试配对。
- **开机自动 root**：启用后，开机后自动运行一键流程，结果
  显示在日志中。应用会请求“显示在其他应用上层”权限，
  以便从后台启动；请在设备的电池/设置界面允许
  Shark-zn 自启动，否则重启后它无法运行。
  如果上一次自动尝试从未完成（流程中重启），
  该选项会自行禁用以避免循环。
- **七种管理器选择**：直接从 Root 管理器下拉菜单选择 KernelSU、
  KernelSU Next、BakaSU、SukiSU Ultra、SukiSU Nova、YukiSU 或
  FinaSU。应用不绑定单一管理器；管理器 APK 需另行安装，
  普通模式使用该 APK 的 `ksud` 与 LKM。
- **管理器热切换**：在 6.18 与 6.12 上支持
  （vivo X300 Pro 与 X300 Ultra 链除外）。在第一次干净启动时，
  选择 `Dynamic Switching` 加载通用 KSU LKM（初始为 KernelSU）；
  之后在附加选项中的“管理器热切换”下选择目标管理器。
  切换会同步版本号、特性、私有 ioctl 与主管理器，并自动
  重新打开目标管理器；无需重启或重新利用漏洞。
- **附加选项（Extras）**：在 6.18 上，**VFS 支持**加载 VFS provider；
  在 6.12 上，**SUSFS 支持**加载 SUSFS。其他开关在 root 后
  禁用安全弹窗、在 root 后执行软重启，
  以及卸载内核安全守护。按需启用；
  某一项失败不影响已经生效的 root。
- **vivo X300 Pro（v2502）**：root 后，打开 KernelSU Next 并软重启一次
  （或启用“root 后软重启”）。Pro 链不会自动重放 KernelSU 启动阶段；
  正是手动软重启激活了 Vector、Zygisk 与
  模块挂载。
- **日志与历史**：运行日志实时滚动。日志标签页右上角有
  **分享 / 导出日志**操作，用于完整的实时日志；每次 root
  运行还会把完整日志保存到历史页，可在其中查看、删除，
  或左滑导出并分享，便于排查失败或留存记录。
- **在线更新**：启动时检查 GitHub Releases。发现新版本时，
  在应用内下载，校验其 SHA-256 与 APK 签名，
  然后交给系统安装器。
- **Droidspaces 支持**：在 6.18 上，可以一键获取最新的
  `droidspaces_lkm` 模块并保存到 `Download/Shark-zn/`，
  随后可在 KernelSU 管理器中刷入；
  应用不捆绑该模块。

## 两种 root 方式

### 普通模式

在 Root 管理器中选择一个管理器；应用使用该管理器 APK 捆绑的
`ksud` 加载它自己的 LKM。这是该管理器原生的 root 环境。

在普通模式下，切换管理器仍然需要重启。

### Dynamic Switching（动态切换）

在 Root 管理器中选择 `Dynamic Switching`。应用使用捆绑的
`libksud_universal.so` 加载通用 KSU LKM；初始管理器是 KernelSU。

加载完成后，附加选项中出现“管理器热切换”：打开下拉菜单
选择目标管理器；应用应用切换并自动
重新打开目标管理器。切换只改变内核中的管理器 profile；
不卸载模块，也不重启。

通用 KO 与原厂 KSU 共享相同的名称和钩子，因此首次加载必须
在没有 KSU 加载的干净启动上进行；`kernelsu` 一旦加载，
就无法热替换。

## 使用方法

1. 安装你想使用的管理器 APK。如果打算使用 Dynamic Switching，
   建议七个全部安装。
2. 连接后端：启动 Stellar 或 Shizuku 并授权，点按**无线 ADB**并配对，或通过 USB 运行 `tools/wired-adb.sh`（见下文）。
3. 在 Root 管理器下拉菜单中选择普通管理器或 `Dynamic Switching`。
4. 启用你需要的附加选项。
5. 点按**一键 root**（成功运行后变为**Verify / 再次 root**）。漏洞利用完成时会输出 `DONE`。
6. 普通模式下，所选管理器会打开并请求 root；Dynamic Switching 下，在附加选项中选择
   目标管理器，应用会切换到它并自动打开。

### 无线 ADB 配对

1. 在开发者选项中启用**无线调试**。
2. 在 Shark-zn 中点按**无线 ADB**。如果出现无障碍提示，请打开
   设置并启用 **Shark-zn pairing helper**。
3. 在设置中点按**使用配对码配对设备**并保持对话框打开。
4. 辅助程序读取六位配对码并自动提交。如果辅助程序
   关闭或无法读取配对码，请展开**发现配对服务**通知，
   在其中输入配对码。
5. 等待 Shark-zn 返回并显示**无线 ADB 已授权**。配对
   通知在成功后会被清除。

辅助程序只观察 `com.android.settings`；它不读取其他应用，
也不打开网络端口。

### 有线 ADB 激活

当 USB 调试可用时，电脑可以直接启动特权 shell；
无需无线调试配对。

1. 启用 USB 调试并授权电脑。
2. 保持 Shark-zn 已安装（应用可以在后台）。
3. 在本仓库目录下运行：

```bash
tools/wired-adb.sh
```

该脚本通过 `app_process` 以 shell 用户启动 `ShellServer`。Shark-zn
检测到 Shizuku 兼容的 binder 并显示**Shizuku 已授权**；
普通 root 流程随后即可通过有线连接工作。

手动运行：

```bash
APK=$(adb shell pm path com.shark.zn | sed -n 's/^package://p' | tr -d '\r')
adb shell "CLASSPATH='$APK' setsid app_process /system/bin \
  --nice-name=shark_shell com.shark.zn.shell.ShellServer \
  </dev/null >/dev/null 2>&1 &"
```

shell 服务器是普通的 shell 进程；它不写入分区。
看门狗会保持它存活，直到设备重启。

### 实验性构建

实验性 APK 使用独立的 versionCode（`9001`、`9002`，……直到当前的
`9009`），因此它们可以互相升级，但签名的公开发布版使用更低的
versionCode，无法覆盖安装在实验性构建之上。
切换到公开发布版之前请先卸载实验性 APK。

## 项目结构

Shark-zn 由 Android 应用、设备上的漏洞利用 runner，以及可选的内核模块组成。

```text
Shark-zn/
├── app/                         Android 应用（Gradle 项目）
│   ├── app/src/main/java/com/shark/zn/
│   │   ├── MainActivity.kt      四个标签页、流程控制、管理器与附加选项状态
│   │   ├── UpdateChecker.kt     GitHub 更新检查
│   │   ├── HistoryStore.kt      日志持久化、历史记录
│   │   └── DroidspacesModule.kt Droidspaces 模块下载
│   ├── app/src/main/jniLibs/arm64-v8a/
│   │   ├── libk61821.so         6.18.21 runner
│   │   ├── libk61269.so         6.12.69 runner
│   │   ├── libk61238.so         6.12.38 runner
│   │   ├── libk61258.so         6.12.58 runner
│   │   ├── libv2502.so          vivo X300 Pro 6.12.58 runner（内嵌 LKM payload）
│   │   ├── libv2502w.so         vivo X300 Pro 6.12.81 runner
│   │   ├── libv2562.so          vivo X300 Ultra 6.12.58 runner（内嵌 LKM payload）
│   │   ├── libk66118.so         6.6.118 runner
│   │   ├── libksud_universal.so 双 KMI 通用加载器
│   │   ├── libsusfs_guard_lkm.so
│   │   ├── libsusfs_guard_lkm_612.so
│   │   └── libhybridmount.so
│   ├── app/src/main/assets/     manual.md、许可证
│   └── gradle/、keystore/
├── exploit/
│   ├── rust-k61821/             6.18.21 Rust runner
│   ├── rust-kplant/             6.12 / 6.6 Rust runner（feature 选择 K 源文件）
│   ├── rust-kplant-legacy/      k61269 的冻结 v2.6.1 Rust 包装
│   ├── payload/                 vivo 捆绑 LKM + 符号表
│   └── src/                     plant_core.inc + K<version>_plant.c（每个内核一个）
├── lkm/
│   ├── susfs4ksu-lkm/           SUSFS 守护源码
│   ├── hybridmount/             VFS provider 源码
│   └── susfs-tools/             SUSFS 规则工具
├── docs/screenshots/            README 截图
├── ports/coloros-61269/         6.12.69 双 OTA 构建说明与恢复工具
├── ports/pkj110-66118/          PKJ110 6.6.118 说明与验证记录
├── ports/honor600-66118/        HONOR 600 6.6.118 说明与验证记录
├── ports/v2502/                 vivo X300 Pro 门链说明与 LKM 细节
├── ports/v2562/                 vivo X300 Ultra 门链说明与 LKM 细节
├── third_party/                 第三方许可与材料
├── NOTICE / LICENSE
└── README.md
```

**模块职责**

- `app/`：Kotlin/Compose UI、Shizuku/Stellar 调用、漏洞链选择、
  附加选项开关、日志与在线更新。
- `exploit/`：Rust 单入口 runner 与 C plant，负责提权、
  fake cred、`ksud late-load` 与清理。
- `lkm/`：SUSFS 守护与 Hybrid Mount VFS provider 的源码和构建脚本。
- `third_party/`：完整的第三方许可文本与参考资料。

**技术栈**

- 应用：Kotlin、Jetpack Compose、COUI-Kit、Shizuku / Stellar API。
- 设备端：Rust + C、Android NDK arm64。
- 内核端：C / GPL-2.0 LKM；通用 KSU KO 在独立项目
  [KSU-Universal](https://github.com/Yunnijian/KSU-Universal) 中。
- 构建：Gradle Kotlin DSL、Cargo、Android SDK/NDK、Docker DDK。

## 从源码构建

应用：

```bash
cd app
./gradlew :app:assembleRelease
```

设备端 runner（每个内核一个 `libk<version>.so`，自动安装进 jniLibs）：

```bash
export ANDROID_NDK_HOME=/path/to/ndk
./exploit/build-all.sh
```

也可以构建单个目标：

```bash
cd exploit/rust-kplant
cargo build --release --target aarch64-linux-android \
    --no-default-features --features k66118
```

共享 crate 声明了 feature `k61238`、`k61258`、`k66118` 与
`k61269`（最后一个仅保留用于对比）。发布的 k61269 runner
从 `exploit/rust-kplant-legacy` 中冻结的 v2.6.1 包装构建。
6.18.21 由 `rust-k61821` 单独构建。

通用 KO 与双 KMI 加载器在
[KSU-Universal](https://github.com/Yunnijian/KSU-Universal) 中构建；Shark-zn 只捆绑编译好的
`libksud_universal.so`。

## 在上游与本分支之间切换

本分支包名为 `com.shark.zn`，上游 Shark-en 为 `com.shark.kty`，两者包名不同，可同时安装、互不影响。
同一个包名用不同签名密钥构建时不能相互覆盖更新：

```
INSTALL_FAILED_UPDATE_INCOMPATIBLE
```

迁移到另一条分支时：

1. 备份你在意的任何内容。
2. 卸载当前构建。
3. 从对应的发布页安装你想要的构建
   （[本分支](https://github.com/Mosota/shark-zn/releases)或
   [上游发布](https://github.com/Yunnijian/Shark-Releases)）。

卸载会清除应用的设置、所选管理器与附加选项，以及
运行历史。root 本来就是临时的，重启后消失。

较旧的 `com.pyb110.onekey` 构建是另一个独立应用。它可以与本应用
并存安装，但设置与历史不会迁移。

## 注意事项

- Dynamic Switching 的首次加载需要干净启动；之后切换
  管理器无需重启。
- 普通模式需要先安装对应的管理器 APK；ksud 不
  随 Shark-zn 捆绑。
- KPM 尚未启用。
- CVE-2026-98260 是竞态条件 UAF；任何一次运行都可能引发内核 panic 或重启。
- X300 Ultra 链使用 CVE-2026-99491，一个 wacom HID use-after-free；它也可能
  使内核 panic。每次开机只运行一次。
- 只在自己的设备上使用，自担风险。

## 来源与许可

- Shark-zn 自身代码为 GPL-3.0；见 `LICENSE`。第三方组件列于 `NOTICE`。
- 通用 KSU LKM 基于 SukiSU Ultra，GPL-3.0。
- SUSFS 守护与 Hybrid Mount 为 GPL-2.0。
- CVE-2026-98260 的设计参考了 AzirX1337 的公开移植（MIT）。
- X300 Ultra 的 CVE-2026-99491 plant 依据公开的 CVE 描述与内核源码编写；
  未复制任何第三方代码进去。
- UI 使用 COUI-Kit（MPL-2.0），远程执行使用 Shizuku API（Apache-2.0）。

## 社区与反馈

- Telegram：<https://t.me/kpgc10kai>
- GitHub / 反馈：<https://github.com/Mosota/shark-zn>

## 发布

- 本分支：https://github.com/Mosota/shark-zn/releases
- 上游发布（仅二进制，无源码）：
  https://github.com/Yunnijian/Shark-Releases
- 上游源码仓库已于 2026 年 11 月删除。本分支从最后一次同步的
  源码（v2.5.1，上游 versionCode 103）继续，并跟进
  上游发布页。

### 发布政策

- 从 `2.5.1-en.6` 起，已发布的 APK **保留为 release 资产**。
  更早的被取代或中间构建可能仍被归档。
- 被取代、损坏或中间的构建保留一个 **pre-release** 通知页并移除 APK，
  这样其旧链接仍然指向
  https://github.com/Mosota/shark-zn/releases/latest
- `tools/archive-release.sh` 拒绝归档 `2.5.1-en.6` 起保留的 tag。
- 归档是脚本化的：`tools/archive-release.sh v2.5.1-en.2` 会移除
  资产、把 release 标记为 pre-release，
  并留下最新下载通知。

### 更新历史

| 分支发布 | 上游 | 变更 |
|---|---|---|
| `2.4.1-en.1` | 2.4 | 开机自动 root（英文 UI） |
| `2.4.1-en.2` | 2.4.1 | 设备表新增 Xiaomi 18 Pro 条目 |
| `2.4.1-en.3` | 2.4.1 | `libk61821.so` 以 Xiaomi 18 Pro `6.18.21-g1d099` 配置（profile）重新构建（偏移已离线对照固件验证） |
| `2.5-en.1` | 2.5 | 新增 Xiaomi 18 Fold / Pad 9 Pro Max `6.18.21-g805aa6adea19` 配置（profile）（**实验性**；数值复制自上游，尚未对照对应固件验证） |
| `2.5-en.2` | 2.5 | **无线 ADB 配对**（实验性）：从设置中配对，自动授予 `WRITE_SECURE_SETTINGS`，然后在已配对的回环 ADB 连接上运行 root 流程——无需电脑或独立的 Stellar/Shizuku 应用 |
| `2.5-en.3` | 2.5 | 无线 ADB 打磨：打开开发者选项并滚动到/高亮“无线调试”，持续发现直到配对对话框出现，配对后通过 `am start` 返回应用 |
| `2.5-en.4` | 2.5 | 主页操作按上游拆分：左侧“无线调试”按钮（激活/配对）与右侧 root 按钮 |
| `2.5-en.5` | 2.5 | 左侧按钮缩短为“无线 ADB”，两个按钮使用同一强调色 |
| `2.5-en.6` | 2.5 | 按钮等宽 50:50 与单行标签 |
| `2.5-en.7` | 2.5 | 状态卡片跟随活动后端（`Wireless ADB authorized` / `not authorized`），取代固定的 Stellar 标签 |
| `2.5-en.8` | 2.5 | 修复无线后端：每条命令一个 ADB 连接，漏洞利用不再立即以 `-1` 退出；把移植的 ADB 日志/错误字符串翻译为英文 |
| `2.5-en.9` | 2.5 | 漏洞利用输出实时流入日志；成功运行后恢复 ftrace（`tracing_on=0`、`buffer_size_kb=1`）；记录 `EXIT=13` 系统跟踪的解决方法 |
| `2.5-en.10` | 2.5 | ftrace 恢复不再因管理器 root 提示阻塞流程（3 秒超时） |
| `2.5-en.11` | 2.5 | 漏洞利用退出标记一到就停止读取，并加入 180 秒看门狗，避免停住持有者的失败 plant 挂起应用 |
| `2.5-en.12` | 2.5 | 手册：`FAIL=fake-cred` 与反复 `EXIT=13` 失败的重试/重启指引 |
| `2.5-en.13` | 2.5 | 无线后端现在传递环境变量与工作目录，修复 vivo/iQOO 延迟加载上的 `env missing ksud` |
| `2.5-en.14` | 2.5 | 手册：`FAIL=selinux` 的重试与重启指引 |
| `2.5.1-en.1` | 2.5.1 | 对齐上游 2.5.1：移除全部 vivo/iQOO 支持；新增 Xiaomi 玄戒 O1（Pad 7S Pro）与 O3（Pad 9 Pro Max）6.18.21 配置（profile） |
| `2.5.1-en.2` | 2.5.1 | 修复更新检查器：`2.5-en.14` 不再被比较为比 `2.5.1` 更新，更新对话框重新出现 |
| `2.5.1-en.3` | 2.5.1 | Issue #6：6.6.118 KASLR 低 21 位对齐修复；通过无障碍辅助程序自动无线配对；配对通知清理；监督超时；手册/README 更新 |
| `2.5.1-en.4` | 2.5.1 | 有线 ADB 激活（`tools/wired-adb.sh`）；附加选项中的配对辅助状态；有界的配对超时；摘要优先的更新检查；监督通知清理；`probe`/`--help` 与无参数诊断；归档工具 |
| `2.5.1-en.5` | 2.5.1 | SukiSU Nova 管理器支持；更稳健的配对码自动输入；对齐内核的 KASLR 单次扫描快速路径；软重启排障指引 |
| `2.5.1-en.6` | 2.5.1 | YukiSU 管理器支持（`org.rouyashiki.yukisu`）；七种管理器选择；YukiSU 延迟加载与通用切换集成 |
| `2.5.1-en.7` | 2.5.1 | HONOR 600（VKJ-NX9）6.6.118 配置（profile），设备上已验证；`experimental/shellserver` 特性转正（YukiSU、SukiSU Nova、无线 ADB）；README 清理与行尾规范化 |
| `2.5.1-en.8` | 2.5.1 | Xiaomi 18 Pro Max（`madrid`）`6.18.21-g73d8f0bd19e0` 配置（profile），设备上端到端验证；`sizeof(task_struct)` 现在是每配置（profile）的 `task_bytes`（此处 5760，OnePlus 构建 5248） |
| `2.5.2` | 2.5.2 | 分支更名为 **Shark-zn**；新增 OnePlus 12（CPH2573）`6.1.157` 链；Telegram 社区链接；GitHub 反馈页；移除捐赠链接 |

每个发布都打上自己的 `2.5-en.N` 版本号，并用分支的发布密钥签名。
每个发布都附带签名 APK 及其 SHA-256 文件。

### 计划中 / 尚未移植

- **配对 UI 打磨 / 英文字符串** — 当前配对流程沿用自 Stellar 的
  基于通知的配对码输入；专门的应用内界面与翻译
  仍在计划中。
- **设备测试** — 无线 ADB 激活是实验性的；在依赖它之前请先在目标
  OnePlus 设备上验证。
- 上游 Xiaomi 18 Fold 配置（profile）仍是实验性的（见 `2.5-en.1`）。

通用内核发布：

- https://github.com/Yunnijian/KSU-Universal/releases/tag/v1.1.0
- `ksu_universal-android16-6.12.ko`
- `ksu_universal-android17-6.18.ko`
- `ksud_universal`
