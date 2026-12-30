# NESCA Global Round 1 — Note
### Bharath Gurujala · Founding Engineer, AI & Technology

Both prototypes are in one page (`index.html`) and run entirely in the browser on live,
public data. No API keys, no paid subscriptions, no dummy listings presented as live,
and no scraping of platforms that restrict it.

## Prototype 1 — Live nearby marketplace

**Approach.** The user either taps “Use my location” (browser geolocation) or types a
place. A typed place is geocoded with OpenStreetMap Nominatim, with Photon (also
OpenStreetMap-based) as a fallback. The plain-language search (“pharmacies near me”,
“cafes”, “gyms”) is mapped to OpenStreetMap tags — for example `amenity=pharmacy`,
`amenity=cafe`, `leisure=fitness_centre` — covering about 40 everyday categories, with
singular/plural handling; unknown words fall back to a name search. Nearby businesses
are fetched live from the Overpass API within 3 km, widening once to 8 km if the first
ring is empty, then distance-sorted nearest-first using the haversine formula. Each card
shows type, distance, address/hours/phone when OpenStreetMap has them, and links to the
place on the map. Changing the place, search, or a quick chip refreshes the results.

**Blockers / problem-solving.** Three real ones. (1) Nominatim refuses some requests
without a proper browser referrer (HTTP 403, seen when testing outside a browser), so I
added the Photon fallback instead of failing. (2) The main Overpass server can be slow
or rate-limited (429), so the code tries two public Overpass mirrors by POST, with a
timeout, and shows a clear “wait a few seconds and search again” message while keeping
the user's typed search — it never invents results. (3) OpenStreetMap data is uneven:
some places are unnamed or lack hours/phone, so cards show only fields that exist and
duplicates are removed.

**Limitations / what breaks at scale.** OpenStreetMap coverage and richness are thinner
than Google Places — fewer ratings, photos and opening hours, especially outside big
cities — but it is permitted, keyless and genuinely live, which fits this brief. At
scale, public Nominatim/Overpass rate limits would be the first wall; a production
version would self-host those services or move to a commercial places API behind a small
backend with caching, and add reviews, ordering, payments and seller onboarding to become
a true marketplace rather than discovery only.

**Business thinking.** Who: anyone in a new area who needs something now — medicine,
food, a gym, an ATM — without installing five apps. Problem solved: one plain-language
search that answers “what is actually near me?” with real places and distances. Revenue:
featured listings and commission from local businesses, lead fees for calls/directions,
and later transaction commission if ordering is added. Local discovery is a wedge into
hyperlocal commerce, which is exactly where a founding team can move fast.

## Prototype 2 — Topic-based social feed

**Approach.** The user enters one or more keywords (“latest AI updates” is cleaned to
“AI”). The feed merges two distinct live platforms into one scrollable list:
Hacker News stories via the public Algolia API, and DEV Community articles via its
public API (topic converted to a DEV tag, with a first-word fallback for multi-word
topics). Every card shows the platform, title linked to the original post, creator,
relative and absolute publication time, and engagement (points/comments or
reactions/comments). Results are de-duplicated, sorted newest-first, and refresh when
the topic changes or a chip is tapped.

**Blockers / problem-solving.** The obvious platforms — Instagram, Facebook, X,
YouTube search — need app review, keys, quotas or paid tiers, and their terms restrict
this kind of aggregation; scraping them would bypass access restrictions, which the
brief says not to do. So I chose two platforms with genuinely public, keyless APIs and
real, recent, creator-attributed content, and stated the trade-off honestly. If one
platform fails or is rate-limited, the feed still shows the other and says so, instead
of going blank. All API text is HTML-escaped before rendering, so a malicious post title
cannot inject markup.

**Limitations / what breaks at scale.** DEV is tag-based, so very specific phrases can
return little; Hacker News skews technical. There is no personalisation, ranking is
purely recency, and public API quotas would need caching and a backend at scale. A
production version would add more permitted sources (RSS, Reddit/YouTube official APIs
with keys, news APIs), topic following, and an LLM layer for summarising “what changed
today in AI” across sources — that summary layer is where AI adds real value on top of
aggregation.

**Business thinking.** Who: professionals and founders who track a topic but cannot
check five platforms daily. Problem solved: one feed, one topic, every source, newest
first, always linking back to the creator. Revenue: freemium saved topics and alerts,
team workspaces, and API access for companies monitoring their market. It starts as a
reading habit and can grow into a market-intelligence product.

## AI tools used — disclosed honestly

I used an AI assistant (Muse) while building this: to plan which free, permitted APIs
could satisfy “real data, no dummy listings”, to draft and iterate the single-page
HTML/CSS/JavaScript, to debug the Nominatim 403 and Overpass slowness and add the
fallbacks, and to help structure this note. I reviewed the approach, the data sources
and the trade-offs, and the prototypes were tested against the live APIs (real
pharmacies near HITEC City, Hyderabad; current Hacker News and DEV posts for “AI”).
No AI-generated or dummy business/post data is shown anywhere — every card comes from
the live APIs at search time.

## How to run

Open `index.html` in any modern browser (double-click works), or serve the folder with
`python3 -m http.server` and open `http://localhost:8000`. Internet is required because
all data is live. Geolocation needs browser permission and, on some browsers, a secure
(https/localhost) page; typing a place always works. See `README.md` for details.
