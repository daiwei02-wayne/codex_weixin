# 任务通知助手 v0.2.4

本次更新聚焦用量概览和状态图标的视觉细节，让信息层级更清楚，界面更轻、更安静。

## 界面改进

- 概览卡片的日期移动到数值右侧，间距增加到 16px。
- 日期继续使用小号灰色文字，并与主数值保持同一基线。
- ChatGPT 状态图标移除圆形灰色底色，减少不必要的视觉焦点。
- 可用状态的彩色提示进一步淡化，不可用状态统一显示为浅灰色。
- 页面静态资源缓存标识已经更新，刷新页面即可看到新布局。

本版本只调整展示细节，不会改变通知、微信绑定、用量统计或历史数据。

## 升级说明

1. 下载并打开新版 DMG。
2. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
3. 重新打开任务通知助手。

原有微信绑定、通知设置和历史数据会继续保存在 `~/Library/Application Support/CodexWeixin`，正常升级不需要重新绑定微信。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.4-arm64-unsigned.dmg`
- App 版本：`0.2.4 (Build 34)`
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
6dcd6bc88852e97001c0fe55a32f3869fe0c2029ac9e26bd8b4c909384c7c473  Task-Notifier-0.2.4-arm64-unsigned.dmg
```

## 发布验证

- 56 项自动化测试全部通过。
- Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。
- 概览布局、状态图标和缓存刷新相关回归测试通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
