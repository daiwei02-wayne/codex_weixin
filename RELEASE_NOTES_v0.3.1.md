# 任务通知助手 v0.3.1

本次更新将 Codex 账号与套餐信息改为后台缓存刷新，避免用量概览页面因同步探测本机 Codex 而出现等待。

## Codex 账号与套餐信息修复

- 用量概览接口不再同步探测 Codex 账号，打开或刷新页面不会再等待本机 Codex 响应。
- 本地模式新增后台账号刷新任务，每 10 分钟更新一次账号类型与套餐信息。
- Codex 暂时不可用或刷新失败时保留已有缓存，不影响用量概览展示。
- 账号刷新使用独立异步锁，避免重复并发探测。
- 新增回归测试，确认概览接口不会同步调用 Codex，并验证后台任务可以正确刷新缓存套餐。

## 升级说明

1. 先退出正在运行的旧版任务通知助手。
2. 下载并打开新版 DMG。
3. 将“任务通知助手”拖到“应用程序”图标，选择替换旧版本。
4. 重新打开任务通知助手，等待菜单栏显示“微信已连接”。

原有微信绑定、授权、通知设置、待发送消息和本地数据都会保留，正常升级无需重新扫码。

## 下载与兼容性

- 安装包：`Task-Notifier-0.3.1-arm64-unsigned.dmg`
- App 版本：`0.3.1 (Build 40)`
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
7d095ff717c4064aa08ac83eed9aa2df4b9d1cdd400c33612460bc1e6db3b22b  Task-Notifier-0.3.1-arm64-unsigned.dmg
```

## 发布验证

- 71 项自动化测试全部通过。
- Ruff 静态检查与 Swift Release 编译通过。
- DMG 校验、挂载回读及“应用程序 → `/Applications`”快捷方式验证通过。
- App 内版本、Build 40、arm64 架构和签名完整性验证通过。
- DMG 内 App 与已安装的 v0.3.1 最终构建内容一致。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
