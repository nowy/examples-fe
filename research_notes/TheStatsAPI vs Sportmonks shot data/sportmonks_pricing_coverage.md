# Sportmonks Football API: pricing, coverage, xG and reliability (as of Dec 2026)

Method note: direct fetches of sportmonks.com and docs.sportmonks.com failed in this environment (DNS blocked: both hosts must be allowed in the session's network settings before they can be fetched). Everything below comes from web-search snippets of those pages plus third-party pages. Search snippets can be paraphrased, so check prices on the live pricing page or in MySportmonks before signing up. All prices are EUR, excluding VAT, monthly unless stated otherwise.

## Q1. Base plans, league counts, rate limits, history

### Takeaway
Sportmonks now uses four league-count plans: Starter €29 (5 leagues), Growth €99 (30), Pro €249 (120) and Enterprise (custom, all leagues). You choose any leagues; there is no "European" or "Worldwide" plan any more. Yearly billing is 20% cheaper. Starter allows 2,000 calls per entity per hour. Only the last three seasons are included; older history is a one-off add-on.

### Cited Findings
- Changelog dated 2026-03-09: Starter €29/mo for 5 leagues, Growth €99/mo for 30 leagues, Pro €249/mo for 120 leagues. All plans have a 14-day free trial, and yearly billing is 20% off — [Sportmonks changelog via search](https://docs.sportmonks.com/v3/changelog/changelog)
- Growth is €99/mo (€79 paid yearly) for any 30 leagues. Pro is €249/mo (€199 yearly) for any 120 leagues. Enterprise is custom for all 2,300+ leagues. Other sources give 2,200+ and 2,500+, so the Enterprise league count is unsettled — [sportsapis.dev review](https://sportsapis.dev/apis/sportmonks); [11.football](https://11.football/tools/sportmonks); [Sportmonks alternatives page](https://www.sportmonks.com/football-api/alternatives/)
- Leagues are picked freely ("pick any 5 leagues worldwide" on Starter). I found no Europe-only SKU. The old European/Worldwide plans have been replaced — [Sportmonks football API page via search](https://www.sportmonks.com/football-api/)
- The "new pricing setup" blog introduced four core plans (Starter, Growth, Pro, Enterprise). It moved odds and historical data out of the core plans into add-ons, sells some add-ons as bundles, and moves existing subscribers over gradually — [Introducing our new pricing setup](https://www.sportmonks.com/blogs/introducing-our-new-pricing-setup/)
- Extra-league add-ons: Starter +1 league for €4/mo, Growth +5 leagues for €14/mo, Pro +10 leagues for €19/mo — [same blog](https://www.sportmonks.com/blogs/introducing-our-new-pricing-setup/)
- Rate limits apply per entity (Fixture, Team, Player…), not per endpoint, and each hour starts from the first request. Starter has 2,000 calls/entity/hour; the plan tiers are 2,000 / 2,500 / 3,000. Extra calls can be bought, and one aggregator says from €29/mo (unverified) — [Rate limit docs](https://docs.sportmonks.com/v3/api/rate-limit); [Sportmonks pricing page via search](https://www.sportmonks.com/football-api/plans-pricing/)
- Data older than three seasons is a one-time add-on on Starter, Growth and Pro, and included only on Enterprise. No price was found — [pricing page via search](https://www.sportmonks.com/football-api/plans-pricing/); [sportsapis.dev](https://sportsapis.dev/apis/sportmonks)
- A free plan covers the Danish Superliga and Scottish Premiership with no card and no expiry. Trials reportedly need a card — [Sportmonks products page via search](https://www.sportmonks.com/products/); [sportsapis.dev](https://sportsapis.dev/apis/sportmonks)

### Inferences
- The 7 target leagues (PL, La Liga, Serie A, Bundesliga, Ligue 1, Championship, Eredivisie) fit either Starter plus 2 extra leagues (€29 + 2×€4 = €37/mo, if the +1 add-on can be bought twice) or Growth (€99/mo, which leaves 23 spare league slots).
- The 3-season history cap barely matters for xG, because xG only exists from 2024/25 anyway (see Q2).

### Gaps
- Whether the Starter "+1 league" add-on can be stacked (bought twice). Confirm with sales.
- Price of the historical-data add-on and the extra-calls add-on.
- Which rate-limit tier (2,500 or 3,000) belongs to Growth and which to Pro. Not confirmed from snippets.

## Q2. xG add-ons: price, contents, league coverage, history, shot-level availability

### Takeaway
xG is a paid add-on: Basic (post-match) costs €19 / €69 / €99 on Starter / Growth / Pro, and Advanced (live) costs €199 / €299 / €399. **Sportmonks' own docs say shot-level xG values are NOT available in either add-on.** Its xG is team-level and player-level per fixture. All 7 target leagues appear in the xG coverage list, and xG starts from 2024/25.

### Cited Findings
- **Prices (official coverage doc):** xG Basic €19 Starter / €69 Growth / €99 Pro. xG Advanced €199 Starter / €299 Growth / €399 Pro. Bundles with Pressure Index: Basic+PI €24 / €84 / €114; Advanced+PI €204–€414 — [Sportmonks docs, xG coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Conflicting price:** the Sportmonks xG Data API marketing page says Basic is "from €15 per month, paid yearly" and Advanced "€159/mo paid yearly". This matches the 20% yearly discount (€19×0.8 ≈ €15; €199×0.8 ≈ €159), so **the figures agree: they are monthly vs yearly billing** — [xG Data API page](https://www.sportmonks.com/football-api/xg-data/)
- A Sportmonks blog gives Basic "from €19/month" and Advanced "from €199/month", paid monthly, excluding VAT and the base plan — [Sportmonks xG blog](https://www.sportmonks.com/blogs/how-to-predict-expected-goals-with-sportmonks-data/)
- **Resolving the €24 figure:** TheStatsAPI's comparison blog quotes "xG metrics (€24)". That equals the Starter **xG Basic + Pressure Index bundle**, not xG on its own. A neutral directory quotes "xG and pressure index add-on from €29", which matches no official figure. Both are vendor or third-party pages and are probably outdated or bundle prices — [TheStatsAPI vs Sportmonks (vendor-written by TheStatsAPI)](https://www.thestatsapi.com/blog/thestatsapi-vs-sportmonks); [Sportmonks docs coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Basic vs Advanced:** Basic gives "access to all xG statistics immediately after match completion". Advanced adds real-time xG during live matches. Both tiers cover the same leagues — [Sportmonks docs coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- One snippet mentions three packages: "Basic … 12 hours post-match, Standard … post-match, Advanced … live". This is probably older doc text and conflicts with the current two-tier Basic/Advanced setup — [Sportmonks xG coverage (search snippet)](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Metric types:** per-fixture, per-team xG, xGoT, xPTS, xGD, xGP and xGA, plus npxG, set-play xG and open-play xG at fixture/team level. Player-level xG is also included. The marketing page claims "13 xG metrics per fixture and player" — [Sportmonks docs coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage); [Statistics types](https://docs.sportmonks.com/v3/definitions/types/statistics); [xG Data API page](https://www.sportmonks.com/football-api/xg-data/)
- **SHOT-LEVEL xG — NOT AVAILABLE per docs:** "Shot-level xG values and an xG timeline during the match are not available in either add-on." The endpoints return team and player totals, not individual shot probabilities or coordinates — [Sportmonks docs, xG coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Conflict:** the Premier League API marketing page says "every shot you query gets its own xG value between 0 and 1". The glossary describes a per-shot model (penalty ≈ 0.79 xG). These describe how the model works, not the API output. The docs are more specific and say no shot-level xG — [Sportmonks PL xG page](https://www.sportmonks.com/football-api/premier-league-api/xg-expected-goals/); [NPxG glossary](https://www.sportmonks.com/glossary/non-penalty-xg/)
- **League coverage:** the xG coverage list includes the Championship (ID 9), Eredivisie (ID 72), Eerste Divisie (74) and Bundesliga (82), with recent additions such as Serie B, Ligue 2, the Greek Super League, Ekstraklasa and the Russian PL. The xG Data page says it covers "Eredivisie and 40+ other leagues". The top-5 leagues are featured in Sportmonks' own xG pages, for example the PL xG page — [Sportmonks docs coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage); [Eredivisie API page](https://www.sportmonks.com/football-api/eredivisie-api/); [PL xG page](https://www.sportmonks.com/football-api/premier-league-api/xg-expected-goals/)
- **History:** "Expected Goals (xG) data is available starting from the 2024 season onward. xG metrics were not collected or generated for seasons prior to 2024." The coverage page also says being listed does not guarantee data back to 2024/25 for every competition — [Sportmonks FAQ](https://www.sportmonks.com/faq/); [Sportmonks docs coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)

### Inferences
- The price conflicts are resolved. €19/€69/€99 (Basic) and €199/€299/€399 (Advanced) are the current monthly list prices. €15 and €159 are the same prices billed yearly. €24 is the Starter Basic+Pressure Index bundle.
- **For a shot-map product, Sportmonks' xG add-on does not deliver what is needed.** It gives no per-shot xG and no per-shot coordinates (see Q3), so a shot map cannot be built from it. The user's belief that the Sportmonks API "has shot-level data" is contradicted by Sportmonks' own docs.
- xG history covers about 2.5 seasons (2024/25, 2025/26, 2026/27 in progress).

### Gaps
- I could not open the coverage table to confirm each of PL (ID 8), La Liga (564), Serie A (384) and Ligue 1 (301) row by row. Search snippets confirm the Championship, Eredivisie and Bundesliga explicitly. The top-5 leagues are very likely covered given Sportmonks' own PL/top-league xG pages, but this is not verified verbatim.
- Whether the xG add-on covers all leagues on the plan, or only xG-supported leagues among the chosen ones (presumably the latter).

## Q3. Other add-ons: ballCoordinates, Pressure Index, odds, predictions

### Takeaway
ballCoordinates is **not a shot map**. It gives raw ball positions sampled 6–12 times a minute, not linked to events or players, for select top leagues only. Shot events have no x/y. Pressure Index costs about €9–€29/mo; Premium Odds about €129/mo; a cheaper odds/predictions bundle (about €15 on Starter) is cited only by a competitor.

### Cited Findings
- The Events include states "event objects do not include pitch coordinates (x/y)" and points to ballCoordinates for pitch position — [Events docs](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/events)
- ballCoordinates holds raw ball x/y positions "captured 6–12 times per minute, independent of which player is involved", on a normalised scale (x 0.01–1.01, y −0.02–1.02). It is not linked shot by shot to events, so you would have to align timestamps yourself — [ballCoordinates docs](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/ballcoordinates); [Sportmonks xG-modelling blog](https://www.sportmonks.com/blogs/modeling-expected-goals-xg-from-match-event-data/)
- A Sportmonks guide says the events endpoint does not return per-shot coordinates, and that building coordinate features means supplementing it with ballCoordinates "or an external shot coordinates source" — [Sportmonks xG-modelling blog](https://www.sportmonks.com/blogs/modeling-expected-goals-xg-from-match-event-data/)
- ballCoordinates is available "only for select top-tier leagues and fixtures" and may be premium or delayed. The v3 launch post said it would be added to plans with advanced data features. I found no separate price — [Sportmonks v3 launch blog](https://www.sportmonks.com/blogs/new-football-api-version-3-0-live/); [ballCoordinates docs](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/ballcoordinates)
- A pass-map blog says passing events carry location_x/y and pass_end_x/y "where tracking data is available", for leagues with optical tracking. It says nothing about shots, and it conflicts with the Events docs — [Sportmonks pass map blog](https://sportmonks.com/blogs/pass-map-football)
- Pressure Index add-on: about €9–€29/mo depending on base plan. Bundled with xG Basic it costs €24 / €84 / €114 — [Sportmonks pressure index page](https://www.sportmonks.com/football-api/football-pressure-index); [Pressure Index docs](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/pressure-index)
- Premium Odds Feed: "from €129/month" (140+ bookmakers, 42 markets), per third-party pages. TheStatsAPI's blog quotes "Odds + Predictions €15/mo" (vendor-written, unverified) — [sportsapis.dev](https://sportsapis.dev/apis/sportmonks); [TheStatsAPI blog (vendor)](https://www.thestatsapi.com/blog/thestatsapi-vs-sportmonks)

### Inferences
- Building a shot map from ballCoordinates would need fragile timestamp matching between a sparse ball sample (every 5–10 s) and the shot event's minute, on top of uncertain league coverage. That is not production-grade.

### Gaps
- An official ballCoordinates price or tier, and its league list.
- An official predictions add-on price.

## Q4. Reliability and maturity

### Takeaway
Sportmonks is a small, privately held Dutch company (about 11–60 staff) that claims 30,000+ developers. Third-party reviews are generally positive. I found no independent Trustpilot, G2 or Reddit complaint data, and no public SLA.

### Cited Findings
- Sportmonks B.V. is registered in the Netherlands, with offices in Deventer and Cornjum, many remote staff, and private ownership. One SourceForge listing says UK and one careers aggregator says Belgium; both conflict with this — [Sportmonks about page](https://www.sportmonks.com/about-sportmonks/); [SourceForge](https://sourceforge.net/software/compare/API-Football-vs-Sportmonks/)
- Headcount: LinkedIn says 11–50, Tracxn says 23 (Sept 2026), and one aggregator says about 60 — [LinkedIn](https://www.linkedin.com/company/sportmonks); [Tracxn](https://tracxn.com/d/companies/sportmonks/__o78DkAk_1PhjhQzpNOsJO99bZkz4SIwkMOsft7CF2eA)
- Claims to be trusted by 30,000+ developers, and shows case studies such as Fine Line (self-reported) — [Sportmonks football API page](https://www.sportmonks.com/football-api/)
- Editorial scores: 9.1/10, 4.3/5 and 9.4/10 (sportsapi.co.uk; an editorial fit score, not user reviews) — [sportsapi.co.uk](https://sportsapi.co.uk/providers/sportmonks/); [apibetting.com](https://www.apibetting.com/providers/sportmonks)
- Support: claims a median first reply under 2 hours in working hours, support 7 days a week, and a data-validation team — [Contact support page](https://www.sportmonks.com/contact-support/)
- Latency: claims about 15 s typical event-to-API latency — [Integrity support page](https://www.sportmonks.com/integrity-support/)
- Known friction (vendor docs): a 200 response with empty fields usually means the data is not in your plan, includes are missing, or filters are too strict. Polling every 10 s may miss values. Sportmonks gives two slightly different league counts on different official pages — [Error codes](https://docs.sportmonks.com/v3/api/error-codes); [API FAQ](https://docs.sportmonks.com/v3/api-faq); [apibetting.com](https://www.apibetting.com/providers/sportmonks)

### Inferences
- Sportmonks is mature, with years of operation and a well-known developer API, but it is small. Its xG product is recent (2024+), so long-run xG accuracy is unproven.

### Gaps
- Trustpilot or G2 rating: no Sportmonks listing surfaced in search. Company founding year: not found (it is commonly cited as the 2010s, but I have no source, so I don't assert it).
- Any published uptime SLA (none found for non-Enterprise plans).
- Independent validation of xG accuracy, or user complaints on Reddit (none surfaced).

## Q5. Data provenance and estimated total monthly cost

### Takeaway
Sportmonks presents xG as a proprietary in-house model, but does not disclose whether its underlying event data is collected in-house or licensed. For the 7 leagues with post-match xG, the cheapest setup is about €56/mo (Starter + 2 leagues + xG Basic). The realistic Growth setup is €168/mo. Live xG costs €236–€398/mo. **None of these include per-shot xG or shot coordinates.**

### Cited Findings
- xG is listed as one of Sportmonks' proprietary metrics, alongside Pressure Index and Predictions. Collection of the underlying data is not described — [xG Data API page](https://www.sportmonks.com/football-api/xg-data/)
- Support says data reports are checked "against the source feeds", which implies upstream feeds, though they are not named — [Contact support page](https://www.sportmonks.com/contact-support/)

### Cost estimate (built from the cited prices above, monthly billing, excluding VAT)
| Setup | Calculation | €/month |
|---|---|---|
| Starter + 2 extra leagues + xG Basic | 29 + 4 + 4 + 19 | **€56** |
| …same with PI bundle instead of xG Basic | 29 + 8 + 24 | €61 |
| …yearly billing (−20% on base; xG €15) | ≈ 23.2 + 8 + 15 | ≈ €46 |
| Growth (30 leagues) + xG Basic | 99 + 69 | **€168** (≈ €79 + €55 ≈ €134 yearly, assuming 20% off the add-on too) |
| Starter + 2 leagues + xG Advanced (live) | 37 + 199 | €236 |
| Growth + xG Advanced (live) | 99 + 299 | €398 |
| Add Premium Odds (if needed) | +129 | — |

### Inferences
- If shot-level xG and shot locations are a hard requirement, Sportmonks cannot meet it at any listed price, according to its own docs. The comparison with TheStatsAPI should focus on whether TheStatsAPI really returns per-shot xG with x/y, rather than on price.
- TheStatsAPI's "€138/mo Sportmonks" figure (vendor-written) mixes odds and bundle prices and does not match the official breakdown.

### Gaps
- Whether the extra-league add-on can be stacked on Starter. If not, Growth at €168/mo is the floor for 7 leagues plus xG.
- VAT treatment, and whether the yearly discount applies to add-ons.
- Whether Enterprise or custom deals offer shot-level xG or coordinates. Not documented; ask sales.
