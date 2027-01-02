# 你好，我是 fengleicn

[English](https://github.com/fengleicn/fengleicn/blob/main/README.en.md)　·　[我写的云信](https://github.com/fengleicn/cloud-computer)　·　[Telegram Collector](https://github.com/fengleicn/telegram_collector)　·　[给我写邮件](mailto:673319230@qq.com)

我写了个聊天应用，里面有台能编译 C 的电脑。下面是我在同一个浏览器窗口里翻照片、跑 `hello.c` 的样子。

[![云电脑里的照片和终端并排打开，GCC 正在编译运行 hello.c](https://cnhome.top/showcase/desktop.webp)](https://github.com/fengleicn/cloud-computer#云电脑)

想自己试试？[打开云信](https://cnhome.top/)，用单独的测试账号进入「发现 → 云电脑」，允许登录后打开「终端」。等 Linux 启动，点一下「运行」，就能看到 `Hello, CNHOME!`。改掉「源码」里的问候语，再跑一次，点「访达」还能找到刚改过的文件。

我还写了一个 [Telegram Collector](#telegram-collector)，用来整理自己有权归档的照片和视频。两个群都发过同一张图，收进归档群时我只想留一份。

## [云信](https://cnhome.top/)

云信最早是我网站上的一个聊天室。我给它加了桌面，后来又把桌面放进了聊天应用。仓库名 [`cloud-computer`](https://github.com/fengleicn/cloud-computer) 就这么留了下来。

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

终端第一次启动时会下载约 55 MiB 的 Linux 环境。习惯用命令行的话，可以自己编译示例程序。

```sh
gcc hello.c -o hello && ./hello
```

我想让电脑记住改过的代码，又不想为每个账号一直开着一台服务器。于是我用 [v86 和 WebAssembly](https://github.com/fengleicn/cloud-computer/blob/main/desktop/tools/vm.js) 在浏览器里跑 Alpine Linux。关掉页面，进程就停了。下次打开时，[已经同步的主目录](https://github.com/fengleicn/cloud-computer/blob/main/desktop/tools/home.js)还在。

每个云信账号用 OAuth 2.0 和 PKCE 打开自己的电脑。云端用 Cloudflare Workers、Durable Objects 和 SQLite 保存数据。个人备份、还原、重置只管这台电脑。**共享社区云盘**里主动发布的文件，其他登录用户也能下载。

<p align="center">
  <img width="48%" alt="桌面里的 15 款小游戏" src="https://cnhome.top/showcase/games.webp">
  <img width="48%" alt="聊天室里约好一起看流星雨" src="https://cnhome.top/showcase/chat.webp">
</p>

闲下来可以逛虚拟网站、开一个聊天室、玩两局五子棋。也能在文本编辑里写文稿、用相机拍照、回到访达整理刚才保存的文件。

[看云电脑的实际操作](https://github.com/fengleicn/cloud-computer#云电脑) · [架构图和授权过程](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [文件和备份](https://github.com/fengleicn/cloud-computer/blob/main/desktop/README.md) · [手机交互测试](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector)

下面是用测试数据跑 `tgc preview` 的结果。两个摄影群一共 14 条消息，里面有两条重复。预览列出了准备发往归档群的 12 条，这一步不会发送消息。

![在两个测试群里扫到 14 条消息，其中 2 条重复，预计向归档群发送 12 条](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

先用 `tgc dialogs` 查群号，配好来源和目标，再跑 `tgc preview`。确认后用 `tgc history` 补历史，或用 `tgc watch` 接着收新消息。

我先挑出七月的照片。下面这次只发了 7 张，`tgc status` 能看到每个群处理到了哪条。改天再收全部，剩下的 5 条才会发过去。

![按日期筛选照片后发送 7 张，status 列出两个来源的进度](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/progress.png)

工具用 Python、Telethon 和 SQLite 写成，支持多来源、多目标、保留说明、中断续传、限流等待和 SOCKS5。上面是离线测试输出。请只处理有权分享的内容，保护好凭据和会话文件，并遵守 [Telegram API 条款](https://core.telegram.org/api/terms)。

[命令示例和配置文件](https://github.com/fengleicn/telegram_collector#先把群选对) · [PyPI](https://pypi.org/project/telegram-collector/) · [报告问题](https://github.com/fengleicn/telegram_collector/issues)

## 关于这两个项目

自己动手做了聊天和桌面，才知道键盘弹起后最后一句话该停在哪儿，窗口关掉再打开该回哪儿，都值得反复试。非常敬佩微信团队和 Apple 的设计与工程团队在这些细节上花的心思。

云信是我个人的非营利编程学习项目，使用 OpenAI Codex 辅助开发和测试。这两个项目均独立维护，与腾讯、Apple、Telegram、OpenAI 无官方隶属或背书关系。名称和素材归各自权利人所有。

**请用单独的测试账号体验云信。** 云信与腾讯微信互不相通。服务端能解密受保护的内容，未提供端到端加密。个人备份 ZIP 没有加密，公开聊天室和社区文件可能被他人访问。演示可变更、暂停或重置，请勿提交敏感资料、真实业务或交易数据。

云信自有代码适用[个人非商业学习许可](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE)，未经另行书面授权不得商用、再分发、公开搭站或对外提供服务。各项目和第三方组件的授权范围分别判断。请勿用于仿冒、误导或侵犯他人权利。学习目的和说明文字不能代替必要授权或免除法定责任。

[使用须知、免责声明及复核流程](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [第三方权利声明](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [隐私与下架联系](mailto:673319230@qq.com)

权利或隐私问题请将具体网址和必要说明发至 **673319230@qq.com**。我会核查并视情况及时下架、限制访问或替换。请勿在公开 Issue 提交私人资料。
