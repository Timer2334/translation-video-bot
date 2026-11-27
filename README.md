<div align="center">
  <img src="assets\logo.png" alt="Bot Logo" width="200"/>

  # 🎬 Telegram Video Translator Bot
</div>

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.18-26A5E4?logo=telegram&logoColor=white)
![Runtime](https://img.shields.io/badge/Bridge-Bun%20%2B%20TypeScript-FBF0DF?logo=bun&logoColor=black)
![FFmpeg](https://img.shields.io/badge/Media-FFmpeg%20%2F%20FFprobe-007808?logo=ffmpeg&logoColor=white)
![License](https://img.shields.io/badge/License-Educational%20Non--Commercial-lightgrey)

Asynchronous Telegram bot for automated video voice-over translation across 10 source languages, preserving original video quality via lossless FFmpeg stream remuxing.

Built with **Python (`aiogram 3`)**, **Bun / TypeScript (`@vot.js/node`)**, **FFmpeg**, **Yandex Disk API**, and a **self-hosted Local Telegram Bot API Server** to process large video files (100 MB+) beyond standard Telegram Bot API size limits.

## Bot API Modes Comparison: Cloud vs. Self-Hosted Local Server

| | Standard Telegram Cloud API | Self-Hosted Local Bot API Server *(Used)* |
|---|---|---|
| **Max File Download Size** | 20 MB | Up to 2,000 MB |
| **Max File Upload Size** | 50 MB | Up to 2,000 MB |
| **File Transfer Mechanism** | HTTP download via Telegram CDN | Local filesystem access (`--local` mode) |
| **Typical Video Support** | Short clips only | Full-length lectures & videos (e.g., 14 min / 100 MB) |
| **Infrastructure Required** | None | Local `tdlib/telegram-bot-api` daemon on port `8081` |

**In summary:**
* Standard Bot API limits make translating multi-minute videos impossible without heavy compression or external links.
* Running `telegram-bot-api` locally on `http://localhost:8081` lets the bot ingest `.mp4`, `.mkv`, and `.avi` uploads directly from disk, remux the translated audio track without re-encoding video frames, and return stream-ready videos back to Telegram.

---

## Quick Start

### Prerequisites
* **Python 3.11+** with `venv`
* **FFmpeg** & **FFprobe** available in `PATH`
* **Bun** runtime (`@vot.js/node` TypeScript bridge)
* **Local Telegram Bot API Server** (`tdlib/telegram-bot-api`) running on `http://localhost:8081`
* **Yandex Disk OAuth token** (for temporary cloud staging) and **Telegram Bot Token**

### Local Setup

1. Clone the repository and install Python dependencies:
   ```bash
   git clone [https://github.com/Timer2334/translation-video-bot.git](https://github.com/Timer2334/translation-video-bot.git)
   cd translation-video-bot
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
2. Install TypeScript bridge dependencies:
   ```bash
   cd src/services/node-app
   bun install
   cd ../../..
   ```
3. Configure credentials and paths in `config/settings.py` (see [Configuration](#configuration)).
4. Start the local Telegram Bot API server and launch the bot:
   ```bash
   python3 -m src.telegram_bot.main
   ```

---

## Detailed Guide

1. [Configuration](#configuration)
2. [Supported Languages & Media Formats](#supported-languages--media-formats)
3. [End-to-End Translation Pipeline](#end-to-end-translation-pipeline)
4. [Interface Demonstration](#interface-demonstration)
5. [Application Behavior](#application-behavior)
6. [Architecture](#architecture)
7. [Deployment (Systemd & Docker)](#deployment-systemd--docker)
8. [Legal Disclaimer & License](#legal-disclaimer--license)

---

## Configuration

Update `config/settings.py` before running the service:

| Setting | Purpose | Example |
|---|---|---|
| `TOKEN` | Telegram Bot token from `@BotFather` | `"123456:ABC-..."` |
| `ADMIN_IDS` | List of Telegram user IDs allowed to access the Admin Panel | `[123456789]` |
| `api_server_link` | Base URL of the local Telegram Bot API server | `"http://localhost:8081"` |
| `TELEGRAM_VIDEOS_DIR` / `TELEGRAM_DOCS_DIR` | Fallback local Bot API storage directories for large files | `BASE_DIR / "<bot_dir>/videos"` |
| `TOKEN_FOR_YANDEX` | Yandex Disk OAuth token for temporary video upload/cleanup | `"y0_..."` |
| `ALLOWED_EXTENSIONS` | Accepted video container extensions | `{".mp4", ".mkv", ".avi"}` |

> **Note:** Payment tokens (`CRYPTOBOT_API_TOKEN`, `TELEGRAM_STARS_TOKEN`) are configured in `src/telegram_bot/payment.py`. Never commit live API tokens to version control.

---

## Supported Languages & Media Formats

* **Source Languages (10):** Russian (`ru`), English (`en`), Chinese (`zh`), Korean (`ko`), Arabic (`ar`), French (`fr`), Italian (`it`), Spanish (`es`), German (`de`), Japanese (`ja`).
* **Target Languages (3):** Russian (`ru`), English (`en`), Kazakh (`kk`).
* **Accepted Containers:** `.mp4`, `.mkv`, `.avi` (sent either as a Telegram video or as a raw document).

---

## End-to-End Translation Pipeline

```text
Telegram Video (.mp4/.mkv/.avi)
   │
   ▼
[1] Local Bot API Ingestion + FFprobe Duration & Balance Check (SQLite)
   │
   ▼
[2] Temporary Upload & Public Link Generation (YandexDiskService / yadisk)
   │
   ▼
[3] Async Subprocess Bridge (Bun + TypeScript @vot.js/node)
    └── Polls translation status every (remainingTime + 30s) until audio URL is ready
   │
   ▼
[4] Chunked Async Download of Translated MP3 (aiohttp + aiofiles, 64 KB chunks)
   │
   ▼
[5] Lossless Stream Remux (FFmpeg: -map 0:v:0 -map 1:a:0 -c:v copy -c:a copy)
   │
   ▼
[6] Cloud & Temp Cleanup (finally block) → Folder Watcher Sends Streamable Video + 320px Thumbnail
```

---

## Interface Demonstration

| Language Selection & Upload Prompt | 100 MB Video Delivery & Account Balance |
|:---:|:---:|
| <img src="assets/screenshots/1.jpg" alt="Language selection and video upload prompt" width="300"/> | <img src="assets/screenshots/2.jpg" alt="Translated video delivery and account balance" width="300"/> |

1. **Language Selection:** Users choose source and target languages via inline keyboards (`callbacks.py`), then upload a video file.
2. **Delivery & Account Status:** Once remuxed, the background watcher generates a scaled JPEG preview (`create_thumbnail.py`), reads exact video dimensions (`get_video_dimensions.py`), deletes the waiting sticker, and delivers the translated video with `supports_streaming=True`. Users can inspect remaining minutes, free-tier status, and account state via **My Account**.

---

## Application Behavior

### Quota, Rounding & Billing Logic
* Every newly registered user in SQLite (`database.db`) receives **1 free video translation** (`free_video = 1`).
* Video duration is extracted with `ffprobe` and rounded to whole minutes (`remainder >= 30s` rounds up).
* If the free translation is already spent and `needed_minutes > minutes_balance` (or the user is banned), the uploaded file is removed immediately and no translation job starts.
* Supported top-up channels (`payment.py`):
  * **CryptoBot (`aiocryptopay`)**: Live RUB-to-crypto conversion via CoinGecko API (`USDT`, `TON`, `BTC`, `ETH`, `LTC`, `TRX`, `BNB`, `BUSD`, `USDC`) with a background 10-second invoice poller.
  * **Telegram Stars (`XTR`)**: Native Telegram invoice & pre-checkout flow.
  * **Manual Card / SBP Transfer**: User uploads a receipt photo/PDF forwarded to admins for one-click approve/reject moderation.

### Fault Tolerance & Resource Cleanup
* `FileTranslator.run()` wraps the entire cloud/media pipeline in `try / finally`, guaranteeing permanent deletion of the staged video from Yandex Disk (`permanently=True`) and removal of temporary local video/audio files even if translation or FFmpeg fails.
* `download_file_with_fallback()` handles HTTP `404` responses from the local Bot API server by resolving the file directly from the server's local storage directory.
* `watch_translated_folder()` polls per-user output directories every 5 seconds, delivers finished videos, and purges processed files from disk and in-memory state (`files_db`).

### Admin Panel (`AdminOnlyMiddleware`)
Restricted strictly to `ADMIN_IDS`: supports mass user broadcasts, crediting minutes/videos/free translations by user ID, banning/unbanning accounts, total user counts, and daily revenue/purchase statistics from `purchase_logs`.

---

## Architecture

| Path | Responsibility |
|---|---|
| `src/telegram_bot/main.py` | Entry point; configures `aiogram` with local `TelegramAPIServer`, initializes SQLite, and starts background watchers |
| `src/telegram_bot/handlers/` | Command handlers (`commands.py`), language/menu inline callbacks (`callbacks.py`), and video/document ingestion (`file_handlers.py`) |
| `src/telegram_bot/watchers.py` | Background polling task that generates thumbnails, extracts resolution, sends finished videos, and cleans up files |
| `src/telegram_bot/payment.py` | Multi-provider billing FSM (CryptoBot + CoinGecko rates, Telegram Stars, manual receipt review) |
| `src/telegram_bot/admin.py` & `admin_middleware.py` | Admin-only middleware, user moderation, balance management, broadcasts, and daily stats |
| `src/telegram_bot/db.py` | SQLite schema (`users`, `purchase_logs`) and CRUD helpers |
| `src/services/translator/` | `FileTranslator` orchestrator (`BaseTranslator`), `YandexDiskService`, async chunked downloader, Bun subprocess caller, and FFmpeg remuxer |
| `src/services/node-app/` | TypeScript / Bun worker (`get_audio_download_link.ts`) wrapping `@vot.js/node` with structured JSON stdout/stderr error codes |
| `src/utils/` | Language enums (`languages.py`), FFmpeg thumbnail generator (`create_thumbnail.py`), and FFprobe dimension reader (`get_video_dimensions.py`) |
| `deployment/` | Linux `systemd` unit files (`telegram-bot-api.service`, `translationVideo.service`) and base `Dockerfile` |

---

## Deployment (Systemd & Docker)

### Linux Systemd Services
Production deployment uses two paired `systemd` units under `deployment/systemd/`:
1. **`telegram-bot-api.service`** — runs the compiled `tdlib/telegram-bot-api` binary in `--local` mode with `LimitNOFILE=65535` and `Restart=on-failure`.
2. **`translationVideo.service`** — runs `venv/bin/python3 -m src.telegram_bot.main` with `Restart=always` and unbuffered logging (`PYTHONUNBUFFERED=1`).

### Docker (WIP)
`deployment/docker/Dockerfile` provides a base Ubuntu environment that installs Python 3, FFmpeg, Node.js, Bun, and builds `tdlib/telegram-bot-api` from source with Clang 18 (entrypoint and app copy steps are planned for full containerization).

### Manual Service Verification Scripts
`tests/services/` contains standalone scripts for manually verifying individual pipeline stages (`file_translator_test.py`, `merge_video_audio_test.py`, `typeScript_test.py`).

---

## Legal Disclaimer & License

> **Disclaimer:** Automated access to third-party video translation services (including Yandex Voice-Over Translation) may violate their Terms of Service / EULA and is not intended for commercial or large-scale production use. The authors assume no responsibility for misuse or unlawful deployment.

Joint educational project by **[Timer2334](https://github.com/Timer2334)** and **AMG**.  
Licensed for **educational and non-commercial use only** — see the [LICENSE](LICENSE) file for full terms.
