## CNHOME · 云信与个人云电脑

我想弄清楚一件事。只用浏览器，能不能做出一台随账号走的电脑？

我从一个虚拟互联网做起，逐步写出了窗口管理、文件系统、即时通讯和能运行 GCC 的 Linux 终端。现在，打开云信的「发现」或「服务」，就能进入自己的云电脑。

**[体验云信](https://wechat.cnhome.top/)** · [打开云电脑](https://cnhome.top/) · [查看源码](https://github.com/fengleicn/cloud-computer) · [系统架构与时序图](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md)

![浏览器里的 Linux 终端与照片应用](https://cnhome.top/showcase/desktop.webp)

### 我最喜欢的三个实现

- **在浏览器里编译 C。** WebAssembly 和 v86 在 Web Worker 中运行 Alpine Linux。终端写下的源码可以直接在桌面的文件管理器里查看。
- **换设备接着做。** 云信通过 OAuth 2.0 与 PKCE 授权登录。每个账号独立保存桌面快照，分片上传和版本检查防止旧窗口覆盖新文件。主动放进共享社区云盘的文件才会对其他桌面用户开放。
- **用一张订单串起工厂。** 在独立的企业演示环境中，从 CRM、ERP 到 MES、IoT 和财务，试着沿工单追踪原料批次和账务记录。

| 文件与邮件 | MES 工单 |
| :---: | :---: |
| ![文件与邮件](https://cnhome.top/showcase/files.webp) | ![生产工单](https://cnhome.top/showcase/mes.webp) |
| **游戏大厅** | **公共聊天室** |
| ![游戏大厅](https://cnhome.top/showcase/games.webp) | ![公共聊天室](https://cnhome.top/showcase/chat.webp) |

### 关于这个项目

出于对微信和 Apple 工程团队的由衷敬意，我把日常使用中那些自然的手势、窗口和消息交互当作编程学习的课题。CNHOME 是我的非营利个人学习项目，使用 OpenAI Codex 辅助开发和测试，与腾讯、Apple、OpenAI 无官方隶属或背书关系。

云信使用独立测试账号，与腾讯微信不互通。请勿使用真实服务的密码或上传隐私资料。服务端可以解密受保护内容，演示数据可能被重置，未接入真实支付。图中数据均为虚构。

**[自有代码限个人非商业学习](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE)**，未经另行许可请勿商用、再分发或对外搭站。请尊重第三方权利，勿用于仿冒或侵权。详见[使用须知与免责声明](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md)和[第三方声明](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md)。

权利通知与下架请求请联系 [673319230@qq.com](mailto:673319230@qq.com)。我会核查并在需要时及时处理。
