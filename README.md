# Getter — Fast, Clean Android Download Manager & Streamer

**Getter** is a free, ad-free Android download manager built with Material 3. It combines a multi-threaded HTTP file accelerator, an ad-blocking browser with HD video extraction (`yt-dlp` + `FFmpeg`), a native BitTorrent & magnet engine (`libtorrent4j`), and **live playback in VLC while downloading**.

---

## Download

- **[Download Latest APK](https://github.com/Boostryx/getter-releases/releases/latest)**
- **Source Code:** [Boostryx/getter](https://github.com/Boostryx/getter) (GPL-3.0)
- **Requires:** Android 8.0+ (API 26+) · Universal APK (`arm64-v8a`, `armeabi-v7a`, `x86_64`)
- **Recommended Player for Live Streaming:** [VLC for Android](https://play.google.com/store/apps/details?id=org.videolan.vlc)

> **First-Time Install Note:** Because Getter is distributed independently outside Google Play, allow **"Install unknown apps"** when prompted. If Android Play Protect shows an *"unrecognized developer"* warning, tap **More details → Install anyway** after verifying the release comes from this official repository.

---

## Screenshots

| Downloads & Progress | Multi-Thread File Probe | Live Segment Telemetry |
| :---: | :---: | :---: |
| <img src="screenshots/downloads.jpg" width="240" alt="Downloads Tab" /> | <img src="screenshots/preflight.jpg" width="240" alt="Pre-Flight Probe" /> | <img src="screenshots/details.jpg" width="240" alt="Download Details" /> |

| Built-In Browser | Ad & Popup Shield | Quick Settings |
| :---: | :---: | :---: |
| <img src="screenshots/browser.jpg" width="240" alt="Built-in Browser" /> | <img src="screenshots/adshield.jpg" width="240" alt="Ad & Popup Shield" /> | <img src="screenshots/settings.jpg" width="240" alt="Settings" /> |

---

## Key Features

### Multi-Threaded Download Engine
- **Up to 32 Parallel Connections** with dynamic work-stealing, throttled-CDN slicing, and automatic slow-socket recovery
- **Live Streaming While Downloading:** Tap **Stream Now** on active or paused direct videos, YouTube/split HD downloads, and HLS streams to watch in VLC immediately via a local loopback bridge without waiting for 100%
- **Full Queue Control:** Instant byte-accurate Pause/Resume, Batch Import, Overnight Scheduler, Per-Task Speed Limits, and Smart Duplicate Detection

### Ad-Blocking Browser & HD Media Grabber
- **Built-In Browser** with `Ad & Popup Shield`, transparent overlay/trap blocking, Incognito tabs, Bookmarks, and automatic stream sniffing
- **HD Video & Audio Extraction** powered by `yt-dlp` (with automatic Nightly/Stable self-updates) and bundled `FFmpeg` (zero separate plugin downloads needed)

### Native BitTorrent & Magnet Client
- **libtorrent4j Engine** with DHT, PEX, LSD, encryption modes, tracker auto-injection, and per-torrent speed limits
- **Sequential Live Streaming in VLC** with strict head + EOF index prioritization and pre-launch buffering so playback starts cleanly without waiting for the full file
- **Smart Seeding & Data Guards:** Auto-stop seeding at 1.0 ratio or mobile data, plus Wi-Fi-only and daily cellular caps

### Privacy, Safety & Customization
- **100% Free & Private:** Zero ads, zero analytics, zero telemetry
- **Power Tools:** DNS-over-HTTPS (DoH), HTTP/SOCKS5 proxy support, Native File Safety Scanner, and **Nerd Mode** (live chunk bars, latency, CDN, and raw HTTP headers)
- **Material 3 + OLED Themes & Custom Fonts**

---

## About the Developer

Getter is built and maintained from scratch by a **solo 17-year-old developer**, taking 2 months to reach `v1.0.0` and continuing to improve with each release.  
AI tools were used to help write code faster, but **the main hard work—planning, architecture, core engine logic, testing, edge-case debugging, and UI/UX design—was all done by me**.

---

## Feedback & Bug Reports

Core workflows have been extensively tested, though Android OEMs and websites vary widely—if you spot a bug, stall, or UI glitch, please open an issue in the **[Issues](https://github.com/Boostryx/getter-releases/issues)** tab with:
1. Your **device model** and **Android version**
2. Your **Getter version** (e.g. `v1.2.0`)
3. **Steps to reproduce** (or screenshots)

---

## Support Development

Every feature in Getter is **100% unlocked by default** for everyone—no supporter keys, paywalls, or locked perks.  
If Getter saves you time, donating helps me maintain the app and keep improving it:
- **[Support Getter on Gumroad](https://boostryx.gumroad.com/l/getter)**

---

## Open-Source Credits

Getter is powered by these open-source projects:
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp) & [youtubedl-android](https://github.com/yausername/youtubedl-android)** — Media extraction (`Unlicense` / `GPL-3.0`)
- **[FFmpeg](https://ffmpeg.org/)** — Live & post-download audio/video muxing (`LGPL` / `GPL`)
- **[libtorrent4j](https://github.com/aldenml/libtorrent4j)** — BitTorrent & magnet engine (`MIT`)
- **Jetpack Compose, Room & WebKit** — Android UI, local storage & browser (`Apache-2.0`)
- **Kotlin Coroutines & JNA** — Concurrency & native bridge (`Apache-2.0`)
