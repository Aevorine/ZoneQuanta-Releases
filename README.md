# ZoneQuanta

<img src="docs/icon.png" alt="ZoneQuanta desktop widget" width="96" align="right">

[中文](#中文) · [English](#english) · [MITNC-1.0](LICENSE)

**ZoneQuanta** is a native Windows desktop utility: a world clock and time-zone widget, taskbar network-speed / CPU / RAM monitor, per-app bandwidth monitor, quick launcher with pinyin search, power scheduler, and a Chrome / Edge new-tab page with two-way bookmark sync.

It is one native **C++17 / Win32** executable, about **6.4 MB**, with no .NET or other runtime dependency. It runs on **Windows 10 and Windows 11 x64**.

**[Download the latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)** · If ZoneQuanta helps you, a ⭐ Star is appreciated.

## 中文

ZoneQuanta是一个运行于Windows10/11的原生C++17/Win32桌面工具：世界时钟与时区小组件、任务栏网速/CPU/内存监控、按应用流量统计、支持拼音搜索的快捷启动面板、电源计划，以及支持Chrome/Edge的浏览器新标签页和书签双向同步。

- **世界时钟**：本地时间、洛杉矶时间和其他城市，自动处理夏令时。
- **任务栏监控**：上传/下载速度、今日流量、CPU和内存，支持详情与曲线。
- **快捷面板**：应用、文件、文件夹、设置和网页；支持拼音、错字容错、全盘搜索，以及像资源管理器一样的多选、剪切、粘贴和撤销。
- **浏览器新标签页**：Chrome/Edge扩展让浏览器书签、快捷面板和新标签页保持双向同步，支持多层文件夹和私密分组。
- **在线更新**：多线路下载，使用ECDSA签名和SHA-256校验。

### 安装

打开[最新Release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)，下载`ZoneQuanta.exe`并运行；系统要求为Windows 10/11 x64。程序没有Authenticode代码签名，Windows SmartScreen可能显示「未知发布者」提示。每个版本的`update.json`提供SHA-256值，程序更新页也会显示校验结果。

## Why ZoneQuanta

- **World clock and time-zone widget** — local time, Los Angeles time, and other cities; automatic daylight-saving-time handling.
- **Taskbar system monitor** — upload / download speed, daily traffic, CPU and memory with detail views and charts.
- **Per-app bandwidth monitor** — upload / download statistics, usage periods and traffic-plan reminders.
- **Quick launcher** — grouped apps, files, folders, settings and web shortcuts; file-style multi-select, cut, paste and undo; pinyin, typo-tolerant and full-disk search.
- **Power scheduler** — sleep, hibernate, restart and shutdown schedules, countdowns, battery rules and save-before-shutdown behavior.
- **Chrome / Edge new-tab extension** — browser bookmarks, the quick launcher and the new-tab page stay synchronized across add-ons, including nested folders and private groups.
- **Themes and performance** — four low-saturation themes, optional animation, native rendering and low idle resource usage.
- **Signed self-update** — multi-route download with ECDSA signature and SHA-256 verification.

## Install

1. Open the **[latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)**.
2. Download `ZoneQuanta.exe` and run it.
3. Choose an installation location on first launch.

System requirement: Windows 10 / 11, x64. Uninstall from **Settings → Apps → Installed apps → ZoneQuanta**.

The executable is not Authenticode-signed, so Windows SmartScreen may show an “unknown publisher” warning. Each release publishes `update.json` with the SHA-256 value; the application also shows the verification result on its update page.

## Releases and verification

The release repository contains the downloadable Windows executable and update metadata, not the application source code. The updater verifies the signed metadata and the downloaded file before replacement.

- [Latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)
- [All releases](https://github.com/Aevorine/ZoneQuanta-Releases/releases)
- [Issues and suggestions](https://github.com/Aevorine/ZoneQuanta-Releases/issues)

## English

ZoneQuanta is a native C++17 / Win32 Windows desktop widget and productivity utility. It combines a world clock and time-zone widget, taskbar network-speed / CPU / memory monitor, per-application bandwidth statistics, a pinyin-friendly quick launcher, power scheduling, and a Chrome / Edge new-tab extension with two-way browser-bookmark synchronization.

It is a single executable of about 6.4 MB with no .NET or other runtime dependency. It supports Windows 10 / 11 x64. The launcher, taskbar monitor, file and app search, bookmark sync, nested bookmark folders, and private bookmark groups are designed to work together rather than as separate import/export tools.

**[Download the latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)** · [Browse all releases](https://github.com/Aevorine/ZoneQuanta-Releases/releases) · [Open an issue](https://github.com/Aevorine/ZoneQuanta-Releases/issues)

Updates are downloaded over multiple routes and verified with both ECDSA signatures and SHA-256. SmartScreen may show “unknown publisher” because the executable is not Authenticode-signed.

## 许可 / License

本仓库中由 Aevorine 持有版权的内容及后续发布的 ZoneQuanta 软件采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)。第 2 条排除 Anthropic 等规定主体，独立开发者可按第 2(c) 条为自己的用途选择工具。v1.26.132 及更早版本的既有授权保持不变，第三方组件和数据沿用原许可。

Aevorine's own material in this repository and future ZoneQuanta releases use the [MIT + NO CLAUDE License](LICENSE) (`LicenseRef-MITNC-1.0`). Section 2 excludes Anthropic and other specified parties. Independent users may choose their tools under Section 2(c). Previous grants for v1.26.132 and earlier remain unchanged. Third-party components and data retain their own licenses.
