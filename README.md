<div align="center">

<img src="./favicon.svg" alt="ChargeMonitor Logo" width="84" height="84" />

# ⚡ ChargeMonitor · Windows 10 / 11 充电速度监测插件

**嵌入右下角原生电池弹窗的轻量级充电监测工具**  
平时完全隐身、不占桌面、不添托盘图标；只有点击任务栏右下角电池图标时，瞬时无缝同步弹出。

[![Version](https://img.shields.io/badge/Version-v2.0.0-16a34a?style=flat-square)](https://github.com/UND1RTAKER/ChargeMonitor/releases/tag/v2.0.0)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%20Windows%2011-0078d7?style=flat-square)](#-兼容性说明)
[![Size](https://img.shields.io/badge/Size-~150%20KB-6366f1?style=flat-square)](#-下载与安装)
[![Website](https://img.shields.io/badge/Website-battery.080967.xyz-f97316?style=flat-square)](https://battery.080967.xyz)

[**🌐 在线下载站 (battery.080967.xyz)**](https://battery.080967.xyz) · [**📦 GitHub Releases**](https://github.com/UND1RTAKER/ChargeMonitor/releases/tag/v2.0.0) · [**❓ 常见问题**](#-常见问题-faq)

</div>

---

## 📸 效果预览

### 缩略模式：Win10 与 Win11 原生自适应融合

| Windows 10 · 正在充电（直角 1px 无缝贴合「电池信息」） | Windows 11 · 已充满（8px 原生圆角悬浮贴合「快速设置」） |
| :---: | :---: |
| <img src="./preview-win10.png" alt="Windows 10 Charging Preview" width="380" /> | <img src="./preview-win11.png" alt="Windows 11 Full Preview" width="380" /> |

### 展开详情面板 & 图形化安装向导

| 展开详情（实时总功率走势 · 电池健康与循环 · 开机自启） | 图形化安装版（免管理员权限 · 默认自启 · 一键卸载） |
| :---: | :---: |
| <img src="./preview-expanded.png" alt="Expanded Details Preview" width="380" /> | <img src="./preview-installer.png" alt="Installer Preview" width="380" /> |

---

## ✨ 核心特性

- **🎯 零打扰，只有点电池图标才出现**
  - 后台静默待命（CPU 占用 `< 0.03%`），不常驻悬浮球、不在右下角多加托盘图标；
  - 点击任务栏电池图标打开系统电池面板时同步滑出，点击空白处关闭时同步隐藏；
  - 采用 `WS_EX_NOACTIVATE` 与 `MA_NOACTIVATE`，在插件内点击「展开详情」「开机自启」「仅插电显示」均**不会抢占焦点导致原生电池弹窗关闭**。
- **🚀 极速显存热缓存，拒绝双框割裂感**
  - 预缓存系统弹窗句柄，配合 `SetWinEventHook`（`EVENT_OBJECT_UNCLOAKED` / `SHOW` / `FOREGROUND`）毫秒级触发；
  - 后台常驻热预热数据与 DWM 显存表面（隐藏时采用 `Opacity=0` + 鼠标穿透而非销毁窗口表面），规避显存重建延迟，动画与原生电池弹窗同起同落。
- **⚡ 总充电瓦数、电压、电流与快充协议一目了然**
  - **总充电功率（W）**：实时叠加「电池净充入功率」与「自校准整机消耗功耗」，还原充电器真实总输出；
  - **充电电压（V）与充电电流（A）**：完整显示 PD/PPS 协商电压档位与输入电流（拔电放电时自动切换为整机功耗、放电电压与放电电流）；
  - **协议识别**：直接调用 Windows 原生 `UsbPmApi.dll`（UCSI）解析 **USB PD 3.0 PPS / USB PD 3.1 EPR / USB PD 20V·15V·9V / USB Type-C 5V / 标准 AC 直流电源**，并在缩略页直接标明具体电压档位（如 `PD 20V`）。
- **🪟 Windows 10 & Windows 11 原生视觉适配**
  - 自动读取系统深色/浅色主题、透明效果（Acrylic 毛玻璃）与强调色，完整适配 100%~250% Per-Monitor V2 高分屏 DPI 与上下左右任务栏；
  - **Win10**：支持现代 XAML「电池信息」与经典 Win32 电池弹窗，直角边缘 +1px 融合消除双接缝；
  - **Win11（含 21H2 ~ 23H2 与 24H2 / 25H2+）**：同时兼容 `ShellExperienceHost` 与新版 `ShellHost.exe / ControlCenterWindow`「快速设置」，自动启用 Win11 原生 8px 圆角悬浮卡片风格。
- **🪶 极简零依赖**
  - 直接基于 Windows 10/11 系统自带的 .NET Framework 4.x 与 Win32 API，**无需安装任何额外运行库**，无需 DLL 注入，无需管理员权限。

---

## 📥 下载与安装

提供 **Cloudflare 全球节点直链** 与 **GitHub Release** 双下载通道，按需选择安装版或绿色便携版：

| 版本 | 文件名 | 大小 | Cloudflare 加速下载 | GitHub 下载 | 适用人群 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **标准安装版（推荐）** | `ChargeMonitor-v2.0-Win10-11-Setup.exe` | 146.5 KB | [☁️ CF 直链下载](https://battery.080967.xyz/ChargeMonitor-v2.0-Win10-11-Setup.exe) | [GitHub 下载](https://github.com/UND1RTAKER/ChargeMonitor/releases/download/v2.0.0/ChargeMonitor-v2.0-Win10-11-Setup.exe) | 想要一键安装、默认开机自启、系统应用列表一键卸载 |
| **绿色便携版** | `ChargeMonitor-v2.0-Win10-11-Portable.zip` | 44.3 KB | [☁️ CF 直链下载](https://battery.080967.xyz/ChargeMonitor-v2.0-Win10-11-Portable.zip) | [GitHub 下载](https://github.com/UND1RTAKER/ChargeMonitor/releases/download/v2.0.0/ChargeMonitor-v2.0-Win10-11-Portable.zip) | 喜欢免安装、解压即用、可随身拷贝到多台电脑 |

### 文件校验（SHA-256）

```text
ChargeMonitor-v2.0-Win10-11-Setup.exe
7cc254e4f1c4397c8b57a196008418dd1cab7318b565ee8110251ef0bc59163e

ChargeMonitor-v2.0-Win10-11-Portable.zip
2c8c2b292aeec13733ea748b9af8fd15b2d73c237f9484770698a6a965bc58aa
```

### 快速上手

1. **安装版**：双击 `ChargeMonitor-v2.0-Win10-11-Setup.exe` → 点击「立即安装」（默认安装到 `%LocalAppData%\ChargeMonitor` 并自动开启开机自启与启动程序）。
2. **绿色版**：解压 `ChargeMonitor-v2.0-Win10-11-Portable.zip` 到固定目录 → 双击 `ChargeMonitor.exe`（或 `启动插件.bat`）；如需开机自启，可双击同目录的 `开启开机自启.bat`，或在面板中勾选「开机自启」。
3. **日常查看**：点击任务栏右下角系统**电池图标**，监测面板立即在正上方同步弹出；点击面板右上角 `⌄` 可展开查看功率走势图、容量/健康度/循环次数，以及开关「开机自启」「仅插电显示」或「退出插件」。

---

## 💻 兼容性说明

| 系统版本 | 宿主弹窗适配 | 贴合样式 |
| :--- | :--- | :--- |
| **Windows 10 (1809 ~ 22H2)** | `ShellExperienceHost.exe`（`电池信息`）及经典 Win32 电池弹窗 | 直角亚克力，1px 无缝融合 |
| **Windows 11 (21H2 ~ 23H2)** | `ShellExperienceHost.exe`（`快速设置`） | 8px 圆角亚克力悬浮卡片 |
| **Windows 11 (24H2 / 25H2+)** | `ShellHost.exe`（`ControlCenterWindow`） | 8px 圆角亚克力悬浮卡片 |

- **硬件兼容**：支持单电池/双电池笔记本（如 ThinkPad、Surface）、支持/不支持 ACPI Power Meter 的 Intel / AMD / ARM 机型，以及有/无 Type-C UCSI 控制器的笔记本（老款圆口/方口电源机型自动安全降级为 `AC 供电`，不会崩溃）。

---

## 🔧 技术原理与命令行参数

### 底层数据链路

- **电池功率与状态**：通过 `SetupDiGetClassDevs(GUID_DEVINTERFACE_BATTERY)` + `IOCTL_BATTERY_QUERY_INFORMATION` / `IOCTL_BATTERY_QUERY_STATUS` 毫秒级直读电池充/放电速率、端电压、剩余/满充/设计容量与循环次数；
- **整机消耗自校准**：优先读取系统 `\Power Meter(_Total)\Power`；若主板未暴露总功耗计，则结合 Win32 `GetSystemTimes` CPU 负载与 `WmiMonitorBrightness` 亮度估算，并在每次拔电使用电池时自动利用真实 `DischargeRate` 持续校准；
- **USB-C / PD 协议解析**：通过 Windows 内置 `UsbPmApi.dll`（`UsbPm_Register` / `UsbPm_RetrieveConnectorState`）解析实时 RDO 协商合同与全部 PDO/APDO（支持 Fixed / Variable / Battery / PD 3.0 PPS / PD 3.1 EPR AVS）；针对部分主板 BIOS UCSI 固件未上报 RDO 的情况，结合物理充电功率自动交叉校验并识别对应高压 PD 档位。

### 支持的命令行参数

```powershell
ChargeMonitor.exe                 # 正常后台静默运行（点击右下角电池图标弹出）
ChargeMonitor.exe --preview       # 在右下角独立显示预览窗口（无需点击电池图标）
ChargeMonitor.exe --diag          # 输出本机电池、整机功耗与 USB-C PD 底层诊断报告到 diag_report.txt
ChargeMonitor.exe --autostart-on  # 开启当前用户的开机自启（写入 HKCU\...\Run）
ChargeMonitor.exe --autostart-off # 关闭开机自启
ChargeMonitor.exe --uninstall     # 运行卸载清理向导（结束进程、移除自启、删除快捷方式与安装目录）
```

---

## ❓ 常见问题 (FAQ)

<details>
<summary><strong>1. 启动后为什么桌面上没有出现窗口？</strong></summary>

这是插件的核心设计：**平时完全隐身，只有点击任务栏右下角电池图标时才同步弹出**。如果你想直接看窗口效果，可以运行 `ChargeMonitor.exe --preview`（绿色版可直接双击 `预览界面.bat`）。
</details>

<details>
<summary><strong>2. Windows SmartScreen 提示“Windows 已保护你的电脑”怎么办？</strong></summary>

个人开源工具未购买商业代码签名证书，首次运行 EXE 时 Windows Defender SmartScreen 可能会弹出提示。点击弹窗中的 **「更多信息」→「仍要运行」** 即可，也可通过上方的 SHA-256 校验值核对文件完整性。
</details>

<details>
<summary><strong>3. 为什么有些笔记本能读到精确的充电器档位，有些笔记本的协议是推算的？</strong></summary>

能否直接读取充电器实时输入电压（VBUS）和完整 PDO 列表，取决于笔记本主板 BIOS 的 UCSI 固件是否完整上报了 `RDO` 协商合同。如果主板完整上报，插件直接展示精确硬件值；如果主板 UCSI 存在漏报，插件会自动结合实时电池充入功率与整机功耗做物理校验，避免误报低功率。对于手机厂商私有协议（如 QC / SCP / VOOC / UFCS）及传统圆口/方口电源，Windows 底层驱动本身不上报协议名。
</details>

<details>
<summary><strong>4. 如何彻底卸载？</strong></summary>

- **安装版**：在 Windows **「设置 → 应用」**（或「控制面板 → 卸载程序」）中找到 `充电速度监测插件 (ChargeMonitor)` 点击卸载，或点击 **「开始菜单 → ChargeMonitor → 卸载 ChargeMonitor」**，即可一键停止进程并清除全部注册表项与文件。
- **绿色版**：在面板展开详情中取消勾选「开机自启」→ 点击「退出插件」→ 直接删除文件夹即可。
</details>

---

## 📝 更新日志

- **v2.0.0**
  - 全面适配 Windows 10 与 Windows 11（含 24H2/25H2 `ShellHost / ControlCenterWindow`）全系列笔记本；
  - 新增自校准整机功耗估算，主卡片直接显示总充电功率（充入 + 消耗）、充电电压、充电电流与电压协议档位；
  - 显存表面热缓存 + 8ms 缓存句柄响应，彻底优化弹出速度与原生一体化视觉；
  - 推出图形化单文件安装版（内置自启、开始菜单与系统卸载入口）与绿色便携版 ZIP；
  - 上线双通道下载站 [battery.080967.xyz](https://battery.080967.xyz)（Cloudflare CDN + GitHub Release）。

---

<div align="center">
Made with ⚡ by <a href="https://080967.xyz">080967.xyz</a> · <a href="https://battery.080967.xyz">battery.080967.xyz</a>
</div>
