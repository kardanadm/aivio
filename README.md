# AIVIO

[![Download APK](https://img.shields.io/badge/Download_APK-Latest_Release-C9A86A?style=for-the-badge&logo=android&logoColor=C9A86A&labelColor=1A1B20)](https://github.com/kardanadm/aivio/releases/latest)
[![Latest Version](https://img.shields.io/github/v/release/kardanadm/aivio?include_prereleases&style=for-the-badge&color=C9A86A&labelColor=1A1B20)](https://github.com/kardanadm/aivio/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kardanadm/aivio/total?style=for-the-badge&color=C9A86A&labelColor=1A1B20)](https://github.com/kardanadm/aivio/releases)

**Personal Cinema Companion, Embedded P2P Player & Transmission Deck for Android (Tablets & Phones).**

> **Public Beta (v0.9.0-beta5) — Clean BYO Architecture:** AIvio ships with **no pre-installed content sources, streaming addons, or bundled API keys**. Connect your own Stremio-compatible addons, self-hosted Transmission server, or AI provider key.

## What's New in v0.9.0-beta5

- **Embedded RAM P2P Engine:** Direct 4K HDR10 / HDR10+ playback with a pure in-RAM sliding buffer (`64 / 128 / 256 MB`) and zero disk wear.
- **Smart Stream Mode:** Detects device hardware codecs (HEVC, AV1, HDR10+, DV) and prioritizes clean, compatible releases automatically.
- **AI Release X-Ray:** Inspect release quality, encoding groups, and hardware compatibility right on source cards — works with your own API key or keyless **Bridge Mode**.
- **3-Layer Subtitle Engine:** Embedded, folder, and online subtitles rendered cleanly in the bottom black bar with live **Size, Color, Backdrop, Position, and Sync** controls.
- **One-Link Setup (`aivio://setup`):** Export and apply language, mode, buffer size, and addon setups across devices in one tap.


---

## Screenshots

| Discover & Live Radar | Cinema Library & Real Media Info |
| :---: | :---: |
| ![Discover](screenshots/discover.jpg) | ![Library](screenshots/library.jpg) |

| AI Cinema Dossier & World Reviews | Transfers & Settings |
| :---: | :---: |
| ![Dossier](screenshots/dossier.jpg) | ![Transfers](screenshots/transfers.jpg) |

---

## Key Features

### Cinema Library
* **Automatic Movies & Series Separation:** Automatically categorizes downloaded and in-progress items into Movies and Series with season/episode badges (`S02`, `S03E04`).
* **16:9 Widescreen Showcase:** Displays backdrop artwork, IMDb rating, runtime, genres, and stylized technical spec badges (`4K UHD`, `DV P8`, `DV P5`, `HDR10+`, `ATMOS`, `5.1`, `HEVC`).
* **Real MKV & MP4 Header Inspection:** Reads actual container headers over HTTP Byte-Range without downloading the full file — detects true resolution, video codec, Dolby Vision profile (`P5` vs hybrid `P8 + HDR10+`), all audio tracks, and both embedded (`SRT`, `TTXT`, `ASS`, `PGS`) and external subtitle files.
* **In-Progress Probing & Playback:** Supports Transmission's `incomplete-dir` and `.part` partial files, allowing media inspection and playback before an entire season pack finishes.
* **Sequential Episode Prioritization:** One-tap **Prioritize Ep 1 First** and per-episode priority controls to finish episodes in natural viewing order (`E01 → E02 → ...`).
* **Clean Docked Player Bar:** Set your default player (`Kodi`, `VLC`, `Nova`, `Plex`, `Jellyfin`, or system chooser) and launch directly with a single **Watch** button.

### Discover & Live Radar
* **Multi-Source Discovery:** Browse **New & Trending**, **Torrent Radar**, **Popular**, and **Top Rated** across Cinemeta, live high-seed feeds, Prowlarr, and custom Stremio catalog add-ons.
* **Serverless Ready:** Works out of the box even without a Transmission server — browse catalogs, read dossiers & reviews, play direct HTTP/Debrid Stremio streams, or open magnets in a local client.

### AI Cinema Dossier, World Reviews & Guide
* **Spoiler-Aware AI Dossier:** Generates structured, magazine-style dossiers (Release Info, Plot Overview, Cast & Crew, Critic & Audience Reception) locked spoiler-free by default until you mark a title as **Watched**.
* **World Reviews & In-App Reader:** Aggregates press reviews and forum discussions (Reddit, IMDb, Letterboxd, Rotten Tomatoes, custom sites) with batch AI translation and full-article in-app reading + translation.
* **Bring Your Own AI (or Free Bridge Mode):** Supports **Gemini**, **OpenRouter**, **Groq**, **OpenAI**, **DeepSeek**, and self-hosted **Ollama / OpenAI-compatible** endpoints — plus a zero-API **Bridge Mode** that copies structured prompts for one-tap use in external AI apps.

### Dedicated Transfers Deck
* Full **Transmission RPC** management separated cleanly from the cinema showcase: status filters (`All`, `Downloading`, `Seeding`, `Paused`, `Error`), sorting, `+ Magnet` / `.torrent` intent handling, file selection, verification, speed/peer telemetry, Turtle Mode, and dual LAN/VPN fallback routing.

### Multilingual Interface
* Full native UI and synchronized AI output in **English**, **Turkish**, and **Russian** (`EN / TR / RU`).

---

## Installation

1. Download the latest `.apk` from the [**Releases**](../../releases) page.
2. Open the APK on your Android tablet or phone (Android 8.0 / API 26 or higher) and allow installation from unknown sources if prompted.
3. *(Optional)* Open **Settings** to configure:
   * **Server:** Add your Transmission RPC address and optional HTTP media base URL for direct playback & real header probing.
   * **AI & Language:** Choose your interface language and enter a free API key (e.g., Gemini, Groq, OpenRouter) or use Bridge Mode without an API key.
   * **Add-ons:** Add Stremio stream/catalog add-ons or connect Prowlarr.

---

## Public Beta & Feedback

AIvio is currently in **Public Beta**. Community feedback helps refine device compatibility, container probing edge cases, and tablet/phone layouts.

* Found a bug or an MKV/MP4 file that did not probe correctly? Open a [**Bug Report**](../../issues/new).
* Have a feature idea or UX suggestion? Start an [**Issue**](../../issues) with your device model and Android version.

---

## Disclaimer

AIvio is a personal media library interface, metadata viewer, and remote Transmission client. It does **not** host, store, index, or distribute any copyrighted media files. Users are solely responsible for the servers, add-ons, and content they connect to the application.
