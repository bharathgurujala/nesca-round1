# NESCA Global Round 1 — Bharath Gurujala

Two working prototypes on live, real data, in a single page. No build step,
no dependencies, no API keys, no paid subscriptions.

## Run it

Option A — just open the file:
- Double-click `index.html` in any modern browser. Internet is required
  (all data is fetched live). Typing a place always works; the
  “Use my location” button may need an https/localhost page on some browsers.

Option B — local server (recommended, geolocation works on localhost):
```bash
cd submission
python3 -m http.server 8000
# open http://localhost:8000
```

## What's inside

- `index.html` (same file as `prototypes.html`) — both prototypes.
  1. **Live nearby marketplace** — browser geolocation or typed place
     (OpenStreetMap Nominatim, Photon fallback), plain-language search mapped
     to OpenStreetMap tags, live businesses from the Overpass API
     (two public mirrors, timeout + graceful rate-limit message),
     nearest-first, 3 km widening to 8 km if empty.
  2. **Topic-based social feed** — Hacker News (Algolia API) + DEV Community
     API merged into one feed; creator, platform, original link and time on
     every card; refreshes when the topic changes; if one platform fails,
     the other still shows and the page says so.
- `note.md` / `note.pdf` — the 1–2 page note: approach, blockers, AI tools
  used (disclosed), limitations/scale, business thinking for both.
- `submission-email-draft.txt` — draft reply for the submission email
  (not sent).

## Data sources & terms

All public, keyless, and used within their terms; no scraping and no bypassing
access restrictions. Instagram/Facebook/X/YouTube search APIs require app
review/keys/paid tiers, so permitted open platforms were chosen instead —
trade-off explained in the note.

- OpenStreetMap © contributors, ODbL — Nominatim + Overpass + Photon
- Hacker News via Algolia API
- DEV Community (Forem) API

Every card shown comes from these APIs at search time. There is no dummy or
AI-generated listing/post data anywhere in the page.
