# ZoneQuanta

<img src="docs/icon.png" alt="ZoneQuanta desktop widget" width="96" align="right">

**中文** · [English](#english)

**ZoneQuanta** is a native Windows desktop utility: a world clock and time-zone widget, taskbar network-speed / CPU / RAM monitor, per-app bandwidth monitor, quick launcher with pinyin search, power scheduler, and a Chrome / Edge new-tab page with two-way bookmark sync.

It is one native **C++17 / Win32** executable, about **6.4 MB**, with no .NET or other runtime dependency. It runs on **Windows 10 and Windows 11 x64**.

**[Download the latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)** · If ZoneQuanta helps you, a ⭐ Star is appreciated.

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
