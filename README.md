# Yearbook — your 2026, in one card

A free, no-account, 100% client-side web app for the New Year season:
turn 2026 into a shareable 4:5 yearbook card, then plan 2027 quarter by quarter.

## Why this exists
Google Trends (5 years, US): planner-app and habit-tracker searches peak **the week of Dec 28 – Jan 2 every year** (+765% for habit trackers the week of Jan 2). The year-in-review recap is the most-shared format of the season, but every major one (Spotify Wrapped, Duolingo) is platform-locked. Yearbook is the open version: anyone, any year, nothing uploaded.

## Run it
It's a single static file. Open `index.html` in any browser, or serve it:

```
cd /Users/dev/yearbook-2027 && python3 -m http.server 8090
# → http://localhost:8090
```

## Deploy (live URL)
Pushed to GitHub Pages: **https://starkjain.github.io/yearbook-2027/**
(repo: github.com/StarkJain/yearbook-2027 — Pages enabled from `main` branch root)

## What's in the box
- `index.html` — the entire app (landing + wizard + canvas card renderer + planner). Zero dependencies, zero tracking.
- `marketing/launch-plan.md` — channel plan keyed to the seasonal demand curve
- `marketing/launch-posts.md` — copy-paste X thread, Product Hunt, Reddit, TikTok scripts, IG caption
- `marketing/revenue-roadmap.md` — honest path from $0 to first dollars (Pro tier, group cards, gift mode, SEO)

## Features
- 7-step wizard (theme → name → 3 wins → hard moment → 3 words → leave/bring → emoji+stats)
- Canvas-rendered 1200×1500 (4:5) card in 3 themes, PNG download, native share, copy-caption button
- 2027 planner: one goal per quarter + milestones, checkbox state, Markdown export, print/PDF
- Everything persists in `localStorage` — refresh-safe, private, works offline after load

## Known limits (honest)
- No analytics yet (deliberate: keeps the app honest re: tracking). Add Cloudflare Web Analytics post-launch if Ray approves.
- No payments yet — Pro tier needs Ray's Stripe Payment Link (see revenue-roadmap.md).
- Card layouts are fixed-size; very long inputs can push sections toward the footer (guard stops rendering past y=1380).