<div align="center">

<img src="assets/logo.png" width="112" alt="Getter logo" />

# Getter

**A fast, free download manager for Android — with a built-in torrent client, ad-blocking browser and video downloader.**

No ads · No tracking · No paywalls

[![Latest release](https://img.shields.io/github/v/release/Boostryx/getter-releases?style=flat-square&label=latest&color=7C83FD)](https://github.com/Boostryx/getter-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Boostryx/getter-releases/total?style=flat-square&color=2D87FF)](https://github.com/Boostryx/getter-releases/releases)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#install)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/Boostryx/getter/blob/main/LICENSE)

<br />

<a href="https://github.com/Boostryx/getter-releases/releases/latest"><img src="https://img.shields.io/badge/Download_APK-7C83FD?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" height="40" /></a>&nbsp;
<a href="https://github.com/Boostryx/getter"><img src="https://img.shields.io/badge/Source_Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Source Code" height="40" /></a>&nbsp;
<a href="https://boostryx.gumroad.com/l/getter"><img src="https://img.shields.io/badge/Support_Getter-FF90E8?style=for-the-badge&logo=gumroad&logoColor=black" alt="Support Getter" height="40" /></a>

<br />

[Screenshots](#screenshots) · [Features](#features) · [Install](#install) · [Verify](#verify-your-download) · [Report a bug](#report-a-bug) · [Credits](#credits)

</div>

---

## Screenshots

<div align="center">

| Downloads |
| :---: |
| <img src="screenshots/downloads.jpg" width="460" alt="Downloads list with live progress" /> |

| Torrents |
| :---: |
| <img src="screenshots/torrents.jpg" width="460" alt="Torrents downloading and seeding" /> |

| Live Download Map |
| :---: |
| <img src="screenshots/details.jpg" width="460" alt="Per-connection download map" /> |

| Ad & Popup Shield |
| :---: |
| <img src="screenshots/browser.jpg" width="460" alt="Ad and popup shield in the built-in browser" /> |

| Settings |
| :---: |
| <img src="screenshots/settings.jpg" width="460" alt="Settings screen" /> |

</div>

---

## Features

### ⚡ Fast downloads
- Splits each file into up to **32 connections** for much faster speeds
- Pause and resume anytime, even after closing the app
- **Stream videos in VLC while they download**, without waiting for 100%
- Download queue, batch import, overnight scheduler and per-download speed limits

### 🧲 Torrents & magnet links
- Built-in BitTorrent client with DHT, PEX and encryption
- **Stream torrent videos as they download**, with sequential mode
- Stop seeding automatically at a set ratio or on mobile data

### 🌐 Browser & video downloader
- Built-in browser that **blocks ads, popups and invisible click traps**
- Detects videos on the page and grabs them in up to 1080p, powered by `yt-dlp` and `FFmpeg`
- Incognito tabs and bookmarks

### 🛡️ Private & safe
- **Zero ads, zero analytics, zero tracking.** Every feature is free for everyone
- Scans downloaded files and warns about risky ones
- Private DNS (Cloudflare, Google, AdGuard, Quad9), plus HTTP and SOCKS5 proxies
- Wi-Fi-only mode and daily mobile data caps

### 🎨 Made to look good
- Material 3 design with 13 dark, light and pure-black AMOLED themes, or your own custom colour
- Choice of fonts, and layouts for phones and tablets
- **Nerd Mode** for live connection stats, latency, CDN and raw HTTP headers

---

## Install

1. Download **`Getter-vX.Y.Z-universal.apk`** from the **[latest release](https://github.com/Boostryx/getter-releases/releases/latest)**.
2. Open the file. If Android asks, allow **Install unknown apps** for your browser or file manager.
3. Tap **Install**.

> [!NOTE]
> Getter isn't on Google Play, so Play Protect may say the developer is *unrecognized*. Make sure the APK came from this page, then tap **More details → Install anyway**.

**Requirements:** Android 8.0 or newer. One APK works on all phones and tablets (`arm64-v8a`, `armeabi-v7a`, `x86_64`).

**Updating:** Getter checks this page for new versions and offers them in the app (**Settings → About & App Updates**). Updates install over the old version and keep your downloads and settings.

**Recommended:** [VLC for Android](https://play.google.com/store/apps/details?id=org.videolan.vlc) for streaming videos while they download.

---

## Verify your download

Every release lists the APK's **SHA-256** in its notes. To check your copy:

```powershell
# Windows
certutil -hashfile Getter-v1.2.1-universal.apk SHA256
```

```bash
# macOS / Linux
sha256sum Getter-v1.2.1-universal.apk
```

All official releases are signed with the same key. Its certificate SHA-256 is:

```
b54c2520283b1e205c5637656ff322e58364caa2151fd9294c9275d74fa012ee
```

---

## Report a bug

Found a bug, stall or layout glitch? **[Open an issue](https://github.com/Boostryx/getter-releases/issues/new)** and include:

1. Your **phone model** and **Android version**
2. Your **Getter version** (shown in **Settings → About & App Updates**)
3. **Steps to reproduce**, plus screenshots if you can

Feature ideas are welcome too.

---

## About

Getter is built and maintained by a **solo 17-year-old developer**. It took two months to reach `v1.0.0` and gets better with every release.

AI tools helped write code faster, but the planning, architecture, core engine logic, testing, debugging and UI/UX design are my own work.

If Getter saves you time, **[supporting it on Gumroad](https://boostryx.gumroad.com/l/getter)** helps keep it free and improving. 💜

---

## Credits

Getter is built on these open-source projects:

| Project | Used for | License |
| --- | --- | --- |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) & [youtubedl-android](https://github.com/yausername/youtubedl-android) | Video extraction | Unlicense / GPL-3.0 |
| [FFmpeg](https://ffmpeg.org/) | Merging audio and video | LGPL / GPL |
| [libtorrent4j](https://github.com/aldenml/libtorrent4j) | Torrent engine | MIT |
| Jetpack Compose, Room & WebKit | UI, storage and browser | Apache-2.0 |
| Kotlin Coroutines & JNA | Concurrency and native bridge | Apache-2.0 |

Getter is free software under the **[GPL-3.0](https://github.com/Boostryx/getter/blob/main/LICENSE)** license. The full source code is at **[Boostryx/getter](https://github.com/Boostryx/getter)**.

<div align="center">
<sub>Screenshots show public-domain films (Sintel, Big Buck Bunny, Tears of Steel) and open-source software downloads.</sub>
</div>
