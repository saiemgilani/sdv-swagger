# sdv-swagger

Collection of OpenAPI 3.0/3.1 / Swagger specs for the sports-data APIs used across the
SportsDataVerse. Reverse-engineered / community-sourced unless noted.

## ESPN (all sports — by host)

Reverse-engineered OpenAPI 3.1 specs for ESPN's public APIs, organized **by host**.
Endpoint shapes are identical across every sport — `{sport}`/`{league}` are path
parameters — so each spec covers all sports. The `x-espn-schema-source` field on each
spec records whether its schemas are data-backed (captured response bodies) or derived
from documented representative responses. The `{sport}`/`{league}` slug set now covers
the expanded league catalog wrapped in sportsdataverse-py v0.0.59, including soccer
(100+ leagues), cricket, and the NCAA/UFL/XFL/CFL families; the per-league slug list
lives in `sdv-internal-refs/espn/catalogs/`. Lacrosse (`pll`, NCAA men's / women's), golf
(`pga`, `lpga`, `liv`, `eur`, `champions-tour`), tennis (`atp`, `wta`), racing, MMA, rugby, rugby
league, college volleyball, water polo, field hockey and Australian football carry a whole-surface probe
there: every endpoint x league marked working or dead (`espn_<sport>_returns.md`).

| Spec | API host | Source |
|---|---|---|
| `espn-core-v2.openapi.yaml` | `sports.core.api.espn.com` — reference data: seasons, events, competitions, athletes, teams, odds, statistics, draft | sdv-internal-refs `espn/` — captured bodies (basketball; sport-agnostic shapes; five paths — league season pointer, league team, competition competitors / leaders, competitor status — from the 2026-11-25 lacrosse + golf surface captures; three tennis paths — an event's competitions, an athlete's event log, a player's season ranks — from the 2026-12-22 `atp` / `wta` surface captures; circuits, manufacturers, season-type standings, session statistics, athlete records, rankings by id and the sport-level athlete routes from the 2026-12-22 `f1` / `ufc` captures) |
| `espn-site-v2.openapi.yaml` | `site.api.espn.com` — scoreboard, summary, teams, rosters, standings, groups, rankings, injuries, transactions, news, league statistics; golf and tennis `tourschedule` (`season=` picks the season whose events are filled) and the golf `leaderboard` (`/apis/site/v2/sports/golf/leaderboard?league=`) | sdv-internal-refs `espn/` — documented (statistics / tourschedule / leaderboard from 2026-11-25 lacrosse + golf captures; tennis rankings / tourschedule from 2026-12-22 captures) |
| `espn-web-v3.openapi.yaml` | `site.web.api.espn.com` — athlete profile (with an MMA fighter's fight history)/overview/stats/gamelog/splits, statistics-by-athlete, search | sdv-internal-refs `espn/` — documented; the profile from a 2026-12-22 `ufc` capture |
| `espn-cdn.openapi.yaml` | `cdn.espn.com` — rich per-game packages (require `?xhr=1`; league-abbreviation slug) | sdv-internal-refs `espn/` — documented |
| `espn-now.openapi.yaml` | `now.core.api.espn.com` — cross-league news feed | sdv-internal-refs `espn/` — documented |

## Fox Sports (all sports — bifrost)

Reverse-engineered OpenAPI 3.1 spec for the Fox Sports **Bifrost** API
(`api.foxsports.com/bifrost/v1`) that powers foxsports.com. Like ESPN, endpoint
shapes are uniform across sports — `{sport}` is a path parameter — so one spec
covers all sports. Auth is a public `apikey` + `api-version` query pair (no account).

| Spec | API host | Source |
|---|---|---|
| `foxsports-api-openapi.yaml` | `api.foxsports.com/bifrost/v1` — scoreboard, league hub (teamnav / standings / conferences / polls / stats-con / odds), event (data / matchup / recap / odds), team (roster / stats / gamelog / standings / header), search / explore / trending | sdv-internal-refs `fox/` — captured bodies across 11 team sports |

## Yahoo Sports (all sports — by host)

Reverse-engineered OpenAPI 3.1 specs for the JSON APIs behind `sports.yahoo.com`,
organized **by host**. Endpoint shapes are uniform across sports — sport/league are
path or query parameters — so each spec covers all sports. No auth for the shangrila
host (send `Origin: https://sports.yahoo.com` + `Referer:
https://sports.yahoo.com/`); the editorial host is retired and answers 404; the NCP resource layer is session-gated (page consent
cookies + crumb) and documented-but-unusable headless. NOT official APIs.

| Spec | API host | Source |
|---|---|---|
| `yahoo-sports-editorial.openapi.yaml` | `api-secure.sports.yahoo.com` — editorial scoreboard + boxscore. **Retired:** Yahoo switched the feed off on 2026-11-20 and every league answers 404. Kept as a record | sdv-internal-refs `yahoo/` |
| `yahoo-sports-shangrila.openapi.yaml` | `graphite-secure.sports.yahoo.com` — stats graph: modern generic queries + 90+ registry resources + legacy football queries (105 paths) | sdv-internal-refs `yahoo/` |
| `yahoo-sports-ncp.openapi.yaml` | `sports.yahoo.com` — NCP matrix-param resource layer (session-gated; documented, unusable headless) | sdv-internal-refs `yahoo/` |

## Hockey (NHL)

| Spec | API host | Source |
|---|---|---|
| `nhl_api_web_openapi.yaml` | `api-web.nhle.com/v1` — **modern** NHL API (incl. EDGE) | fastRhockey `data-raw` |
| `nhl_stats_rest_openapi.yaml` | `api.nhle.com/stats/rest` — stats query API | fastRhockey `data-raw` |
| `nhl_records_openapi.yaml` | `records.nhl.com` — franchise/records/draft | fastRhockey `data-raw` |
| `nhl_api.yaml` | `statsapi.web.nhl.com/api/v1` — **deprecated** (retired Sep 2023) | erunion/sport-api-specifications |

## Hockey (HockeyTech / LeagueStat — 20 verified leagues)

OpenAPI 3.1 spec for the **HockeyTech (LeagueStat) feed API** — the JSON
backend behind the PWHL and many pro-minor/junior hockey league sites. One
physical endpoint (`/feed/index.php`) dispatched by query string: `feed=`
selects a family (`modulekit` / `gc` / `statviewfeed`) and `view=` (or `tab=`
for gc) selects the view, so the spec models each view as a
fragment-suffixed path (22 operations). Auth is a **public `key` +
`client_code` query pair** shipped in each league's front-end. The spec's
`x-league-registry` carries **20 live-verified league rows** (2026-07-12):
PWHL, AHL, ECHL, SPHL, CHL (umbrella: Memorial Cup), OHL, WHL, QMJHL, USHL,
BCHL, AJHL, SJHL, OJHL, CCHL, GOJHL, MHL, NOJHL, VIJHL, KIJHL, MJHL — plus
still-valid alternate key generations and an `x-league-registry-unverified`
list (NAHL/FPHL/LNAH/U Sports/PJHL). `statviewfeed` responses are
paren-wrapped JSONP; errors are HTTP-200 in-body sentinels; PBP granularity
varies per league (USHL ships goals/penalties only, no coordinates).

| Spec | API host | Source |
|---|---|---|
| `hockeytech.openapi.yaml` | `lscluster.hockeytech.com/feed/index.php` (serves all 20 leagues; `cluster.leaguestat.com` mirrors QMJHL) — seasons, scorebar, teams, roster, player stats, standings, leaders, brackets, transactions, game centre (summary / clock / preview / pxpverbose PBP), statviewfeed PBP + player profile, gameshifts | sdv-internal-refs `hockeytech/` — 21-view PWHL sweep + 16-league proof captures + 20-league key probe, live 2026-07-12; sdv-py 2026-06-09 design spec |

## Baseball and softball (MLB, WPBL and AUSL)

| Spec | API host | Source |
|---|---|---|
| `mlb-stats-api.openapi.yaml` | `statsapi.mlb.com` — MLB Stats API | toddrob99/pseudo-r consolidated |
| `mlb-statcast-api.openapi.yaml` | `baseballsavant.mlb.com` — Statcast / Baseball Savant (43 paths: search/leaderboard/gamefeed/player) | reverse-engineered from live capture |
| `mlb_game_api.yml` | `statsapi.mlb.com` — MLB Stats API (legacy community-sourced comprehensive spec, 103 paths; predates the sdv-built `mlb-stats-api.openapi.yaml`) | community / legacy |
| `wpbl-stats.openapi.yaml` | **Women's Pro Baseball League** (`stats.womensprobaseballleague.com/v1`). The feed behind womensprobaseballleague.com: schedule, standings, leaders, teams, players, season statistics, and box scores with every play and pitch; 2026 is the league's first season. 10 operations, no key. No terms found for the feed: live calls only, no bulk pulls, no published files. | sdv-internal-refs `wpbl/` (`_intake/rest_catalog.py`, captures 2026-12-25) |
| `ausl-site.openapi.yaml` | **Athletes Unlimited Softball League** (`theausl.com`). The Athletes Unlimited Softball League's site tables: results, standings, batting, pitching and fielding. 8 operations, no key. The terms bar robots: live calls only. | sdv-internal-refs `ausl/` (captures 2026-12-27) |

## Basketball

### stats.nba.com / stats.wnba.com (NBA Stats API family)

OpenAPI 3.1 specs for the `stats.nba.com` / `stats.wnba.com` family, reverse-engineered from live
captures and generated by `nba/tools/build.py` in `sdv-internal-refs`. The unified spec covers all
four leagues via the `LeagueID` parameter; the league projections are per-league subsets for
validators and narrower consumers. The live-CDN spec covers `cdn.nba.com` / `cdn.wnba.com` / `cdn-gleague.nba.com` feeds and
uses concrete file-level CDN URLs with `application/json` response bodies (per-game feeds carry a
`game_id` path parameter). Note: `stats.nba.com` TLS-fingerprint-blocks plain HTTP clients — the
sdv-py runtime uses `curl_cffi` with `impersonate="chrome"`.

The nba.com "Inside the Game" endpoints (`shotqualityleaders`, `gravityleaders`,
`leverageleaders`, `zonedefenseteamleaders`, `handlescore`, `dunkscoreleaders`) return a JSON object
whose one named array holds the rows (for example `shots`, `leaders` or `handleScores`) instead of
`resultSets`; each 200 response names that array and documents the body as captured. History
starts 2025-26 (`dunkscoreleaders` 2024-25); WNBA serves only shot quality and gravity (2025 on).

| Spec | API host / scope | Source |
|---|---|---|
| `nba-stats.openapi.yaml` | `stats.nba.com` — unified spec covering NBA (`LeagueID=00`) + G-League (`20`) + Summer League (`15`) + WNBA (`stats.wnba.com`, `LeagueID=10`); 151 NBA-side + 115 WNBA-side wrappers | sdv-internal-refs `nba/tools/build.py` — live captures |
| `nba-stats-nba.openapi.yaml` | `stats.nba.com` — NBA-only projection (`LeagueID=00`) | sdv-internal-refs `nba/tools/build.py` |
| `nba-stats-wnba.openapi.yaml` | `stats.wnba.com` — WNBA-only projection (`LeagueID=10`) | sdv-internal-refs `nba/tools/build.py` |
| `nba-stats-gleague.openapi.yaml` | `stats.nba.com` — G-League projection (`LeagueID=20`) | sdv-internal-refs `nba/tools/build.py` |
| `nba-stats-summer.openapi.yaml` | `stats.nba.com` — Summer League projection (`LeagueID=15`) | sdv-internal-refs `nba/tools/build.py` |
| `nba-live-cdn.openapi.yaml` | `cdn.nba.com` (NBA) / `cdn.wnba.com` (WNBA) / `cdn-gleague.nba.com` (G League) — live data feeds: `scoreboard/todaysScoreboard_00.json` (NBA) / `_10.json` (WNBA, current only on `cdn.wnba.com`), `boxscore/boxscore_{game_id}.json`, `playbyplay/playbyplay_{game_id}.json`, `odds/odds_todaysGames.json`, `staticData/scheduleLeagueV2.json` (G League, on `cdn-gleague.nba.com`); concrete file-level URLs with JSON response schemas | sdv-internal-refs `nba/tools/render_openapi.py` — live captures |

### Other Basketball APIs

| Spec | API host | Source |
|---|---|---|
| `nba-openapi.json` | `data.nba.com` — NBA Mobile Stats Feed v2022 (live box scores, play-by-play, schedules, rosters; covers NBA / WNBA / G-League) | community / NBA Data Services |
| `pbpstats.json` | `api.pbpstats.com` — PBP Stats API (player/team/lineup totals, on/off splits, possessions; NBA/WNBA/G-League/NCAA) | community / pbpstats.com |
| `cbbd-openapi.json` | CollegeBasketballData API (`api.collegebasketballdata.com`) — OpenAPI 3.0, v1.33.0, 45 paths; bearer API key (`Authorization: Bearer <key>`; HTTP bearer scheme named `apiKey`) | CBBD's own spec: `options.swaggerDoc` from `https://api.collegebasketballdata.com/swagger/swagger-ui-init.js`, captured 2026-12-14, written as plain JSON |
| `unrivaled-site.openapi.yaml` | **Unrivaled** (`www.unrivaled.basketball (page data)`). The 3-on-3 league's own pages, read as data: schedule, standings, box scores, play-by-play, player and team season statistics, rosters, player game logs. 9 operations, no key, no JSON route. Terms bar scrapers: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `unrivaled/` (`_intake/rest_catalog.py`, captures 2026-12-22) |

### International basketball

Not official or supported. Access notes, terms and season keys are in each provider's README in sdv-internal-refs.

| Spec | API host | Source |
|---|---|---|
| `genius-livestats.openapi.yaml` | **Genius Sports / FIBA LiveStats** (`fibalivestats`, `hosted` and `widget.wh` `.geniussports.com`): one finished game (box score, play-by-play, shots) per `matchId`, schedules and competition lists for 21 organisations: Greece, Poland, Croatia, Romania, Czechia, BNXT, Canada, Puerto Rico, Mexico, New Zealand, BAL, Israel, France, Britain (men and women), Uruguay, Australia, Philippines, Indonesia, Sweden, Iceland. No key; `x-leagues` maps every competition id to a season | sdv-internal-refs `genius-livestats/` |
| `atrium-embed.openapi.yaml` | **Sportradar Atrium embed** (`embed-api.eui.connect.sportradar.com`): LNB France, LNBP Mexico, NBL1, El Salvador, Panama, Austria, Montenegro | sdv-internal-refs `atrium-embed/` |
| `fiba-gdap.openapi.yaml` | **FIBA digital API** (`digital-api.fiba.basketball/hapi`): national-team and FIBA club competitions, schedules and standings | sdv-internal-refs `fiba/` |
| `fiba-gamepage.openapi.yaml` | **FIBA game pages** (`www.fiba.basketball`, `www.championsleague.basketball`): box score, play-by-play, shots from the page data | sdv-internal-refs `fiba/` |
| `euroleague-api-live.openapi.yaml` | **EuroLeague and EuroCup** (`api-live.euroleague.net`, `live.euroleague.net`) | sdv-internal-refs `euroleague/` |
| `aba-liga.openapi.yaml` | **ABA League and ABA League 2** (`aba-liga.com`, `druga.aba-liga.com`), HTML pages | sdv-internal-refs `aba-liga/` |
| `acb-api.openapi.yaml` | **ACB, Spain** (`api2.acb.com`): Liga Endesa and cups | sdv-internal-refs `acb/` |
| `feb-livestats.openapi.yaml` | **FEB, Spain** (`intrafeb.feb.es`, `baloncestoenvivo.feb.es`): Primera and Segunda FEB, Liga Femenina | sdv-internal-refs `feb/` |
| `legabasket.openapi.yaml` | **Lega Basket Serie A, Italy** (`www.legabasket.it/api`) | sdv-internal-refs `legabasket/` |
| `scb-basketball.openapi.yaml` | **BBL and DBBL, Germany** (`api.basketball-bundesliga.de`, `api-1.dbbl.scb.world`) | sdv-internal-refs `scb/` |
| `sportpress.openapi.yaml` | **BNXT League, Belgium and Netherlands** (`bnxt.sportpress.info`) | sdv-internal-refs `sportpress/` |
| `sportality.openapi.yaml` | **Basketligaen, Denmark** (`www.basketligaen.dk/api`) | sdv-internal-refs `sportality/` |
| `lkl.openapi.yaml` | **LKL, Lithuania** (`lkl.lt`) | sdv-internal-refs `lkl/` |
| `kzs.openapi.yaml` | **Slovenia** (`api.kzs.si`), men and women | sdv-internal-refs `kzs/` |
| `tbf-app.openapi.yaml` | **Turkey** (`miniappapi.tbf.org.tr`) | sdv-internal-refs `tbf/` |
| `vtb-league-api.openapi.yaml` | **VTB United League** (`api.vtb-league.com`) | sdv-internal-refs `vtb/` |
| `vtb-infobasket.openapi.yaml` | **VTB United League statistics** (`org.infobasket.su`) | sdv-internal-refs `vtb/` |
| `ibba.openapi.yaml` | **Israel** (`basket.co.il`) | sdv-internal-refs `ibba/` |
| `ibba-segev.openapi.yaml` | **Israel, live statistics** (`stats.segevstats.com`) | sdv-internal-refs `ibba/` |
| `nbl-rosetta.openapi.yaml` | **NBL, WNBL and NBL1, Australia** (`prod.rosetta.nbl.com.au`) | sdv-internal-refs `nbl-rosetta/` |
| `cebl-stats.openapi.yaml` | **CEBL, Canada** (`api.data.cebl.ca`) | sdv-internal-refs `cebl/` |
| `bleague.openapi.yaml` | **B.LEAGUE, Japan** (public S3 files, `www.bleague.jp`) | sdv-internal-refs `bleague/` |
| `wjbl.openapi.yaml` | **W League, Japan, women** (`api.wjbl.01core.app`) | sdv-internal-refs `wjbl/` |
| `kbl.openapi.yaml` | **KBL, South Korea** (`api.kbl.or.kr`) | sdv-internal-refs `kbl/` |
| `cba.openapi.yaml` | **CBA, China** (`data-server.cbaleague.com`) | sdv-internal-refs `cba/` |
| `tpbl.openapi.yaml` | **TPBL, Taiwan** (`api.tpbl.basketball`) | sdv-internal-refs `tpbl/` |
| `pleague.openapi.yaml` | **P. LEAGUE+, Taiwan** (`pleagueofficial.com`) | sdv-internal-refs `pleague/` |
| `pleague-preciser.openapi.yaml` | **P. LEAGUE+ widgets** (`api.preciser.io`): shot chart, win probability, rotation | sdv-internal-refs `pleague/` |
| `easl.openapi.yaml` | **East Asia Super League** (`easl.joshricha.com`, an unofficial third-party copy) | sdv-internal-refs `easl/` |

## Football

| Spec | API | Source |
|---|---|---|
| `nfl_api_openapi.yaml` | NFL.com "Shield" data API (`api.nfl.com`) — 43 paths: anonymous device-token mint, `/football/v2/*` (incl. live team + player statistics per game, `stats/historical/*`, prospects/draft, playoffs), `/experience/v1,v2/gamedetails*` (by game, slug, and team-season), `/live/v1` listings, `/ngs-trends/trends/*` team trends (2018 on). All verified with the anonymous token during a live game (2026-09-15), the trends routes on 2026-12-25. | sdv-internal-refs `nfl/` + `nfl/captures/shield/` |
| `nflpro_public_openapi.yaml` | **NFL Pro public tier** (`pro.nfl.com/api/*`) — 12 paths that need **no auth** (no token, no cookies): schedules (current/weeks/games/game/standings/week odds), live scores, team directory + rosters, per-game box score and NGS gamecenter. Teams keyed by 4-digit NGS team id, games by NGS `gameId`. | sdv-internal-refs `nfl/nflpro/` + `captures/public/2026-09-14/` |
| `nflpro_secured_openapi.yaml` | **NFL Pro** Next Gen Stats (`pro.nfl.com/api/secured/*`) — the full per-play NGS surface, behind an NFL+ Premium paywall (`nextgenstats.nfl.com` still serves leaderboards and highlight-play tracking anonymously, but denies per-game lookups). 18 paths (passing/rushing/receiving/defense-overview/defense-nearest/team-offense/team-defense/fantasy × season/week/game scopes, plus per-game play list and NGS win probability). User-bound bearer auth (client-credentials tokens are NOT sufficient — see the spec's `info.description`). | sdv-internal-refs `nfl/nflpro/` — live captures against a subscribed account |
| `cfbd-swagger.json` | CollegeFootballData API (`api.collegefootballdata.com`) — OpenAPI 3.0, v5.34.3, 93 paths; bearer API key (`Authorization: Bearer <key>`; HTTP bearer scheme named `apiKey`) | CFBD's own spec: `options.swaggerDoc` from `https://api.collegefootballdata.com/swagger/swagger-ui-init.js`, captured 2026-12-14, written as plain JSON (replaces the 2026-06-04 v5.9.2 capture, which kept the init's `options` object wrapper and trailing `;` and did not parse as JSON) |
| `pff-developer.openapi.json` | **PFF Developer API** (`api.pff.com`) — PFF's OFFICIAL spec, mirrored byte-for-byte (v2.1.0, ETag `98f012f6…`, 2026-11-24; 71 ops). `/v1` = the Premium Stats reports (NFL/NCAA/AAF/UFL; snake_case filters — camelCase `franchiseId`/`gameId` are silently ignored); `/v2/{league}` = team stats w/ ranks, rosters, schedules (PFF Elo, SOS), leaders, 19 report tables (NFL/NCAA); leaders carry PFF `war` (NFL) / `waa` (college) with rank/percentile. Auth: bearer API key (`pffApiKey`, scripts/CI) or PFF's interactive Clerk OAuth (`pffOAuth`, the restish CLI) — both declared by PFF's own spec; PFF Pro. PFF titles it "PFF Premium Stats Pro CLI API" and ships `x-cli-*` extensions for restish. | PFF (`developer.pff.com/openapi.json`); docs in sdv-internal-refs `pff/developer/` |
| `pff-premium.openapi.yaml` | **LEGACY** (superseded by `pff-developer.openapi.json`) — PFF **Premium Stats 2.0** (`premium.pff.com/api/v1`) — By Game/Team/Position/Player over 34 stat reports (passing/receiving/rushing/defense/blocking/special-teams + signature); NFL/NCAA/AAF/UFL via `league`. Session-cookie auth (Clerk `__session` JWT + Phoenix `_premium_key`); paywalled (PFF+). NOT official. | sdv-internal-refs `pff/` — live captures |
| `247sports-recruit-database.openapi.yaml` | 247Sports Recruit Database (`ipa.247sports.com/rdb/v1/`, guest-JWT, curl_cffi) — coaches, recruits, rankings, transfers, predictions | sdv-internal-refs `247sports/` (recruitR) |
| `247sports-site-pages.openapi.yaml` | 247Sports **Site Pages** (`247sports.com/*.json` front-end page-model, **auth-free**, curl_cffi) — 35 routes: player/coach/institution/recruitment traversal, rank history, crystal-ball, draft picks; flat FK-graph payloads | sdv-internal-refs `247sports/` (`gen_site_pages_openapi.py` from real captures) |
| `on3-recruit-database.openapi.yaml` | On3 **public** Recruit Database (`api.on3.com/public/rdb/v1/*` + one `/rdb/v2`, **auth-free**, plain requests) — 82 endpoints (36 live-validated 2026-07-08): recruiting/rankings/NIL valuations/transfer-portal/draft/coaches/collectives. Sibling of the 247 RDB (On3 owns Rivals). NOT official | sdv-internal-refs `on3/` (`gen_openapi.js` from `on3_ts_api.ts` Api class + `public-contracts.ts` + live captures) |
| `espn-fantasy.openapi.yaml` | **ESPN Fantasy** public read API (`lm-api-reads.fantasy.espn.com/apis/v3`, player news on `site.api.espn.com/apis/fantasy/v3`) — 8 paths that answer with **no cookies**, for ffl/fba/flb/fhl/wfba: games, seasons, pro-team schedules (`view=proTeamSchedules_wl`), the player universe (`players_wl`), ESPN's public-league directory and default settings, public leagues by id (`view=` mTeam/mRoster/mMatchupScore/mBoxscore/mSettings/mDraftDetail/mTransactions2/kona_player_info; `X-Fantasy-Filter` header) and player news. Private leagues need the owner's `espn_s2`/`SWID` cookies and are out of scope. Shapes from redacted captures (2026-11-26, hockey league 2026-12-22). NOT official | sdv-internal-refs `espn-fantasy/` (`tools/gen_openapi.py` from captures) |
| `myfantasyleague.openapi.yaml` | **MyFantasyLeague** (`api.myfantasyleague.com`). The documented developer API for public fantasy football leagues, plus site-wide players, average draft position, auction values, trends, rankings and the NFL schedule. 31 `export` requests over one route per season, no key. Free to use, except harvesting leagues or users and overloading the service. | sdv-internal-refs `myfantasyleague/` (captures 2026-12-26) |
| `fleaflicker.openapi.yaml` | **Fleaflicker** (`www.fleaflicker.com/api`). The documented API for fantasy football, baseball, basketball and hockey leagues: standings, scoreboards, box scores, rosters, rules, drafts, transactions, trades, player pool. 13 operations, no key. For live calls by a user, not for collecting. | sdv-internal-refs `fleaflicker/` (captures 2026-12-26) |
| `espn_fantasy_v3.json` | ESPN Fantasy League Manager Platform (`/apis/v3`) — cross-sport fantasy leagues, draft, rosters, transactions (Swagger 2.0) | community / ESPN Fantasy Platform Engineering |

## Golf

| Spec | API | Source |
|---|---|---|
| `pgatour-orchestrator.openapi.yaml` | **PGA TOUR** GraphQL API (`orchestrator.pgatour.com/graphql`, AWS AppSync), the API behind www.pgatour.com — 25 operations, each one `POST /graphql` keyed `/graphql#<Operation>` (the fragment is never sent) with its document in `x-graphql-document`, typed `variables`, and a response schema from captures typed by the introspected schema: schedules, tournaments, leaderboards (base64+gzip `*Compressed` payloads, decoded schema in `x-decoded-schema`), hole-by-hole, ShotLink shot detail, tee times, field, past results, course / hole stats, players, season stats, points races, priority rankings, PGA TOUR University ranking; PGA TOUR, Champions, Korn Ferry, Americas, University. Needs an `x-api-key` header — the public key the site's own frontend ships (discovered at run time; `PGA_API_KEY` override). NOT official; wrap-only | sdv-internal-refs `pgatour/` (introspection + captures 2026-11-25 and 2026-12-22) |
| `lpga-site.openapi.yaml` | **LPGA and Epson Tour** (`www.lpga.com/-/, www.epsontour.com/-/`). The JSON routes behind the LPGA's and the Epson Tour's sites (same code on both hosts): schedules, leaderboards, hole-by-hole scorecards, tournament details, past winners, statistics tables, player pages and results. 16 operations, no key. Terms bar systematic collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `lpga/` (`_intake/rest_catalog.py`, captures 2026-12-22) |
| `dpworld-site.openapi.yaml` | **DP World Tour** (`www.europeantour.com (page data)`). What the DP World Tour, HotelPlanner Tour and Legends Tour pages carry: the current season's schedule with winners, season ranking, players, recent winners. 4 operations, no key; robots.txt closes `/api/`, so no leaderboards. Terms allow personal use only: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `dpworld/` (`_intake/rest_catalog.py`, captures 2026-12-22) |
| `let-tour.openapi.yaml` | **Ladies European Tour** (`api.euro.ocs-software.com/let/cache/let`). The tour's own files: season schedules, players, Order of Merit and statistics, results, leaderboards with every hole, tee times, prize money, a player's season. 15 operations, no key. The files also hold contacts and site keys; the spec lists the data only. Live calls only, no published files. | sdv-internal-refs `let/` (`_intake/rest_catalog.py`, captures 2026-12-22) |
| `wagr-api.openapi.yaml` | **World Amateur Golf Ranking** (`worldgolfranking2021api.wagr.com/api/wagr`, `www.wagr.com` page data). The source for college golf: weekly rankings of men and women, every counting event with field strength and winner, each player's rounds, profiles, ranking history, turned-pro list. 11 operations, no key. Terms allow reproducing the ranking with credit and bar altering it: live calls only, no published files. | sdv-internal-refs `wagr/` (`_intake/rest_catalog.py`, captures 2026-12-22) |

ESPN's golf surface (`pga`, `lpga`, `liv`, `eur`, `champions-tour`, `ntw`, `tgl`, `wtgl`, `mens-olympics-golf`, `womens-olympics-golf`) is in the ESPN specs above.

## Tennis

| Spec | API | Source |
|---|---|---|
| `wta-api.openapi.yaml` | **WTA** (`api.wtatennis.com/tennis`). The API behind wtatennis.com: rankings and their history, players, seasons, matches, head to head, tournaments, draws, entries, match scores and statistics by set, matches in play. 15 operations, no key. Terms bar automated access: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `wta/` (`_intake/rest_catalog.py`, captures 2026-12-22) |

ESPN's tennis surface (`atp`, `wta`) is in the ESPN specs above.

## Cricket

ESPN's cricket coverage rides the ESPN specs above. This is the open ball-by-ball source.

| Spec | API | Source |
|---|---|---|
| `cricsheet.openapi.yaml` | **Cricsheet** (`cricsheet.org`). Zip and CSV downloads, not a query API: one archive of JSON match files per competition with every delivery (about 23,700 matches), and registers mapping people and venues to Cricinfo and other ids. Match ids are Cricinfo's and ESPN's. A response schema is the rows read out of the file (`x-file-data`). 6 operations, no key. ODC Attribution License 1.0: republishing allowed with credit. | sdv-internal-refs `cricsheet/` (`_intake/rest_catalog.py`, captures 2026-12-22) |

## Soccer

| Spec | API | Source |
|---|---|---|
| `mls-mlssoccer.openapi.yaml` | **MLS** (`stats-api`, `sportapi` and `dapi.mlssoccer.com`): competitions, seasons, standings, matches, clubs, rosters, and per match every shot with its location and xG, fouls, cards, corners and substitutions, and its text commentary. No key. The MLS terms allow personal, noncommercial use: live calls only, no published files. 14 paths. | sdv-internal-refs `mls/` |
| `nwsl-statsperform-sdp.openapi.yaml` | **NWSL** (`api-sdp.nwslsoccer.com`, StatsPerform): competitions, seasons, matches, standings, team and player statistics, lineups. No key. 9 paths. | sdv-internal-refs `nwsl/` |
| `asa-american-soccer-analysis.openapi.yaml` | **American Soccer Analysis** (`app.americansocceranalysis.com`): xG, goals added, xPass and salaries for seven U.S. leagues. No key. 16 paths. | sdv-internal-refs `asa/` |
| `fifa-api-v3.openapi.yaml` | **FIFA** front-end API v3 (`api.fifa.com`): competitions, seasons, match calendar, live matches, teams, players, stadiums. No key. 9 paths. | sdv-internal-refs `fifa/` |
| `uefa-frontend.openapi.yaml` | **UEFA** front-end APIs (`comp`, `match`, `standings` and `matchstats.uefa.com`): competitions, teams, players, matches, standings, match statistics. No key. 7 paths. | sdv-internal-refs `uefa/` |
| `fotmob.openapi.yaml` | **FotMob** (`www.fotmob.com`): the JSON behind its league, match, team and player pages. No key. 14 paths. | sdv-internal-refs `fotmob/` |

## Lacrosse

| Spec | API | Source |
|---|---|---|
| `pll-stats.openapi.yaml` | **Premier Lacrosse League** stats API (`stats.premierlacrosseleague.com/api`), the REST proxy behind the league's stats site, plus four `premierlacrosseleague.com/api/league` read routes (per-path `servers`) -- 25 GET operations: schedules (2019-2026), game header, play-by-play with win probability, player and team box scores and insights (2021+), standings, team and player season and advanced stats, season and career leaders, rosters, player bios; Global Lacrosse Games and the WLL schedule. **No token**: the 21 stats-host routes need the stats site's own `Referer` (a required header parameter; 403 `Origin not allowed` without it); the four main-site routes take that site's `Referer` as an optional header. Every captured field carries a description; a field null in every capture stays untyped (`x-observed`) unless its type is known from another route or its meaning. NOT official; wrap-only | sdv-internal-refs `pll/` (catalog + captures 2026-11-25) |
| `nll-stats-app.openapi.yaml` | **National Lacrosse League** (`nllstatsapp.aordev.com`). The feed behind nll.com: schedules and playoffs, standings, teams, players, and matches with player statistics, every goal and every penalty; seasons back to 1998-99 with gaps. 5 operations over one route, no key. No terms found for the feed: live calls only, no bulk pulls, no published files. | sdv-internal-refs `nll/` (`_intake/rest_catalog.py`, captures 2026-12-22) |

ESPN's lacrosse surface (`pll`, `mens-college-lacrosse`, `womens-college-lacrosse`, `nll`) is in the ESPN specs above; it shares no game id with this API.

## Motorsport

| Spec | API | Source |
|---|---|---|
| `nascar-feeds.openapi.yaml` | **NASCAR** (`cf.nascar.com`). The JSON files behind nascar.com and its live leaderboard, for the Cup Series (1), the second series (2) and the Trucks (3): race lists, race weekends (entries, results, stages, practice, qualifying), lap times, lap notes, pit stops, loop data, season points, drivers, tracks. 14 operations, no key. Terms bar automated collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `nascar/` (captures 2026-12-22) |
| `indycar-results.openapi.yaml` | **IndyCar** (`www.indycar.com/api/results`). The routes behind indycar.com's Results and Standings pages: seasons, events and sessions, session results, season points with every race's score, winners by year. 7 operations, no key; the series is a GUID. Terms bar automated collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `indycar/` (captures 2026-12-22) |
| `motogp-api.openapi.yaml` | **MotoGP** (`api.motogp.pulselive.com`). The API behind motogp.com's results pages: seasons since 1949, events, categories, sessions, classifications, grids, world standings, riders, live timing snapshot. 9 operations, no key; ids are UUIDs. Terms allow personal use only: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `motogp/` (captures 2026-12-22) |
| `openf1.openapi.yaml` | **OpenF1** (`api.openf1.org/v1`). OpenF1's documented open-source Formula 1 API, sessions since 2023: laps and sectors, stints, pit stops, positions, gaps, overtakes, race control, weather, results, the championship during a race, car telemetry and location. 18 operations, no key for sessions that are over. CC BY-NC-SA 4.0: credit OpenF1, no commercial use. NOT official | sdv-internal-refs `openf1/` (captures 2026-12-26) |

ESPN's racing surface (`f1`, `irl`, `nascar-premier`, `nascar-secondary`, `nascar-truck`) is in the ESPN specs above.

## Combat sports

| Spec | API | Source |
|---|---|---|
| `ufc-live-stats.openapi.yaml` | **UFC** (`d29dxerjsp82wz.cloudfront.net/api/v3 (ufc.com)`). The two files ufc.com's event pages poll: the fight card, and one fight with strikes by round and target, takedowns, control time, judges' scores and knockdowns. 2 operations, no key; no route lists events. Terms bar automated collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `ufc/` (captures 2026-12-22) |
| `boxerbook-api.openapi.yaml` | **Boxerbook** (`boxerbook.com/v1`). Boxerbook's documented boxing API: schedule, results, boxer search, division rankings. 5 keyless operations (60 requests a minute, 50 a day per address); boxer, bout and event routes need a free key and are only named. Needs a visible credit line; live calls only. | sdv-internal-refs `boxerbook/` (captures 2026-12-22) |
| `open-boxing.openapi.yaml` | **Open Boxing** (`openboxing.org/api`). Documented JSON files of every world title bout, scheduled title bouts, reigns and champions since the 1880s, by weight class and sanctioning body. 7 operations, no key. MIT licensed. | sdv-internal-refs `open-boxing/` (captures 2026-12-22) |
| `sumo-api.openapi.yaml` | **Sumo-API** (`www.sumo-api.com/api`). Documented professional sumo data since 1958: wrestlers, ranks, measurements, ring names, tournaments, banzuke, bouts and winning techniques. 13 operations, no key. Free for sumo projects, with a visible credit and link. | sdv-internal-refs `sumo-api/` (captures 2026-12-26) |

ESPN's MMA surface (`ufc`, `pfl` and 46 more promotions) is in the ESPN specs above; ESPN has no boxing API.

## Rugby

| Spec | API | Source |
|---|---|---|
| `world-rugby-api.openapi.yaml` | **World Rugby** (`api.wr-rims-prod.pulselive.com/rugby/v3`). The API behind world.rugby: men's and women's rankings, internationals since 1871, match summary, timeline and statistics, tournaments with schedules, tables and squads, teams, players. 13 operations, no key. Terms bar automated collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `world-rugby/` (captures 2026-12-22) |
| `nrl-site.openapi.yaml` | **NRL** (`www.nrl.com (<page>/data)`). Every nrl.com page answers its model as JSON at `<page>/data`: draw, ladder, match centre (team lists, timeline, statistics), season leaders, players, for the NRL, NRLW, State of Origin and state competitions. 5 operations, no key. Terms allow personal, non-commercial use: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `nrl/` (captures 2026-12-22) |
| `champion-data-mc.openapi.yaml` | **Champion Data** (`mc.championdata.com/data`). The files behind Champion Data's embedded match centres: competitions, fixtures and full match statistics (player, team, by period, score flow, substitutions) for Super Netball and international netball, the NRL and NRLW. 4 operations, no key. No terms found for the files: live calls only. NOT official | sdv-internal-refs `champion-data/` (captures 2026-12-22) |

ESPN's rugby union (25 numeric league ids) and rugby league (`3`) surfaces are in the ESPN specs above.

## Australian football

| Spec | API | Source |
|---|---|---|
| `afl-api.openapi.yaml` | **AFL** (`aflapi.afl.com.au/afl/v2`). The API behind afl.com.au: competitions (AFL, AFLW, state leagues), seasons, rounds, matches, ladders, teams, squads, players, venues. 9 operations, no key. Terms (Telstra's) bar reproducing or publishing content: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `afl/` (captures 2026-12-22) |
| `squiggle-api.openapi.yaml` | **Squiggle** (`api.squiggle.com.au`). Squiggle's documented AFL API: games and scores, ladder, and the public models' tips, projected ladders and power rankings. 7 operations over one route, no key. Open; asks bots for a User-Agent that says who is calling. | sdv-internal-refs `squiggle/` (captures 2026-12-22) |

ESPN's `afl` surface is in the ESPN specs above.

## Volleyball and NCAA championship sports

| Spec | API | Source |
|---|---|---|
| `fivb-vis.openapi.yaml` | **FIVB** (`www.fivb.org/vis2009`). The federation's documented Volleyball Information System: volleyball and beach volleyball tournaments and matches with set scores. 4 operations over one POST route (XML request, JSON answer), no key for public data. Documented for public use; live calls only. | sdv-internal-refs `fivb/` (captures 2026-12-22) |
| `lovb-site.openapi.yaml` | **League One Volleyball** (`www.lovb.com`). League One Volleyball's site pages: schedule with set scores, standings, club and player statistics, box scores, rosters. 7 operations, no key. The terms bar robots: live calls only. | sdv-internal-refs `lovb/` (captures 2026-12-27) |
| `mlv-site.openapi.yaml` | **Major League Volleyball** (`mlvb.com/api`). The JSON API behind Major League Volleyball's site: clubs, schedule, standings, rosters, season and match statistics. 10 operations, no key. The terms bar robots: live calls only. | sdv-internal-refs `mlv/` (captures 2026-12-27) |
| `ncaa-gql.openapi.yaml` | **NCAA.com GraphQL** (`sdataprod.ncaa.com`). The GraphQL gateway behind ncaa.com's scoreboards and game pages, for every championship sport and division: schedule dates, scoreboards, games, box scores, team statistics, play-by-play, scoring summaries, brackets. 9 persisted queries (GET with a hash), no key. Not stats.ncaa.org. Terms bar automated collection: live calls only, no bulk pulls, no published files. NOT official | sdv-internal-refs `ncaa-gql/` (captures 2026-12-22) |

ESPN's college volleyball, water polo and field hockey surfaces are in the ESPN specs above.

## Aquatics

| Spec | API | Source |
|---|---|---|
| `world-aquatics.openapi.yaml` | **World Aquatics** (`api.worldaquatics.com/fina`). The JSON API behind World Aquatics' site: competitions, medals, results with splits and dives, athletes, rankings, records. 12 operations, no key. The terms bar robots: live calls only. | sdv-internal-refs `world-aquatics/` (captures 2026-12-27) |

## Ultimate

| Spec | API | Source |
|---|---|---|
| `ufa-stats.openapi.yaml` | **Ultimate Frisbee Association** (`www.backend.ufastats.com/api/v1`). The league's documented stats API (docs.ufastats.com): teams, players, games, every event of a game with throw coordinates, and player statistics per game and season since 2012. 6 operations, no key. Documented for public use; live calls only. | sdv-internal-refs `ufa-stats/` (captures 2026-12-26) |

## Cross-sport / odds

| Spec | API | Source |
|---|---|---|
| `the_odds_api.openapi.yaml` | The Odds API (`api.the-odds-api.com`) — sports, current/historical odds, scores across bookmakers (v4) | the-odds-api/odds-api official spec |
| `polymarket-gamma.openapi.yaml` | Polymarket **Gamma** (`gamma-api.polymarket.com`), keyless: market, event and tag metadata (4 paths); limit/offset paging; decimals arrive as strings. NOT official | sdv-internal-refs `polymarket/` (captures 2026-10-06) |
| `polymarket-clob.openapi.yaml` | Polymarket **CLOB** (`clob.polymarket.com`), keyless reads: market list, order book, midpoint, price (4 paths); next_cursor paging. NOT official | sdv-internal-refs `polymarket/` (captures 2026-10-06) |
| `polymarket-us.openapi.yaml` | **Polymarket US** (`gateway.polymarket.us/v1`), the CFTC-regulated US exchange, keyless reads (6 paths): `/v1/markets` (limit/offset, active/closed), one market by `/v1/market/id/{id}` or `/v1/market/slug/{slug}`, and per slug `/v1/markets/{slug}/bbo` (best bid/offer), `/book` and `/settlement` (404 until the market settles; pass the listing's exact `slug`: `aec-` + a Gamma event's `usId` is only a game's game-winner market). NOT official | sdv-internal-refs `polymarket/` (captures 2026-11-18, open + expired/closed samples) |
| `kalshi.openapi.yaml` | **Kalshi** Trade API v2 (`api.elections.kalshi.com/trade-api/v2`), keyless market-data routes: exchange status, series, events, markets, orderbook, trades (9 paths); opaque `cursor` paging. Trading and portfolio routes need keys and are out of scope. NOT official | sdv-internal-refs `kalshi/` (captures 2026-10-06) |
| `cbssports-napi.openapi.yaml` | CBS Sports **NAPI** (`api.cbssports.com/napi`) — auth-free REST; registry-generated OpenAPI 3.1, 82 endpoints (leagues/seasons/teams/rosters/standings/scoring/odds). Live game scoring + recruiting are torq-only / id-gated. | sdv-internal-refs `cbs/` |

> The ESPN and Fox specs above are generated from `sdv-internal-refs` (`espn/`, `fox/`)
> and cover all sports via path parameters. The per-sport endpoint **catalogs** in
> `sdv-internal-refs/espn/catalogs/*_endpoint_catalog.md` remain the breadth reference
> for league-slug coverage across all sports.
