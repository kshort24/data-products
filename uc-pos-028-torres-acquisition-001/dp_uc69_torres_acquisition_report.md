# The eye, not the bat: what the Phillies signed in Gleyber Torres
### Acquisition read · 2B · bats R · Gleyber Torres (MLBAM 650402) · 2018–26 regular season · data through 2026-09-22

**Prepared for:** front office, hitting department, pro scouting, lineup construction · **Question:** who will Gleyber the hitter be? (offense only)

**Approach line:** 2022–24 swing 47.1% / chase 24.8% / BB 9.0% · Detroit 2025–26 swing 41.2% / chase 17.8% / BB 13.5% · heart-of-the-zone swing 75.3% → 75.0%

**Governance:** Use Case #69 (`uc-pos-028`) · build `dp_uc69` v1.0.0 · kernel `dp_uc69_kernel.py` imports `dp_uc68_kernel` and `dp_uc59_kernel` (sha256-pinned chains). New objects OS-1, LC-1, DS-1, SD-1, CR-1, BS-1 are provisional, filed in the BID before they were computed. DQ 24/0/0 · harness 71/71 · see `05_quality_certification.md`.

**Companion:** `dp_uc69_torres_acquisition_dashboard.html`, the same story in six chapters plus receipts.

> ⚠️ **Read this first: data window, sources, carry-ins.**
>
> - **Entity lock:** MLBAM 650402, never a name filter. Regular season for every rate (19,270 pitches); 990 postseason pitches (2018–25) sit in their own ledger.
> - **Source:** `data/opponents/gleyber.parquet` (pulled 2026-11-30); 60 other files carry his rows and all de-dupe into it (the client frame = 20,260 rows, DQ EN-3). `truncated_pa` (6 regular-season rows) is non-terminal (TP-1).
> - **'Detroit' = 2025–26 pooled (1,048 PA); the baseline is 2022–24 (1,909 PA).** 2026 alone is 420 PA.
> - **Ranks and percentiles** are Phillies hitter-seasons 2015–26 with ≥250 PA (104 seasons, 40 hitters); Torres is inserted for rank only. **Not MLB-wide.**
> - **Carry-ins, never computed on:** CI-1 One-year, $12M contract with the Phillies, agreed 2026-11-30; CI-2 2026 with Detroit: .727 OPS in 420 PA; 'limited by injuries'; CI-3 2026: 18.9% chase rate, 13.5% walk rate; CI-4 9.1% walk rate with the Yankees 2018–24; walks 'developed considerably' in two Detroit seasons; CI-5 Phillies lineup described as left-handed-heavy; Daulton Varsho (L) signed the same day (UC68); CI-6 Alec Bohm signed with Kansas City; Torres projected at second base, Stott at third.
> - **No medical inference.** The log shows what his swing did, not why.

---

## Bottom line
**An on-base second baseman with a below-median slug and a chase rate that would rank second-lowest among Phillies regular seasons since 2015. Detroit made him that hitter by cutting bad swings, not good ones. He does hit lefties, so the notebook's 'meh' was wrong. The thing to watch is the bat: 2026 was his slowest tracked swing and his softest top-end contact.**

1. **High OBP, limited SLG: OS-1 CONFIRMED.** Detroit line (2025–26, 1,048 PA): OBP .361, #12 of 105 Phillies hitter-seasons since 2015 (89th percentile); SLG .378, #86 (18th); ISO .120 (15th). His nearest Phillies neighbours are César Hernández 2016 and 2018.
2. **Limited chase: LC-1 CONFIRMED, and near the top of the pool.** Detroit chase rate 17.8%, #2 of 105; only Andrew McCutchen 2019 (14.7%) chased less. He was already 80th-percentile in 2022–24 (24.8%).
3. **The approach change is real, and it is selective, not passive (DS-1 SELECTIVE).** Against 2022–24: chase -7.0 pts (z -6.4), overall swing -5.9 pts, but heart-of-the-zone swing rate 75.3% → 75.0% (SAME). BB% +4.6 pts (CHANGED), K% -1.6 pts, +0.20 pitches per PA. The cost: he takes more borderline strikes (edge-in swing 64% → 56%), and his heart swings did less damage.
4. **Does he crush lefties? Yes (CR-1 CRUSHES); the 'meh' does not hold.** Career xwOBA vs LHP .370 on 1,233 PA, 83rd percentile of 93 Phillies right-handed hitter-seasons vs LHP; Detroit .394 (90th) with a .402 OBP. Left-handed batters took 56.7% of Phillies PA in 2026, and Phillies righties hit .315 xwOBA vs LHP.
5. **What to watch: the bat, not the eye.** Mean bat speed 66.7 mph in 2026, -1.6 on 2024 (BS-1 CHANGED, z -5.4); fast swings 3%; EV90 100.3 (5th pct). 2025 was not slower (SAME). CI-2 reports he was limited by injuries in 2026; the log cannot say whether that is why. Nothing here is a forecast.

## The notebook's questions, answered

| You asked | Answer |
|---|---|
| *Who will Gleyber the hitter be?* | The Detroit hitter: OBP in the top eighth of Phillies seasons, slugging in the bottom fifth, chase near the very bottom. Twice in two years, so it is not a one-season walk spike. |
| *High OBP but limited SLG* | CONFIRMED (OS-1): 89th pct OBP, 18th pct SLG. |
| *Limited chase* | CONFIRMED (LC-1): 17.8%, #2 of 105. |
| *Does he crush lefties? Meh.* | NOT CONFIRMED: CR-1 CRUSHES (83rd pct career, 90th Detroit). |
| *How has his approach changed the last two years?* | Selective (DS-1): far fewer chases, the same heart swings, more walks, a little less contact damage. |
| *Something about his swing decisions?* | Best on waste pitches; he gives back some value taking borderline strikes, and heart swings earned less in Detroit. |
| *How has his bat speed been? How does he handle velo?* | Below most Phillies regulars and down in 2026 (BS-1 CHANGED); 95+ was fine through 2025 and soft in 2026 on 91 PA. |

## 1 · The season line
Nine seasons, the client's KPI list plus xwOBA and WR-1. Detroit owns the on-base columns: OBP .358 and .364, BB% 13.5% and 13.6%, chase 17.1% and 18.9%. The slugging went the other way after 2023: .453 → .378 → .387 → .363. Career WR-1 112.

| Season | Team | PA | G | AVG | OBP | SLG | OPS | wOBA | xwOBA | wRC+† | K% | BB% | HR/PA | Chase | Whiff | HH% | EV90 | Bat spd‡ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2018 | NYY | 484 | 122 | .271 | .340 | .480 | .820 | .349 | .338 | 124 | 25.2% | 8.7% | 5.0% | 30.2% | 31.4% | 36.8% | 103.2 | — |
| 2019 | NYY | 604 | 144 | .278 | .337 | .535 | .871 | .359 | .342 | 126 | 21.4% | 7.9% | 6.3% | 31.1% | 28.0% | 36.8% | 104.0 | — |
| 2020 | NYY | 160 | 42 | .243 | .356 | .368 | .724 | .326 | .334 | 104 | 17.5% | 13.8% | 1.9% | 20.3% | 28.0% | 38.0% | 102.9 | — |
| 2021 | NYY | 516 | 127 | .259 | .331 | .366 | .697 | .307 | .331 | 95 | 20.2% | 9.7% | 1.7% | 22.6% | 26.3% | 35.7% | 103.3 | — |
| 2022 | NYY | 572 | 140 | .257 | .310 | .451 | .761 | .328 | .326 | 113 | 22.6% | 6.8% | 4.2% | 27.8% | 27.2% | 45.1% | 104.7 | — |
| 2023 | NYY | 672 | 157 | .273 | .347 | .453 | .800 | .346 | .363 | 119 | 14.6% | 10.0% | 3.7% | 25.9% | 21.8% | 40.3% | 103.9 | 69.4 |
| 2024 | NYY | 665 | 154 | .257 | .331 | .378 | .709 | .313 | .315 | 102 | 20.5% | 9.8% | 2.3% | 21.4% | 22.9% | 35.4% | 102.6 | 68.4 |
| 2025 | DET | 628 | 145 | .256 | .358 | .387 | .745 | .332 | .364 | 113 | 16.1% | 13.5% | 2.5% | 17.1% | 19.5% | 39.0% | 104.6 | 68.6 |
| 2026 | DET | 420 | 96 | .260 | .364 | .363 | .727 | .328 | .325 | 108 | 19.3% | 13.6% | 1.9% | 18.9% | 22.5% | 32.3% | 100.3 | 66.7 |

*†WR-1 (park-unadjusted, not FanGraphs). ‡Mean bat speed on tracked swings (BT-1); 2023 covers 42% of swings. G = games with a PA. 2020 = 60-game season. Source: `out/dp_uc69_season_panel.csv`.*

![f2_cum_obp](out/dp_uc69_f2_cum_obp.png)
*Cumulative OBP by PA; 2025 red, 2026 navy, 2018–24 grey; dotted = 2022–24 pooled. `out/dp_uc69_cumulative_by_pa.csv`.*

![f3_cum_slg](out/dp_uc69_f3_cum_slg.png)
*Cumulative SLG by PA. Same receipt.*

## 2 · High OBP, limited SLG
Placed among 105 Phillies hitter-seasons (2015–26, ≥250 PA; he was not a Phillie, so his seasons are inserted for rank only), the Detroit line is top-12 on OBP and bottom-20 on SLG. OS-1 needed OBP ≥ 75th and SLG ≤ 50th: it got 89th and 18th. By year, only 2019 (SLG 98th pct, 38 HR) breaks the pattern. He also does not walk-and-slug like the pool's top OBP seasons; he walks and slaps (ISO .120 vs .164 in 2022–24).

| Metric (of 105 Phillies seasons) | Detroit 2025–26 · rank · pct | 2022–24 · rank · pct | 2025 | 2026 | Pool median |
|---|---|---|---|---|---|
| OBP | .361 · #12 · 89th | .330 · #40 · 62nd | #15 | #8 | .318 |
| SLG | .378 · #86 · 18th | .427 · #51 · 51st | #81 | #89 | .423 |
| ISO | .120 · #89 · 15th | .164 · #57 · 46th | #80 | #97 | .170 |
| wOBA | .330 · #42 · 60th | .329 · #43 · 59th | #41 | #46 | .322 |
| xwOBA | .349 · #20 · 81st | .335 · #35 · 67th | #13 | #45 | .320 |
| BB% | 13.5% · #11 · 90th | 9.0% · #32 · 70th | #11 | #11 | 6.7% |
| K% (low = #1) | 17.4% · #29 · 73rd | 19.0% · #35 · 67th | #19 | #37 | 21.7% |
| Chase (low = #1) | 17.8% · #2 · 99th | 24.8% · #21 · 80th | #2 | #3 | 30.3% |
| Whiff (low = #1) | 20.7% · #26 · 75th | 23.9% · #42 · 60th | #23 | #35 | 25.7% |
| Hard-hit | 36.4% · #71 · 32nd | 40.0% · #54 · 49th | #58 | #84 | 40.1% |
| Barrel | 7.4% · #48 · 54th | 8.2% · #41 · 61st | #41 | #65 | 6.9% |

*KP-1: rank = 1 + pool seasons strictly better; percentile = share strictly worse. `out/dp_uc69_kp1_ranks.csv`.*

![f4](out/dp_uc69_f4_obp_slg_context.png)
*OBP vs SLG, Phillies hitter-seasons 2015–26 ≥250 PA; dotted lines are the OS-1 bars. `out/dp_uc69_pool_hitter_seasons_250.csv`.*

## 3 · Limited chase, and the approach change
AS-1 against 2022–24 (1,909 PA), the three seasons before Detroit. Changed: swing, chase, out-of-zone-region swing, whiff, in-zone whiff, BB%, P/PA. Same: heart swing rate (-0.3 pts), zone rate (-0.3 pts; pitchers did not change how they pitched him). Leans: K% down, OBP up, hard-hit down, pull-air down. Against the whole Yankee career (2018–24, the CI-4 frame) DS-1 is still SELECTIVE. 2026 vs 2025: no CHANGED call; heart swing up and hard-hit down both LEAN.

![f5](out/dp_uc69_f5_chase_bb_context.png)
*Chase vs walk rate, Phillies hitter-seasons 2015–26 ≥250 PA; Torres's seasons joined in order.*

| Metric | 2022–24 | 2025 | 2026 | Detroit vs 2022–24 | 2026 vs 2025 |
|---|---|---|---|---|---|
| Pitches per PA | 4.03 | 4.22 | 4.24 | CHANGED (z +2.5) | SAME (z +0.1) |
| Swing rate | 47.1% | 40.7% | 41.9% | CHANGED (z -6.3) | SAME (z +0.8) |
| Chase rate | 24.8% | 17.1% | 18.9% | CHANGED (z -6.4) | LEANS (z +1.1) |
| Out-of-zone-region swing rate (edge-out + waste) | 27.6% | 19.2% | 21.5% | CHANGED (z -6.7) | LEANS (z +1.4) |
| Heart swing rate | 75.3% | 73.1% | 78.0% | SAME (z -0.2) | LEANS (z +1.8) |
| Whiff rate | 23.9% | 19.5% | 22.5% | CHANGED (z -2.6) | LEANS (z +1.5) |
| In-zone whiff rate | 19.0% | 14.9% | 15.8% | CHANGED (z -3.0) | SAME (z +0.5) |
| Pitches in the zone | 49.5% | 49.5% | 48.7% | SAME (z -0.3) | SAME (z -0.5) |
| BB% | 9.0% | 13.5% | 13.6% | CHANGED (z +3.9) | SAME (z +0.0) |
| K% | 19.0% | 16.1% | 19.3% | LEANS (z -1.1) | LEANS (z +1.3) |
| OBP | .330 | .358 | .364 | LEANS (z +1.7) | SAME (z +0.2) |
| Hard-hit rate | 40.0% | 39.0% | 32.3% | LEANS (z -1.6) | LEANS (z -1.8) |
| Barrel rate | 8.2% | 8.2% | 6.1% | SAME (z -0.6) | LEANS (z -1.1) |
| Pulled air balls (share of BIP) | 16.8% | 15.5% | 11.5% | LEANS (z -1.7) | LEANS (z -1.5) |

*AS-1: pooled two-proportion z (P/PA: Welch t); CHANGED |z| ≥ 1.96, LEANS ≥ 1.0. `out/dp_uc69_as1_calls.csv`.*

![f6](out/dp_uc69_f6_approach_shift.png)
*Level change in points vs 2022–24, coloured by the AS-1 call; DS-1 legs in the subtitle.*

## 4 · Swing decisions
SD-1 splits every located pitch into four regions on the house K59 geometry and prices each decision with Statcast run value (batter's side). In Detroit he swung at 12% of waste pitches (2022–24: 18%), and his takes there earned +5.7 runs per 100 pitches (+4.7). Heart swings held at 75%, but they earned -0.5 runs per 100 heart pitches against +0.8 before: the eye improved and the damage on hittable pitches did not come along. Total decision value: +0.33 (2022–24), +0.43 (2025), +0.11 (2026) runs per 100 pitches.

| Region | Period | Share of pitches | Swing | Whiff | Runs/100 on swings | Runs/100 on takes | Runs/100 total |
|---|---|---|---|---|---|---|---|
| Heart (in zone, off the edge) | 2022-24 (2,069) | 27% | 75% | 15% | +0.81 | -1.50 | -0.68 |
| Heart (in zone, off the edge) | Detroit (1,139) | 26% | 75% | 11% | -0.55 | -1.52 | -2.07 |
| Edge, inside the zone | 2022-24 (1,425) | 19% | 64% | 23% | -1.84 | -1.77 | -3.61 |
| Edge, inside the zone | Detroit (871) | 20% | 56% | 18% | -2.30 | -2.28 | -4.57 |
| Edge, outside the zone | 2022-24 (1,299) | 17% | 49% | 27% | -1.26 | +0.73 | -0.53 |
| Edge, outside the zone | Detroit (742) | 17% | 39% | 30% | -2.21 | +1.54 | -0.67 |
| Waste (well off the plate) | 2022-24 (2,893) | 38% | 18% | 47% | -1.30 | +4.69 | +3.38 |
| Waste (well off the plate) | Detroit (1,674) | 38% | 12% | 54% | -0.79 | +5.67 | +4.88 |

*SD-1: run value = Σ Statcast delta_run_exp × 100 / pitches in the region, batter's side (+ is good for Torres). `out/dp_uc69_sd1_regions.csv`.*

![f7](out/dp_uc69_f7_swing_decisions.png)
*Swing rate and decision value by region, 2022–24 vs 2025 vs 2026.*

## 5 · Lefties, and the lineup
CR-1 CRUSHES: both legs met (vs-LHP xwOBA above the Phillies-RHB median, .370 vs .332; split gap +.042 vs a median +.029, the narrower leg, 63rd pct). The edge is in every era. Detroit made it louder: vs LHP .402 OBP, 18.6% BB, 15.6% chase on 301 PA. Against righties, Detroit is an OBP bat with no slug: .344 / .351 on 747 PA.

| Split | PA | OBP | SLG | wOBA | xwOBA | BB% | Chase | Barrel |
|---|---|---|---|---|---|---|---|---|
| vs LHP, career | 1,233 | .360 | .494 | .365 | .370 | 12.1% | 22.5% | 10.8% |
| vs RHP, career | 3,488 | .332 | .404 | .321 | .328 | 9.3% | 24.9% | 7.3% |
| vs LHP, Detroit | 301 | .402 | .450 | .373 | .394 | 18.6% | 15.6% | 9.7% |
| vs RHP, Detroit | 747 | .344 | .351 | .313 | .331 | 11.5% | 18.8% | 6.5% |

*`out/dp_uc69_platoon_career.csv`, `out/dp_uc69_platoon_det.csv`. CR-1 pool: `out/dp_uc69_cr1_pool_rhb_by_hand.csv`.*

![f8](out/dp_uc69_f8_platoon_context.png)
*xwOBA by pitcher hand vs Phillies right-handed hitter-seasons 2015–26.*

## 6 · Bat speed and velocity
The client's two asides. Bat speed (BT-1, tracked swings): 68.4 / 68.6 / 66.7 mph in 2024–26, slower than most of the roughly ten Phillies regulars with tracking each year (10th pct in 2026). Velocity (VS-1): Detroit xwOBA .364 on 95+ fastballs (218 PA) vs .403 below 95; 2026 alone .309 on 91 PA. He sees more of it every year (25% of fastballs at 95+ in 2018–21, 35% in 2026).

![f9](out/dp_uc69_f9_bat_speed_contact.png)
*BT-1 bat speed and EV90 vs Phillies hitter-seasons. `out/dp_uc69_bat_tracking.csv`, `out/dp_uc69_contact_by_year.csv`.*

![f10](out/dp_uc69_f10_velocity.png)
*VS-1, fastballs only; bars are xwOBA with PA. `out/dp_uc69_vs1_fastball_velo.csv`.*

## 7 · Your notebook, graded
Bars were filed in the BID (2026-12-04 00:52 ET) before any rank was computed; *values seen* means the season line had been printed, not the pool.

| HP | Claim | Bar | Result | Verdict |
|---|---|---|---|---|
| HP-01 | *High OBP* | OS-1 leg A: DET (2025-26) OBP at or above the 75th percentile of Phillies hitter-seasons 2015-26 (>= 250 PA) | OBP .361 on 1048 PA: #12 of 105, 89th pct (pool median .318). 2025 86th and 2026 93rd percentile on their own; the Yankee years ranged 40th-86th. | **CONFIRMED** |
| HP-02 | *but limited SLG* | OS-1 leg B: DET SLG at or below the pool median (50th percentile) | SLG .378: #86 of 105, 18th pct (median .423); ISO .120, 15th pct. OS-1 overall: CONFIRMED. 2019 (SLG 98th pct) is the only season that breaks the pattern. | **CONFIRMED** |
| HP-03 | *Limited chase* | LC-1: DET chase rate at or above the 75th house percentile (75% of pool seasons chase more) | chase 17.8%: #2 of 105 (lowest is #1), 99th pct; pool median 30.3%. 2022-24 was already 80th pct (24.8%); Detroit took him from good to nearly the best in the pool. | **CONFIRMED** |
| HP-04 | *Does he crush lefties? Meh.* | CR-1 = PARTIAL or NO (the client's 'meh') | CR-1 CRUSHES: career xwOBA vs LHP .370 (1233 PA), 83th pct of 93 Phillies RHB-seasons vs LHP (median .332); split gap +.042 vs median +.029. Sensitivity, DET only: CRUSHES (xwOBA vs LHP .394 on 301 PA, 90th pct). | **NOT CONFIRMED** |

**HP-05, your three cells reproduced.** Your own functions (IX-1, extracted from `Baseball Functions.ipynb` and pinned) run on your frame (`nphl[nphl.player_name == 'Torres, Gleyber']`, 20,260 rows, identical to the subject file). Two gaps, both known house defects: PA +6 in total (2021 +1, 2022 +3, 2024 +1, 2025 +1: exactly the TP-1 rows), and OBP up to 0.007 low (2018; 2026 yours .357 vs governed .364). Chase and bat speed match to the third decimal. `out/dp_uc69_client_reconciliation.csv`.

## 8 · Your code, reviewed

| # | Finding | On this player · fix |
|---|---|---|
| CR-1 | nresults counts truncated_pa as a PA (TP-1) | +6 PA across 2021/22/24/25; equals the regular-season TP-1 rows exactly (the 7th is a 2024 postseason row). Point nresults at the governed nresults_unrounded (UC68 E-3, still open). |
| CR-2 | legacy OBP denominator (REC-2) | largest OBP gap 0.007 (2018); the client's 2026 OBP is .357, governed .364. Same fix as CR-1. The client's own number understates the very skill the hypothesis is about. |
| CR-3 | 'stand' in the level list | Torres bats R only, so it is harmless here; for a switch-hitter it would split every season in two. Keep it; label it. The governed panel drops it for a one-sided hitter. |
| CR-4 | mu_bat_speed = mean of bat_speed over every row | matches BT-1 to the decimal on this file (bat_speed is only populated on swings). No change to the number. Add the tracked-swing count beside it: 2023 covers 42% of swings, so 2023 is not comparable. |
| CR-5 | inds merged in cell 2, its columns never shown | dead merge (no effect on output). Drop it or show it. |
| CR-6 | pull_air_rate / hr_rate requested in kpis | hr_rate and pull_air_rate are not produced by the merges shown; the selection would KeyError unless an earlier cell defined them. Governed panel carries both (HR/PA, K56 pull-air). |
| CR-7 | career-by-hand (cell 2) pools 2018-26 with no era | the vs-LHP edge is real in every era, so the pooled cell does not mislead here; vs-RHP moved more. Add era or DET to the level; CR-1 prints both. |
| CR-8 | chase_rate on all pitches vs typed pitches | largest chase gap 0.000: legacy and governed agree to the third decimal or nearly. No change. |

## Candid data-window & freshness caveats
- Ranks and percentiles are Phillies hitter-seasons (2015–26, ≥250 PA; 104 seasons, 40 hitters), Torres inserted for rank only. They are not MLB-wide: the plane has no league log.
- 2026 is 420 PA; the Detroit vs-LHP line is 301 PA; 2026 95+ fastballs 91 PA. Read direction, not decimals, on any single-season split.
- SD-1 zone regions use per-pitch sz_top / sz_bot from Statcast (located on 99.64% of pitches). Run value is Statcast's delta_run_exp: a take's value includes the count it creates, a swing's includes the contact. It describes decisions; it is not a skill grade.
- Bat tracking: 2023 covers 42% of swings (shown, never compared); the Phillies bat-speed pool is about ten regulars a year, so its percentiles are coarse.
- WR-1 is a park-unadjusted wRC+ and is not FanGraphs wRC+; no FanGraphs carry-in was taken for Torres, so WR-1 is printed without a reference.
- No medical inference: CI-2 'limited by injuries' is a reported fact. The log shows a slower swing in 2026; it does not show why.
- Nothing is forecast. 'What to watch' names measurements, not outcomes. Defense (second base) is out of scope.

**Carry-ins (labelled, never computed on)**

| CI | Fact | Source |
|---|---|---|
| CI-1 | One-year, $12M contract with the Phillies, agreed 2026-11-30 | Philadelphia Inquirer; ESPN (Passan) via ClutchPoints (2026-11-30) |
| CI-2 | 2026 with Detroit: .727 OPS in 420 PA; 'limited by injuries' | Philadelphia Inquirer (2026-11-30) |
| CI-3 | 2026: 18.9% chase rate, 13.5% walk rate | Philadelphia Inquirer (2026-11-30) |
| CI-4 | 9.1% walk rate with the Yankees 2018–24; walks 'developed considerably' in two Detroit seasons | NBC Sports Philadelphia (2026-11-30) |
| CI-5 | Phillies lineup described as left-handed-heavy; Daulton Varsho (L) signed the same day (UC68) | Metro Philadelphia via Digg; UC68 |
| CI-6 | Alec Bohm signed with Kansas City; Torres projected at second base, Stott at third | Flashscore; Tixel (2026-11-30/12-01) |

*Receipts: MLB `out/dp_uc69_*`; trail `Agents for Data Products/data-products/uc-pos-028-torres-acquisition-001/`. Postseason ledger (236 PA, 2018–25) is in `out/dp_uc69_postseason_ledger.csv` and enters no rate.*