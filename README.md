## CNHOME 云上桌面

> 一台运行在浏览器里的电脑，拥有自己的文件系统、Linux 内核、编译器和工业管理系统。

我用原生 JavaScript 构建了一套 macOS 风格的云端桌面环境。在同一张桌面上，你可以用 GCC 编译 C 程序，也可以从一张发运单追溯到产品使用的原料批次。

**[在线体验](https://cnhome.top/)** · [Linux 终端](https://cnhome.top/#terminal) · [MES 系统](https://cnhome.top/#mes)

演示账号及密码均为 `admin`。

![CNHOME 云上桌面](https://cnhome.top/showcase/desktop.webp)

### 核心技术

`JavaScript` `WebAssembly` `Linux` `v86` `Cloudflare Workers` `Durable Objects` `SQLite` `IndexedDB` `WebSocket` `PWA`

### 技术亮点

- **浏览器虚拟化** — 基于 WebAssembly 和 v86 模拟 x86 计算机，在 Web Worker 中运行 Alpine Linux，内置 GCC、Python、Lua 和 SQLite，支持本地代码编译与执行。

- **桌面系统架构** — 自主实现多窗口管理、应用生命周期、窗口调度、Dock、全局搜索及移动端触控交互。

- **持久化文件系统** — 基于 IndexedDB 实现本地文件管理，打通 Linux 开发环境与桌面文件系统，支持 ZIP 整机备份与恢复。

- **工业数字化应用** — 集成 CRM、ERP、MES、IoT 和财务系统，实现跨系统业务协同、岗位权限控制、生产批次追溯及财务自动记账。

- **Serverless 架构** — 基于 Cloudflare Workers、Durable Objects 与 SQLite 构建服务端，支持实时通信、云盘存储及企业业务数据管理。

- **PWA 与即时通讯** — 支持应用安装、离线缓存、WebSocket 实时消息、图片、语音、Web Push 推送及未读消息角标。

### 应用展示

| 文件系统与邮件 | MES 制造执行系统 |
| :---: | :---: |
| ![文件系统](https://cnhome.top/showcase/files.webp) | ![MES](https://cnhome.top/showcase/mes.webp) |

| 游戏大厅 | 即时通讯 |
| :---: | :---: |
| ![游戏大厅](https://cnhome.top/showcase/games.webp) | ![聊天室](https://cnhome.top/showcase/chat.webp) |

### 项目理念

这个项目最初源于一个简单的想法。

**浏览器究竟能在多大程度上成为一台真正的电脑？**

从模拟 2006 年的虚拟互联网，到桌面操作系统、Linux 虚拟化，再到工业数字化应用，CNHOME 是我对 Web 技术边界的一次持续探索。

---

🌐 [cnhome.top](https://cnhome.top/)

*当前为公开演示环境，工单与聊天截图使用虚构数据。*
