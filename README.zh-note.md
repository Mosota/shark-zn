# Shark-zn — Shark-en 中文翻译副本

本仓库是 [kpgc10kai/Shark-en](https://github.com/kpgc10kai/Shark-en) 的**中文翻译副本**（GPL-3.0），
现已独立更名为 **Shark-zn**（包名 `com.shark.zn`），并增加了自己的发布构建。

内容：
- `README_ZH.md` — 完整中文 README（与英文版逐行对齐，GitHub alert 块、表格、锚点结构保留）
- `app/app/src/main/res/values-zh/strings.xml` — 应用内中文字符串（补齐了上游缺失的 37 个键）；键与 `values/strings.xml` 完全对齐
- 相对于上游 Shark-en `bc35fd2`，另含：
  - 应用显示名改为 **Shark-zn**，包名改为 `com.shark.zn`
  - `libstarter.so` 内嵌的 `com.shark.zn.shell.ShellServer` 与 `pm path com.shark.zn` 同步改名
  - 应用内更新检查指向本仓库 `Mosota/shark-zn` 的 release
  - 版本 2.6.21（含上游 2.6.21 的更新提醒修复）

**许可**：遵循原项目的 GNU General Public License v3；本副本同样以 GPL-3.0 发布。
**构建**：本仓库自带 GitHub Actions 工作流，推送 `Shark-zn_<version>` 标签即产出签名 release APK。
**风险**：临时 root 工具，任何运行都可能导致崩溃/重启/数据丢失；仅限自己拥有且可承受丢失的设备。
