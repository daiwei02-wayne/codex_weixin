# 任务通知助手 v0.2.9

本次更新修复 DMG 缺少“应用程序”快捷方式的问题，恢复打开安装包后将任务通知助手拖入“应用程序”的标准安装流程。

## 安装包修复

- DMG 现在同时包含“任务通知助手.app”和“应用程序 → `/Applications`”快捷方式。
- 用户可以直接将任务通知助手拖到“应用程序”完成安装。
- 打包脚本已固化目录结构，每次生成 DMG 都会强制包含 App 和“应用程序”快捷方式。
- 打包完成后自动挂载校验 App、快捷方式目标和版本号，任意一项不符合要求都会停止构建。

本次更新只修复安装包结构，不会改动当前 `/Applications` 中已经安装的版本，也不会影响微信绑定、通知设置和本地数据。

## 升级说明

1. 先退出正在运行的旧版任务通知助手。
2. 下载并打开新版 DMG。
3. 将“任务通知助手”拖到“应用程序”图标，选择替换旧版本。
4. 重新打开任务通知助手。

原有微信绑定、授权、通知设置和本地数据都会保留，正常升级无需重新扫码。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.9-arm64-unsigned.dmg`
- App 版本：`0.2.9 (Build 39)`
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
d73b08a3dd06bbdd0d6501fc858d7acb1ff52a6cf7c386d0ff9cb6f2cf10b7e8  Task-Notifier-0.2.9-arm64-unsigned.dmg
```

## 发布验证

- 69 项自动化测试全部通过。
- Ruff 静态检查与 Swift Release 编译通过。
- DMG 校验、挂载回读及“应用程序 → `/Applications`”快捷方式验证通过。
- App 内版本、Build 39、arm64 架构和签名完整性验证通过。
- DMG 内 App 与本次发布构建内容一致。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
