# 你好，我是 fengleicn

[English](https://github.com/fengleicn/fengleicn/blob/main/README.en.md) · [CNHOME 官网](https://cnhome.top/) · [联系我](mailto:673319230@qq.com)

我喜欢琢磨两件事。手机浏览器里能不能跑一台会记住文件的电脑？几个群里的照片，能不能只整理一次，断了也能接着来？这是我在维护的两个项目。

| 项目 | 试一试 | 技术 |
| --- | --- | --- |
| [云信](https://github.com/fengleicn/yunxin) | [打开应用](https://wechat.cnhome.top/) · [宁波本地生活](https://wechat.cnhome.top/#local) · [云电脑](https://wechat.cnhome.top/#desktop) | PWA、WebRTC、Cloudflare Workers、SQLite、WebAssembly |
| [Telegram Collector](https://github.com/fengleicn/telegram_collector) | [安装说明](https://github.com/fengleicn/telegram_collector#安装和配置) · [PyPI](https://pypi.org/project/telegram-collector/) | Python、asyncio、Telethon、SQLite |

## [云信](https://wechat.cnhome.top/)

假如周六想约朋友去宁波走走，在群里发张照片，接龙看看谁有空。消息太多就按日期找，点一下回到原文。不方便听语音时，长按可以转文字。还可以打语音和视频电话、发朋友圈、看视频号。手机上能[装到主屏幕](https://github.com/fengleicn/yunxin/blob/main/docs/apps.md)。

<p align="center">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/boat.png" alt="群里发照片和接龙">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/read.png" alt="转写一条语音消息">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/post.png" alt="朋友圈的照片和评论">
</p>

**[本地生活](https://wechat.cnhome.top/#local)**　想避开熟悉的景点，可以在「小众去处」里找龙宫村，看看沿溪的石头房子。宁波十个区县市共收录 3,285 条地点记录，275 处有实拍。可以手选地标出发，查步行、骑行或驾车路线，打开前台语音导航。古道记录只覆盖部分路段，出发前请核实路况。

<p align="center">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/local-village.png" alt="龙宫村的实景与介绍">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/local-trails.png" alt="古道和步道筛选">
  <img width="31%" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/local-route.png" alt="天一广场到天一阁的路线">
</p>

**[云电脑](https://wechat.cnhome.top/#desktop)**　这是云信里我最想请你动手试试的地方。打开「终端」，输入 `gcc hello.c -o hello && ./hello`。编译器在你自己的浏览器里运行。用访达整理文件、打开照片、编辑文稿和切换窗口，桌面和文件会跟着云信账号同步。

[![云电脑上的照片、源文件和终端](https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/homepage/compact/cnhome/desktop.webp)](https://wechat.cnhome.top/#desktop)

> 云信是非营利学习演示，和微信账号互不相通。请用独立密码和虚构资料。服务端能解密，管理员可查阅和导出聊天。个人桌面 ZIP 未加密，社区云盘文件对其他云电脑用户可见。演示数据可能重置，请勿用于真实交易或存放隐私资料。

[项目源码](https://github.com/fengleicn/yunxin) · [系统架构](https://github.com/fengleicn/yunxin/blob/main/docs/architecture.md) · [隐私与安全](https://github.com/fengleicn/yunxin/blob/main/docs/yunxin-security.md) · [地点和照片署名](https://github.com/fengleicn/yunxin/blob/main/THIRD_PARTY_NOTICES.md#本地生活的地点数据)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector)

用自己的 Telegram 账号，把几个群里有权分享的照片、视频和说明文字整理到归档群。`tgc preview` 先算会发多少条，`history` 补历史，`watch` 跟进新消息。可以按日期或类型筛选，每个目标分别去重。

![离线示例中，扫描 14 条，去重后预计发送 12 条](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

图中是离线示例。两个来源共 14 条，去掉 2 条重复，预计发送 12 条。预览阶段不会发送消息。请保管好会话文件，确认所有目标都有权接收这些内容。

[命令和配置](https://github.com/fengleicn/telegram_collector) · [安装包](https://pypi.org/project/telegram-collector/) · [Telegram API 条款](https://core.telegram.org/api/terms)

## 谢谢这些产品背后的团队

我很佩服 **Apple** 把访达的预览做得那么顺手，敲一下空格就能看完文件，又很容易回到原处。我也喜欢**腾讯微信**里那条可以点回原文的引用，隔了几百条消息也能接着聊。到了陌生街区，**大众点评**把照片、店铺和地图放在一起，帮人想清楚下一顿吃什么。自己写过这些交互，才更懂得做好每一个小动作要花多少心思。

## 许可与联系

两个项目由我独立维护，开发中使用 OpenAI Codex 辅助编程和测试。与 Apple、腾讯微信、美团及大众点评、Telegram、OpenAI 无官方隶属、联合运营或背书关系。各品牌、软件、数据和素材的权利归相应权利人。

云信自有代码限[个人非商业学习](https://github.com/fengleicn/yunxin/blob/main/LICENSE)，商用、再分发、公开部署或对外服务须另获书面许可。[第三方内容](https://github.com/fengleicn/yunxin/blob/main/THIRD_PARTY_NOTICES.md)适用各自条款。云信的许可不适用于 Telegram Collector。致敬、非营利和注明来源不能代替授权。

如涉及版权、商标、隐私或其他权益，请把链接、权利依据与联系方式发到 [673319230@qq.com](mailto:673319230@qq.com)。我会核查，必要时及时下架或替换。[权利通知与复核流程](https://github.com/fengleicn/yunxin/blob/main/LEGAL.md) · 请勿公开敏感资料。
