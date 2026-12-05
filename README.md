# ZoneQuanta

<img src="docs/icon.png" alt="ZoneQuanta" width="96" align="right">

**中文** · [English](#english)

Windows桌面世界时钟（多时区时钟小组件）+ 任务栏网速 / CPU / 内存监控 + 按应用的流量统计 + 快捷启动面板（拼音搜索应用与文件）+ 浏览器新标签页（书签双向同步）。一个约6.4MB的原生exe，不依赖.NET等任何运行时，常驻内存约7–16MB。

**[下载最新版](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)** · 觉得好用的话，点右上角的 ⭐ Star 支持一下。

## 功能

| | |
|---|---|
| 世界时钟 | 本地 + 任意城市（内置36个热门城市，可搜索系统全部时区），夏令时自动切换，24小时日轴按经纬度显示日出日落 |
| 任务栏监控条 | 上传 / 下载速度、今日流量、CPU、内存，悬停看详情与实时曲线 |
| 应用流量统计 | 按应用统计上传 / 下载，今天、本周、账期、一年等范围；流量套餐：每月、每 N 天、月包 / 季包 / 半年包 / 年包，到期提醒与每日可用量 |
| 快捷面板 | 类似「开始」菜单的已固定：自动分组、整齐排列、卡片按「几行×几列」显示；图标像文件一样多选、剪切、粘贴；搜索应用、文件（自带全盘索引）、设置、网页、算式，支持拼音与错字 |
| 电源 | 锁定 / 睡眠 / 休眠 / 重启 / 关机，定时计划与倒计时，电量触发，关机前自动保存文档 |
| 浏览器新标签页 | Chrome / Edge扩展：浏览器书签、快捷面板、新标签页三处双向同步（删、改、移、增都写回书签），多层文件夹可折叠，四十个搜索引擎，图片 / 视频背景，可接自建同步服务，手机平板同一份数据 |
| 外观 | 四套低饱和护眼主题，动画可关；原生C++程序，常驻内存约7–16MB，空闲CPU通常在1%以内 |
| 在线更新 | 多线路并发下载，ECDSA签名与SHA-256双重校验 |

## 安装

在[Releases](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)下载`ZoneQuanta.exe`，双击运行，首次运行选择安装位置。系统要求：Windows 10 / 11（x64）。卸载：「设置 → 应用 → 已安装的应用」里的ZoneQuanta。

程序没有购买代码签名证书，SmartScreen可能提示「未知发布者」，点「更多信息 → 仍要运行」。每个版本的SHA-256写在该版本的`update.json`里，程序的「更新」页也会显示。

## 反馈

问题与建议请提到本仓库的[Issues](https://github.com/Aevorine/ZoneQuanta-Releases/issues)。

---

<a name="english"></a>

## English

A lightweight Windows desktop world clock and time zone widget with a taskbar monitor (network speed, CPU, memory), per-app traffic statistics with data plans (monthly, every N days, 30 / 90 / 180 / 360-day packs), a quick launcher with tidy groups and file-style select / cut / paste plus search (apps, files, settings, web), power actions with schedules, and a new-tab page for Chrome / Edge that keeps your browser bookmarks, the launcher and the page in two-way sync. One native C++ exe of about 6.4 MB: no .NET or other runtime, about 7–16 MB of memory.

**[Download the latest release](https://github.com/Aevorine/ZoneQuanta-Releases/releases/latest)** (Windows 10 / 11, x64). If you find it useful, a ⭐ is appreciated.

Updates are downloaded over several routes at once and verified twice (ECDSA signature and SHA-256). The program is not Authenticode-signed, so SmartScreen may show "unknown publisher".

This repository carries the releases and this page; issues are welcome here.
