# 任务通知助手 v0.2.6

本次更新按照 Hermes 微信适配器的实际行为重构通道状态机，重点解决反复显示“等待恢复”、错误要求发送恢复消息以及 `prepare failed` 影响通知队列的问题。

## 通道状态机重构

- 移除自定义的 `notifystart` / `notifystop` 生命周期握手，消除重复恢复流程的根源。
- 微信收发连接改为独立管理，空闲连接在 2 秒后回收，并在收到消息后预热 context。
- 只在 `-14` 或 `-2 unknown error` 时清理 context，普通网络波动不会再破坏有效会话。
- `prepare failed` 进入 30 秒冷却后自动重试，不再被误判为断联或授权失效。
- `prepare failed` 重试不消耗通知的有限重试次数，待发消息会继续保留在队列中。
- 旧版本遗留的生命周期错误不会再让界面把健康的长轮询显示为断联。

## 升级说明

1. 先退出正在运行的旧版任务通知助手。
2. 下载并打开新版 DMG。
3. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
4. 重新打开任务通知助手，等待菜单栏显示“微信已连接”。

原有微信绑定、授权、通知设置、历史数据和待发消息都会保留。正常升级不需要重新绑定，也不需要再向微信发送“恢复消息”。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.6-arm64-unsigned.dmg`
- App 版本：`0.2.6 (Build 36)`
- 处理器：Apple Silicon（arm64）
- 系统：macOS 13 Ventura 或更高版本

## 未签名应用授权

当前版本未使用 Apple Developer ID 签名和公证。如果 macOS 阻止首次打开：

1. 在 Finder 的“应用程序”中，按住 Control 点击“任务通知助手”，选择“打开”。
2. 在提示框中再次点击“打开”。
3. 如果没有“打开”按钮，请前往“系统设置 → 隐私与安全性”，点击“仍要打开”，再使用登录密码或 Touch ID 确认。

请只从本仓库的 Releases 页面下载安装包。

## SHA-256

```text
293229745cd04451f282eb3cb93958811ba398de00bec8fcd4eb292c7ac34f60  Task-Notifier-0.2.6-arm64-unsigned.dmg
```

## 发布验证

- 64 项自动化测试全部通过。
- Ruff 静态检查与 Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。
- Hermes 状态机、冷却重试和队列保留相关回归测试通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
