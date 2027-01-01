<h1 align="center">fengleicn</h1>
<p align="center"><strong>我喜欢把日常会用到的东西，从界面一路写到数据存储。</strong></p>
<p align="center">简体中文 · <a href="https://github.com/fengleicn/fengleicn/blob/main/README.en.md">English</a></p>

<p align="center">
  <a href="https://github.com/fengleicn/cloud-computer">云信与云电脑</a>　·　<a href="https://github.com/fengleicn/telegram_collector">Telegram Collector</a>　·　<a href="mailto:673319230@qq.com">联系我</a>
</p>

## 云信　·　给每个账号一台电脑

**[在线体验](https://cnhome.top/)**　·　[项目与完整功能](https://github.com/fengleicn/cloud-computer)　·　[手机安装手册](https://github.com/fengleicn/cloud-computer/blob/main/docs/apps.md)　·　[系统架构图](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md)　·　[加密与隐私](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-security.md)

最初我想做一个可以四处逛的虚拟互联网。给它写了窗口和文件系统后，我又想知道，能不能让一个人从手机聊天切到桌面，写段 C 程序，再换台设备接着改？现在，打开云信的「发现」就能试试。

<p align="center">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-inbox.png" alt="云信会话与未读消息">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-discover.png" alt="发现里的云电脑">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-desktop.png" alt="手机上打开自己的云电脑">
</p>

<p align="center"><sub>云信会话　→　发现　→　个人云电脑。截图来自隔离测试环境，使用虚构数据。</sub></p>

| 在云信里 | 我做了什么 |
| --- | --- |
| 找到朋友 | 云信号、个人头像与状态、扫码名片、好友验证、备注与星标、群聊、公告、@ 提醒和接龙。 |
| 消息与通话 | 文字、图片、语音、文件、动态表情、语音转文字、搜索、引用、转发、撤回、收藏、草稿。WebRTC 音视频优先直连，按需尝试 TURN 中继。 |
| 发现与服务 | 朋友圈、短视频、关注与评论、小微 AI、股票自选、站内账本、红包、转账及提现申请。没有外部支付或真实出款通道。 |
| 随身使用 | 手机和桌面布局、边缘返回手势、可安装 PWA、消息与来电通知、未读角标。WebSocket 同步新消息，IndexedDB 加密缓存近期记录。 |

**一台能运行 Linux 的浏览器电脑**

![云电脑的照片应用和 Linux 终端，使用 GCC 编译 C 程序](https://cnhome.top/showcase/desktop.webp)

- **试试终端。** 在「发现」或「我 → 服务」授权进入云电脑。Web Worker 中的 v86 和 WebAssembly 运行 Alpine Linux，支持 GCC、Python、Lua、SQLite。还可以在访达里看源码、整理照片、编辑文稿或做笔记。
- **换台设备继续。** OAuth 2.0 与 PKCE 建立独立桌面会话。每个账号单独保存快照，分片上传后检查版本，防止旧窗口覆盖新文件。个人备份、还原和重置只影响自己的电脑。共享社区云盘需要主动发布。
- **跟一张订单走完工厂。** 在独立的企业演示环境里体验 CRM、ERP、MES、IoT 和财务，再通过数据要素流通平台审批，进入可信空间查询获准的指标。

| 文件与邮件 | MES 生产工单 |
| :---: | :---: |
| ![文件与邮件](https://cnhome.top/showcase/files.webp) | ![MES 生产工单](https://cnhome.top/showcase/mes.webp) |
| **游戏大厅 · 15 款游戏** | **多房间聊天室** |
| ![游戏大厅](https://cnhome.top/showcase/games.webp) | ![多房间聊天室](https://cnhome.top/showcase/chat.webp) |

[从浏览器到 Cloudflare Workers、Durable Objects 与 SQLite 的实现](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [企业流程与权限](https://github.com/fengleicn/cloud-computer/blob/main/enterprise/README.md) · [移动端测试](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## Telegram Collector　·　先预览，再同步

**[GitHub](https://github.com/fengleicn/telegram_collector)**　·　[PyPI](https://pypi.org/project/telegram-collector/)　·　[命令与配置](https://github.com/fengleicn/telegram_collector/blob/master/README.md)

我把重复整理照片和视频的工作做成了一个 Python 命令行工具。用 `tgc` 列出聊天、核对来源和目标，先看预计会发多少条，再选择补齐历史或只监听新消息。Telethon 负责通信，SQLite 按账号和目标记录发送进度。

![离线示例，Telegram Collector 扫描 14 条，跳过 2 个重复项，预计发送 12 条](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

`init` 创建配置，`dialogs` 查 ID，`check` 离线检查，`preview` 预览发送量，`history` 补齐历史，`watch` 持续监听。支持多来源与多目标、媒体说明、去重、中断续传、限速等待和 SOCKS5。图中用离线测试数据运行，没有发送真实消息。请只复制获准分享的内容，保护好本地配置和会话文件，并遵守 [Telegram API 条款](https://core.telegram.org/api/terms)。

## 学习、致敬与使用边界

我由衷敬佩微信团队对沟通体验的打磨，也非常钦佩 Apple 团队让 macOS 的窗口、字体和手势自然衔接的功力。云信是我的非营利编程学习项目，使用 OpenAI Codex 辅助开发和测试。这些是独立个人项目，与腾讯、Apple、Telegram 或 OpenAI 没有官方隶属或背书关系。相关名称和素材归各权利人所有。

**请用单独的测试账号体验云信。** 云信与腾讯微信互不相通。服务端能解密受保护的内容，未提供端到端加密。个人备份 ZIP 没有加密，公开聊天室、社区文件和企业演示记录可能被他人访问。演示可变更、暂停或重置，请勿提交敏感资料、真实业务或交易数据。

云信自有代码适用[个人非商业学习许可](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE)，未经另行书面授权不得商用、再分发、公开搭站或对外提供服务。各项目和第三方组件的授权范围分别判断。请勿用于仿冒、误导或侵犯他人权利。学习目的和说明文字不能代替必要授权或免除法定责任。

[使用须知、免责声明及复核流程](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [第三方权利声明](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [隐私与下架联系](mailto:673319230@qq.com)

权利或隐私问题请将具体网址和必要说明发至 **673319230@qq.com**。我会核查并视情况及时下架、限制访问或替换。请勿在公开 Issue 提交私人资料。
