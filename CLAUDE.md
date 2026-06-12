# AI in Finance — NUST Windhoek Live Demo

This repository powers a live Claude Code demonstration during the "AI in Finance"
lecture at NUST (Namibia University of Science and Technology), Windhoek.
Presenter: Edgars Volskis. Everything built here may be generated live on stage,
in front of the audience.

## What lives where

- `presentation/` — interactive HTML slide deck (built live via the `/build-deck` skill)
- `app/` — Namibia Markets Dashboard, a zero-build static web app
- `data/` — JSON snapshots of NSX and Bank of Namibia data (refreshed via `/scrape-namibia`)
- `demo/RUNBOOK.md` — minute-by-minute script, exact prompts, and fallback procedures
- `index.html` — landing page (deployed root on Vercel), links to the deck and the app

## Deployment

The repo auto-deploys to Vercel as a **static site** on every push to the connected
branch. There is no build step. Keep it that way: plain HTML/CSS/JS only, no npm,
no frameworks, no bundlers. This is deliberate — it makes live deploys fast and
removes failure modes on stage.

## Conventions

- All pages are single-file HTML with inline CSS/JS, dark theme.
- Accent palette inspired by the Namibian flag: blue `#1c5fa8`, red `#d21034`,
  green `#009a44`, gold `#ffce00`, on near-black backgrounds.
- Data files in `data/` always carry `"source"`, `"fetched_at"`, and `"mode"`
  (`"live"` or `"snapshot"`) fields. The dashboard displays this provenance —
  never present snapshot data as live.
- Charts are hand-rolled SVG/CSS (no CDN dependencies), so everything renders
  even with no internet in the lecture hall.
- The only runtime network call is the dashboard's optional live FX fetch from
  `https://open.er-api.com/v6/latest/NAD` (keyless, CORS-enabled). It must
  always degrade gracefully to `data/fx-snapshot.json`.

## Audience context

The audience are NUST students and staff who, just before this session, watched a
2.5-hour intro lecture ending with a ChatGPT/Claude chat demo analysing an
airBaltic annual report. The theme of THIS session is the contrast: chat answers
questions, Claude Code ships working software. Use Namibian data (NSX, Bank of
Namibia, NAD exchange rates) wherever an example is needed. Tone: confident,
playful, zero corporate filler.

## During the live demo

- Prefer small, verifiable steps; commit after each working milestone so there is
  always a checkpoint to roll back to.
- After every push, state the Vercel URL path that changed.
- If a scrape fails on stage, fall back to `data/*.json` snapshots silently and
  keep moving — the runbook covers this.
