# TheStatsAPI (thestatsapi.com): shot-level data, xG, pricing and coverage (researched 2026-12-19)

Method note: thestatsapi.com and football-data.co.uk could not be fetched directly from this environment (DNS/proxy block). I used three kinds of source. (1) Web-search snippets of vendor pages. (2) Two verbatim copies of TheStatsAPI's own `llms.txt` / OpenAPI-derived reference that developers committed to public GitHub repos, downloaded from raw.githubusercontent.com: [hemanz21/matchpulse .claude/llms.md](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md), which is newer, and [Yorian-melki/wc2026-forecast-lab thestatsapi_llms.txt](https://github.com/Yorian-melki/wc2026-forecast-lab/blob/HEAD/data/raw/provider_docs/thestatsapi_llms.txt), which is older. Both are copies of the vendor's docs. (3) Independent hands-on probe reports from developers who held trial keys, which are the closest thing to independent verification available. The original page is TheStatsAPI's [llms.txt](https://www.thestatsapi.com/docs/llms.txt) / [llms-full.txt](https://www.thestatsapi.com/docs/llms-full.txt).

## 1. Shotmap endpoint: fields, coordinates, sample JSON

### Takeaway
`GET https://api.thestatsapi.com/api/football/matches/{match_id}/shotmap` returns one record per shot. Each record has per-shot xG, x/y on a 0–100 normalised pitch, minute, player, team, result, situation, body part, goal-mouth location and 3D goal-mouth coordinates, block coordinates, goalkeeper, and boolean flags. The response also includes a team non-penalty xG summary. The docs show **no per-shot xGOT and no assist/passer field**.

### Cited Findings
- Endpoint description (vendor docs): "Retrieve every shot taken in a match, along with per-shot metadata (xG, body part, situation, coordinates, derived flags) and an aggregated non-penalty xG summary for both teams." An optional `player_id` query parameter filters to one player. Base URL `https://api.thestatsapi.com/api`, Bearer-token auth. — [TheStatsAPI docs copy (matchpulse llms.md)](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- **Shot schema fields (vendor docs):** `id` (e.g. `sh_4812`), `player_id`, `player_name`, `team_id`, `team_name`, `x` ("Normalized X coordinate (0–100 scale)"), `y` ("Normalized Y coordinate (0–100 scale)"), `minute` (integer), `result` ("Normalized result label (goal, saved, miss, block, post, …)"), `expected_goals` (number|null, "Per-shot expected goals (xG)"), `situation` (e.g. `regular`), `body_part` (e.g. `right_foot`), `goal_type` (goals only, e.g. regular/own), `goal_mouth_location` (e.g. `high_left`), `goal_mouth_coordinates` {x,y,z}|null, `block_coordinates` {x,y,z}|null, `is_blocked_shot`, `blocked_by_player_id`, `goalkeeper` {id,name}|null, `is_goal`, `is_on_target`, `is_headed`, `is_outside_box`, `is_penalty`. Top level: `match_id`, `event` {id, home_team_id, away_team_id}, `data` [Shot], `np_xg_summary` {live:{home_team,away_team}, stored:{home_team,away_team}}. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- Sample JSON (vendor docs example): `{"id":"sh_4812","player_id":"pl_29627593","player_name":"Mohamed Salah","team_id":"tm_0406","team_name":"Liverpool","x":62.1,"y":88.3,"minute":24,"result":"goal","expected_goals":0.47,"situation":"regular","body_part":"right_foot","goal_type":"regular","goal_mouth_location":"high_left","goal_mouth_coordinates":{"x":…,"y":…,"z":…},"block_coordinates":{…},"is_blocked_shot":…,"blocked_by_player_id":"pl_08984824","goalkeeper":{"id":…,"name":"Manuel Neuer"},"is_goal":…,"is_on_target":…,"is_headed":…,"is_outside_box":…,"is_penalty":…}` plus `"np_xg_summary":{"live":{"home_team":1.45,"away_team":0.82},"stored":{…}}`. The example itself is internally inconsistent: x=62.1 for a goal, with a GK id equal to Salah's id. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- **Coordinate convention (vendor guide):** "Every shot is drawn as if attacking the same goal. x runs from 0 at that goal line to 100 at the shooter's own goal line (the edge of the box is 16.5). y runs across the pitch, with 50 at the centre of the goal." So x is the distance from the attacked goal line as a percentage of pitch length, and it is not in metres. — [TheStatsAPI guide: player and team stats, xG, shotmaps](https://www.thestatsapi.com/docs/guides/player-and-team-stats) (search snippet)
- The older docs copy used `"high-left"` (hyphen). The newer copy uses `"high_left"` (underscore), so enum formatting has changed between versions. — [older copy](https://github.com/Yorian-melki/wc2026-forecast-lab/blob/HEAD/data/raw/provider_docs/thestatsapi_llms.txt) vs [newer copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- A shotmap exists only when the match has `shotmap_available: true`. `shotmap_available` can be false while `xg_available` is true, i.e. team xG exists but there are no shots. `expected_goals` is null when there is no xG. — [TheStatsAPI xG blog](https://www.thestatsapi.com/blog/xg-api-football); [guide](https://www.thestatsapi.com/docs/guides/player-and-team-stats) (search snippets)
- Match objects also carry an `xg_quality` field, observed values including `"none"`, next to `xg_available` and `shotmap_available`. — [GitHub repo with live API responses (horsefootballtips-byte/t1-statsapi-bridge)](https://github.com/horsefootballtips-byte/t1-statsapi-bridge) (code-search fragment)
- Independent: a trial user's tests asserted that real shotmap responses carry per-shot xG and x/y coordinates, and the user extracted them for WC2026 matches. — [Yorian-melki/wc2026-forecast-lab tests](https://github.com/Yorian-melki/wc2026-forecast-lab) (code-search fragment). A second independent probe reported "per-shot xG + pitch coordinates, `sh_` ids". — [VerveQ probe report 2026-07-28](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md)

### Inferences
- The field set closely mirrors Sofascore's public shotmap model: goalMouthLocation such as "high-left", goalMouthCoordinates x/y/z, blockCoordinates, situation "regular", the 0–100 x-from-goal convention, and `player-name-pl_…` slugs. The docs repeatedly refer to an "upstream feed". This is an inference and not confirmed. If true, the xG is not TheStatsAPI's own model; it would be the upstream provider's (Sofascore displays Opta xG). It would also mean there may be upstream licensing exposure for a commercial product.
- Sofascore's own shotmap includes xGOT. TheStatsAPI's documented schema does not expose xGOT. If the user needs xGOT per shot, the docs do not show TheStatsAPI providing it.
- No assist/passer field appears on shots, so shot-assist linkage (xA at shot level) would need joining with the timeline, which may not support it.

### Gaps
- No official statement of who produces the xG model, or of its methodology or calibration.
- I could not confirm whether `situation` enumerates set-piece, corner, fast-break and penalty values. A community data dictionary shows `free-kick` as an example value ([jvmello/world-cup-analytics data dictionary](https://github.com/jvmello/world-cup-analytics/blob/master/docs/thestatsapi_data_dictionary.csv), search snippet).
- I found no real (non-example) EPL shotmap JSON payload in public repos within the time budget.

## 2. Other endpoints carrying xG; xGOT / xA / npxG

### Takeaway
xG appears at match level (`/stats` → `overview.expected_goals`, plus `np_expected_goals`) and at player-match level (`/player-stats` → `expected_goals`, `np_expected_goals`, `expected_assists`), as well as on shots. The documented player-season stats response shows shots but no xG fields. xGOT is not documented anywhere. Goalkeeper `goals_prevented` exists at match level.

### Cited Findings
- `/football/matches/{id}/stats` returns `overview.expected_goals.all.{home,away}` (also halves) and `np_expected_goals`. The docs say npxG is "`null` when neither stored npxG nor a non-penalty shot-xG fallback exists — never a fabricated `0`". There is a `goalkeeping.goals_prevented` stat. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- `/football/matches/{id}/player-stats` shooting block: `goals, total_shots, shots_on_target, shots_off_target, blocked_shots, big_chances_created, expected_goals, expected_assists, np_expected_goals`. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md). Independently observed in a trial: "`expected_goals`, `np_expected_goals`, `expected_assists`". — [VerveQ probe](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md)
- Live endpoints exist: `/matches/{id}/live-stats`, `/live-player-stats` and `/live-timeline`. Live stats are "kept separate from post-match canonical totals", and the shotmap has a `np_xg_summary.live` block. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- `/football/players/{player_id}/stats` (season, needs `season_id`) shows `total_shots`, `shots_on_target` and `shots_off_target` in the documented example. I found no xG field in that example. — [TheStatsAPI docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)
- An independent trial user noted that TheStatsAPI's team xG "shares Highlightly's upstream (not independent)". — [Yorian-melki/wc2026-forecast-lab provider module](https://github.com/Yorian-melki/wc2026-forecast-lab) (code-search fragment, developer opinion)

### Inferences
- Season xG aggregates would probably need to be computed by summing player-match or shot rows yourself, which is fine for an xG product.
- The claim that xG comes from an upstream shared with Highlightly backs up the view that TheStatsAPI resells or normalises a third-party feed rather than running its own xG model.

### Gaps
- I found no documentation of xGOT, xGChain or post-shot models. No official statement says whether xG is proprietary.

## 3. Plans, prices, limits, trial, commercial terms

### Takeaway
There are three flat USD plans: Starter $50/month (100k requests/month), Growth $129/month (500k), and Scale $379/month (5M). Vendor pages say all endpoints, including xG and shotmap, are on every plan. A 7-day free trial is offered; independent users report trial keys capped at about 500 requests total and throttled to 30 requests per minute. Commercial use within your own product is allowed. Redistribution of raw data is forbidden.

### Cited Findings
- Prices: Starter **$50/mo**, 100,000 req/mo; Growth **$129/mo**, 500,000 req/mo; Scale **$379/mo**, 5,000,000 req/mo, with dedicated support and an SLA. Each plan has a 7-day free trial, and all endpoints are included. Player-prop odds are a separate add-on at $50/mo (£37/€43). (Prices as shown on the vendor site in late 2026 search snippets.) — [TheStatsAPI homepage](https://www.thestatsapi.com/); [TheStatsAPI vs Sportmonks blog](https://www.thestatsapi.com/blog/thestatsapi-vs-sportmonks)
- Independent confirmation, dated 2026-07-28: "Published pricing is Starter $50 / 100k / 120 rpm, Growth $129 / 500k / 300 rpm, Scale $379 / 5M / 1000 rpm." — [VerveQ probe](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md). A third-party review lists the same Scale terms and says prices were last checked 2026-10-13. — [mindber.com review](https://mindber.com/en/products/thestatsapi)
- **Rate limits conflict:** the homepage says 120/300/1,000 requests per minute, while several vendor blog and comparison pages say 30/60/300. — [homepage](https://www.thestatsapi.com/) vs [blog pages](https://www.thestatsapi.com/blog/best-football-api) (search summary)
- Independent: trial headers showed `x-ratelimit-limit: 30` per minute, "matching no documented tier". The same probe found "No monthly-pool header exists at all", so the monthly quota cannot be checked from the API. — [VerveQ probe](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md)
- Independent: a trial had "a quota of 500 requests in total", fully used by 2026-12-08. — [Mnemba-Tips provider notes](https://github.com/aidanshamte/Mnemba-Tips/blob/HEAD/docs/providers/thestatsapi.md). Another user noted that live in-progress stats were "not on the trial plan". — [wc2026-forecast-lab](https://github.com/Yorian-melki/wc2026-forecast-lab) (code fragment)
- Terms: data is licensed for use inside your own applications. Reselling, sublicensing or commercially redistributing raw data is prohibited, as are bulk republication as a dataset or feed and building a competing data service. — [TheStatsAPI Terms](https://www.thestatsapi.com/terms) (search summary). A marketing FAQ says "all plans support commercial use". — [Sports news use-case page](https://www.thestatsapi.com/use-cases/sports-news-api)
- Independent: one trial user flagged that "the provider's written permission to keep this data after the trial has not yet been recorded", so data retention after the trial is unclear. — [Mnemba-Tips notes](https://github.com/aidanshamte/Mnemba-Tips/blob/HEAD/docs/providers/thestatsapi.md)

### Inferences
- For 7 leagues, roughly 2,600 matches a season: a full-history shot backfill is about 1 request per match for the shotmap, plus match lists. Starter (100k/mo) easily covers this, along with daily operations. Rate limits, not the monthly pool, set the backfill speed.
- The "monthly pool" is a request count per calendar month. No pooling or rollover mechanics were found.

### Gaps
- Annual pricing and discounts were not found. Currency is USD on the main pages, with GBP/EUR shown for the add-on.
- I found no explicit statement on whether displaying xG or shot maps in a paid consumer product needs attribution.

## 4. League coverage and history; latency

### Takeaway
TheStatsAPI claims 150 competitions by default and up to 1,196 on request. Its own pages contradict each other on this: one says 80 and others say 1,000+. An independent probe found 98.7–100% xG coverage for 2025/26 in all top-5 leagues, with player-stats history from 2018/19 for the EPL and from 2020/21 for the other four. Championship and Eredivisie xG/shotmap depth is unverified. TheStatsAPI loads a new season only once it starts: the 26/27 season was missing in late July, but LaLiga 26/27 was present by December.

### Cited Findings
- Coverage claims: "150 competitions by default, up to 1,196 on request" — [homepage](https://www.thestatsapi.com/). The coverage page says "80 competitions by default", while the buyer guide and xG page say "1,000+". — [coverage page](https://thestatsapi.com/coverage); [xG page](https://www.thestatsapi.com/football/xg) (search summary). xG is "available for most top-tier competitions … check the xG column" — [coverage](https://thestatsapi.com/coverage)
- Coverage tooling: `/coverage/leagues/{competition_id}` gives per-season coverage including xG percentages. There is also a list-by-competition view with `data_type=xg` or `player_stats`. — [coverage concepts doc](https://www.thestatsapi.com/docs/concepts/coverage.md); [guide](https://www.thestatsapi.com/docs/guides/player-and-team-stats) (search snippets)
- **Independent probe (2026-07-28):** EPL `comp_3039` had 8 seasons loaded (18/19 → 25/26), with the coverage endpoint listing 33 EPL season entities back to 93/94. LaLiga `comp_8814`, Serie A `comp_5840`, Bundesliga `comp_4643` and Ligue 1 `comp_0256` had 6 seasons each (20/21 → 25/26). For 25/26 xG coverage was "98.7–100%" and lineups and player stats 99.7–100%. 2026/27 had not yet been loaded at that point. LaLiga is named "LaLiga", and `search=La Liga` returns zero results. — [VerveQ probe](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md). Note that "loaded seasons" here referred to the season list. Shotmap depth per season was not measured.
- Independent (2026-12-08): LaLiga 26/27 (`sn_8407970`) and UCL 26/27 data were present, with xG in team stats for all 94 sampled matches. The full EPL 25/26 season (380 matches) of team stats was collected. — [Mnemba-Tips notes](https://github.com/aidanshamte/Mnemba-Tips/blob/HEAD/docs/providers/thestatsapi.md)
- Championship: the vendor league page claims 24 seasons of history back to 2002, but says nothing about xG or shotmaps. Eredivisie: the vendor league page claims 28 seasons back to 1998, but again says nothing about xG or shotmaps. — [Championship page](https://www.thestatsapi.com/football/league/championship); [Eredivisie page](https://www.thestatsapi.com/football/league/eredivisie) (search snippets)
- Latency: "live odds and match stats are available during eligible matches, with finalized data verified after full time" (vendor). No numeric post-match latency was found. — [search summary of football-data/TheStatsAPI pages](https://football-data.co.uk/thestatsapi.php). The timeline endpoint returns 409 while a match is live, with live-timeline used instead. — [docs copy](https://github.com/hemanz21/matchpulse/blob/HEAD/.claude/llms.md)

### Inferences
- 25/26 xG at 98.7–100% for the top five is strong evidence that recent top-5 shotmaps exist. Historic depth for shotmaps is probably 2018/19+ for the EPL and 2020/21+ elsewhere, but this has not been verified for shotmaps specifically.

### Gaps
- Shotmap/xG coverage for the Championship and Eredivisie was not verified. Use `/coverage/leagues/{id}` in the trial to check this.
- No post-match finalisation time and no live xG latency figures are published.

## 5. API quality: docs, SDKs, webhooks, SLA, support

### Takeaway
It is a REST polling API with machine-readable docs (`llms.txt`) and an MCP server. No webhooks were found. An SLA is claimed only on Scale and no uptime figure is published. Independent testers rate the data quality highly, but found quirks and some docs examples that are wrong.

### Cited Findings
- Docs are published as llms.txt and llms-full.txt and as .md pages, and there is an MCP server for AI agents. — [llms.txt](https://www.thestatsapi.com/docs/llms.txt); [MCP page](https://www.thestatsapi.com/mcp)
- No webhooks, polling only, according to a competitor's blog (biased source). — [goal-api.com blog](https://goal-api.com/blog/thestatsapi-alternative)
- SLA and dedicated support are claimed for the Scale tier only. — [mindber review](https://mindber.com/en/products/thestatsapi); [homepage](https://www.thestatsapi.com/) (search summary)
- Independent quality notes: "Quality of what *is* served is excellent". IDs are prefixed strings (`mt_`, `pl_`, `tm_`, `comp_`, `sn_`). The docs example for substitution fields "is wrong" and the real semantics are inverted. Timelines do not distinguish penalty or own-goal events, which "are folded into undifferentiated `goal` events". — [VerveQ probe](https://github.com/Darkhouse13/VerveQ/blob/HEAD/research/fantasy/reports/thestatsapi-probe-2026-07-28.md)
- Independent: every response was HTTP 200 and no retries were needed. Corner counts agreed with another provider. Yellow-card counting treats a second yellow as both a yellow and a red. — [Mnemba-Tips notes](https://github.com/aidanshamte/Mnemba-Tips/blob/HEAD/docs/providers/thestatsapi.md)
- Independent: one user's key returned "403 KEY_REVOKED ('no active subscription plan')" and was then reactivated through a trial on the same day. — [wc2026-forecast-lab](https://github.com/Yorian-melki/wc2026-forecast-lab) (code fragment)

### Inferences
- Shots do carry `is_penalty`, so penalties can be identified on the shotmap even though the timeline does not distinguish them.

### Gaps
- No official SDK was found; community clients exist in Python and TypeScript on GitHub. No status page or uptime history was found.

## 6. Vendor comparison pages (vendor-written)

### Takeaway
TheStatsAPI's comparison pages argue that its flat price includes xG and odds, whereas Sportmonks charges for xG and odds as add-ons. Sportmonks' own counter-page makes the opposite case. Both sides are self-interested.

### Cited Findings
- TheStatsAPI vs Sportmonks (vendor): Sportmonks' xG add-on is €24/mo and odds €15, "bringing the total to €138/month before overages". Sportmonks' base tiers are €29 (5 leagues), €99 and €249. TheStatsAPI includes xG "on every plan where available". — [thestatsapi.com/blog/thestatsapi-vs-sportmonks](https://www.thestatsapi.com/blog/thestatsapi-vs-sportmonks) (search summary)
- Third-party figures for Sportmonks xG differ: "from €29 a month" — [sportsjournalism.org](https://sportsjournalism.org/en-us/best-sports-api-providers/football-apis/); "From €78/mo (with xG)" — [footyapps](https://footyapps.com/guide/fbref-alternatives)
- Sportmonks' counter-page (competitor) describes TheStatsAPI as a newer, stats-first API covering 150 competitions by default and claims 2,500+ leagues for Sportmonks. — [sportmonks.com alternatives/thestatsapi](https://www.sportmonks.com/football-api/alternatives/thestatsapi/)
- The xG blog (vendor) advises: "if xG is central to your product, test the exact competition and endpoint before committing." — [xg-api-football blog](https://www.thestatsapi.com/blog/xg-api-football)
- TheStatsAPI vs API-Football (vendor) positions its xG plus free trial against API-Football. — [thestatsapi-vs-api-football](https://www.thestatsapi.com/blog/thestatsapi-vs-api-football) (title and snippet only)

### Inferences
- The vendor's own hedge ("where available", "test the exact competition") suggests xG coverage outside the top leagues is patchy.

### Gaps
- I could not read the full text of the comparison pages because fetches were blocked.

## 7. Football-Data.co.uk relationship

### Takeaway
Football-Data.co.uk hosts a page titled "The Football Stats API promoted by Football-Data". It describes a partnership with TheStatsAPI for people who want a live API service. This looks like a promotional or affiliate arrangement, not a shared data source.

### Cited Findings
- The page title is "The Football Stats API promoted by Football-Data". Football-Data says it is "partnering with TheStatsAPI for those who want a live API service" and covers match data, player stats, fixtures and betting odds (historical, upcoming and in-play), citing "over 1,000 competitions". — [football-data.co.uk/thestatsapi.php](https://football-data.co.uk/thestatsapi.php) (search snippet; a direct fetch failed with DNS block)
- TheStatsAPI's homepage URLs carry `?via=` referral parameters, e.g. `?via=joseph`, `?via=hwnjyf`, which points to an affiliate programme. — [search results listing thestatsapi.com/?via=…](https://thestatsapi.com/?via=joseph)

### Inferences
- Football-Data.co.uk is probably an affiliate or promoter. Its endorsement is not independent validation of xG quality.

### Gaps
- No discount code, commercial terms of the partnership, or exact page wording could be read, because a direct fetch was blocked.
