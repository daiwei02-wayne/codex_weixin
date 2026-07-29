# 任务通知助手 v0.2.7

本次更新进一步收敛 Hermes 微信协议参数和发送重试边界，重点解决客户端参数漂移、无效重试和一条微信触发多条历史回复的问题。

## 协议与重试修复

- iLink 请求固定使用 Hermes 的 `channel_version=2.2.0` 和 `iLink-App-ClientVersion=131584`。
- 移除额外的 `bot_agent` 字段及可覆盖协议版本的环境变量，避免不同机器使用不同协议参数。
- 保持独立收发长轮询、持久同步游标与 2 秒连接复用策略。
- `-2` 和 `prepare failed` 在单次发送内按 Hermes 规则退避重试。
- 只有 `-14` 或 `-2/unknown error` 才执行一次无上下文重发。
- 移除“收到一条微信就重发旧失败通知”的逻辑，避免一条消息触发多条历史回复。
- 界面不再引导用户反复发送消息或重新授权。

## 升级说明

1. 先退出正在运行的旧版任务通知助手。
2. 下载并打开新版 DMG。
3. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
4. 重新打开任务通知助手，等待菜单栏显示“微信已连接”。

原有微信绑定、授权、通知设置和本地数据都会保留，正常升级无需重新授权。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.7-arm64-unsigned.dmg`
- App 版本：`0.2.7 (Build 37)`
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
3573ef2cc5b70c063978c8a87bd4e993b19c24a558f82087975ea40614879ff0  Task-Notifier-0.2.7-arm64-unsigned.dmg
```

## 发布验证

- 65 项自动化测试全部通过。
- Ruff 静态检查与 Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。
- Hermes 协议参数、重试边界和历史消息隔离相关回归测试通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
