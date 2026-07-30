# 任务通知助手 v0.2.8

本次更新恢复腾讯官方 OpenClaw iLink v2.4.6 的完整微信协议，并修复 Codex 任务数量重复和历史孤儿记录问题。

## 微信通道修复

- 恢复 OpenClaw iLink v2.4.6 的完整协议与 `notifystart` / `notifystop` 生命周期。
- 移除错误的旧 Hermes 指纹和手写 `Content-Length`。
- 移除单条消息连续重试，避免发送失败后冻结整条队列并集中补发。
- 发送失败改为独立的重试状态，不再影响其他待发送通知。
- 界面不再提示用户“发送任意微信消息恢复”或反复重新授权。

协议实现依据腾讯维护的 [openclaw-weixin](https://github.com/Tencent/openclaw-weixin) 官方项目。

## 任务计数修复

- Codex 任务改为按 `session_id` 对账。
- 同一侧边栏任务只保留最新一轮记录，避免重复计数。
- App 启动时自动清理历史孤儿任务，确保运行中任务数与真实状态一致。

## 升级说明

1. 先退出正在运行的旧版任务通知助手。
2. 下载并打开新版 DMG。
3. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
4. 重新打开任务通知助手，等待菜单栏显示“微信已连接”。

原有微信绑定、授权、通知设置和本地数据都会保留，正常升级无需重新扫码。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.8-arm64-unsigned.dmg`
- App 版本：`0.2.8 (Build 38)`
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
08fd824fbfd74cc04624ee0b13ed60b8eebba7d6f9781dfa6ed13a6a7755753e  Task-Notifier-0.2.8-arm64-unsigned.dmg
```

## 发布验证

- 66 项自动化测试全部通过。
- Ruff 静态检查与 Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。
- OpenClaw iLink 生命周期、发送重试隔离与任务计数相关回归测试通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
