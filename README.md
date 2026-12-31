# AIvio

[![Download APK](https://img.shields.io/badge/Download_APK-Latest_Release-C9A962?style=for-the-badge&logo=android&logoColor=C9A962&labelColor=14161F)](https://github.com/kardanadm/aivio/releases/latest)
[![Release](https://img.shields.io/github/v/release/kardanadm/aivio?include_prereleases&style=for-the-badge&label=Release&color=C9A962&labelColor=14161F)](https://github.com/kardanadm/aivio/releases)
[![Platform](https://img.shields.io/badge/Android-8.0%2B-C9A962?style=for-the-badge&labelColor=14161F)](#platforms--editions)

AIvio is a cross-platform media library, discovery, and streaming client designed for **Android (Mobile & Tablet)**, **Android TV**, and an upcoming **Windows** desktop edition. It unifies self-hosted NAS archives, local/USB storage, remote Transmission management, and Stremio-compatible add-ons inside a single native interface.

> **Clean BYO Architecture:** AIvio ships with no pre-installed content sources, streaming add-ons, or bundled API keys. Connect your own local/USB storage, self-hosted NAS / Transmission server, Stremio-compatible add-ons, or AI provider key.

## Platforms & Editions

| Platform | Interface | Architecture | Status |
| :--- | :--- | :--- | :--- |
| **Android Mobile & Tablet** | Touch & responsive split-pane UI | `arm64-v8a` (Android 8.0+) | Release Candidate (`v1.0.0-rc2`) |
| **Android TV** | Dedicated D-Pad & 10-foot UI | `arm64-v8a`, `armeabi-v7a` | Release Candidate (`v1.0.0-rc2`) |
| **Windows** | Desktop client | `x64` | Planned |

---

## Screenshots

### Mobile & Tablet
| Discover | Title Details & Sources |
| :---: | :---: |
| ![Discover](docs/screenshots/mobile/discover.jpg) | ![Title Details & Sources](docs/screenshots/mobile/detail.jpg) |

| Cinema Library | Transfers & File Inspector |
| :---: | :---: |
| ![Cinema Library](docs/screenshots/mobile/library.jpg) | ![Transfers & File Inspector](docs/screenshots/mobile/transfers.jpg) |

| AI Cinema Guide | Settings & Release Radar |
| :---: | :---: |
| ![AI Cinema Guide](docs/screenshots/mobile/ai_guide.jpg) | ![Settings & Release Radar](docs/screenshots/mobile/settings.jpg) |
---

## Key Features

### Playback Engine
- **Hardware Video + Custom FFmpeg Audio:** Built on AndroidX Media3 (ExoPlayer) with hardware-accelerated 4K, HDR10, and Dolby Vision video decoding, paired with a self-built FFmpeg audio decoder (`AC-3`, `E-AC-3`, `TrueHD`, `DTS`, `DTS-HD`, `FLAC`, `Opus`).
- **Dual Simultaneous Subtitles:** Displays primary and secondary subtitle tracks concurrently across embedded MKV tracks, sidecar files, and online sources, with live timing offset and typography controls.
- **Playback Continuity:** Supports MKV chapter markers and IntroDB for recap/intro skipping, automatic next-episode queuing, and per-episode resume tracking.
- **External Player Handoff:** Optional launch into external players (Kodi, VLC, Nova, or system chooser) alongside the built-in player.

### Cinema Library & Storage
- **Unified Media Showcase:** Organizes movies and multi-season series across NAS (HTTP/WebDAV), Transmission, and local/USB storage (SAF).
- **Direct Container Probing:** Reads real MKV and MP4 headers over HTTP Byte-Range without downloading the full file—reporting resolution, codec, Dolby Vision profile (`P5` vs hybrid `P8 + HDR10`), grouped audio tracks, and embedded/external subtitles.
- **In-Progress Playback & Prioritization:** Supports `.part` / incomplete-directory inspection, sequential episode prioritization (`E01 -> E02 -> ...`), and season-level watch tracking.

### Discovery, Sources & Release Radar
- **Multi-Source Discovery:** Browse catalogs from Cinemeta, Prowlarr, and custom Stremio-compatible add-ons with structured filtering (year range, IMDb rating, runtime, genre).
- **Universal Source Filtering:** Filter streams by resolution (`4K`, `1080p`, `720p`), dynamic range (`HDR / DV`), audio format (`Atmos / DTS`), language, file size cap, and provider, with five sorting modes.
- **Instant P2P Streaming:** Optional embedded BitTorrent streaming engine with automatic season-pack episode selection and hot episode switching.
- **Watchlist Release Radar:** Monitors watchlisted titles against a user-defined quality target (`1080p+`, `HDR / DV`, `4K`, `4K + HDR`, `BluRay / BDRip`, `REMUX`), displaying poster badges and optional periodic background notifications once a qualifying release is detected.

### AI Dossier & World Reviews
- **Spoiler-Aware Dossiers:** Generates structured production, cast, and reception overviews locked spoiler-free until a title is marked as watched.
- **World Reviews:** Aggregates press and community reviews with optional in-app reading and batch translation.
- **Bring Your Own AI:** Supports Gemini, OpenRouter, Groq, OpenAI, DeepSeek, and self-hosted Ollama / OpenAI-compatible endpoints, plus a zero-API Bridge Mode.

### Transfers & Localization
- **Dedicated Transfers Deck:** Remote Transmission RPC management (status filters, magnet/`.torrent` handling, file selection, verification, Turtle Mode, dual LAN/VPN routing) and local device downloads.
- **Multilingual UI:** Native interface and synchronized output in **English**, **Turkish**, and **Russian** (`EN / TR / RU`).

---

## The Story Behind AIvio

I am not a professional software developer or part of a team—just someone who has been tinkering with digital media since the early MP3 and DivX days. When AI coding tools became capable enough to turn ideas into working software, it felt like the genie was out of the bottle, so I started building the exact media app I had always wished for.

My usual movie night meant juggling four separate places: reading reviews (sometimes for hours before picking a film), grabbing a link, pasting it into a remote Transmission app, waiting for it to land, and switching to a separate player—all while trying to make dual subtitles work because my wife and I speak different native languages. There may already be more mature apps that solve some of this, and existing media tools are great at what they do, but I wanted my entire routine under one roof built around my own taste and habits.

**Project Status:** AIvio is completely free, with no ads, tracking, or paid tiers (any `+` or `vip` badge visible in early screenshots is just from my personal test build). The source code is currently private—I may open-source it down the road, or keep it as a personal freeware project.

---

## Installation

1. Open the [Releases](../../releases) page and download the package matching your device:
   - **Android Mobile / Tablet:** `AIvio-v*-public.apk` (`arm64-v8a`)
   - **Android TV:** `AIvio-TV-v*-public.apk` (`arm64-v8a` / `armeabi-v7a`)
   - **Windows:** *(Coming in a future release)*
2. Install the package on your device (allow installation from unknown sources on Android if prompted).
3. *(Optional)* Open **Settings** to configure:
   - **Server / Storage:** Add a Transmission RPC + HTTP media server and/or grant access to a local/USB media folder.
   - **Add-ons:** Add Stremio-compatible stream/catalog add-ons or connect a Prowlarr instance.
   - **AI & Language:** Select the interface language and configure an optional AI provider API key.
   - **Release Radar:** Choose a target release quality tier and optional background check schedule.

---

## Feedback & Bug Reports

Report playback, container probing, or device-specific issues via [Issues](../../issues). Please include your device model, OS version, and edition (`Mobile`, `Android TV`, or `Windows`).

---

## Disclaimer

AIvio is a personal media library interface, playback client, and remote Transmission controller. It **does not** host, store, index, or distribute any copyrighted media files. Users are solely responsible for the servers, add-ons, and content they connect to the application.
