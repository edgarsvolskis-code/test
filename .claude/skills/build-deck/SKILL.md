---
name: build-deck
description: Build the interactive HTML slide deck for the NUST "AI in Finance" lecture, live on stage. Use when asked to build, rebuild, or extend the presentation.
---

# Build the lecture deck

Generate a complete, self-contained slide deck at `presentation/index.html`.
This usually happens LIVE in front of the audience, so work in one continuous
pass: write the full file, verify it opens (check the HTML parses, no broken
JS), then commit and push so Vercel serves it at `/presentation/`.

## Hard requirements

- Single HTML file, inline CSS and JS, no external dependencies whatsoever
  (must work with zero internet).
- Keyboard navigation: `→`/`Space`/`Enter` next, `←` previous, `Home`/`End`
  jump, number keys jump to slide N.
- Slide counter (e.g. `4 / 12`) and a thin progress bar across the bottom.
- Press `t` to toggle an on-screen elapsed timer (presenter has 90 minutes).
- Dark theme, Namibian-flag accent palette per `CLAUDE.md`. Big type:
  titles ≥ 64px, body ≥ 28px — readable from the back of a lecture hall.
- Subtle entrance animation per slide; nothing that delays reading.

## Content outline (one slide each unless noted)

1. **Title** — "AI in Finance: From Answers to Agents" / Edgars Volskis / NUST
   Windhoek / today's date. Subtitle: "This deck was built by an AI agent,
   live, just now."
2. **The contrast** — left: "Chat" (answers questions, you copy-paste, knowledge
   frozen), right: "Agents" (use tools, write & run code, verify their own
   work, ship software).
3. **What is Claude Code** — a terminal agent: reads/writes files, runs
   commands, browses, commits, deploys. The loop: *gather context → plan →
   act → verify → repeat*.
4. **CLAUDE.md** — persistent project memory. Show a short real excerpt from
   this repo's CLAUDE.md.
5. **Skills** — reusable expertise as files. Punchline: "This deck was built
   by the skill you're looking at." Show a short excerpt of this SKILL.md.
6. **MCP & plugins** — "USB ports for AI": GitHub, browsers, databases,
   internal systems. One diagram, few words.
7. **Live build announcement** — "Let's build a financial analytics product
   for THIS room": scrape NSX + Bank of Namibia → dashboard → deploy to the
   internet. Estimated time: minutes.
8. **Architecture** — terminal agent scrapes → JSON in repo → static dashboard
   → Vercel. Simple boxes-and-arrows in CSS/SVG.
9. **QR code slide** — placeholder box labelled "QR appears here after we
   deploy" (the presenter regenerates this slide after the app is live, with
   an inline-SVG QR code of the production URL — generate the QR yourself,
   no external service).
10. **Your turn** — "Shout a feature. We'll ship it before Q&A ends."
11. **What this means for you** — finance careers in Namibia: the analyst who
    can ship tools beats the analyst who can only ask questions.
12. **Thanks / contact** — Edgars Volskis, lecture title, date.

## After writing the file

1. Sanity-check: open count of `<section class="slide">` matches the outline.
2. `git add presentation/index.html && git commit -m "Build lecture deck" && git push -u origin <current branch>`.
3. Tell the presenter the deck is live at `<vercel-url>/presentation/` and
   remind them: arrow keys to navigate, `t` for the timer.
