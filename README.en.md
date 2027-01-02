# Hi, I'm fengleicn

[简体中文](https://github.com/fengleicn/fengleicn/blob/main/README.md) · [Yunxin](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md) · [Telegram Collector](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md) · [Email me](mailto:673319230@qq.com)

I made a messenger with a computer inside it. Here's what browsing photos and compiling `hello.c` look like in the same browser tab.

[![Photos and a Linux terminal running GCC in Cloud Computer](https://cnhome.top/showcase/desktop.webp)](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md#cloud-computer)

To try it, [open Yunxin](https://cnhome.top/) with a separate test account. Choose **Discover → Cloud Computer** (发现 → 云电脑), approve sign-in and open Terminal (终端). When Linux is ready, tap Run (运行) to see `Hello, CNHOME!`. Change the greeting under Source (源码), run it again and open Finder (访达) to see your edit on disk.

I also wrote [Telegram Collector](#telegram-collector) to organize photos and videos I have permission to archive. When the same photo turns up in two chats, I want just one copy in the archive.

## [Yunxin](https://cnhome.top/)

Yunxin started as a chat room on my website. I built a desktop around it, then put the desktop inside a messenger. That's how the repo got its name, [`cloud-computer`](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md).

<p align="center">
  <img width="31%" alt="Friends talk about a boat reservation and who takes milk in their coffee" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/boat.png">
  <img width="31%" alt="Changing the headcount from two to three" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/edit.png">
  <img width="31%" alt="Six photos from the lake and a request for the original" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/post.png">
</p>

Xiaoman is booking a boat for Saturday. Xiaoshu signed up for two, but now a third person wants to come. One quick edit and the list is up to date. By the time the pictures go up, someone's asking for the original of photo three. Someone else is still thinking about their cold coffee.

I made up these friends to test the app. Sending “test 123” back and forth between two accounts wasn't going to tell me much about the things I wanted to know.

- **Can I still find the meeting place after a hundred more messages?** Search for “gate” in the group, tap a result and read enough of the original conversation to work out whether it's north or south. Quotes and saved messages link back, too.
- **What if I can't play a voice note out loud?** Hold the bubble and confirm to transcribe it. When it's easier to talk, start a voice or video call. WebRTC tries a direct connection first and can fall back to a TURN relay.
- **Will that photo still open if I lose reception?** A local encrypted cache holds recent messages and some previously viewed media. WebSocket updates resume online. Push alerts and badges depend on the device. Notification text stays hidden by default.

<p align="center">
  <img width="31%" alt="Three matches for gate" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/find.png">
  <img width="31%" alt="Jump to the message confirming 7:30 at the north gate" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/jump.png">
  <img width="31%" alt="The transcript under a short voice note" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/read.png">
</p>

You can also exchange contact cards, stickers and files, post a group announcement, pick an audience for a photo album or browse short videos. There's a writing assistant called Xiaowei, a stock watchlist and a ledger for gifts, transfers and withdrawal requests. **No banks or cash payouts are connected.**

[Open the app in Chinese](https://cnhome.top/) · [Install on a phone](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md#install-on-a-phone) · [See the rest of the tour](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md#six-friends-one-boat-reservation) · [Storage and privacy](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-security.md)

## The computer that runs C

<p align="center">
  <img width="31%" alt="The desktop entry in Discover" src="https://cnhome.top/showcase/yunxin-discover.png">
  <img width="31%" alt="Opening a personal desktop" src="https://cnhome.top/showcase/yunxin-desktop.png">
  <img width="31%" alt="Two Markdown files saved in the Documents folder" src="https://raw.githubusercontent.com/fengleicn/cloud-computer/main/docs/tour/finder.png">
</p>

Terminal downloads about 55 MiB on first use. If you prefer the command line, compile the sample yourself.

```sh
gcc hello.c -o hello && ./hello
```

I wanted the computer to remember my edits without keeping a server running for every account. So I run Alpine Linux in the browser using [v86 and WebAssembly](https://github.com/fengleicn/cloud-computer/blob/main/desktop/tools/vm.js). Closing the tab stops the processes. The [synced home directory](https://github.com/fengleicn/cloud-computer/blob/main/desktop/tools/home.js) is there when you come back.

Each Yunxin account opens its own desktop via OAuth 2.0 with PKCE. Cloudflare Workers, Durable Objects and SQLite handle the server side. Personal ZIP backups, restores and resets apply to one desktop. Files you publish to the **community drive** are available to every signed-in desktop user.

<p align="center">
  <img width="48%" alt="Fifteen games in the library" src="https://cnhome.top/showcase/games.webp">
  <img width="48%" alt="Friends making plans in the desktop chat room" src="https://cnhome.top/showcase/chat.webp">
</p>

You can wander around fictional websites, open a chat room or play Gomoku. You can also write a document, take a photo or go back to Finder to organize what you just saved.

[Desktop walkthrough](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md#cloud-computer) · [Architecture and sign-in](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [Files and backups](https://github.com/fengleicn/cloud-computer/blob/main/desktop/README.md) · [Mobile interaction tests](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md)

Here’s a run of `tgc preview` against two sample photography chats. Fourteen posts, two duplicates, twelve ready for the archive. The preview leaves the destination untouched.

![Two sample chats, 14 posts, two duplicates and 12 possible deliveries](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

I use `tgc dialogs` to find the chat IDs, configure the sources and destination, then run `tgc preview`. Once the list looks right, I use `tgc history` to catch up or `tgc watch` to follow new posts.

This time I started with just the photos from July. That sends seven, and `tgc status` tells me how far each chat got. If I decide I want the rest later, only five are left to send.

![Seven July photos sent, followed by progress for each source chat](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/progress.png)

I built this with Python, Telethon and SQLite. It keeps captions, supports multiple sources and destinations, resumes interrupted runs, respects rate limits and works with SOCKS5. The example uses offline test data. Only copy material you have permission to share. Keep credentials and session files private and follow the [Telegram API terms](https://core.telegram.org/api/terms).

[Commands and sample configuration](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md#pick-the-right-chats) · [PyPI](https://pypi.org/project/telegram-collector/) · [Report an issue](https://github.com/fengleicn/telegram_collector/issues)

## A note on both projects

Building a messenger made me care where the last line of a conversation sits as the keyboard comes up. Building a desktop made me care where a window reappears when I open it again. I have a great deal of respect for the teams at WeChat and Apple who spend their time on details like these.

Yunxin is a non-commercial personal programming project. I use OpenAI Codex to help with development and testing. Both projects are independent, with no official affiliation with or endorsement from Tencent, Apple, Telegram or OpenAI. Names and assets belong to their respective rights holders.

**Use a separate test account for Yunxin.** It does not connect to WeChat. Protected content can be decrypted by the server. There is no end-to-end encryption. Personal ZIP backups are unencrypted. Public rooms and community files may be visible to others. The demo can change, pause or reset. Keep private data, real business records and financial transactions out of it.

Yunxin's original code is covered by the [Personal Study License](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE). Commercial use, redistribution, public hosting and offering services to others require separate written permission. Check each project's terms and third-party licenses individually. Avoid impersonation, misleading use and infringement. Educational intent and notices cannot replace required permissions or waive statutory obligations.

[Terms, disclaimers and review process](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [Third-party notices](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [Privacy and takedowns](mailto:673319230@qq.com)

For privacy or rights concerns, send the URL and relevant details privately to **673319230@qq.com**. I will review the report and promptly remove, restrict or replace material as warranted. Keep private data out of public issues.
