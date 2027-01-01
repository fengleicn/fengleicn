<h1 align="center">fengleicn</h1>
<p align="center"><strong>I build tools I use, from the first screen down to the storage layer.</strong></p>
<p align="center"><a href="https://github.com/fengleicn/fengleicn/blob/main/README.md">简体中文</a> · English</p>

<p align="center">
  <a href="https://github.com/fengleicn/cloud-computer/blob/main/README.en.md">Yunxin and Cloud Computer</a> · <a href="https://github.com/fengleicn/telegram_collector/blob/master/README.en.md">Telegram Collector</a> · <a href="mailto:673319230@qq.com">Contact</a>
</p>

## Yunxin · A computer for every account

**[Try Yunxin](https://cnhome.top/)** · [Full feature guide](https://github.com/fengleicn/cloud-computer/blob/main/README.en.md) · [Mobile installation](https://github.com/fengleicn/cloud-computer/blob/main/docs/apps.md) · [Architecture](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [Privacy](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-security.md)

I started with a virtual internet to explore. Once it had windows and a file system, I wondered whether I could step out of a conversation on my phone, write a C program and pick it up on another device. Today you can try that in Yunxin's Discover tab.

<p align="center">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-inbox.png" alt="Conversation list with unread messages">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-discover.png" alt="Cloud Computer in Discover">
  <img width="31%" src="https://cnhome.top/showcase/yunxin-desktop.png" alt="Personal files and apps on mobile">
</p>

<p align="center"><sub>Conversations → Discover → Personal desktop. Captured in isolated tests with fictional data.</sub></p>

| In the messenger | What I built |
| --- | --- |
| People | Yunxin IDs, avatars and status, QR contact cards, friend approvals, notes, starred contacts, groups, announcements, mentions and sign-up lists. |
| Messages and calls | Text, photos, voice, files, animated stickers, transcription, search, quotes, forwarding, recall, favorites and drafts. WebRTC voice and video prefer a direct connection with optional TURN fallback. |
| Discover and Services | Moments, short videos, follows, comments, Xiaowei AI, stock watchlists, a ledger, gift envelopes, transfers and withdrawal requests. There is no external payment or payout channel. |
| On the go | Phone and desktop layouts, swipe-back navigation, an installable PWA, message and call alerts and unread badges. WebSockets deliver updates and IndexedDB caches recent conversations with encryption. |

**A desktop that runs Linux in the browser**

![Photos and a Linux terminal compiling C with GCC](https://cnhome.top/showcase/desktop.webp)

- **Try the terminal.** Open Cloud Computer in Discover or Me → Services. v86 and WebAssembly run Alpine Linux in a Web Worker with GCC, Python, Lua and SQLite. Browse source files, organize photos, edit documents or take notes.
- **Switch devices.** OAuth 2.0 and PKCE establish a separate desktop session. Each account has its own snapshot. The server checks revisions before committing uploaded chunks so stale windows cannot overwrite new work. Personal backups, restores and resets affect one desktop. Publishing to the community drive takes a separate action.
- **Follow an order through a factory.** The independent enterprise sandbox connects CRM, ERP, MES, IoT and finance. Request access through the data exchange and query approved metrics in a trusted workspace.

| Files and mail | MES work orders |
| :---: | :---: |
| ![Files and mail](https://cnhome.top/showcase/files.webp) | ![MES work orders](https://cnhome.top/showcase/mes.webp) |
| **Game library · 15 games** | **Room chat** |
| ![Game library](https://cnhome.top/showcase/games.webp) | ![Room chat](https://cnhome.top/showcase/chat.webp) |

[Cloudflare Workers, Durable Objects and SQLite](https://github.com/fengleicn/cloud-computer/blob/main/docs/architecture.md) · [Enterprise workflows and role checks](https://github.com/fengleicn/cloud-computer/blob/main/enterprise/README.md) · [Mobile test cases](https://github.com/fengleicn/cloud-computer/blob/main/docs/yunxin-ui.md)

## Telegram Collector · Preview before syncing

**[GitHub](https://github.com/fengleicn/telegram_collector)** · [PyPI](https://pypi.org/project/telegram-collector/) · [Commands and configuration](https://github.com/fengleicn/telegram_collector/blob/master/README.en.md)

I built `tgc` to take the repetition out of organizing photos and videos across Telegram chats. List chats, verify destinations and preview delivery counts before choosing a history backfill or a watch session. Telethon handles messaging. SQLite records progress by account and destination.

![Telegram Collector scans 14 messages, skips 2 duplicates and plans 12 deliveries](https://raw.githubusercontent.com/fengleicn/telegram_collector/master/docs/preview.png)

```sh
python -m pip install --upgrade telegram-collector
tgc --help
```

Use `init` to create a configuration, `dialogs` to find IDs, `check` to validate settings offline and `preview` to estimate deliveries. Run `history` to catch up or `watch` to follow new posts. The tool supports multiple sources and destinations, captions, deduplication, resumable progress, rate-limit handling and SOCKS5. The illustrated run used offline fixtures and sent no messages. Copy only authorized material, protect local credentials and session files, and follow the [Telegram API terms](https://core.telegram.org/api/terms).

## Acknowledgments and responsible use

I have deep respect for the WeChat team's attention to communication and Apple's work on the interplay of windows, typography and gestures in macOS. Yunxin is a non-commercial personal learning project developed and tested with assistance from OpenAI Codex. My projects are independent and have no official affiliation with or endorsement from Tencent, Apple, Telegram or OpenAI. Names and assets belong to their respective rights holders.

**Use a separate test account for Yunxin.** It does not connect to WeChat. Protected content can be decrypted by the server. There is no end-to-end encryption. Personal ZIP backups are unencrypted. Public rooms, community files and enterprise demo records may be visible to others. The demo can change, pause or reset. Keep private data, real business records and financial transactions out of it.

Yunxin's original code is covered by the [Personal Study License](https://github.com/fengleicn/cloud-computer/blob/main/LICENSE). Commercial use, redistribution, public hosting and offering services to others require separate written permission. Check each project's terms and third-party licenses individually. Avoid impersonation, misleading use and infringement. Educational intent and notices cannot replace required permissions or waive statutory obligations.

[Terms, disclaimers and review process](https://github.com/fengleicn/cloud-computer/blob/main/LEGAL.md) · [Third-party notices](https://github.com/fengleicn/cloud-computer/blob/main/THIRD_PARTY_NOTICES.md) · [Privacy and takedowns](mailto:673319230@qq.com)

For privacy or rights concerns, send the URL and relevant details privately to **673319230@qq.com**. I will review the report and promptly remove, restrict or replace material as warranted. Keep private data out of public issues.
