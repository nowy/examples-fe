# Sportmonks Football API v3: shot-level xG and shot locations (as of Dec 2026)

Method note: docs.sportmonks.com and www.sportmonks.com could not be fetched directly from this environment (network proxy blocked both), and the third-party GitHub repos found were not readable either. **Every finding below comes from web-search result snippets and search-engine summaries of those pages, not from pages I read in full.** Quotes are as the search tool gave them. Verify the key lines on the live pages before making a purchase decision.

## Q1. What do xG Basic / xG Advanced include, and what does "shot-level values" mean? (the contradiction)

### Takeaway
Sportmonks' own **docs say no**: neither xG add-on includes shot-level xG. Both give team-level and player-level (per-match) aggregates. Basic is post-match. Advanced adds live updates. The "every shot gets a value" wording comes from **marketing/blog** copy. It describes how the xG model works (each shot is scored 0–1 internally, then summed). It does not describe a per-shot record that the API returns.

### Cited Findings
- **Confirmed in docs:** the xG Coverage guide says Basic includes "Expected Goals (xG) for each team, player-level xG data" and that "Shot-level xG values and an xG timeline during the match are not available in either add-on." — [Sportmonks docs: Expected → Coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Confirmed in docs:** xG Basic is "Access to all xG statistics immediately after match completion (€19–€99 depending on your base plan)". xG Advanced is "Real-time xG statistics during live matches plus all post-match data (€199–€399 depending on your base plan)". Per-plan prices as the search summary gave them: Basic €19 (Starter), €69 (Growth), €99 (Pro); Advanced €199 / €299 / €399. — [Coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Confirmed in docs:** the GET Expected by Player (lineups) endpoint returns full per-player values, not per-chance values. The docs say you won't see expected values per chance, only the full values per player. Fields: player_id, lineup id, type_id, value. — [Expected → Endpoints tutorial](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/endpoints); [GET Expected by Player](https://docs.sportmonks.com/v3/beta-documentation/expected-goals/endpoints/get-expected-by-player). The search tool flagged the tutorial page as roughly 2 years old.
- **Marketing claim:** the xG pricing blog reportedly says "every shot gets a value between 0 and 1" and that Basic "delivers all xG metrics directly after a match has ended". — [Sportmonks blog: xG pricing explained](https://www.sportmonks.com/blogs/xg-pricing-explained/). I could not get the verbatim phrase "shot-level values" from the page.
- **Marketing claim:** another Sportmonks article says it provides "pre-calculated xG values for every shot in every match across 2,500+ leagues". — [Sportmonks blog: how to predict expected goals with Sportmonks data](https://www.sportmonks.com/blogs/how-to-predict-expected-goals-with-sportmonks-data/)
- **Sportmonks blog, more recent, agrees with the docs:** the xG endpoints "return team and player totals, not individual shot probabilities or coordinates". — this came from a search summary that cited [xG meaning / how to use xG data with Sportmonks](https://www.sportmonks.com/blogs/how-to-use-xg-data-with-sportmonks-football-api/)
- **Sportmonks FAQ:** if you need shot-level data, "use a verified shot-level source that supports your calculation". — [Sportmonks FAQ](https://www.sportmonks.com/faq/)
- **Conflicting docs:** the older Expected (xG) endpoint page describes three tiers: Basic gives xG 12 hours after the match, Standard right after, Advanced in real time. The newer Coverage page has two tiers, with Basic immediately after the match. — [Expected (xG) endpoint page](https://docs.sportmonks.com/football/endpoints-and-entities/endpoints/expected-xg) vs [Coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- **Conflicting marketing prices:** the xG Data API page shows "€15 per month, paid yearly" for Basic and €159 for Advanced. A third-party page cites €39 / €269. TheStatsAPI (a competitor) says "from €24/month". — [xG Data API](https://www.sportmonks.com/football-api/xg-data/); [apis.io Sportmonks plans](https://apis.io/plans/sportmonks/sportmonks-plans-pricing/); [TheStatsAPI blog](https://www.thestatsapi.com/blog/sportmonks-alternative)

### Inferences
- How the contradiction resolves: "shot-level" in the marketing copy describes the **model's granularity**. Sportmonks scores each shot internally and aggregates the values. It is not an API deliverable. The docs explicitly exclude shot-level values from both tiers, so the docs win.
- Pricing pages disagree with each other: monthly vs yearly billing, old vs new tiers. Treat every price as indicative until checked on the live pricing page.

### Gaps
- I did not get the exact wording of "shot-level values" on the xg-pricing-explained blog, because the page could not be fetched.
- Publish and update dates for the Coverage page are unconfirmed. The search tool described it as the most recent source.

## Q2. Does any endpoint or include return individual shots with x/y, xG, xGOT, outcome, player and minute?

### Takeaway
**No.** Nothing in the documented API returns individual shots with coordinates and per-shot xG.
- **Events** gives shot-type events: player, minute and sub-type (body part / method), but no x/y.
- **ballCoordinates** gives sampled ball x/y with timers, not linked to a player or a shot. Coverage is limited and plan-gated.
- **xG endpoints** give only team and player aggregates.

### Cited Findings
- **Confirmed in docs:** "Event objects do not include pitch coordinates (x/y)". The docs point to ballCoordinates for pitch position, which is not linked to a specific player. — [Events include tutorial](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/events)
- **Sportmonks blog:** the events endpoint does not return per-shot coordinates. Shot sub-type (body part / method: left foot, right foot, header) is available via `include=events.subType`. The suggested workaround is to supplement with ballCoordinates or "an external shot coordinates source". — [Modeling xG from match event data](https://www.sportmonks.com/blogs/modeling-expected-goals-xg-from-match-event-data/)
- **Confirmed in docs (ballCoordinates):** a fixture include, split out of the old `metadata` include. Fields: id, fixture_id, period_id, timer (e.g. "93:32"), x, y. Coordinates are normalised to the pitch: x roughly 0.01–1.01 along the length, y roughly −0.02–1.02 across the width. — [ballCoordinates tutorial](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes/ballcoordinates); [ballcoordinates include reference](https://docs.sportmonks.com/football/api/request-options/ballcoordinates-include)
- **Docs:** the includes reference describes it as "tracking data of the ball in the fixture (x/y coordinates)", real-time, and says it "may be premium or delayed". — [Includes](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/includes)
- **Sportmonks blog (secondary):** the data is raw ball x/y "captured 6–12 times per minute", ball only, with no player positions. — [Ball coordinates blog](https://www.sportmonks.com/blogs/ball-coordinates/)
- **Sportmonks glossary:** the data is available only "for competitions with optical tracking infrastructure" / "on selected fixtures". — [Final third entries glossary](https://www.sportmonks.com/glossary/final-third-entries/)
- **Third party (secondhand):** a GitHub issue reports a 403 on the ballCoordinates include on a trial plan. — [kete1987/sportmonks issue #72](https://github.com/kete1987/sportmonks/issues/72)
- **Conflicting marketing:** a Sportmonks pass-map glossary page claims the events payload has `location_x`, `location_y`, `pass_end_x`, `pass_end_y` "where tracking data is available". No docs page confirms these fields, and the Events docs say the opposite. — [Pass map glossary](https://www.sportmonks.com/glossary/pass-map-football/)
- **Third party (secondhand, late 2026):** developer GitHub issues and PRs say Sportmonks gives no shot time/position and no per-shot xG on any plan. One example is a project replacing a shot-map placeholder with shot counts. — [cBallGitWork/draft-platform #2557](https://github.com/cBallGitWork/draft-platform/issues/2557); [carsuelos/football-analytics-stream PR #69](https://github.com/carsuelos/football-analytics-stream/pull/69). I could not read these directly.
- **Changelog:** the entry dated 2026-05-21 adds season-level xG over/under tracking for players and teams, and lists the endpoints v3/football/expected/fixtures and /expected/lineups. No shot-level or shot-coordinate feature appeared in the snippets. — [Changelog](https://docs.sportmonks.com/v3/changelog/changelog)

### Inferences
- A shot map could in theory be **approximated**: match each shot event's minute to the nearest ballCoordinates sample. This is unreliable for several reasons:
  - Samples are about 6–12 per minute, so up to ~10 s apart, and the ball moves.
  - Event minutes are whole minutes.
  - Coverage is limited to selected fixtures with tracking.
  - The approach still yields no per-shot xG.

  It is not a substitute for real shot-location data.
- "Ball coordinates" is not "shot coordinates". This is the main source of the confusion in the earlier conversation.

### Gaps
- `trends` and `pressure` includes: I did not get specific doc snippets. From prior knowledge (unverified), trends are per-minute team statistic snapshots and pressure is a per-minute pressure index. Neither is per-shot.
- Which plan or tier unlocks ballCoordinates, and the exact list of leagues it covers: not found.
- I could not read the full changelog for 2024–2026. Only the 2026-05-21 entry surfaced.

## Q3. Do any premium products or widgets show shot maps?

### Takeaway
No Sportmonks shot-map widget or product turned up. The documented xG widget, in the World Cup 2026 widget set, shows match-level xG and xGA only.

### Cited Findings
- The World Cup 2026 widgets include an xG widget "showing xG and xGA per match alongside actual results", "Available in World Cup Complete only". — [World Cup 2026 Widgets](https://docs.sportmonks.com/v3/football-widgets/our-widgets/world-cup-2026-widgets)
- The Sportmonks home page lists "Ball coordinates & match facts" as a feature. This is a marketing line and refers to the ballCoordinates include, not to shots. — [Football API](https://www.sportmonks.com/football-api/)

### Inferences
- There is no hidden shot-map data source behind the widgets that the API could expose.

### Gaps
- I did not check whether an enterprise or custom deal could include shot-level data. Only Sportmonks sales could answer that.

## Q4. Expected (xG) type IDs

### Takeaway
All xG-family types are aggregates: team or player per fixture, and since May 2026 also per season. None is per-shot.

### Cited Findings
- Type IDs from the search summaries of the docs pages:

  | Type | ID |
  |---|---|
  | xG (EXPECTED_GOALS) | 5304 |
  | xGoT (EXPECTED_GOALS_ON_TARGET) | 5305 |
  | xGD | 9684 |
  | Shooting Performance | 9685 |
  | xGP (prevented) | 9686 |
  | xGA | 9687 |
  | Penalty xG | 7940 (football docs) |
  | xGFK | 7941 |
  | xGC | 7942 |
  | xGOP | 7945 |

  npxG (EXPECTED_NON_PENALTY_GOALS) exists, but its ID was not shown. — [Expected types (v3)](https://docs.sportmonks.com/v3/definitions/types/expected); [Expected types (football)](https://docs.sportmonks.com/football/definitions/types/expected); [xGOT glossary](https://www.sportmonks.com/glossary/expected-goals-on-target/)
- The xG type is *defined* as "estimating the probability of each shot resulting in a goal". This is a definition, not a per-shot payload. — [Expected types](https://docs.sportmonks.com/v3/definitions/types/expected)
- Some IDs or codes differ between the v3 page and the football page (e.g. two different meanings of "xGP"). — same sources
- A blog says Basic and Advanced share "the same 13 metrics". — [xG explainer blog](https://www.sportmonks.com/blogs/how-to-predict-expected-goals-with-sportmonks-data/)
- xA: not seen in the type list snippets.

### Gaps
- I did not see the full verified list, and I did not see the npxG ID.

## Q5. xG league coverage (PL, La Liga, Serie A, Bundesliga, Ligue 1, Championship, Eredivisie)

### Takeaway
The current xG Coverage page lists the Premier League, Championship, Eredivisie and Bundesliga, and also Ligue 2 (ID 304). The search snippets did not show La Liga, Serie A or Ligue 1 in the visible portion of that page. Other Sportmonks sources say Ligue 1 and La Liga have xG.

### Cited Findings
- Premier League, Championship, Eredivisie and Bundesliga appear on the current Coverage page. Ligue 2 (ID 304) is added in the expanded coverage. — [Coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- Ligue 1 (ID 301) appears in the legacy beta xG FAQ. — [Beta xG FAQ](https://docs.sportmonks.com/v3/beta-documentation/expected-goals/faq)
- Historical availability varies by league and fixture, and being listed does not guarantee data back to 2024/25. A separate page says xG was not collected before the 2024 season. — [Coverage](https://docs.sportmonks.com/v3/tutorials-and-guides/tutorials/expected/coverage)
- The Eredivisie page says xG is a paid add-on, and shot counts (total, on target, inside box, woodwork) come with base stats. — [Sportmonks FAQ](https://www.sportmonks.com/faq/)
- La Liga page — [La Liga API](https://www.sportmonks.com/football-api/la-liga-api/)
- Marketing figures conflict: "Premier League + 40+ other leagues" vs "2,500+ leagues". — [xG Data API](https://www.sportmonks.com/football-api/xg-data/)

### Gaps
- I could not confirm La Liga, Serie A or Ligue 1 on the current Coverage page from the visible snippets. Read the full table.
