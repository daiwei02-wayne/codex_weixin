<div align="center">
  <img src="./docs/images/app-icon.png" width="128" alt="Codex通知助手图标">
  <h1>Codex通知助手</h1>
  <p><strong>离开电脑，也不错过 Codex 进度。</strong></p>
  <p>原生 macOS 菜单栏助手：把 Codex 每轮任务的开始、完成、异常中断与额度变化发送到微信。</p>
  <p>
    <a href="https://github.com/daiwei02-wayne/codex_weixin/releases/latest"><img src="https://img.shields.io/github/v/release/daiwei02-wayne/codex_weixin?style=flat-square&label=release&color=2f9d68" alt="最新版本"></a>
    <img src="https://img.shields.io/badge/macOS-13%2B-111111?style=flat-square&logo=apple" alt="macOS 13 或更高版本">
    <img src="https://img.shields.io/badge/Apple%20Silicon-arm64-f2a93b?style=flat-square" alt="Apple Silicon arm64">
    <a href="https://github.com/daiwei02-wayne/codex_weixin/releases"><img src="https://img.shields.io/github/downloads/daiwei02-wayne/codex_weixin/total?style=flat-square&label=downloads&color=2f9d68" alt="累计下载"></a>
  </p>
  <p>
    <a href="https://github.com/daiwei02-wayne/codex_weixin/releases/latest"><strong>下载最新版本</strong></a>
    ·
    <a href="./CHANGELOG.md">查看版本记录</a>
  </p>
</div>

![Codex通知助手“关于”页面](./docs/images/about-overview.jpg)

> [!NOTE]
> 本仓库仅用于发布安装包、产品介绍和版本记录，不公开产品源码。

> [!TIP]
> v1.0 起，产品显示名称为“Codex通知助手”。旧版“任务通知助手”的微信绑定、本地设置和历史数据仍会保留。

## 为什么做这个工具

Codex 执行稍长的任务时，人往往需要反复切回电脑确认进度。Codex通知助手把这些状态变成微信提醒：绑定一次，之后安静地在 Mac 后台工作。任务开始、完成、意外停止或额度发生变化时，你都能及时知道。

| ↗ 任务进度到微信 | ◷ 用量与耗时统计 | ⌂ 数据留在本机 |
| --- | --- | --- |
| Codex 开始、完成或意外停止时自动提醒，不必反复回到电脑查看。 | 汇总每次任务的 Token 消耗和耗时，让今天与近 7 天的使用情况一眼可见。 | 设置、任务记录和统计数据保存在这台 Mac，默认不依赖额外的平台服务。 |

## 主要功能

- **微信任务提醒**：自动发送任务开始、完成和异常中断通知。
- **额度变化提醒**：通知可用重置次数新增或使用、额度窗口自动重置以及官方临时恢复额度。
- **原生 macOS 界面**：设置、使用统计、关于与开发者模式统一在原生窗口中管理，菜单栏随时可查看状态。
- **扫码完成连接**：使用微信扫码绑定，并可发送测试通知确认配置。
- **提醒方式可控**：任务通知、系统通知以及不同通知时机均可独立开关。
- **通知文案可定制**：内置多种通知风格，也可以继续修改具体文案。
- **Codex 状态概览**：在菜单栏查看连接状态、任务耗时和 Codex 用量。
- **微信收发状态**：在设置中查看接收和推送状态、待发送数量、最近成功时间和下次重试时间。开启“微信异常提醒”后，同一次故障持续两分钟，Mac 会提醒一次。
- **断线恢复**：断网或 Mac 唤醒后，助手从上次接收的位置继续。微信暂时拒绝推送时，仍有效的通知会自动重试。
- **本机优先**：应用服务、SQLite 数据库、发送队列与运行日志都在 Mac 本机运行。

## 安装与第一次通知

1. 前往 [Releases](https://github.com/daiwei02-wayne/codex_weixin/releases/latest) 下载最新的 `.dmg` 安装包。
2. 打开 DMG，将“Codex通知助手”拖入 Finder 的“应用程序”文件夹。
3. 按照下方说明完成 macOS 的首次打开授权，应用启动后会驻留在菜单栏。
4. 点击“连接微信”，扫码并按页面提示完成绑定。
5. 点击“开启 Codex 通知”，按提示允许助手接收任务开始和完成事件。若提示重新打开 Codex，请先保存当前工作。
6. 点击“发送测试通知”；微信收到测试消息后即设置完成。

### macOS 未签名应用授权

> [!IMPORTANT]
> 当前版本尚未使用 Apple Developer ID 签名和公证。第一次启动时，macOS 可能显示“无法验证开发者”或“Apple 无法检查其是否包含恶意软件”。请先确认安装包来自本仓库，再继续授权。

1. 确认应用已经从 DMG 拖入“应用程序”，不要直接在 DMG 中运行。
2. 在“应用程序”中找到“Codex通知助手”，按住 **Control** 点击应用图标，选择“打开”。
3. 在再次出现的提示框中点击“打开”。通常每个版本只需要确认一次。
4. 如果提示框没有“打开”按钮，请前往 **系统设置 → 隐私与安全性**，向下找到 Codex通知助手的拦截提示，点击“仍要打开”，再使用登录密码或 Touch ID 确认。
5. 应用成功启动并出现在菜单栏后，继续完成微信连接和 Codex 通知配置。

### 从 v1.0.4 升级：微信已连接，但卡在“允许 Codex 通知”

这是旧版助手识别新版 Codex 的兼容性问题。退出**通知助手**，将新版拖到“应用程序”并替换，再打开即可。已有有效授权会自动识别，不必清缓存、删除历史记录或重新扫码。如果提示“未找到 Codex 命令行程序”，请确认已安装 Codex 桌面应用，再点击“重新检查 Codex”。

### 从 v0.x 升级

v1.0 的 App 名称改为“Codex通知助手”。先退出旧版“任务通知助手”，再拖入并打开新版。既有数据仍保存在原来的本机目录；确认新版能够显示微信连接和历史数据后，可以移除“应用程序”中的旧 App，避免两个实例同时运行。

请只从本仓库的 Releases 页面下载安装包。每个版本的发布页都提供 SHA-256，可用于核对下载文件。

## 数据与隐私

- 不要求平台注册，不使用产品自建的远端账号、云数据库或远端业务 API。
- 默认不发送提示词、代码、文件内容、完整路径或 Codex 最终回答。
- 微信是发送通知所必需的外部通道；配置、凭证、任务状态和发送记录由本机应用管理。
- 通知服务发生故障时不会阻塞 Codex，待发送消息会留在本机队列中等待恢复。

## 系统要求

| 项目 | 要求 |
| --- | --- |
| Mac | Apple Silicon（M1 或更新机型） |
| macOS | macOS 13 Ventura 或更高版本 |
| Codex | 已安装并可正常使用 |
| 网络与微信 | 用于连接微信和发送通知 |

## 联系与支持

使用中遇到问题，或者有希望增加的功能，欢迎联系开发者。反馈时附上 macOS 版本、Codex 版本和问题截图，可以更快定位。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/images/developer-wechat.png" width="240" alt="添加开发者微信的二维码"><br>
      <strong>问题反馈，扫码加微信</strong><br>
      <sub>邮箱：<a href="mailto:494974325@qq.com">494974325@qq.com</a> · QQ：494974325</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/sponsor-alipay.jpg" width="240" alt="支付宝赞助开发者一杯瑞幸咖啡二维码"><br>
      <strong>支持持续开发</strong><br>
      <sub>如果这个工具帮到了你，欢迎赞助开发者一杯瑞幸咖啡（9.9 元）。</sub>
    </td>
  </tr>
</table>

## 版本记录

- [v1.0.5 · 修复“允许 Codex 通知”初始化卡住](./RELEASE_NOTES_v1.0.5.md)
- [v1.0.4 · 微信断线恢复与收发状态](./RELEASE_NOTES_v1.0.4.md)
- [v1.0.2：原生 macOS 界面大版本升级](./RELEASE_NOTES_v1.0.2.md)
- [v0.3.2：Codex 额度与重置变化微信通知](./RELEASE_NOTES_v0.3.2.md)
- [v0.3.1：Codex 账号与套餐后台缓存刷新](./RELEASE_NOTES_v0.3.1.md)
- [v0.3.0：微信主动通知发送链路独立化](./RELEASE_NOTES_v0.3.0.md)
- [v0.2.9：DMG 拖拽安装入口修复](./RELEASE_NOTES_v0.2.9.md)
- [v0.2.8：OpenClaw 协议恢复与任务计数修复](./RELEASE_NOTES_v0.2.8.md)
- [v0.2.7：Hermes 协议参数与重试收敛](./RELEASE_NOTES_v0.2.7.md)
- [v0.2.6：Hermes 微信状态机重构](./RELEASE_NOTES_v0.2.6.md)
- [v0.2.5：微信通道与队列可靠性修复](./RELEASE_NOTES_v0.2.5.md)
- [v0.2.4：用量概览界面优化](./RELEASE_NOTES_v0.2.4.md)
- [v0.2.3：套餐识别与自动更新](./RELEASE_NOTES_v0.2.3.md)
- [v0.2.2：微信通道稳定性更新](./RELEASE_NOTES_v0.2.2.md)
- [v0.2.1：首个公开版本](./RELEASE_NOTES_v0.2.1.md)
- [完整更新记录](./CHANGELOG.md)
