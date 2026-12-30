# MissionPlanner 简体中文版（zh-Hans）

> **声明**：本仓库是非官方的社区简体中文发行版，由社区维护，与 ArduPilot、MissionPlanner、MAVLink 官方均无隶属关系。MissionPlanner 的版权归上游作者与贡献者所有；使用问题请反馈到本仓库，而不是上游。

## 这是什么

本仓库是 [ArduPilot/MissionPlanner](https://github.com/ArduPilot/MissionPlanner) 的简体中文发行版：在上游 master 之上补齐简体中文界面，把写死在代码里的英文提示接入翻译，让飞控告警显示成中文，并把默认地图换成中国大陆能直接打开的图源。功能与 MAVLink 协议同上游一致，面向使用 **ArduPilot** 开源飞控的中国大陆用户：高校教学与科研、行业集成、飞手外场作业。

> 需要中文界面和国内可用地图时选本发行版；其他情况建议直接使用上游官方版本。

## 与上游原版的差异

以下各条都可以在本仓库代码中核对。

- **界面全中文**：补齐并校订各窗体的 zh-Hans 资源（`*.zh-Hans.resx`，现有 112 个），并把原先写死在代码里的英文提示接入 `L10NU` 翻译表（101 个源文件、735 行调用点），覆盖连接、固件、校准、飞行、规划、摇杆、数传电台、日志等主流程。
- **飞控告警中文显示（STATUSTEXT）**：飞控发来的运行消息（如 `PreArm: Baro: not healthy`）在消息列表、飞行页的告警提示条和语音播报中显示中文。内置 ArduPilot 语料 203 条（136 条精确匹配 + 67 条正则模板）。仅在界面语言为中文时启用，语料未覆盖的消息原样显示；日志里保留英文原文。
- **修复上游的编码问题**：上游把中文翻译表 `strings_zhHans.txt` 的编码声明写成 `gb2312`，而文件实际是 UTF-8，运行时会读出乱码；本仓库改为 `utf-8`。
- **默认换成高德地图**：界面语言为简体中文且从未保存过地图设置时，默认使用**高德卫星地图**并弹窗说明——免 key、中国大陆可直连。上游原先的默认图源「谷歌中国卫星地图」已不再提供瓦片，首次启动只会看到空白地图。需要街道图时，在规划页右上角的地图类型里切换为「高德地图」。
- **高德瓦片改走 HTTPS**：上游的高德图源地址是 HTTP，本仓库全部改为 HTTPS。
- **首屏定位到中国**：界面语言为简体中文且没有保存过地图位置时，地图直接显示中国全图，而不是停在大西洋 (0, 0)。

## 下载

到 [Releases 页](https://github.com/01luyicheng/MissionPlanner-zh-Hans/releases/latest) 下载最新版。本发行版是一个 zip 压缩包，解压即用，不需要安装。

| 文件 | 用途 |
| --- | --- |
| `MissionPlanner-zhCN-<版本号>.zip` | 主程序，解压后运行 `MissionPlanner.exe` |
| `checksums-sha256.txt` | 新版 Release 中包内每个文件的 SHA-256 校验值，优先使用 |
| `checksums.txt` | 兼容用 MD5 校验清单；旧版 Release 可能只提供此文件 |
| `version.txt` | 版本号 |
| `ChangeLog.txt` | 上游更新日志（英文） |

运行环境是 Windows，需要 .NET Framework 4.7.2 或更高版本。本发行版目前只有 Windows 包。

## 校验下载文件

把 zip 和对应 Release 提供的校验清单都下载下来，解压 zip 后把清单放进解压目录。新版优先使用 `checksums-sha256.txt`；较早的 Release 可能只有 `checksums.txt`（MD5）。不要用一种算法去校验另一种算法生成的清单。清单中的每一行对应解压目录下的一个文件。

Windows（PowerShell），以主程序为例：

```powershell
Get-FileHash .\MissionPlanner.exe -Algorithm SHA256
Select-String -Path .\checksums-sha256.txt -Pattern "\*net461/MissionPlanner\.exe$"
```

第一条命令输出的哈希值，应与第二条命令输出行开头的那一串一致（不区分大小写）。

如果 Release 只有旧版 `checksums.txt`，其中是 MD5，可用以下命令核对主程序：

```powershell
Get-FileHash .\MissionPlanner.exe -Algorithm MD5
Select-String -Path .\checksums.txt -Pattern "net461/MissionPlanner\.exe$"
```

Linux，在解压目录里校验新版 SHA-256 清单中的全部文件（路径带有 `net461/` 前缀，先去掉）：

```bash
sed 's#\*net461/#*#' checksums-sha256.txt | sha256sum -c --quiet
```

没有任何输出就表示全部通过。旧版 Release 只有 MD5 清单时，使用：

```bash
sed 's# net461/#  #' checksums.txt | md5sum -c --quiet
```

macOS 可用 `shasum` 核对新版 Release 中的主程序：

```bash
shasum -a 256 MissionPlanner.exe
grep "\*net461/MissionPlanner.exe" checksums-sha256.txt
```

SHA-256 比 MD5 抗碰撞能力更强，是本发行版推荐使用的算法；旧版 MD5 清单仅用于兼容检查。两种校验和都与程序通过同一个未签名的 GitHub Release 渠道分发，只能帮助发现意外损坏，**不能认证发布者身份，也不是数字签名**；若发布渠道本身被篡改，校验和也可能一并被替换。

## 安装须知

**主程序没有代码签名**：发布流程里没有签名步骤，`MissionPlanner.exe` 未做 Authenticode 签名，所以首次运行会出现安全提示。校验和不能证明发布者身份；只有在你独立信任该发布来源时才继续运行。

- **Windows SmartScreen**：可能提示「未知发布者」或「Windows 已保护你的电脑」。不要仅凭校验和绕过警告；校验和不能认证发布者身份。
- **先解压再运行**：不要在压缩包里直接双击。请把 zip 完整解压到任意目录，再运行其中的 `MissionPlanner.exe`，否则会因缺少 DLL 报错。
- **不会安装驱动**：上游 README 说明，用于给 Windows 串口驱动签名的 CA 证书是随 MSI 安装程序安装的。本发行版是 zip 包，不走 MSI 安装流程，因此不会安装这些组件；若飞控无法识别串口，请另行安装对应驱动。
- **界面语言**：默认跟随系统，中文 Windows 下直接显示简体中文。需要手动切换时，在「配置 → Planner → 界面语言（英文界面为 UI Language）」里选择简体中文，然后重启软件。
- **默认地图的弹窗**：首次启动会弹出「已默认使用高德地图」的说明，点确定即可。

## 已知限制

- **汉化尚未 100% 覆盖**：连接、固件、校准、飞行、规划、常规配置等主流程已是中文；深度调参、调试工具和部分第三方插件页面仍可能显示英文，属于正常回退。
- **参数名和参数描述仍是英文**：它们来自 ArduPilot 固件的参数定义，不属于地面站界面文本。
- **术语按惯例保留英文**：GNSS、RTK、MAVLink、RTL 等缩写不做翻译。
- **飞控告警只覆盖常见条目**：语料只有 ArduPilot 一套，未覆盖的消息原样显示英文。
- **国内免 key 图源只有高德**：高德底图使用 GCJ-02 坐标；本发行版的地图控件对高德图源启用 GCJ-02 投影换算，载具位置、航点等叠加物与底图对齐。换用其他国内图源前，请先确认叠加物是否对齐。
- **只有 Windows 包**：Releases 页上的 `Linux Development Build` 是 2026 年 11 月的早期预发布构建，早于本发行版的大部分汉化改动。

## 如何反馈问题

请到本仓库的 [Issues](https://github.com/01luyicheng/MissionPlanner-zh-Hans/issues) 提交，并附上：

- 使用的版本号（例如 `v1.0.4-zhCN`）；
- Windows 版本；
- 飞控硬件与 ArduPilot 固件版本（机型与版本号，例如 Copter 4.5.x）；
- 复现步骤与截图；
- 日志文件（默认在 `文档\Mission Planner\logs` 目录下）。

## 向上游贡献

通用性的修复会尽量回馈上游。目前已向 [ArduPilot/MissionPlanner](https://github.com/ArduPilot/MissionPlanner) 提交 4 个 PR，截至 2026-12-26 都还在评审中，尚未合并：

- [#3881](https://github.com/ArduPilot/MissionPlanner/pull/3881)：修正 `strings_zhHans.txt` 的编码声明（gb2312 → utf-8）
- [#3882](https://github.com/ArduPilot/MissionPlanner/pull/3882)：把剩余的硬编码界面字符串接入 Strings / L10NU
- [#3883](https://github.com/ArduPilot/MissionPlanner/pull/3883)：修正、补全并新增简体中文（zh-Hans）资源
- [#3884](https://github.com/ArduPilot/MissionPlanner/pull/3884)：飞控 STATUSTEXT 消息的中文显示层翻译

## 许可证

MissionPlanner 以 **GPL-3.0** 许可发布，全文见 [COPYING.txt](COPYING.txt)。版权归 MissionPlanner 的原作者与贡献者所有；本仓库新增的翻译与改动以相同许可发布。上游 README 中的各项声明原样保留在下方。

---

## 上游 README（英文原文）

以下为上游 [ArduPilot/MissionPlanner](https://github.com/ArduPilot/MissionPlanner) README 的英文原文，为保留出处与各项声明而转载（只调整了标题层级）。其中的徽章、下载链接和网址均指向上游官方版本，不是本发行版。

## MissionPlanner

![Dot Net](https://github.com/ardupilot/missionplanner/actions/workflows/main.yml/badge.svg) ![Android](https://github.com/ardupilot/missionplanner/actions/workflows/android.yml/badge.svg) ![OSX/IOS](https://github.com/ardupilot/missionplanner/actions/workflows/mac.yml/badge.svg)

Website : http://ardupilot.org/planner/

Forum : http://discuss.ardupilot.org/c/ground-control-software/mission-planner

Download latest stable version : http://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-latest.msi

Changelog : https://github.com/ArduPilot/MissionPlanner/blob/master/ChangeLog.txt

License : https://github.com/ArduPilot/MissionPlanner/blob/master/COPYING.txt


### How to compile

#### On Windows (Recommended)

##### 1. Install software

###### Main requirements

Currently, Mission Planner needs:

Visual Studio 2022

###### IDE

#### Visual Studio Community
To compile Mission Planner, we recommend using Visual Studio. You can download Visual Studio Community from the [Visual Studio Download page](https://visualstudio.microsoft.com/downloads/ "Visual Studio Download page").

Visual Studio is a comprehensive suite with built-in Git support, but it can be overwhelming due to its complexity. To streamline the installation process, you can customize your installation by selecting the relevant "Workloads" and "Individual components" based on your software development needs.

To simplify this selection process, we have provided a configuration file that specifies the components required for MissionPlanner development. Here's how you can use it:

1. Go to "More" in the Visual Studio installer.
2. Select "Import configuration."
3. Use the following file: [vs2022.vsconfig](https://raw.githubusercontent.com/ArduPilot/MissionPlanner/master/vs2022.vsconfig "vs2022.vsconfig").

By following these steps, you'll have the necessary components installed and ready for Mission Planner development.

###### VSCode
Currently VSCode with C# plugin is able to parse the code but cannot build.

##### 2. Get the code

If you get Visual Studio Community, you should be able to use Git from the IDE. 
Clone `https://github.com/ArduPilot/MissionPlanner.git` to get the full code.

In case you didn't install an IDE, you will need to manually install Git. Please follow instruction in https://ardupilot.org/dev/docs/where-to-get-the-code.html#downloading-the-code-using-git

Open a git bash terminal in the MissionPlanner directory and type, "git submodule update --init" to download all submodules

##### 3. Build

To build the code:
- Open MissionPlanner.sln with Visual Studio
- From the Build menu, select "Build MissionPlanner"

#### On Linux

See [Linux build and download instructions](Linux/README.md). Build with
`./Linux/build.sh` and launch with `./Linux/run.sh`.

### Launching Mission Planner on other system

Mission Planner is available for Android via the Play Store. https://play.google.com/store/apps/details?id=com.michaeloborne.MissionPlanner
Mission Planner can be used with Mono on Linux systems. Be aware that not all functions are available on Linux.
Native MacOS and iOS support is experimental and not recommended for inexperienced users. https://github.com/ArduPilot/MissionPlanner/releases/tag/osxlatest 
For MacOS users it is recommended to use Mission Planner for Windows via Boot Camp or Parallels (or equivalent).

#### On Linux

Download the precompiled Linux archive and install the runtime packages listed in
[Linux/README.md](Linux/README.md), then extract it and run `./run.sh`.
No SDK or compiler is needed for the download.

You can debug startup with `MONO_LOG_LEVEL=debug ./run.sh`.

#### External Services Used

| Source | Use | How to disable | Custodian |
|---|---|---|---|
| https://firmware.oborne.me  | used as a global cdn for checking for MP update check - checked once per day at startup | edit missionplanner.exe.config | Michael Oborne |
| https://firmware.ardupilot.org  | used for updates to stable, firmware metadata, firmware, user alerts, gstreamer, SRTM, SITL | updates to stable (edit missionplanner.exe.config) - all others Not possible | Ardupilot Team |
| https://github.com/ | used for updates to beta | edit missionplanner.exe.config | Michael Oborne |
| https://raw.githubusercontent.com | old param metadata, sitl config files | Not possible | Ardupilot Team |
| https://api.github.com/ | ardupilot preload param files | Not possible | Ardupilot Team |
| https://raw.oborne.me/  | used as glocal cdn for parameter metadata generator, no longer primary source | only used at user request to regenerate, edit missionplanner.exe.config | Michael Oborne |
| https://maps.google.com  | used for elevation api - removed due to abuse | N/A | N/A |
| https://discuss.cubepilot.org/ | use for SB2 reporting - only on affected boards when user enters details | only used at user request | CubePilot |
| https://altitudeangel.com  | utm data - removed | N/A | N/A |
| https://autotest.ardupilot.org  | dataflash log meta data, parameter metadata | Not Possible | Ardupilot Team |
| Many | your choice of map provider google/bing/openstreetmap/etc | User selectable | User/Many |
| https://www.cloudflare.com | geo location provider - for NFZ selection | Not Possible | Michael Oborne |
| https://esua.cad.gov.hk | HK no fly zones - user enabled | User selectable | HK Gov |
| https://ssl.google-analytics.com | Google Analytics Anonymous Stats - Screen Loads, Exceptions/Crashs, Events (Connect), Startup Timing, FW upload (FW Type and Board Type) | disable in Config > Planner > OptOut Anon Stats | Michael Oborne |
| https://api.dronelogbook.com | logging - disabled | N/A | N/A |
| https://ardupilot.org | help urls on many pages | User Initiated | ArduPilot Team |
| https://www.youtube.com | help videos on many pages | User Initiated | ArduPilot Team |
| https://files.rfdesign.com.au | RFD firmwares | User Initiated | RFDesign |
| https://teck.airmarket.io | airmarket - disabled | N/A | N/A |

#### Offline Use - No Internet

| Location | Use | Transferable between pcs |
|---|---|---|
| C:\ProgramData\Mission Planner\gmapcache | Map cache | yes |
| C:\ProgramData\Mission Planner\srtm | Elevation data cache | yes |
| C:\ProgramData\Mission Planner\\*.pdef.xml | Parameter cache | yes |
| C:\ProgramData\Mission Planner\LogMessages*.xml | DF Log metadata cache | yes |

on linux this is in /home/<user>/.local/share/Mission Planner/

#### Offline Data Supported
##### Elevation
* SRTM Cache
* GeoTiff's in WGS84/EGM96
* DTED

##### Images
* Map Cache
* WMS
* WMTS
* GDAL

#### Paths used - Default

| Location | Use |
|---|---|
| C:\ProgramData\Mission Planner | All cross user content |
| C:\Users\USERNAME\Documents\Mission Planner | All per user content |

on linux this is in /home/<user>/.local/share/Mission Planner/

#### CA Cert
A CA cert is installed to the root store and used to sign the windows serial port drivers, and is installed as part of the MSI install.

[![FlagCounter](https://s01.flagcounter.com/count2/A4bA/bg_FFFFFF/txt_000000/border_CCCCCC/columns_8/maxflags_40/viewers_0/labels_1/pageviews_0/flags_0/percent_0/)](https://info.flagcounter.com/A4bA)
