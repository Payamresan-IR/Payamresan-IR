<p align="center"><img src="assets/banner.png" alt="Payamresan" width="100%"></p>

<p align="center">
<a href="https://arshiahub.ir/payamresan"><img src="https://img.shields.io/badge/Live_Demo-arshiahub.ir-2F8CFF?style=for-the-badge" alt="Live demo"></a>
<img src="https://img.shields.io/badge/Status-Beta-6D4AFF?style=for-the-badge" alt="Beta">
<img src="https://img.shields.io/badge/PWA-Installable-22C5F0?style=for-the-badge" alt="PWA">
</p>

<p align="center"><b>English</b> · <a href="README.fa.md">فارسی</a></p>

## About

**Payamresan** is a Persian, right-to-left web messenger with private chats, groups, channels, calls, bots and built-in shops. It runs in the browser, installs as an app (PWA) and is built with PHP, MySQL and vanilla JavaScript.

> **Beta:** the project is under active development. Some features may change or contain bugs.

## Features

### 💬 Messaging
- Text, photos, videos, files, voice and video messages, stickers and GIFs
- Reply, edit, delete, forward (many messages to many chats), pin and star
- Reactions, polls, scheduled messages and threads
- Formatting: bold, italic, strikethrough, spoiler, code, quotes and automatic links
- Read receipts, typing indicator, online status and link previews
- Unsent text is kept when the connection or session drops

### 👥 Groups and channels
- Admin roles, custom admin titles and ownership transfer
- Invite links, join requests and public directory
- Slow mode, member restrictions and bans
- Channel usernames and view counts

### 📞 Calls
- One-to-one voice and video calls (WebRTC)
- Group calls with LiveKit *(optional, requires a VPS)*

### 🔐 Privacy and security
- End-to-end encrypted secret chats *(one-to-one, text only)*
- Two-step verification, app lock PIN and active session management
- Last-seen and privacy controls, blocking and reporting
- SMS one-time codes for sign-up and password recovery

### 🎨 Personalization
- Light and dark themes with multiple accent colors
- Chat folders, archive, mute and saved messages
- Profile photos, profile music and "now playing"
- Live location sharing

### 🧩 Platform
- Built-in shops: products, orders, card-to-card and online payment
- Bot API, admin panel and referral system
- Push notifications
- Optional WebSocket gateway for instant delivery (Node.js), with polling as fallback
- Android wrapper configuration (TWA)

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP, MySQL / MariaDB |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Real-time | Smart polling, WebSocket *(optional)* |
| Calls | WebRTC, LiveKit |
| App | PWA, Android TWA |

## Roadmap

- [ ] Test group calls on real mobile networks and iOS
- [ ] Build and test the Android app
- [ ] Fix beta feedback and release a stable version

## Contact

The full project is available for **handover and sale**. Try the [live demo](https://arshiahub.ir/payamresan) or visit [arshiahub.ir](https://arshiahub.ir).

**Developer:** Arshia Rahnama
