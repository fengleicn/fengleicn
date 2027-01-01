# 你好，我是 fengleicn

[English](https://github.com/fengleicn/fengleicn/blob/main/README.en.md)　·　[我写的云信](https://github.com/fengleicn/cloud-computer)　·　[Telegram Collector](https://github.com/fengleicn/telegram_collector)　·　[给我写邮件](mailto:673319230@qq.com)

我给自己的网站写了个聊天室。写着写着，想在旁边加个桌面。既然有桌面，总得能放文件吧？有了文件，又想在里面写点 C。最后，聊天室旁边真的多了一台能编译程序的电脑。

现在它藏在云信的「发现」里。想知道这个项目为什么还叫 `cloud-computer`，大致就是这么回事。

## [云信](https://cnhome.top/)

如果只看一组图，我想给你看这三张。

<p align="center">
  <img width="31%" alt="划船群里有人在统计人数，有人在问咖啡加不加奶" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/boat.png">
  <img width="31%" alt="在原来的接龙上把两个人改成三个" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/edit.png">
  <img width="31%" alt="朋友圈发了六张湖边的照片，朋友来讨原图" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/post.png">
</p>

小满在群里问周六几个人去划船。小树报了两个，临时又来一个，点开原来的接龙改一下就好。回到家，朋友圈里有人要原图，还有人惦记着那杯凉掉的咖啡。

这几个朋友是我为了试功能编出来的。比起在两个账号之间来回发「测试 123」，我更想知道下面这些事。

- **聊天刷过去好几屏，还找得到集合地点吗？** 在群里搜一个「门」字，点结果回到原话，看清到底是南门还是北门。引用、收藏也能带你回去。
- **不方便听语音时怎么办？** 长按语音，确认后转成文字。要当面说就打语音或视频电话。WebRTC 先试直连，有需要再尝试 TURN 中继。
- **没网了，刚才那张照片还能看吗？** 最近读过的消息和部分媒体会加密缓存在本机。重新联网后，通过 WebSocket 接收更新。提醒和未读角标要看设备支持，锁屏通知默认隐藏正文。

<p align="center">
  <img width="31%" alt="搜门找到三条群消息" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/find.png">
  <img width="31%" alt="定位到周六七点半北门见" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/jump.png">
  <img width="31%" alt="三秒钟语音下方显示转写结果" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/read.png">
</p>

好友名片、动态表情、文件、群公告、朋友圈可见范围、视频号、小微和股票自选都能试。还做了红包、转账和提现申请的站内账本，**没有接入银行或真实出款**。

[打开云信](https://cnhome.top/) · [怎么装到手机](https://github.com/fengleicn/cloud-computer/blob/main/docs/apps.md) · [按场景看功能截图](https://github.com/fengleicn/cloud-computer#周六去划船) · [加密和隐私](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-security.md)

## 那台能写 C 的电脑

<p align="center">
  <img width="31%" alt="发现页点云电脑" src="https://cnhome.top/showcase/yunxin-discover.png">
  <img width="31%" alt="授权后打开自己的桌面" src="https://cnhome.top/showcase/yunxin-desktop.png">
  <img width="31%" alt="访达里刚保存的两份 Markdown 文件" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/finder.png">
</p>

打开「发现 → 云电脑 → 终端」。第一次会下载 Linux 环境。等提示符出来，直接试试里面那份 `hello.c`。

```sh
gcc hello.c -o hello && ./hello
```

![照片窗口旁边的 Alpine Linux 终端，GCC 编译并运行了 C 程序](https://cnhome.top/showcase/desktop.webp)

我喜欢这张图里两个完全不搭的窗口。左边在翻相册，右边在跑 Linux。v86 和 WebAssembly 让程序在浏览器里执行，关掉页面，进程就停了。保存并同步过的主目录，下次打开还在。

每个云信账号用 OAuth 2.0 和 PKCE 打开自己的电脑。云端用 Cloudflare Workers、Durable Objects 和 SQLite 保存数据。个人备份、还原、重置只管这台电脑。**共享社区云盘**里主动发布的文件，其他登录用户也能下载。

<p align="center">
  <img width="48%" alt="桌面里的 15 款小游戏" src="https://cnhome.top/showcase/games.webp">
  <img width="48%" alt="制造执行系统里的生产工单" src="https://cnhome.top/showcase/mes.webp">
</p>

闲下来可以逛虚拟网站、开一个聊天室、玩两局五子棋。想换点费脑子的，桌面里还有一套工厂应用。接一笔订单，查库存、排生产、看设备读数，再去财务核账。CRM、ERP、MES、IoT 和财务共用演示业务记录。数据要素流通平台和可信空间负责申请、审批和查汇总数据。

[看云电脑的实际操作](https://github.com/fengleicn/cloud-computer#云电脑) · [架构图和授权过程](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [企业流程](https://github.com/fengleicn/cloud-computer/blob/main/enterprise/README.md) · [手机交互测试](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector)

另一个项目只用敲几行命令。假设两个摄影群都发过同一张图，把它们整理进归档群时，我只想让那张图出现一次。

![在两个测试群里扫到 14 条消息，其中 2 条重复，预计向归档群发送 12 条](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

我一般先用 `tgc dialogs` 查群号，配好来源和目标，再跑 `tgc preview`。看到上图的 12 条，实际上还一条都没发。确认后用 `history` 补历史，或用 `watch` 接着收新消息。

在 0.4.0 的代码里，还能先挑出七月的照片。下面这次只发了 7 张，`tgc status` 能看到每个群处理到了哪条。改天再收全部，剩下的 5 条才会发过去。

![按日期筛选照片后发送 7 张，status 列出两个来源的进度](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/progress.png)

工具用 Python、Telethon 和 SQLite 写成，支持多来源、多目标、保留说明、中断续传、限流等待和 SOCKS5。上面是离线测试输出。请只处理有权分享的内容，保护好凭据和会话文件，并遵守 [Telegram API 条款](https://core.telegram.org/api/terms)。

[命令示例和配置文件](https://github.com/fengleicn/telegram_collector#先把群选对) · [PyPI](https://pypi.org/project/telegram-collector/) · [报告问题](https://github.com/fengleicn/telegram_collector/issues)

## 关于这两个项目

自己动手做了聊天和桌面，才知道键盘弹起后最后一句话该停在哪儿，窗口关掉再打开该回哪儿，都值得反复试。非常敬佩微信团队和 Apple 的设计与工程团队在这些细节上花的心思。

云信是我个人的非营利编程学习项目，使用 OpenAI Codex 辅助开发和测试。这两个项目均独立维护，与腾讯、Apple、Telegram、OpenAI 无官方隶属或背书关系。名称和素材归各自权利人所有。

**请用单独的测试账号体验云信。** 云信与腾讯微信互不相通。服务端能解密受保护的内容，未提供端到端加密。个人备份 ZIP 没有加密，公开聊天室、社区文件和企业演示记录可能被他人访问。演示可变更、暂停或重置，请勿提交敏感资料、真实业务或交易数据。

云信自有代码适用[个人非商业学习许可](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE)，未经另行书面授权不得商用、再分发、公开搭站或对外提供服务。各项目和第三方组件的授权范围分别判断。请勿用于仿冒、误导或侵犯他人权利。学习目的和说明文字不能代替必要授权或免除法定责任。

[使用须知、免责声明及复核流程](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [第三方权利声明](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [隐私与下架联系](mailto:673319230@qq.com)

权利或隐私问题请将具体网址和必要说明发至 **673319230@qq.com**。我会核查并视情况及时下架、限制访问或替换。请勿在公开 Issue 提交私人资料。
