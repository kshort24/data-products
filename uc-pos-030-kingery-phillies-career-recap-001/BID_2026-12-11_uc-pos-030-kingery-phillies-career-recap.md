# BID: An Ode to Scott Kingery. A governed Phillies career recap (2018–21, plus the 2026 epilogue), with a moments ledger built for the client's video

**Status:** FILED 2026-12-11 23:41 ET · **AWARDED by RFP rule (treat as winner)** · delivery and actuals in `07` §5.
**Bidder:** the data product organization (`data-product-owner`, bidding for all seven departments) · **Human DPO:** Kellen Short
**ID reservation:** UC **#72** · contract `uc-pos-030` · build `dp_uc72` · folder `uc-pos-030-kingery-phillies-career-recap-001`
**Collision check (23:40 ET):** the UC71 ledger patch reserves "next: UC #72 / dp_uc72 (pos `uc-pos-030`)". No `dp_uc72*` in the MLB root or `out/`; no `uc-pos-030` folder; the only
`uc-pos-030` / `dp_uc72` strings in either plane are the UC70/UC71 reservation lines.

## The ask
A career recap of Scott Kingery as a Phillie, in the scouting-report voice, PDF required, interactive dashboard "if it makes sense", one-stop report that intertwines prose,
data and embedded video. Five client observations to grade:
1. *"He crushed Max Fried!"*
2. *"He was awesome in the first half of 2019 and deserved to be an All-Star."*
3. *"He had a few silly outfield assists."*
4. *"He laid down some bunts in 2018."*
5. *"He started hot with the homer, outfield assist, and grand slam against the Reds in April."*
Plus a fact to verify: *"his lone hit in 2026 … came against the Phillies."*

The organization reads the buyer's question as: **who was Scott Kingery at the plate, in the field and on the bases over four Phillies seasons, which of the client's memories hold up
in the log, and where are the plays worth putting in the video?** The client is cutting the video himself; the organization's job is to hand him the play list.

## Layer 1: what the scoping found (`use-case-validator`, `source-system-profiler`, `domain-steward-proxy`)
| Gap | Finding | Resolution |
|---|---|---|
| **G-1 entity** | Name-parse of `des` (terminal "Scott Kingery …" rows) resolves to one id, **664068**, 4,442 rows. | EN-1 lock by MLBAM id; name only for parsing fielder credit. |
| **G-2 the frame** | Batting rows 2018 (137 G), 2019 (125), 2020 (36), 2021 (11); **2026: 4 PA in 2 games, all Phillies-pitching rows (Cubs)**. B-Ref (CI-1) shows 2026 = 4 PA in total, so every 2026 PA he took came against the Phillies. 2022: 1 game, no PA (CI-1). | Career = regular season 2018–21 (batting role). Epilogue = 2026 pitching-role rows, never pooled with the Phillies career. |
| **G-3 games** | Public 325 Phillies games (CI-1: 147/126/36/15/1). The log has 309 games with a PA. | AB-1: games with a PA + defensive-only + pinch-run-only games from fielder/runner columns; printed against CI-1. |
| **G-4 Fried** | Fried's id (608331) is not printed on batting rows. | EN-3: lock Fried by name-parse of his own batting `des` rows (pre-2022 pitchers batted) before any head-to-head is computed. |
| **G-5 "All-Star"** | No league log in the plane: NL 2B/utility rivals cannot be computed. The Phillies' lone 2019 All-Star was J.T. Realmuto (CI-4). | AS-1 is a **Phillies-frame** case (house first halves, Realmuto's 2019 first half, the roster-reveal cut on 6/30) and says so. No MLB-wide claim. |
| **G-6 halves** | `eras.json` governs only `asb_2026`. | AS-0 registry of All-Star Game dates 2015–25 (carry-in CI-5), 2020 excluded (no ASG). First half = games before the ASG date. |
| **G-7 assists** | `des` is on every pitch 2015–25 (EC-2, uc-def-003). | OA-1 reads the terminal row only. |
| **G-8 video** | No `play_id` in the house schema, so no Savant clip link can be built. | ML-1 moments ledger keys every moment on `game_pk` + `at_bat_number` (+ inning, count, pitch) with a clip-slot filename the client drops his cut into. |

## Data position (verified at bid time)
House log `data/phillies/phils_2015..2026.parquet` (K58 column set), anchor 2026-10-01; key `game_pk, at_bat_number, pitch_number`; `des`, `description`, `events`,
`fielder_3..9`, `hc_x/hc_y`, `launch_speed/angle`, `estimated_woba_using_speedangle`, `bat_score/post_bat_score` present. ENV-3/5/6/7/9 at T0: `/tmp/kh72`,
`requirements-render.txt` copied then installed (pandas 2.2.3, plotly 6.0.1, kaleido 0.2.1, weasyprint 70.0); ENV-8 foreground ≤175 s.

**Carry-ins (labelled at every use, never computed on):** CI-1 Baseball-Reference season lines 2018–26 (2018 .226/.267/.338 484 PA; 2019 .258/.315/.474 19 HR 500 PA;
2020 .159/.228/.283; 2021 .053 in 19 PA; 2022 1 G 0 PA; 2025 LAA 29 PA; 2026 CHC 8 G 4 PA 1 H) · CI-2 six-year, $24M extension signed 2018-03-25 before his debut,
club options 2024–26 (MLB.com) · CI-3 debut 2018-03-30, Opening Day (Wikipedia; MLB.com) · CI-4 Realmuto the Phillies' lone 2019 All-Star; rosters revealed 2019-06-30;
ASG 2019-07-09 (MLB.com) · CI-5 ASG dates 2015–25 · CI-6 2026: Cubs contract selected 3/25, DFA 4/24, released by Iowa 7/19 (MLB.com transactions) ·
CI-7 traded to the Angels before 2025 (Phillies Nation).

## Pre-registration (filed 23:41 ET)
**Disclosure (what the organization saw before filing).** The T0 probe printed: Kingery's PA counts by season and role; the April 2018 game-by-game event strings
(including the 4/9 HR and the 4/10 grand slam text); the three terminal-row `des` strings matching an outfield assist; the bunt pitch counts by season and the 7 bunt `des`
rows; his 15 PA against pitcher 608331 with event text; a rough unweighted slash for each season, for 2019 split at 7/7, and by 2019 month; the 4 PA of 2026.
**Not computed:** any wOBA/xwOBA, any pool, rank or percentile, any Phillies-hitter comparison (Fried or All-Star), the cumulative curves, GW-1, positions, any figure.

**HP-01 Fried (FR-1).** Head-to-head = regular-season PA with `pitcher == Fried` (EN-3). **CONFIRMED** if all three hold: (a) house wOBA vs Fried ≥ .400; (b) rank top-3
among Phillies hitters with ≥ 10 PA vs Fried, 2017–26; (c) ≥ .100 above his own Phillies career wOBA. **PARTLY** on two; **NOT CONFIRMED** otherwise.
xwOBA vs Fried printed beside it (contact vs results), and the sample (PA) on every line.
**HP-02 first half 2019 (AS-1).** "Awesome": **CONFIRMED** if first-half 2019 wOBA ≥ .350 and in the top quartile of Phillies first halves 2015–26 (≥ 150 PA, 2020 excluded).
"Deserved to be an All-Star", Phillies frame only: **SUPPORTED** if his first-half wOBA *and* xwOBA both exceed Realmuto's first-half 2019 line, on the 6/30 roster-reveal cut
and on the full first half; **PARTLY** if one of the two; **NOT SUPPORTED** otherwise. The PA gap (volume) is printed, never hidden. No MLB-wide verdict.
**HP-03 outfield assists (OA-1).** An OF assist = terminal-row `des` matches `(left|center|right) fielder Scott Kingery to`, with the named position's `fielder_7/8/9 == 664068` on
that row. Class: **throw-out** (runner retired advancing) or **double-off** (batter retired on the catch, runner doubled off). "A few" = 2–5; "silly" = **CONFIRMED** if
a majority are double-offs. Context: every Phillies outfielder's OF assists 2018–21 by the same rule, per OF game.
**HP-04 bunts (BU-1).** A bunt attempt = a pitch with `description` in {foul_bunt, missed_bunt, bunt_foul_tip} or a ball in play whose `des` contains "bunt".
**CONFIRMED** if 2018 has ≥ 3 bunts in play and more bunt attempts than any other Kingery season. Context: Phillies bunt hits by player, 2018.
**HP-05 the Reds series (RS-1).** **CONFIRMED** if the log holds, against CIN in April 2018, a HR, a grand slam and an OF assist (OA-1), and his cumulative wOBA at the end
of that series is ≥ .350. The fall that followed is printed (cumulative curve, CU-1), not judged.
**HP-06 2026.** **CONFIRMED** if his 2026 rows hold exactly one hit and it came with the Phillies in the field, reconciled to CI-1 (1 H in 4 PA).
**CU-1 cumulative wOBA by PA** (house `cumulative_metric.py`, one line per season, endpoints reconciled to the season panel; 2019 highlighted).
**PO-1 positions** games by position by season from `fielder_3..9` on Phillies-pitching rows (utility profile; no defensive value claimed).
**GW-1 deciding runs** inherited from K67 for 2018–21, ranked among Phillies hitters with ≥ 500 PA in 2018–21.
**ML-1 moments ledger.** Every play cited by HP-01..06, plus the debut hit, every home run, the bunt hits and the GW-1 plays, one row each with `game_pk`, `at_bat_number`,
inning, count, pitcher, pitch, EV/LA/distance where tracked, the play text, and a clip slot `clips/<id>.mp4`. Descriptive; no ranking of "best" moments.

A bar changed after publication is a breaking change (`version-controller`).

## Why this shop wins
1. **It grades the memories against the log and says which ones are true.** Each claim gets a bar filed before the number exists.
2. **It hands the editor a play list.** The moments ledger is the bridge from the analysis to the client's video: every cited play, keyed so the clip can be found and dropped in.
3. **Inherit, don't re-derive.** K67 (`load_house`, TP-1, GW-1, `field_outline`) over the K61 chain (`season_panel`, `hitter_seasons`, `house_percentile`, `derive_loc`),
   the house `cumulative_metric.py`, uc-def-003's EC-2 terminal-row rule, `recap_viz` V1–V7.
4. **It will not call a Phillies-frame case an MLB verdict.** The All-Star question is answered as far as the plane allows and the boundary is printed.

## Product types explored
| # | Form | Owns | Bid |
|---|---|---|---|
| P1 | Reader report (md → PDF, scouting-report voice) | bottom line, career, the five claims graded, moments table with clip slots | **Build (hero)** |
| P2 | "Ode" interactive dashboard (house shell; plotly via `render.plotly_script_tag()`) | chapters with prose + charts + an embedded `<video>` slot per moment, reel order, season inspector | **Build** |
| P3 | Moments ledger CSV (the clip manifest) | the editor's play list | **Build** |
| P4 | Published Artifact | local video files cannot play from a hosted page | Not offered (offered in reply only) |

## Scope
**In:** kernel, build, receipts, EDA to file, FR-1/AS-1/OA-1/BU-1/RS-1/CU-1/PO-1/GW-1/ML-1, HP-01..06, ~8 figures, PDF, dashboard, harness, `00`–`07`, README, contract,
ledger patch. **Out:** video editing or hosting, MLB-wide ranks, defensive run value (OAA/DRS), minor-league or Angels data, the client's clips (never read or moved).

## Price
**Basis:** UC71 actual (≈ 235k / 30 min), UC67 Bohm career retrospective (same `pos` career shape). **Down:** four short seasons, no forecast, K67 inheritable. **Up:** six claims
(each needs its own population), a moments ledger joined to the dashboard's video slots, a second consumable surface designed around media.
T0 is sunk at bid time (two-plane recon, Bohm/Turner packages, skill load, env, T0 probe, web carry-ins): ≈ 120k on the turn log.

| Phase | Tokens | Minutes |
|---|---|---|
| T0 intake, recon, env, probe, carry-ins, Layer-1 scoping, BID (**sunk**) | 120k | 10 |
| T1 kernel + build + receipts + HP + EDA + ML-1 | 45k | 10 |
| T2 figures (~8) + brand + V1–V7 audit | 35k | 8 |
| T3 Ode dashboard with video slots | 22k | 6 |
| T4 report + PDF | 20k | 5 |
| T5 harness + DQ + certification | 15k | 4 |
| T6 `00`–`07`, README, contract, ledger patch | 35k | 8 |
| D defect discovery (always priced) | 12k | 4 |
| **BID** | **≈ 305k** | **≈ 55 min** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85% in / 15% out) ≈ **$4.9**, band **$3.9–5.9**. API-equivalent value; Cowork bills subscription usage.
**De-scope options priced:** no dashboard (−22k / −6 min) · no PDF, markdown only (−6k / −2 min) · no harness (not offered).

**Competitive position.** A shop without the house kernel rebuilds the loader, wOBA weights and pools (≈ 60k more). A shop that answers "deserved to be an All-Star" from a
first-half slash line alone ignores that he took 218 PA in that half (the probe) and that the Phillies' own All-Star was a catcher with roughly twice the playing time. A shop
that hands the client a polished PDF without the moments keyed to `game_pk` and at-bat leaves him to hunt for every clip by hand.

## Assumptions, exclusions, carry-ins
A-1 regular season only · A-2 Phillies-frame ranks only, populations named on every superlative · A-3 xwOBA from Statcast `estimated_woba_using_speedangle` (K61 XW-1) ·
A-4 no injury or health inference; absences appear only as carry-in dates if cited. Entity lock by MLBAM 664068. Carry-ins labelled at every use and never computed on.
