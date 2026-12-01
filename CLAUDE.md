# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Zalo bot (Vietnamese) for holiday/occasion reminders. Entire app is one file: `index.js` (CommonJS). Deploys to Render (free tier — see wake-up cron below).

## Commands

- Run: `node index.js`
- No tests, no build, no lint configured.

## Architecture

Single file with three subsystems sharing one `ZaloBot` instance:

1. **Webhook server** (Express, end of file): `/webhook` POST endpoint, verified by `x-bot-api-secret-token` header against `WEBHOOK_SECRET`. Bot is created with `polling: false` — webhook only. On startup, `bot.setWebHook(WEBHOOK_URL + "/webhook")` registers the callback with Zalo if `WEBHOOK_URL` is set.

2. **Reminders (nhắc hẹn)** — Vietnamese-named module in the middle:
   - User data persisted in `data/nhac-nho.json`, keyed by stringified `chat.id`, shape: `{ [chatId]: { remind: boolean, occasions: [{ten, ngay, thang}] } }`.
   - Commands (all matched via `bot.onText` regexes, parsed by more regexes — no command parser): `/nhacnho [bat|tat]`, `/themdip <tên> <DD/MM>`, `/xemdip`, `/xoadip <số>`.
   - Fixed holidays in `NGAY_LE_CO_DINH` + computed Lunar New Year (Tết).
   - `node-cron` job `0 8 * * *` (Asia/Ho_Chi_Minh) calls `quetVaNhac()`: for each user with `remind: true`, sends a message listing occasions due in exactly 0, 1, or 7 days.

3. **Wake-up ping** (7:55 Vietnam time): pings the Render external URL to prevent free-tier sleep.

### Key details that span the code

- **All "today" logic is Vietnam time (UTC+7), not server time.** `homNayVN()` converts via `toLocaleString(..., { timeZone: "Asia/Ho_Chi_Minh" })` and truncates to midnight. Never use bare `new Date()` for date comparisons.
- **Tết computation** (`ngayTetAmLich`) is a from-scratch astronomical lunar-calendar algorithm (JD conversions, new-moon phase, sun longitude) tuned to the UTC+7 timezone — nontrivial; test carefully before touching.
- **Config via `.env`** (loaded explicitly at line 1): `BOT_TOKEN` (required, exits without), `WEBHOOK_SECRET` (required), `WEBHOOK_URL` or `Render`'s `RENDER_EXTERNAL_URL` (optional — bot still runs but webhook won't be registered). Note the wake-up cron builds an `http://` URL from `WEBHOOK_URL`, which is `https` in production — it still pings but may fail; don't "fix" without checking Render's actual behavior.
- **Language**: bot messages and comments are in Vietnamese (no diacritics in identifiers/comments). Keep new user-facing text in Vietnamese, matching the casual "cậu/tớ" tone.
- Errors in `quetVaNhac` per-user sends are swallowed silently (`catch {}`) — one bad chat must not stop the loop.
