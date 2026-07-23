# 任务通知助手 v0.2.3

本次更新完善 Codex 套餐识别、微信主动查询和软件更新体验，让用量信息更准确，也更容易获得后续版本。

## 新增功能

- 新增 GitHub Releases 版本检查。发现高于当前版本的正式版时，App 会显示升级入口并打开对应发布页。
- 支持在微信中主动询问 Codex 当前任务状态。
- 根据当前没有任务、一个任务或多个任务，返回对应的状态回复。
- 支持在通知设置中编辑三类微信主动询问回复模板。

## 显示改进

- `prolite` 套餐统一显示为 `PRO 5X`。
- `pro` 套餐统一显示为 `PRO 20X`。
- `plus` 套餐统一显示为 `PLUS`。
- Swift 菜单栏 App 与本地服务使用同一套映射，不会再把同一套餐显示成不同名称。

Codex 当前没有提供可靠的本机套餐到期日或取消日期接口，因此本版本不会抓取网页账单数据，也不会展示未经验证的信息。

## 升级说明

1. 下载并打开新版 DMG。
2. 将“任务通知助手”拖入“应用程序”，选择替换旧版本。
3. 重新打开任务通知助手。

原有微信绑定、通知设置和历史数据会继续保存在 `~/Library/Application Support/CodexWeixin`，正常升级不需要重新绑定微信。

## 下载与兼容性

- 安装包：`Task-Notifier-0.2.3-arm64-unsigned.dmg`
- App 版本：`0.2.3 (Build 33)`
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
1395c0816d09e490d2f4b76964a6049436ca2c98670eefa03a30c9d684c78cd7  Task-Notifier-0.2.3-arm64-unsigned.dmg
```

## 发布验证

- 55 项自动化测试全部通过。
- Swift Release 编译通过。
- DMG 校验、App 内版本、arm64 架构与签名完整性验证通过。
- 实机套餐识别、微信绑定、收发通道、模板设置和健康状态检查通过。

完整版本记录见 [CHANGELOG.md](https://github.com/daiwei02-wayne/codex_weixin/blob/main/CHANGELOG.md)。
