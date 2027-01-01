# Hi, I'm fengleicn

[简体中文](https://github.com/fengleicn/fengleicn/blob/main/README.md) · [Yunxin](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md) · [Telegram Collector](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md) · [Email me](mailto:673319230@qq.com)

I put a chat room on my website. Then I wanted a desktop next to it. A desktop needs somewhere to put files, and once I could save a file, I wanted to write a little C. That's how the chat room ended up with a computer that can compile programs.

These days the computer is tucked away in the Discover tab of a messenger. The repo is still called `cloud-computer`.

## [Yunxin](https://cnhome.top/)

If I could show you just three screenshots, I'd pick these.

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

Go to **Discover → Cloud Computer → Terminal** (发现 → 云电脑 → 终端). Wait for Linux to download the first time, then try the copy of `hello.c` that's already there.

```sh
gcc hello.c -o hello && ./hello
```

![The photo library behind an Alpine Linux terminal compiling and running a small C program](https://cnhome.top/showcase/desktop.webp)

I like the odd pairing of windows in that picture. There's a photo album on the left and a Linux shell on the right. v86 and WebAssembly run the guest in the browser. Closing the tab stops your processes. The home directory survives once it's saved and synced.

Each Yunxin account opens its own desktop via OAuth 2.0 with PKCE. Cloudflare Workers, Durable Objects and SQLite handle the server side. Personal ZIP backups, restores and resets apply to one desktop. Files you publish to the **community drive** are available to every signed-in desktop user.

<p align="center">
  <img width="48%" alt="Fifteen games in the library" src="https://cnhome.top/showcase/games.webp">
  <img width="48%" alt="Production orders on the factory desktop" src="https://cnhome.top/showcase/mes.webp">
</p>

You can wander around fictional websites, open a chat room or play Gomoku. There's also a small factory in here. Take an order, check stock, schedule a run, read equipment data and reconcile a payment. CRM, ERP, MES, IoT and finance share a demo dataset. The data marketplace handles access requests and approvals, and the trusted workspace lets you query approved totals.

[Desktop walkthrough](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md#cloud-computer) · [Architecture and sign-in](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [Factory workflows](https://github.com/fengleicn/cloud-computer/blob/main/enterprise/README.md) · [Mobile interaction tests](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## [Telegram Collector](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md)

My other project fits in a terminal. Say two photography chats have a shot in common. I want both chats to feed one archive, where that shot should appear once.

![Two sample chats, 14 posts, two duplicates and 12 possible deliveries](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

I use `tgc dialogs` to find the chat IDs, configure the sources and destination, then run `tgc preview`. The 12 in the screenshot is a prediction. Nothing has been sent yet. Use `history` to catch up or `watch` to follow new posts.

In the 0.4.0 code I can start with just the photos from July. That sends seven, and `tgc status` tells me how far each chat got. If I decide I want the rest later, only five are left to send.

![Seven July photos sent, followed by progress for each source chat](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/progress.png)

I built this with Python, Telethon and SQLite. It keeps captions, supports multiple sources and destinations, resumes interrupted runs, respects rate limits and works with SOCKS5. The example uses offline test data. Only copy material you have permission to share. Keep credentials and session files private and follow the [Telegram API terms](https://core.telegram.org/api/terms).

[Commands and sample configuration](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md#pick-the-right-chats) · [PyPI](https://pypi.org/project/telegram-collector/) · [Report an issue](https://github.com/fengleicn/telegram_collector/issues)

## A note on both projects

Building a messenger made me care where the last line of a conversation sits as the keyboard comes up. Building a desktop made me care where a window reappears when I open it again. I have a great deal of respect for the teams at WeChat and Apple who spend their time on details like these.

Yunxin is a non-commercial personal programming project. I use OpenAI Codex to help with development and testing. Both projects are independent, with no official affiliation with or endorsement from Tencent, Apple, Telegram or OpenAI. Names and assets belong to their respective rights holders.

**Use a separate test account for Yunxin.** It does not connect to WeChat. Protected content can be decrypted by the server. There is no end-to-end encryption. Personal ZIP backups are unencrypted. Public rooms, community files and enterprise demo records may be visible to others. The demo can change, pause or reset. Keep private data, real business records and financial transactions out of it.

Yunxin's original code is covered by the [Personal Study License](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE). Commercial use, redistribution, public hosting and offering services to others require separate written permission. Check each project's terms and third-party licenses individually. Avoid impersonation, misleading use and infringement. Educational intent and notices cannot replace required permissions or waive statutory obligations.

[Terms, disclaimers and review process](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [Third-party notices](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [Privacy and takedowns](mailto:673319230@qq.com)

For privacy or rights concerns, send the URL and relevant details privately to **673319230@qq.com**. I will review the report and promptly remove, restrict or replace material as warranted. Keep private data out of public issues.
