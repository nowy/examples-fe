# TheStatsAPI vs Sportmonks: data provenance, licensing and business risk for public shot-level xG (as of Dec 2026)

Method note: direct fetches of thestatsapi.com, api.thestatsapi.com (llms.txt), sportmonks.com and football-data.co.uk were blocked by this session's network (DNS/proxy refusal), so the vendor pages are cited from search-engine snippets. The GitHub code search worked once: it found about 30 public repos that integrate TheStatsAPI. Then it hit the rate limit, and file contents of those repos could not be read. Nothing here comes from a live API response.

## 1. Who operates TheStatsAPI, how old is it, and how mature is it?

### Takeaway
TheStatsAPI is a very young service. It appears to have launched in 2026, and I could not identify the legal entity behind it. The only named founder (Manoj Ahirwar) comes from a single third-party review site. Football-Data.co.uk does not run it. Football-Data.co.uk is a referral partner that earns commission. Maturity signals are thin: dozens of hobby or forecasting GitHub repos, a Product Hunt listing, and one sceptical third-party review.

### Cited Findings
- A review site lists the founder as Manoj Ahirwar and the founding year as 2026. The same page says some details are "not verified". — [Mindber review](https://mindber.com/en/products/thestatsapi)
- Mindber gives a score of 5.1/10, labels the product's liveness "dying", and "advises caution before building any critical infrastructure on TheStatsAPI, given its current trajectory". The page contradicts itself: its structured data shows a score of 7.7, and it says its pricing and traffic data are still being verified. — [Mindber review](https://mindber.com/en/products/thestatsapi)
- The Football-Data.co.uk relationship is a referral partnership. Football-Data.co.uk hosts a page called "The Football Stats API promoted by Football-Data". The X account @12Xpert (Joseph Buchdahl's account, which is how football-data.co.uk is known; that attribution is my background knowledge) posted: "I'm often asked for a football data API… So I've now partnered with a service who can… Full disclaimer: I will earn from referrals, but that will help keep FD in business." — [football-data.co.uk/thestatsapi.php](https://football-data.co.uk/thestatsapi.php); [X post](https://x.com/12Xpert/status/2039031379581694226)
- Referral-style links exist, for example `thestatsapi.com/?via=joseph`. — [thestatsapi.com/?via=joseph](https://thestatsapi.com/?via=joseph)
- A third-party write-up describes it as a "newer stats-first football API that bundles xG and bookmaker odds into every plan… from $50/month". Sportmonks' comparison page describes it as having a "smaller track record and a thinner support and reliability story". — [Sportmonks alternative page](https://www.sportmonks.com/football-api/alternatives/thestatsapi/); [football-charts.com comparison](https://www.football-charts.com/best-football-data-apis)
- A competitor's blog says it "launched as a flat-rate, stats-first football API at $50 a month" and is REST polling only. — [goal-api.com](https://goal-api.com/blog/thestatsapi-alternative)
- There is a Product Hunt listing. — [Product Hunt](https://www.producthunt.com/posts/thestatsapi)
- The privacy policy names Supabase (accounts), Google Analytics and third-party payment processors, and says API logs are kept for 90 days. It does not name a legal entity in the snippet I saw. — [Privacy policy](https://www.thestatsapi.com/privacy)
- GitHub adoption: a code search for "thestatsapi" returned about 30 repositories. Examples: `Yorian-melki/wc2026-forecast-lab`, `rajarshiroydev/goatsbattle`, `Ofrank-design/goalgrid`, `VincentSmedinga/sc-heerenveen-fansite`, and `ByteLogic214/TheStatsAPI` (created 2026-08-18). The earliest repos found date from about Aug–Sep 2026, and they are mostly betting, forecasting or hobby projects. — GitHub search API (run in this session; per-repo URLs such as [github.com/ltaln/thestatsapi-football-collector](https://github.com/ltaln/thestatsapi-football-collector))

### Inferences
- The founding year, the GitHub repo dates and the World Cup 2026 marketing all suggest the service is less than one year old in Dec 2026.
- The heavy volume of SEO content (dozens of "vs X" and "best football API" blog posts) and the affiliate distribution look like a small indie or solo-founder product, not an established data company.
- Football-Data.co.uk's endorsement is commercial (paid referrals), not technical, and it says nothing about where the data comes from.

### Gaps
- Legal entity name, country of incorporation, registered address and governing law: the ToS and About pages could not be fetched, and no snippet named them. No Companies House record was found.
- No Trustpilot, Reddit or Hacker News discussion of TheStatsAPI was found.
- I could not verify whether Mindber's "dying" label rests on real traffic data.

## 2. Where does TheStatsAPI's data (especially shot-level xG) come from?

### Takeaway
TheStatsAPI does not publicly name the source of its match, event or xG data. I found no statement that it collects data itself, and no licence from Opta, StatsBomb, Sportradar or Genius. Its odds sources are named (Bet365, Pinnacle, Betfair, Kambi, Paddy Power). Several circumstantial features match Sofascore's public product closely, but that is an inference, not proof of scraping.

### Cited Findings
- The terms of service do not name upstream data providers, according to the search summary of the ToS page. — [Terms](https://www.thestatsapi.com/terms)
- The odds page names bookmakers and exchanges as odds sources (Bet365, Pinnacle, Betfair Exchange, Kambi; the homepage also lists Paddy Power and Betfair Sportsbook). — [Odds API page](https://www.thestatsapi.com/odds-api); [Homepage](https://www.thestatsapi.com/)
- Shot-level endpoint: `GET /football/matches/{match_id}/shotmap`, which is useful "only when the match has shotmap_available: true". Each shot has its xG, result, body part, situation and pitch position. A code sample reads `minute`, `result`, `expected_goals`, `x`, `y`. — [Docs guide: player and team stats, xG, shotmaps and heatmaps](https://www.thestatsapi.com/docs/guides/player-and-team-stats); [xG API blog](https://www.thestatsapi.com/blog/xg-api-football)
- Fields listed for each shot: `expected_goals`, `x`, `y`, `body_part`, `situation`, `is_on_target`, `result`. A flag `xg_quality` is "full" when shots carry per-shot xG and "none" otherwise. `xg_available` can be true when shotmap xG is absent. — [xG API blog](https://www.thestatsapi.com/blog/xg-api-football)
- Coordinate convention: x runs from 0 at the attacked goal line to 100 at the shooter's own goal line, and y runs across the pitch with 50 at the centre of the goal. — [Docs guide](https://www.thestatsapi.com/docs/guides/player-and-team-stats)
- No source documented an `xgot` or goal-mouth coordinate field for TheStatsAPI. — searches of the docs and blog snippets (see above)
- The product offers "heatmaps, timelines, xG shotmaps" plus odds across "1,000+"/"1,196" competitions. Default competition counts conflict: 80 or 150. — [About](https://thestatsapi.com/about); [SportsDataStack](https://sportsdatastack.com/tools/thestatsapi/); [Sportmonks alternative page](https://www.sportmonks.com/football-api/alternatives/thestatsapi/)
- Sofascore's (unofficial) shotmap JSON uses `playerCoordinates {x,y}` on a 0–100 scale, plus `xg`, `xgot`, `goalMouthCoordinates`, `bodyPart`, `situation` and `shotType`. Third-party references disagree on the direction of x: one describes x as distance from the opposition goal line, while another example shows a penalty at x=88. — [TacosScore Sofascore API reference](https://github.com/Tariq-15/TacosScore/blob/main/docs/sofascore-api-reference.md); [Apify Sofascore scrapers](https://apify.com/incognito_mode/sofascore-match-analytics-scraper)
- Sofascore and FotMob have no public commercial API, and scraping them breaks their terms. FotMob's terms require written consent for data use and restrict automated retrieval. — [footballscience substack](https://footballscience.substack.com/p/where-to-get-football-data-and-what); [SoccerAnalytics ranking](https://socceranalytics.net/articles/every-free-public-soccer-data-source-ranked.html)

### Inferences (labelled; not proven)
- **Several points resemble Sofascore.** The field set (`body_part`, `situation`, per-shot xG, on-target flag) and the 0–100 coordinate convention measured from the goal line with y=50 at goal centre both match Sofascore's shotmap model. So does the per-match `shotmap_available` flag. Per-player heatmaps are a hallmark Sofascore feature. The scale (around 1,196 competitions with xG on a subset, priced from $50/month) is roughly Sofascore's footprint, and it is hard to reconcile with in-house collection or an Opta/Sportradar licence at that price. Together these make an aggregated or scraped consumer-app source (most plausibly Sofascore) a reasonable hypothesis.
- **This is not proof.** Generic field names such as body_part and situation are used by many providers, and the 0–100 coordinate scale is common (Opta uses it too). Without a raw response showing Sofascore-specific IDs or key names (`playerCoordinates`, `goalMouthCoordinates`, Sofascore event or player IDs), this stays an inference.
- **The Sofascore chain is murky.** If the data is Sofascore-derived, Sofascore's own xG is reported (by a single unverified blog) to come from Opta. That would add a third-party rights holder to the chain.

### Gaps
- No raw TheStatsAPI shotmap or match JSON was obtained (the host was blocked, and GitHub file reads were refused or rate-limited). A decisive test: request a match's shotmap and compare the shot xG values and coordinates with Sofascore's public shotmap for the same match. Identical xG values to 2–3 decimals would be near-conclusive.
- I could not check whether TheStatsAPI IDs map to Sofascore IDs.
- The vendor has made no statement on data collection methodology.

## 3. TheStatsAPI terms of service: commercial use, public display, attribution, redistribution, liability

### Takeaway
The ToS grants a limited, revocable, non-transferable licence to use the data "within your own applications and products". That reads as allowing display inside a commercial site. It forbids resale or redistribution of raw data, bulk republication, competing data services, and removing attribution "where attribution is required". The ToS offers no visible warranty that TheStatsAPI holds upstream rights.

### Cited Findings
- "limited, non-exclusive, non-transferable, revocable licence to access and use the data provided through the API within your own applications and products". — [Terms](https://www.thestatsapi.com/terms)
- Prohibited uses: reselling or redistributing raw data, republishing it in bulk, building a competing data service, caching beyond what the application needs, and removing, obscuring or misrepresenting the source of the data where attribution is required. — [Terms](https://www.thestatsapi.com/terms)
- The ToS page title references "Usage & Refund Policy". — [Terms](https://www.thestatsapi.com/terms)

### Inferences
- Displaying shot maps and xG on a subscription site probably fits "use within your own applications and products". Showing per-shot data for every match at scale could arguably come close to "republishing in bulk", depending on wording I could not read in full.
- "Where attribution is required" implies some upstream source may require attribution, yet the provider does not say which one. That is a minor signal that the data has third-party origins.
- A small provider's licence cannot pass on rights it does not hold. If the upstream is scraped, the customer gets no protection against claims by the original database owner, whatever the ToS says.

### Gaps
- Full text of the liability, indemnity, warranty and governing-law clauses was not readable. It is especially unknown whether TheStatsAPI warrants that it has the right to license the data or indemnifies customers. That should be checked directly.

## 4. Legal context: scraping, database right and re-display risk

### Takeaway
In the UK and EU, the sui generis database right protects investment in obtaining and verifying sports event data. *Football DataCo v Sportradar* held that a supplier extracting a substantial part of a live-match database infringed, and its downstream customer (a bookmaker) was jointly liable. A site that publicly re-displays shot data originating from a scraped Opta, Sofascore or FotMob database is therefore exposed in principle, even if it paid a middleman.

### Cited Findings
- The High Court found database right in Football DataCo's live data ("Football Live"). Stan James users, who received data via Sportradar, infringed, and Stan James was jointly liable. The Court of Appeal held that recording match events is "obtaining", not merely "creating", data, and upheld the finding that Sportradar took a "substantial part". — [Pinsent Masons Out-Law](https://www.pinsentmasons.com/out-law/news/high-court-breaks-down-application-of-database-rights-for-factual-data-recorded-from-football-games); [Bloomberg Law](https://news.bloomberglaw.com/privacy-and-data-security/english-court-of-appeal-issues-decision-in-key-database-rights-infringement-case); [Mayer Brown PDF](https://www.mayerbrown.com/-/media/files/perspectives-events/publications/2013/03/rights-in-data--football-dataco-case-goes-to-uk-co/files/ipt_update_mar2013_football-dataco/fileattachment/ipt_update_mar2013_football-dataco.pdf)
- The CJEU allowed the claim in England because UK users were targeted, even though Sportradar's servers were in Germany and Austria. — [Legal500](https://www.legal500.com/intelligence/united-kingdom/intellectual-property/database-right-advocate-general-publishes-opinion-in-football-dataco-case)
- Limits: extracting a few goal facts was not a "substantial part". — [Pinsent Masons Out-Law](https://www.pinsentmasons.com/out-law/news/high-court-breaks-down-application-of-database-rights-for-factual-data-recorded-from-football-games)
- Stats Perform (Opta) is the official data partner for the Premier League, EFL and SPFL through Football DataCo. — [Stats Perform press](https://www.statsperform.com/press/stats-perform-extends-long-term-official-statistics-partnership-for-premier-league-efl-and-spfl)
- Opta licences prohibit republishing the underlying numbers. FBref lost its Opta data in early 2026; one source dates this to January 2026 and another to a date that is likely a typo. — [SoccerAnalytics ranking](https://socceranalytics.net/articles/every-free-public-soccer-data-source-ranked.html)
- Scraping libraries such as soccerdata (Sofascore and FotMob readers) tell users to follow each site's ToS. — [soccerdata on PyPI](https://pypi.org/project/soccerdata/)

### Inferences
- Per-shot xG plus coordinates for a whole league-season is a much larger and more investment-heavy extraction than a few goal times. It would more likely count as a "substantial part" of the originating database.
- Under the Stan James reasoning, a UK-targeted subscription site could face joint liability for re-displaying scraped data, or at least takedown demands. The realistic first-order risk is a cease-and-desist or the upstream source blocking the supplier. Either would make the data feed disappear without warning, a business-continuity risk.
- xG values are a provider's own model output. If they were copied from Sofascore or Opta, the xG itself, not only the event facts, is the proprietary part.

### Gaps
- I found no reported 2024–2026 enforcement case specifically against a Sofascore or FotMob scraper or reseller. Absence of reports is not absence of enforcement (cease-and-desists are usually private).
- I could not confirm Sofascore's xG supplier (Opta per one blog; unverified).
- This is not legal advice. A UK or EU IP lawyer should review the specific supply chain.

## 5. Sportmonks provenance and rights (comparison)

### Takeaway
Sportmonks says it collects data with its own worldwide scout network and an in-house collection platform, supplemented by partner feeds. It calculates its own xG. It explicitly says it is a data provider, not an official rights holder. Its FAQ says storing and distributing data inside your own product is allowed, but the ToS page wording ("personal and non-commercial purposes") conflicts with that. Commercial and public-display rights should be confirmed in writing either way.

### Cited Findings
- Sportmonks says it collects data via its own scout network and specialist partners. Its docs describe an in-house platform its scouts use to add and validate data, and it computes its own xG, Pressure Index and predictions. — [Sportmonks welcome page](https://www.sportmonks.com/home/welcome-to-sportmonks/); [Sportmonks data corrections docs](https://docs.sportmonks.com/v3/api/data-corrections)
- Sportmonks states it is a data provider, not an official rights holder for any competition. "Storing, transferring and distributing the data inside your own product is explicitly permitted by our terms of service". Reselling or redistributing the feed requires approval. For commercial public-facing products, "treat that as a real line item in your legal review". — [Sportmonks integrity support](https://www.sportmonks.com/integrity-support/)
- The Sportmonks ToS page snippet says use of data and materials is "permitted only for personal and non-commercial purposes". This conflicts with the FAQ and integrity pages; the ToS wording may concern website materials rather than the API licence. — [Sportmonks ToS](https://www.sportmonks.com/terms-of-service/); [Sportmonks FAQ](https://www.sportmonks.com/faq/)
- Logos and player photos are copyrighted by their owners, and customers must clear them. — [Sportmonks FAQ](https://www.sportmonks.com/faq/)
- Sportmonks' "TheStatsAPI alternative" page presents TheStatsAPI as a newer stats-first API with xG and odds on all plans, 80–150 default and up to 1,196 competitions on request, football only, with a "smaller track record and a thinner support and reliability story". It positions Sportmonks as 2,500+ leagues with odds as a separate add-on (Odds & Predictions bundle from about €15/month). This is a competitor's marketing. — [Sportmonks alternative page](https://www.sportmonks.com/football-api/alternatives/thestatsapi/)
- Sportmonks is a Dutch company with a funding and company profile on Dealroom. — [Dealroom](https://app.dealroom.co/companies/sportsmonks)

### Inferences
- Sportmonks has a documented, self-collected provenance chain and a long operating history. That makes it the lower-provenance-risk choice for public display. Its data is still not "official" league data, and it does not indemnify against league or Football DataCo claims, but its scout-collected data is its own database.
- The ToS vs FAQ inconsistency is a paperwork risk, not a provenance risk. Get a written confirmation of commercial public display of xG and shot data.

### Gaps
- Whether Sportmonks' shot-level data (per-shot xG plus coordinates) is available on the user's plan tier and for which leagues was not covered here (see other research notes).
- The full text of Sportmonks' data licence was not read.

## 6. Cheaper alternatives: are they scrape-based?

### Takeaway
OpenFootAPI openly says its big-five historical xG is derived from Understat. Understat has no official API, so this is scrape-derived data. PitchAPI's upstream source is undisclosed. "API.SH Understat" could not be found. Understat-based APIs, and Apify-style Sofascore scrapers, carry the same or higher provenance risk as TheStatsAPI.

### Cited Findings
- OpenFootAPI: historical big-five xG is "derived from Understat", and each response names the provider and licence. The shot map and xG endpoints do not add, remove or estimate shots. — [OpenFootAPI blog](https://openfootapi.com/blog/football-api-with-xg-data); [OpenFootAPI docs](https://openfootapi.com/docs); [openfoot-mcp](https://glama.ai/mcp/servers/bartokulus/openfoot-mcp)
- Understat has no official API, and community tools scrape it. — [understatAPI on GitHub](https://github.com/collinb9/understatAPI); [Apify Understat scraper](https://apify.com/datascraperes/understat-football-data/api/openapi)
- PitchAPI: its docs and SDK describe xG and shot data "derived from the event feed" without naming an upstream source. — [PitchAPI docs](https://pitchapi.dev/docs); [pitchapi on PyPI](https://pypi.org/project/pitchapi/)
- Many commercial "Sofascore xG/shotmap" scrapers are sold on Apify. This shows the data is widely scraped and resold. — [Apify Sofascore scraper](https://apify.com/zen-studio/sofascore-scraper); [Apify xG scraper](https://apify.com/tunjayoff/sofascore-football-scraper)

### Inferences
- A cheap API with per-shot xG across many leagues usually means re-served consumer-site data (Sofascore, FotMob, Understat) unless the vendor names a licensed source. TheStatsAPI fits that pattern but has not been shown to belong to it.

### Gaps
- No information was found on "API.SH Understat". PitchAPI's source is unknown.
