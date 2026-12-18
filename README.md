# Youth Athlete Content Factory

An open-source, automated **short-form video content factory for youth athletes and their parents**. It turns raw match and training footage into vertical highlight clips and publishes them on a schedule — always with a human approval step before anything goes live.

**Live reference case study:** [Kirill Stefinov](https://kirillstefinov.com/) — water polo goalkeeper, born 2010.

> Status: early public template. The code is being cleaned up and generalized from the working setup used for Kirill's channels.

## What it does

1. **Ingest** — raw match and training videos are stored in Google Drive.
2. **Cut** — the factory automatically finds key moments (for a goalkeeper: saves) and renders vertical **9:16** highlight clips with FFmpeg.
3. **Approve** — every clip is sent to a **Telegram bot** with *Approve* / *Reject* buttons. Nothing is published without a human decision.
4. **Publish** — approved clips enter a queue limited to **one clip per day** and are auto-posted to **Instagram Reels**, **YouTube Shorts** and **Telegram**, plus a ready-to-post package for **VK Clips**.

## Architecture

```mermaid
flowchart LR
    A[Google Drive<br/>raw match & training footage] --> B[Content factory<br/>FFmpeg / Python<br/>9:16 vertical cuts]
    B --> C{Telegram approval bot<br/>Approve / Reject}
    C -- Rejected --> X[Archived, not published]
    C -- Approved --> D[Publishing queue<br/>max 1 clip per day]
    D --> E[Instagram Reels]
    D --> F[YouTube Shorts]
    D --> G[Telegram channel]
    D --> H[VK Clips<br/>ready package]
```

```text
Google Drive ──> Content factory ──> Telegram approval ──> Queue (1/day) ──> Instagram / YouTube / Telegram / VK
 (raw footage)    (FFmpeg 9:16)      (human decides)       (scheduled)
```

## Key principles

- **Human approval before publishing.** Automation prepares clips; a parent or the athlete decides what goes public.
- **Minor-safe privacy defaults.** Only the birth *year* is used publicly — never an exact birth date, school, address or private contact details.
- **Real moments only.** Clips show real saves and strong plays; no invented statistics.
- **Clean sports framing.** The athlete and the ball stay fully in frame; no blur and no black bars.
- **Royalty-free music.** Only music that is safe to use on every platform; no voice-over required.
- **Consistent, moderate cadence.** At most one clip per day across accounts.

## Live reference case study: Kirill Stefinov

Kirill Stefinov is a Russian youth **water polo goalkeeper (born 2010)** who plays for **Yunost Moscow** and the **Russia U16 national team**. His short-form highlight videos are produced with this content factory.

- Portfolio: https://kirillstefinov.com/
- YouTube: https://www.youtube.com/@kirill_stefinov_wp
- Instagram: https://www.instagram.com/stefinovkirill/
- Telegram: https://t.me/kirill_stefinov_wp

Selected public honours:
- Russia U16 national team (2026)
- 5th place, World Aquatics U16 Championships 2026
- Best Goalkeeper, Moscow U17 Championship 2025/26
- Russian U16 Champion (2025) and Russian U14 Champion (2023)

The same approach works for other youth sports — football, hockey, basketball, volleyball, swimming and more — by adapting moment detection and framing rules.

## Repository layout (template)

```text
youth-athlete-content-factory/
├── README.md
├── LICENSE
├── .env.example          # placeholder names only, no real keys
├── requirements.txt
├── config/
│   └── athlete.example.yaml   # athlete name, sport, birth year, channels
├── src/
│   ├── ingest/           # list and download source videos from Google Drive
│   ├── cut/              # moment detection and 9:16 rendering with FFmpeg
│   ├── captions/         # captions and hashtags
│   ├── approval/         # Telegram bot: send clips, handle Approve / Reject
│   └── publish/          # queue and per-platform publishing adapters
├── templates/            # editing presets (hook, slow-motion replay, framing)
└── docs/
    ├── architecture.md
    └── privacy.md
```

## Quick start

```bash
git clone https://github.com/DS12881/youth-athlete-content-factory.git
cd youth-athlete-content-factory
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in your own tokens locally; never commit them
cp config/athlete.example.yaml config/athlete.yaml
```

You will need:
- FFmpeg installed
- A Google Drive folder with source videos
- A Telegram bot (created via @BotFather) for approvals
- API access for the platforms you want to publish to

## Privacy and safety

This project is designed for content about minors. Keep credentials out of the repository, publish only the birth year, get parental consent for every public clip, and keep the human approval step enabled.

## License

To be decided (for example MIT).
