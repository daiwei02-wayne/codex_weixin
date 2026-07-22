# 任务通知助手 v0.2.2

这是一次微信通道稳定性更新，重点改善 App 启动、退出、会话失效和网络短暂波动时的连接恢复体验。

## 本版改进

- App 启动长轮询前主动执行微信上线握手，让通知通道更快恢复在线。
- App 退出时补充微信下线握手，使通道状态正常收尾。
- 微信会话返回 `-14` 失效状态时立即重新连接，不再等待 10 分钟。
- 主动发送遇到 `prepare failed` 时自动重建通道并重试。
- 接收轮询短暂超时时不再误判整个通知功能已经断联。
- 新增微信通道生命周期健康状态检测，异常时可以更及时地发现和恢复。

## 升级说明

1. 下载并打开新版 DMG。
2. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
3. 重新打开任务通知助手。

原有微信绑定和本地数据会继续保存在 `~/Library/Application Support/CodexWeixin`，正常升级不需要重新绑定微信。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.2-arm64-unsigned.dmg`
- App 版本：`0.2.2 (Build 32)`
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
3017a23ab339de36235b094d98f78aa3b51a3f8246bf431b5d820bc5e768f7a6  Task-Notifier-0.2.2-arm64-unsigned.dmg
```

## 发布验证

- 51 项自动化测试全部通过。
- Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
