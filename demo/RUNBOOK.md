# Live Demo Runbook — "AI in Finance", NUST Windhoek (90 min)

The audience just watched 2.5 hours ending with a chat demo on an airBaltic
annual report. Your through-line: **chat answers questions — Claude Code ships
software.** Say it early, prove it three times, repeat it at the end.

## Pre-flight checklist (do this the night before AND 30 min before)

- [ ] Laptop charged; venue Wi-Fi tested; **phone hotspot configured as backup**
- [ ] `git status` clean, latest pushed, Vercel deployment green
- [ ] Run the scrape on real network: open Claude Code in this repo →
      `/scrape-namibia` → confirm `data/*.json` now say `"mode": "live"` → push
- [ ] Open `<vercel-url>/app/` — all three panels render, FX badge says LIVE
- [ ] Open `<vercel-url>/presentation/` — fallback deck works, arrow keys navigate
- [ ] Create the safety tag: `git tag stage-ready && git push origin stage-ready`
      (instant rollback: `git checkout stage-ready -- presentation/ app/ data/`)
- [ ] Terminal: font size ≥ 18pt, dark theme, dock/notifications hidden
- [ ] Claude Code logged in, `claude` starts, model responds (one warm-up prompt)
- [ ] Phone QR generator bookmarked as backup (in case the deck's QR slide fails)

## Run of show

### 00:00 — Cold open (the first WOW)
Walk in, project the terminal. Say one sentence: *"My colleague showed you AI
that answers questions. I'm going to show you AI that does work. Watch."*
Then type:

> **/build-deck**

While it builds (2–4 min), narrate the agentic loop out loud: it's reading
CLAUDE.md for context, following a skill file, writing HTML, committing,
deploying. **This narration IS the lecture content — dead air is impossible
if you rehearse this part.**

When it pushes: open `<vercel-url>/presentation/` and present from the deck
the audience just watched being born.

**Fallback:** if the build stalls > 5 min, say "luckily, agents are
reproducible — I ran this exact skill yesterday", open the deck already
deployed at the same URL, and move on. Nobody loses anything.

### 00:10 — Present slides 1–6 (concepts)
Chat vs agents · the loop · CLAUDE.md · skills (show the actual `/build-deck`
file — "this built what you're watching") · MCP. Keep it to 15 min.

### 00:25 — The main build (second WOW)
Bridge: *"Mr. <colleague> asked AI for 5 KPIs. Let's ask AI to build the
analyst — with YOUR data, not airBaltic's."* Then, live:

> **/scrape-namibia**

Narrate the tool calls as they scroll: it's hitting the NSX, the Bank of
Namibia, an FX API; parsing; writing JSON. Show a `data/*.json` file when done
— point at `"mode": "live"`.

Then the build prompt (say it, don't read it — it's deliberately one sentence):

> **Build a financial analytics dashboard at app/index.html from the data in
> data/ — NSX indices and listed companies, Bank of Namibia repo rate history
> as a chart, and live NAD exchange rates — dark theme, then commit and push.**

Narrate again while it works. When deployed, open `<vercel-url>/app/`.

**Fallback:** the pre-built dashboard is already at that URL. If the live
build breaks something, `git checkout stage-ready -- app/` + push, and frame
it honestly: "agents make mistakes; the difference is checkpoints and
rollbacks — that's engineering."

### 00:55 — QR moment (the WOW they'll remember)
Prompt:

> **Regenerate the QR slide in the presentation with a QR code for
> <vercel-url>/app/ and push.**

Put the QR on screen: *"Open it. That's production software, on your phones,
that didn't exist 40 minutes ago."* Pause. Let the room buzz.

### 01:00 — Feature requests from the room
Take 2–3 shouted features (e.g. "convert prices to EUR", "add a dual-listed
filter", "sort by change %"). Type each as ONE sentence to Claude Code, push,
have them pull-to-refresh on their phones. This section sells itself — your
only job is to repeat the feature back clearly before typing it.

**Pick features that are UI/data-shaping on existing data. Politely defer
anything needing new external data ("great idea — that's a new scraper,
I'll show you how you'd ask for it") rather than gambling on an unknown
source live.**

### 01:15 — Close + Q&A
Final slide. Closing line: *"My colleague showed you AI as a very smart
analyst. I showed you AI as a very fast engineering team. The interesting
careers — especially here, where the tooling hasn't been built yet — are at
the intersection."* Q&A; if questions are slow, ship one more audience
feature.

## Disaster matrix

| Failure | Move |
|---|---|
| Venue Wi-Fi dies | Phone hotspot (rehearse the switch once) |
| Scrape fails on stage | Snapshot JSONs are already the data source — say "it fell back to yesterday's snapshot, by design — look at the badge" and keep going. It's a *feature demo*, not a failure |
| Live build breaks the app | `git checkout stage-ready -- app/` → push |
| Claude API outage | Present from the pre-built deck + pre-built app; the demo becomes a guided tour of the skill files and repo — still a strong talk |
| Projector hates the terminal | Increase font, or present the deck from the Vercel URL on any browser |

## Rehearsal plan

Run the full sequence 3×: once tonight, once tomorrow, once in the venue if
you can get in early. After each run: `git checkout stage-ready -- .` to reset,
verify, re-tag if you improved something.
