# 🎓 DU Schedule Assistant & Secretary Bot

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/Telegram-Bot%20API-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-critical?style=for-the-badge" alt="License" />
</p>

A Telegram bot for Daugavpils University timetables. It scrapes the LU LUIS schedule, caches it, and answers students in private chats and through inline mode.

---

## ⚡ Features

- **Schedule lookups:** `/today`, `/tomorrow`, `/week`, `/next` and `/now` for the student's saved study program and semester.
- **Inline mode:** type the bot's username in any chat to share today's, tomorrow's or a given day's schedule without adding the bot (the program is set up once in a private chat).
- **Search:** `/find` searches the schedule, `/teacher` finds a lecturer's classes.
- **Private chats only:** if the bot is added to a group, it says so and leaves.
- **Multilingual:** Latvian (LV), Russian (RU) and English (EN), chosen in `/settings`.
- **Background sync:** the schedule is refreshed every 4 hours and at 07:00 (Europe/Riga); `/sync` forces a refresh.
- **Support inbox:** students can message support from the bot; admins answer with `/reply`.
- **Admin commands (in Telegram):** `/admin` login, `/broadcast`, `/broadcast_from`, `/patchnote [test] Title | Text`, `/block`, `/unblock`.

There is no web admin panel: all administration happens through Telegram commands.

---

## 🛠 Tech Stack

- **Bot:** Python 3.11, `python-telegram-bot` 22 (job queue on APScheduler)
- **Scrapers:** Node.js with `puppeteer-core` and system Chromium, run through `scraper_worker.py`
- **Storage:** SQLite (WAL mode) plus JSON catalogs in `data/`
- **Deployment:** Docker and Docker Compose

## Deployment and secrets

Copy `.env.example` to `.env` and replace every placeholder with a newly generated value before starting Compose:

```powershell
Copy-Item .env.example .env
docker compose up -d --build
```

| Variable | Purpose |
| --- | --- |
| `BOT_TOKEN` | Telegram bot token from BotFather |
| `ADMIN_DANIK_ROOT_PASSWORD`, `ADMIN_SINICA_PASSWORD` | Passwords for the `/admin <login> <password>` command; an empty value disables that login |
| `ADMIN_PASSCODE`, `ADMIN_KEY` | Secret `/admin` path; only active when both are set |
| `MASTER_ADMIN_IDS` | Comma-separated Telegram user IDs that are always admins |
| `SCHEDULE_CACHE_TTL_SECONDS` | Schedule cache lifetime, default `3600` |
| `SCRAPER_CONCURRENCY` | Parallel scraper runs, default `1` |
| `PUPPETEER_EXECUTABLE_PATH` | Chromium path, default `/usr/bin/chromium` |

Tokens, passwords and passcodes are never committed to the repository. Revoke and regenerate any credentials that were previously exposed in repository history.

Schedule responses use a stale-while-revalidate cache, with concurrent refreshes deduplicated per program and semester. Scraping is limited by `SCRAPER_CONCURRENCY` to avoid Chromium memory spikes. High-churn bot state lives in SQLite's `app_state` table, while legacy JSON files remain for rollback compatibility. Broadcasts use a bounded, rate-limited queue. Docker restarts the bot if it exits (`restart: unless-stopped`) and rotates its logs (10 MB x 3).

---

## 🔒 Copyright & Intellectual Property

**Author & Sole Rights Holder:** Daniels Guzenko © 2026.  
All rights reserved.

> **Legal Notice:**  
> This project is the exclusive personal intellectual property of Daniels Guzenko, created independently without the use of university facilities, grants, or academic sponsorship. No university, institution, or third party holds any rights, claims, or license to appropriate, rebrand, or distribute this software without explicit written authorization.
