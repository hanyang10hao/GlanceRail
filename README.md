# GlanceRail

GlanceRail 是一款 macOS 菜单栏工具，帮助你查看系统状态、排查资源占用，并在连接 Codex 后查看剩余额度和重置时间。

## 下载测试版

[下载 v1.0.0 公开测试版（ZIP）](https://github.com/hanyang10hao/GlanceRail/releases/download/v1.0.0/GlanceRail-1.0.0-macos-arm64.zip) · [查看更新说明](https://github.com/hanyang10hao/GlanceRail/releases/tag/v1.0.0) · [历史版本](https://github.com/hanyang10hao/GlanceRail/releases)

支持 Apple 芯片 Mac，最低 macOS 15.0。升级前请退出旧版。如果启用了本机历史，建议先备份 `~/Library/Application Support/GlanceRail/` 文件夹。解压后将 GlanceRail 拖入「应用程序」，再从菜单栏打开。

测试包采用临时签名（ad hoc），尚未通过 Apple 公证，macOS 可能阻止首次打开。

## 本次测试重点

v1.0.0 改进了本机历史数据库的兼容性检查。遇到无法识别的数据库版本时，应用会提示历史不可用，并保留原数据库。实时监控仍可使用。欢迎反馈升级后偏好设置是否保留、历史趋势能否正常打开，以及睡眠唤醒后浮窗是否仍可操作。

## 可以试什么

- 从菜单栏查看 CPU、内存、网速、磁盘以及短时趋势和进程排行。
- 在菜单栏面板的「···」中切换侧栏和 Dock 上方的浮窗。
- 如果本机已安装并登录 Codex，查看账户额度和重置时间。
- 在「设置 → 数据与账号 → 本机历史」启用默认关闭的七天历史，从「诊断与历史」回看趋势和系统状态事件。
- 在「设置 → 异常提醒」中选择内存压力、散热负载和启动盘空间提醒。三项默认关闭，可静音一小时。
- 在「关注数据」中为概览和菜单栏分别选择项目。点击查看来源日期、最近更新和可重试时间。

## 反馈

欢迎到 [Issues](https://github.com/hanyang10hao/GlanceRail/issues) 反馈安装、使用体验或功能建议。请注明 macOS 版本、芯片型号和你的操作步骤。请勿提交 API Key、登录凭据或含账号信息的截图。
