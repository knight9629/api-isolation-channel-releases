# API 隔离通道

稳定下载入口：[下载最新版](https://github.com/knight9629/api-isolation-channel-releases/releases/latest)

当前稳定版：[v2.7.2](https://github.com/knight9629/api-isolation-channel-releases/releases/tag/v2.7.2)，同一版本提供 Mac DMG 与 Windows EXE，附 SHA-256 校验文件。

- Apple Silicon Mac：macOS 12 及以上。
- Windows：正式支持 Windows 11 x64；Windows 10 与 Windows ARM 可能不支持。

## 安装

### Mac

1. 打开 DMG，将“API 隔离通道”拖入“应用程序”。
2. 首次打开如被 macOS 拦截，进入“系统设置 → 隐私与安全性”，点击“仍要打开”。

### Windows

1. 下载名称包含 `Windows-x64` 的 EXE 并运行。
2. 安装包未使用 Authenticode，Windows 可能显示“未知发布者”或 SmartScreen 提示。

解锁后，点 Mac 菜单栏或 Windows 系统托盘的线路图标打开小面板。Windows 图标也可能在任务栏的隐藏图标中。

Mac 菜单栏看不到图标时，再次双击应用或按 **Control + Option + Command + I** 可唤出面板。会话锁定时先显示解锁框。旧版没有这两个入口，请下载当前 DMG 更新。

在小面板点齿轮，进入“设置 → 软件更新”检查版本。下载和安装都需要用户确认。关闭管理窗口会保留后台通道。

本仓库只用于发布安装包和更新文件，不包含源代码。
