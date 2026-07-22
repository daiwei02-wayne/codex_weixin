# 任务通知助手 v0.2.1

这是任务通知助手的首个公开版本。

任务通知助手是一款运行在 Mac 本机的 Codex 任务通知工具。连接微信并启用 Codex 通知后，每轮任务开始、完成或异常中断时都会自动发送提醒，让你离开电脑也能及时掌握进度。

## 本版亮点

- Codex 任务开始、完成和异常中断时自动发送微信通知。
- 微信扫码连接，并提供测试通知验证。
- 可独立控制任务通知、系统通知及不同通知时机。
- 支持多种通知风格与自定义文案。
- 菜单栏展示连接状态、任务耗时与 Codex 用量信息。
- 本机保存配置、发送队列和运行记录；失败通知会自动重试。
- 默认不发送提示词、代码、文件内容、完整路径或 Codex 最终回答。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.1-arm64-unsigned.dmg`
- 处理器：Apple Silicon（arm64）
- 系统：macOS 13 Ventura 或更高版本

## 安装和未签名授权

1. 下载并打开 DMG，将“任务通知助手”拖入“应用程序”。
2. 在 Finder 的“应用程序”中，按住 Control 点击“任务通知助手”，选择“打开”。
3. 在提示框中再次点击“打开”。
4. 如果没有“打开”按钮，请前往“系统设置 → 隐私与安全性”，在拦截提示旁点击“仍要打开”，再用登录密码或 Touch ID 确认。
5. 应用出现在菜单栏后，连接微信、开启 Codex 通知并发送测试通知。

当前版本未使用 Apple Developer ID 签名和公证。请只从本仓库的 Releases 页面下载安装包。

## SHA-256

```text
61c1553a6fa51f056e4ca281ed2a3c47ce887fdceebb0a3985d04ff4d4696534  Task-Notifier-0.2.1-arm64-unsigned.dmg
```

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
