# AI in Finance — NUST Windhoek Live Demo Kit

Everything for the Claude Code segment of the "AI in Finance" lecture at NUST,
Windhoek. The talk's premise: chat answers questions, agents ship software —
and the audience watches it happen on Namibian market data.

| Path | What it is |
|---|---|
| `demo/RUNBOOK.md` | **Start here.** Minute-by-minute script, exact prompts, fallbacks |
| `CLAUDE.md` | Project memory Claude Code reads before every task |
| `.claude/skills/build-deck/` | `/build-deck` — builds the slide deck live on stage |
| `.claude/skills/scrape-namibia/` | `/scrape-namibia` — refreshes NSX / Bank of Namibia / FX data |
| `presentation/` | Interactive HTML deck (pre-built fallback; rebuilt live) |
| `app/` | Namibia Markets Dashboard (pre-built fallback; rebuilt live) |
| `data/` | JSON data with provenance (`"mode": "live"` or `"snapshot"`) |

Deploys to Vercel as a plain static site on push — no build step, by design.
