# 你好，我是 fengleicn

[English](https://github.com/fengleicn/fengleicn/blob/main/README.en.md) · [CNHOME 官网](https://cnhome.top/) · [联系我](mailto:673319230@qq.com)

我维护两个项目。[云信](https://wechat.cnhome.top/)可以聊天、找宁波周边的去处，还能打开一台个人云电脑。[Telegram Collector](https://github.com/fengleicn/telegram_collector) 用来把多个聊天里的照片和视频整理到一起。

## [云信](https://wechat.cnhome.top/)

用浏览器打开就能聊，也可以[装到手机上](https://github.com/fengleicn/yunxin/blob/main/docs/apps.md)。支持私聊、群聊、语音和视频通话。群里可以发起接龙，搜到一条消息后点一下就能回到原文。发朋友圈时可以选谁能看。

<p align="center">
  <img width="31%" alt="群聊里的照片和接龙" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/boat.png">
  <img width="31%" alt="朋友圈里的组图和评论" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/post.png">
  <img width="31%" alt="本地生活首页" src="https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/local-start.png">
</p>

**[本地生活](https://wechat.cnhome.top/#local)** 收录宁波十个区县市约 3,000 条地点记录。按区县或地标找餐馆、咖啡馆和公园，也可以翻看实景照片，逛逛「野山古道」。点「去这里」看步行、骑行或驾车路线。手动选地标可以跳过定位。

**[个人云电脑](https://wechat.cnhome.top/#desktop)** 可以一边聊天，一边整理文件、写文稿。打开「终端」，等浏览器里的 Alpine Linux 启动后，输入 `gcc hello.c -o hello && ./hello` 就能编译并运行示例程序。

[![个人云电脑里的云信窗口，显示照片和语音转写](https://raw.githubusercontent.com/fengleicn/yunxin/main/docs/tour/inside.png)](https://wechat.cnhome.top/#desktop)

云信是我的非商业学习项目，和微信互不相通。**请用独立的测试账号和密码，别上传敏感资料。** 服务端能解密消息，未提供端到端加密。备份 ZIP 未加密，公开聊天室和社区云盘的内容可被他人看到。演示数据可能重置，请勿用于真实交易。

[云信源码](https://github.com/fengleicn/yunxin) · [安全与隐私](https://github.com/fengleicn/yunxin/blob/main/docs/yunxin-security.md) · [使用须知](https://github.com/fengleicn/yunxin/blob/main/LEGAL.md)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector)

`tgc` 是一个 Python 命令行工具。用自己的 Telegram 账号复制照片、视频和说明文字，可以按日期和类型筛选，补历史消息或持续收新消息。

![离线示例中，tgc preview 扫描 14 条消息，跳过 2 条重复，预计发送 12 条](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

上图是离线示例。两个来源有 2 条媒体重复，归档群预计收到 12 条。`tgc preview` 只预览，不发送。请只同步有权分享给所有目标的内容，保管好账号凭据和会话文件。

[安装与使用](https://github.com/fengleicn/telegram_collector) · [PyPI](https://pypi.org/project/telegram-collector/) · [Telegram API 条款](https://core.telegram.org/api/terms)

## 许可与联系

云信自有代码仅供[个人非商业学习](https://github.com/fengleicn/yunxin/blob/main/LICENSE)。商用、再分发、公开部署或对外提供服务需另获书面授权。[第三方组件与素材](https://github.com/fengleicn/yunxin/blob/main/THIRD_PARTY_NOTICES.md)适用各自条款。

两个项目均由我独立维护，与腾讯、Apple、Telegram、OpenAI 无官方隶属或背书关系。涉及隐私或权利问题，请将网址和必要说明发到 [673319230@qq.com](mailto:673319230@qq.com)，请勿在公开 Issue 提交个人资料。
