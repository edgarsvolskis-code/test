---
name: scrape-namibia
description: Scrape Namibian market data (NSX listings/index, Bank of Namibia repo rate, NAD exchange rates) and refresh the JSON files in data/. Use when asked to fetch, refresh, or update Namibian market data.
---

# Scrape Namibian market data

Refresh the three data files the dashboard reads. Work source-by-source; a
failure in one must never block the others. This may run live on stage —
narrate-friendly, fast, resilient.

## Targets

1. **`data/nsx-snapshot.json`** — NSX Overall + Local index levels and the
   listed companies table (name, ticker, sector, last price in NAD, change %).
   Primary source: `https://nsx.com.na/` (market data / listed companies
   pages). Secondary: `https://www.african-markets.com/en/stock-markets/nsx`
   (note: rejects default user agents — send a real browser User-Agent header).
   Tertiary: Trading Economics Namibia page for the index level only.
2. **`data/bon-repo.json`** — current Bank of Namibia repo rate, prime rate,
   and the repo-rate decision history (date + rate). Source:
   `https://www.bon.com.na/Bank/Monetary-Policy/Repo-rate-history.aspx`.
3. **`data/fx-snapshot.json`** — NAD per USD, EUR, GBP, ZAR, CNY, BWP.
   Source: `https://open.er-api.com/v6/latest/NAD` (keyless JSON; invert the
   rates so the file stores NAD-per-unit-of-foreign-currency). Secondary:
   Bank of Namibia exchange-rates page.

## Method

- Fetch with curl using a real browser User-Agent, e.g.
  `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125 Safari/537.36`.
- Parse with a short throwaway Python script (stdlib only: `re`, `json`,
  `html.parser`). Do not add dependencies to the repo.
- Be polite: one request per page, no crawling, no retries beyond 2.

## File contract (the dashboard depends on this)

Every file MUST keep its existing JSON shape (see current files in `data/`)
and MUST set:

- `"fetched_at"`: ISO-8601 UTC timestamp of the fetch
- `"mode"`: `"live"` if freshly scraped, `"snapshot"` if the scrape failed
  and the previous values were kept
- `"source"`: the URL actually used

## Failure handling

If a source is unreachable or its page structure changed and can't be parsed
in ~2 minutes: KEEP the existing file untouched (it is the fallback by
design), report which source failed, and move on. Never write partial or
guessed numbers. Never let one failed source delay the demo.

## After refreshing

`git add data/ && git commit -m "Refresh Namibian market data" && git push -u origin <current branch>` — the dashboard picks the files up on the next
Vercel deploy. Summarise for the presenter: which sources were live, which
fell back, and the headline numbers (NSX Overall, repo rate, USD/NAD).
