# MissionPlanner 简体中文汉化版(zh-Hans Localization)

本仓库是 [ArduPilot MissionPlanner](https://github.com/ArduPilot/MissionPlanner) 的简体中文汉化版,**非官方**构建。在上游 master 基础上完成了一次系统性翻译审核与修复,不改动任何业务逻辑。

> 本文是落地页 [README.md](README.md) 的详细说明,只保留实现细节和注意事项;下载、校验、安装须知、已知限制与反馈方式的摘要都在 README.md,这里不再重复。

## 相比上游的改动

### 1. 翻译修正(准确性)

- 修正 25 处错译/漏译,例如:
  - 「估算便宜」→「估算偏移」(Estimate Offset)
  - 「在起点投放图像」→「丢弃开头图像」(Drop image at start,此处 Drop 指剔除)
  - 「操作重发」→「机会性重发」(Opportunistic Resend)
  - 「很有空」→「很有用」等错别字
- 运行时会覆盖 resx 中文翻译的 21 处代码赋值,全部改为走 `L10NU.GetString()` 翻译表(否则界面永远显示英文)。

### 2. 补齐缺失翻译(完整性)

- 审计发现约 1000 条用户可见字符串从未翻译(回退英文)。本次补译:
  - 共享字符串库 `Strings.resx`(94 条)、FlightData、SiK 数传电台、GridUI 测绘规划(整页 82 条)、GPS 注入模拟器 ConfigSerialInjectGPS(整页 69 条)、SITL 仿真设置等
  - 新增 `GridUI.zh-Hans.resx`、`ConfigSerialInjectGPS.zh-Hans.resx`、`SITL.zh-Hans.resx` 三个整页汉化资源
- 38 个高频弹窗/按钮的硬编码英文(连接失败、解锁/上锁确认、参数写入、固件刷写等)接入 `L10NU` 翻译表并补齐中文。

### 3. 修复上游编码 Bug

- `ExtLibs/Utilities/Properties/Resources.resx` 中 `strings_zhHans.txt` 的编码声明为 `gb2312`,而文件实际是 UTF-8,导致翻译表运行时读出乱码。已改为 `utf-8`。

### 4. 飞控消息友好翻译(STATUSTEXT)

- 飞控下发的英文运行消息(如 `PreArm: Baro: not healthy`)在消息列表与语音播报中显示中文译文;语料 203 条覆盖 ArduPilot 常见告警,仅当界面语言为中文时启用,未命中的消息原样透传,任何异常自动降级——消息永不丢失。
- 仅翻译显示副本:日志、语音压制、解锁前检查匹配仍用英文原文,不影响任何功能逻辑。

### 5. 主流程界面全量汉化(2026-11-22)

- 新增 25 个窗体的 zh-Hans 资源,覆盖固件安装页(含 ConfigFirmwareManifest)、解锁前检查、振动/EKF 状态、罗盘校准、串口参数、舵口输出、初始参数、摇杆动作对话框、离线地图预取、日志分析等主流程/常用页面;回填 33 个已有窗体缺失的 246 条用户可见条目。
- 再补 329 处硬编码英文弹窗/按钮/提示(含强制解锁/上锁的安全确认文案、全部共用对话框的 确定/取消/是/否 按钮),按所在程序集接入 `Strings.*` 或 `L10NU` 翻译表。

### 6. 中国地图默认值(开箱即用,无需申请 API Key)

- 中文环境首次启动默认使用**高德卫星地图**(AMap Satellite):免 Key、中国大陆可直连;街道图可在右上角地图类型切换为「高德地图」。
- 此前默认的「谷歌中国卫星地图」在国内已无法加载瓦片,首次启动会看到空白地图,故改用高德。
- 高德瓦片全部走 HTTPS;GMap.NET 的 AMap provider 使用 `MercatorProjectionGCJ`,叠加物与点击坐标按 GCJ-02 修正,不再与底图偏移。
- 首次启动且没有保存过地图位置时,地图定位到中国全图,不再停在 (0,0) 大西洋。

## 使用方法

1. 下载 [Releases](../../releases) 中的 `MissionPlanner-zhCN-*.zip` 并解压,运行 `MissionPlanner.exe`(需 .NET Framework 4.7.2,Windows)。
2. 界面语言**默认跟随系统**:从未设置过语言时使用系统界面语言(`L10N.cs` 的 `GetConfigLang()` 返回 `CultureInfo.CurrentUICulture`),中文 Windows 下启动即简体中文。
3. 其他语言的系统要手动切换:菜单 `配置(Configuration) → Planner → 界面语言(UI Language)`,选择 **简体中文(zh-Hans)**,重启后生效。

新版 Releases 提供 `checksums-sha256.txt`（SHA-256，优先使用）和兼容用的 `checksums.txt`（MD5）；旧版 Release 可能只有 MD5 清单。SHA-256 比 MD5 抗碰撞能力更强,但两种校验和都与程序通过同一个未签名的 Release 渠道分发,只能发现意外损坏,**不能认证发布者身份,也不是数字签名**。详见落地页 [README.md](README.md) 的校验说明。

## 与上游同步

本 fork 基于上游 master 的某个快照,并直接修改了上游文件,合并上游时会有预期内的冲突:

- 易冲突点:`GCSViews/FlightData.cs`、`GCSViews/FlightPlanner.cs`、`MainV2.cs`、`GCSViews/ConfigurationView/Config*.cs`(做过 L10NU 包裹)、`ExtLibs/Utilities/Properties/Resources.resx`(编码修复),以及各 `*.zh-Hans.resx`(上游会随翻译更新重写)。
- 同步流程:`git fetch origin && git rebase origin/master`。
- resx 冲突的处理原则:保留本地中文条目,合并上游新增的控件条目;冲突面大时以上游版本为基础重放本地条目。

## 覆盖现状(诚实声明)

汉化尚未 100% 覆盖,以下范围内遇到英文界面属于正常回退:

- zh-Hans 资源共 112 个 `*.zh-Hans.resx`;主流程(连接、固件、校准、飞行、规划、常规配置)已全部中文。2026-12-22 缺口审计列出的 29 个含可翻条目的文件中,16 个共 325 条可翻字符串已有 zh-Hans 译文;其余 191 条分布在 13 个仍未建 zh-Hans 资源的文件里,主要是第三方插件(`plugins/FaceMap`,93 条)、程序集/图表库资源(GeoUtility 48 条、HUDT 22 条、ZedGraph 14 条等)、开发者工具(resedit)、个别设置页(ConfigHWPX4Flow 2 条、MavCommandSelection 1 条)与 wasm HUD。
- 写死在代码里的硬编码提示已接入 `L10NU`:101 个源文件、735 行调用点(`L10NU.GetString(` 共 868 处)。
- 回归门禁 `tools/i18n/check_zhhans.py` 守着:110 个已翻译窗体(基线 96)、21 个 `Designer.cs` 的 113 处迁移、`strings_zhHans.txt`(744 个 key)的全部调用点、203 条 STATUSTEXT 语料,以及 28 个审计文件的硬编码回归(基线 65 条)。
- 参数编辑器中每个参数的英文元数据描述来自上游参数定义,属于专业知识文本,未翻译;参数名本身也保持原文。
- 开发者调试类消息、第三方插件/示例页面、SiK 电台独立程序的部分弹窗仍为英文。
- 欢迎按需补充:复制同名 `.resx` 中对应的 `<data>` 条目到 `.zh-Hans.resx` 即可开始。

## 构建

```bat
git submodule update --init
nuget restore MissionPlanner.sln
msbuild -v:m -restore -t:Build -p:Configuration=Release MissionPlanner.sln
```

需要 Windows + Visual Studio 2022。推 `v*-zh*` 格式的 tag 会触发 `release-zh.yml` 自动构建并发布 Release;也可手动运行该 workflow,但必须输入一个已存在且符合 `v*-zh*` 格式的 tag,工作流会检出该 tag 对应的提交。

## 许可

遵循上游 [GPL-3.0](COPYING.txt) 许可,版权与功劳属于 MissionPlanner 的原作者与贡献者。本仓库的翻译改动同样以 GPL-3.0 发布。
