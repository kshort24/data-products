# Lefties, yes; platoon bat, no: what 350 plate appearances of Ramón Laureano buy
### Acquisition read · corner OF · bats R · Ramón Laureano (MLBAM 657656) · 2018–26 regular season · data through 2026-05-30 · forecast season 2027

**Prepared for:** front office, hitting department, pro scouting, lineup construction · **Question:** what do 350 PA of Laureano buy in 2027, and how many of them come against lefties? (offense only)

**The 2027 card (scenario):** 125 PA vs LHP at .338–.349 wOBA · 225 vs RHP at .317–.328 · +2.4 to +5.4 runs above average · ~92 PA with RISP · PF-1 **SCENARIO ONLY**

**Governance:** Use Case #70 (`uc-pos-029`) · build `dp_uc70` v1.0.0 · kernel `dp_uc70_kernel.py` imports `dp_uc69_kernel` (sha256-pinned K69 → K68 → K67 and K59 chains) · forecast module `dp_uc70_forecast.py` (first `machine-learning-engineer` engagement on a `pos` read; model card `out/dp_uc70_pf1_model_card.json`). New objects MF-1, HV-1, HH-1, PT-1, RO-1, RV-1, PF-1 are provisional, filed in the BID before computed. DQ 28/3/0 · harness 65/65 · see `05_quality_certification.md`.

**Companion:** `dp_uc70_laureano_acquisition_dashboard.html`, the same story with a PA-scenario slider that re-prices the range and the runs.

> ⚠️ **Read this first: data window, sources, carry-ins, what the forecast is.**
>
> - **Entity lock:** MLBAM 657656, never a name filter. Regular season for every rate (12,275 pitches); 43 postseason PA sit in their own ledger. `truncated_pa` (2 rows) is non-terminal (TP-1).
> - **Source:** `data/opponents/laureano.parquet` (client pull 2026-12-01), 2018-08-03 → 2026-05-30. 2026 is 206 PA (CI-2).
> - **The season is 2027** (CI-1). The scratch's '2026' is relabelled; 350 PA and the 125 / 225 split are the client's inputs, never forecast (A-3).
> - **PF-1 failed its filed bar, so the 2027 line is a SCENARIO range**, not a projection. Backtest on 190 hitters; test cell 42 rows.
> - **Ranks** are Phillies frames (hitter-seasons 2015–26 ≥250 PA, 104 seasons); Laureano inserted for rank only. **Not MLB-wide.**
> - **Carry-ins, never computed on:** CI-1 One-year deal with the Phillies, agreed 2026-12-01, reportedly $10M, pending a physical; 'a 2027 flier'; CI-2 2026 ended in early June with right-hip labrum surgery; 53 games, .203/.286/.374; CI-3 2025: .855 OPS, 24 HR in 132 games with Baltimore and San Diego; CI-4 Likely platoon duty in right field with Brandon Marsh (L); two corner platoons possible with Crawford, Marsh, Laureano, Derek Hill; CI-5 Lockout looming; rosters about to be frozen; CI-6 Varsho (L, CF) and Torres (R, 2B) signed in the same 24 hours.
> - **No medical inference and no availability forecast.**

---

## Bottom line
**A league-average-plus right-handed bat whose platoon split is ordinary, not extreme: he hits lefties well and righties nearly as well. In the client's 125 / 225 scenario he looks like a .338–.349 wOBA hitter against lefties and .317–.328 against righties, worth about +2.4 to +5.4 runs above average. That is a scenario range, not a forecast: the forecasting function was held to a bar filed before it was fit, and it could not beat 'league-average against lefties' by more than noise.**

1. **Hits lefties well: PARTLY (CR-1 PARTIAL).** Career xwOBA vs LHP .348 on 917 PA, 66th percentile of 93 Phillies right-handed hitter-seasons vs LHP; 2024–26 .355 (75th). But his split (+.024) is narrower than the Phillies median (+.029): vs RHP .323 is 66th pct. He is a good bat that can platoon, not a lefty specialist.
2. **125 of 350 PA against lefties is a sound call (HP-02 CONFIRMED).** Phillies righties with 250–450 PA saw lefties in 23%–43% of their PA (median 30%, 26 seasons) = 82–150 PA. The scratch's own rule, 75% of a regular righty's LHP PA, gives 119.
3. **The 2027 hitter, as a scenario.** vs LHP .338–.349 wOBA (80% band .276–.411), vs RHP .317–.328; roughly .329/.471 OBP/SLG vs lefties and .313/.432 vs righties. +2.4 to +5.4 runs above average in 350 PA, 158 of them with men on and 92 with runners in scoring position.
4. **The forecasting function's lesson.** His own history, unregressed (the scratch's 'based solely off his historical performance'), lost to league-average by 7 points of RMSE on the 2024–26 test; last season's split lost by 16. Heavily regressed models tied league-average. The selected model (M3, ridge) won tuning and lost the test, so PF-1 is **SCENARIO ONLY** by the filed rule.
5. **The profile claims.** Middle of the field: CONFIRMED (MF-1, 21% straightaway, 77th pct), and the twist is that his middle contact is his best (.461 xwOBAcon). Velocity: right twice (HV-1 HOLDS UP at 95; a real fall at 96). 'Hits it pretty hard': NOT CONFIRMED on EV90 and hard-hit (both mid-pool), but his barrel rate is 83rd pct.

## The scratch's questions, answered

| You asked | Answer |
|---|---|
| *Traditionally hits lefties well* | PARTLY: 66th pct vs LHP, but his split is ordinary; he hits righties too (66th pct). |
| *How many PA vs LHP? Bohm / J.T. type? Casty? 75% of the regulars?* | 75% of the regulars = 119; the PT-1 band at 350 PA is 82–150 (median 104). |
| *350 PA, 35% vs LHP (125 / 225)* | CONFIRMED: 35.7% is inside the band, above its median. |
| *What kind of hitter in that split?* | Scenario: .338–.349 wOBA vs LHP, .317–.328 vs RHP; +2.4 to +5.4 runs above average. |
| *Runners on X%, RISP X%?* | Men on 45% (~158 PA), RISP 26% (~92 PA). His RISP split is noise (SAME). |
| *Doesn't hit to the middle much?* | CONFIRMED (77th pct), and the middle is where his best contact goes. |
| *95 vs 96 mph?* | Right twice: 95+ HOLDS UP (81st pct); at 96+ xwOBA falls to .294. |
| *Hits it pretty hard?* | Mid-pool on EV90 and hard-hit; top-fifth barrel rate (83rd pct). |

## 1 · The season line
Nine seasons, five clubs. The career line is .250/.320/.440 with 113 HR and a WR-1 of 109. Two peaks (2019 and 2025: 24 and 24 HR, wOBA .356 and .364), a trough in 2022–23 (wOBA .294, .298), and a 2026 that stopped at 206 PA (CI-2). 2026's xwOBA (.312) ran ahead of its wOBA (.292), and its barrel rate (14.3%) was his highest.

| Season | Team | PA | AVG | OBP | SLG | OPS | wOBA | xwOBA | wRC+† | K% | BB% | HR | Barrel | HH% | EV90 | Middle‡ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2018 | ATH | 176 | .288 | .358 | .474 | .832 | .358 | .345 | 130 | 28.4% | 9.1% | 5 | 11.1% | 41.7% | 103.8 | 18.5% |
| 2019 | ATH | 481 | .288 | .340 | .521 | .860 | .356 | .348 | 125 | 25.6% | 5.6% | 24 | 9.7% | 39.7% | 104.8 | 21.4% |
| 2020 | ATH | 222 | .213 | .338 | .366 | .704 | .315 | .337 | 97 | 26.1% | 10.8% | 6 | 9.4% | 34.4% | 104.9 | 21.9% |
| 2021 | ATH | 378 | .246 | .317 | .443 | .760 | .328 | .333 | 109 | 25.9% | 7.1% | 14 | 10.7% | 40.2% | 105.3 | 22.5% |
| 2022 | ATH | 383 | .211 | .287 | .376 | .663 | .294 | .308 | 89 | 27.2% | 6.5% | 13 | 11.6% | 38.4% | 105.0 | 17.4% |
| 2023 | ATH/CLE | 404 | .224 | .304 | .371 | .676 | .298 | .304 | 86 | 28.2% | 8.2% | 9 | 9.7% | 35.9% | 103.4 | 21.4% |
| 2024 | CLE/ATL | 309 | .259 | .311 | .437 | .748 | .324 | .313 | 110 | 31.1% | 4.9% | 11 | 12.6% | 40.8% | 105.1 | 22.0% |
| 2025 | BAL/SD | 488 | .281 | .342 | .512 | .855 | .364 | .363 | 135 | 24.4% | 7.2% | 24 | 13.8% | 48.8% | 106.8 | 22.8% |
| 2026 | SD | 206 | .203 | .286 | .374 | .660 | .292 | .312 | 83 | 31.6% | 9.7% | 7 | 14.3% | 41.2% | 104.8 | 20.2% |

*†WR-1 (park-unadjusted, not FanGraphs). ‡Straightaway share of classifiable BIP (DR-1 wedge). 2020 = 60-game season. `out/dp_uc70_season_panel.csv`.*

![f2_cum_woba](figures/dp_uc70_f2_cum_woba.png)
*Cumulative wOBA by PA; 2025 red, 2026 navy, 2018–24 grey. `out/dp_uc70_cumulative_by_pa.csv`.*

![f3_cum_ops](figures/dp_uc70_f3_cum_ops.png)
*Cumulative OPS by PA. Same receipt.*

## 2 · Lefties, and righties
CR-1, inherited from UC69 unchanged: leg A met (vs-LHP xwOBA .348 above the Phillies-RHB median .332), leg B not (split +.024 vs median +.029, 46th pct). So the scratch is right that he hits lefties, and the reason is that he hits: vs RHP he is 66th pct of 59 Phillies RHB-seasons. His best lefty seasons were 2021, 2024 and 2025; his 2026 vs LHP was .234 wOBA on 55 PA, a sample to read for direction only.

| Split | PA | AVG | OBP | SLG | wOBA | xwOBA | K% | BB% | Barrel |
|---|---|---|---|---|---|---|---|---|---|
| vs LHP, career | 917 | .269 | .337 | .459 | .342 | .348 | 24.8% | 7.7% | 10.8% |
| vs RHP, career | 2,130 | .242 | .313 | .432 | .322 | .323 | 28.2% | 7.1% | 11.6% |
| vs LHP, 2024–26 | 316 | .268 | .326 | .481 | .345 | .355 | 25.3% | 7.3% | 14.3% |
| vs RHP, 2024–26 | 687 | .254 | .319 | .452 | .333 | .329 | 29.1% | 6.8% | 13.1% |

*`out/dp_uc70_platoon_career.csv`, `out/dp_uc70_platoon_recent.csv`; CR-1 pool `out/dp_uc70_cr1_pool_rhb_by_hand.csv`.*

![f4](figures/dp_uc70_f4_platoon_context.png)
*xwOBA vs RHP and vs LHP, Phillies right-handed hitter-seasons 2015–26.*

## 3 · How many plate appearances against lefties
PT-1 turns the scratch's share scatter into a governed band. A right-handed Phillie with 250–450 PA saw lefties in 23%–43% of his PA (median 30%); the fewer the PA, the more of them against lefties. 125 / 350 = 35.7%, inside the band, above its median: a platoon-leaning use. The roles the scratch names: the regulars (Realmuto, Hoskins, Bohm, Castellanos, 2021+) averaged 159 PA vs LHP at 28%, so 75% of them is 119; the bench bats (Bader, Hill, Sosa, Hays) averaged 87 at 45%. Team share vs LHP rose to 31.5% in 2026 (mean 28.6%); a left-heavy 2027 lineup (CI-6) may keep it there. The band's own check was weak: built on 2015–23, it covered 3 of 6 seasons in 2024–26 (DQ PT-1 WARN).

| Usage frame | PA vs LHP | Share vs LHP | Basis |
|---|---|---|---|
| The client's call | 125 of 350 | 35.7% | scratch |
| PT-1 band at 350 PA (10th / 50th / 90th) | 82 / 104 / 150 | 23% / 30% / 43% | 26 Phillies RHB seasons, 250–450 PA |
| 75% of the regulars (Realmuto, Hoskins, Bohm, Castellanos; ≥400 PA, 2021+) | 119 of 418 | 28.4% | 18 seasons × 0.75 |
| Bench bats (Bader, Hill, Sosa, Hays; 2021+) | 87 of 193 (max 138) | 45.3% | 8 seasons |
| Laureano's own career | — | 30.1% | all clubs |

*`out/dp_uc70_pt1_rhb_seasons.csv`, `pt1_role_regulars.csv`, `pt1_role_bench.csv`, `team_lhp_share_by_year.csv`.*

![f5](figures/dp_uc70_f5_lhp_share_pt1.png)
*The scratch's share scatter, governed: regular season, house log, PT-1 band shaded.*

**Base states (RO-1).** Phillies righties with 250–450 PA batted with a runner on in 45% of PA (37%–48%) and with RISP in 26% (22%–30%): about 158 and 92 of 350 PA. His career: 43% and 24% of 3,047 PA. With RISP he has hit .313 wOBA (741 PA) vs .333 otherwise: SAME (z -0.5), so the RISP PA get the same projected line, no clutch term. `out/dp_uc70_ro1_*.csv`, `risp_split.csv`.

## 4 · The 2027 forecast, and why it ships as a scenario
PF-1 was briefed, split and given its success bar in the BID before any model was fit. Seven candidates, tuned on target seasons 2017–23, tested once on 2024–26 against 190 hitters' season × hand rows (Laureano excluded). On right-handed batters vs LHP (42 test rows), the naive methods lost clearly: last season (B0) 0.0684 and his own unregressed history (B1) 0.0593, against 0.0523 for 'everyone at the pool mean' (B2). The regressed models (M1 0.0516, M2 0.0524, M2x 0.0519) tied B2; the bootstrap puts every difference inside ±.003. The filed rule selected the tuning winner, ridge (M3), which overfit (+17%) and finished behind B2. Coverage of its 80% interval was fine (74%). Result: **SCENARIO ONLY**. The deliverable is the range across the four regressed candidates, with the interval around it.

| Model | What it is | Tune RMSE | Test RMSE | Test − B2 (bootstrap 80%) |
|---|---|---|---|---|
| B0 | last season's split | 0.0834 | 0.0684 | +0.0163 (+0.0092 to +0.0234) |
| B1 | his weighted history, unregressed | 0.0771 | 0.0593 | +0.0071 (+0.0020 to +0.0127) |
| B2 | everyone at the pool mean | 0.0531 | 0.0523 | — |
| M1 | Marcel by hand | 0.0506 | 0.0516 | -0.0008 (-0.0028 to +0.0011) |
| M2 | Marcel overall + regressed platoon gap | 0.0490 | 0.0524 | +0.0001 (-0.0025 to +0.0028) |
| M2x | M2 with an xwOBA blend | 0.0480 | 0.0519 | -0.0004 (-0.0031 to +0.0023) |
| M3 | ridge on Marcel summaries (selected) | 0.0473 | 0.0553 | +0.0031 (-0.0000 to +0.0062) |

*Primary cell = right-handed batters vs LHP, PA-weighted RMSE of season wOBA (tuning 98 rows, test 42). Bar legs: beats B0/B1/B2 **missed** · ≥5% under B0 **met** · 80% coverage 70–90% **met** (74%). Constants k_o and k_g finished at the top of their grids (ML-7): the data wanted even more regression. `out/dp_uc70_pf1_scores.csv`, `pf1_bootstrap_vs_b2.csv`, `pf1_model_card.json`.*

![f6](figures/dp_uc70_f6_pf1_backtest.png)
*The gate, tuning vs test.*

| 2027 scenario (A-1 · A-3) | vs LHP | vs RHP |
|---|---|---|
| Plate appearances (A-3, the client's) | 125 | 225 |
| wOBA, range over four candidates | .338–.349 | .317–.328 |
| 80% band around the range | .276–.411 | .271–.375 |
| Selected model (M3), the filed call | .338 | .317 |
| Without 2026 (sensitivity) | .350–.354 | .321–.326 |
| His own history, unregressed (B1) | .342 | .338 |
| OBP / SLG (secondary, M2 form) | .329 / .471 | .313 / .432 |
| K% / BB% (secondary) | 26.3% / 8.0% | 28.3% / 6.9% |
| Expected K / BB in the scenario | 33 / 10 | 64 / 16 |
| Runs above average (wRAA, 2026 constants) | +2.2 (M3) | +0.2 (M3) |

*Runs above average over all 350 PA: +2.4 to +5.4 across the candidates (80% band -8.1 to +15.9); the bench line in the same PA +0.9. Implied WR-1 106–113. `out/dp_uc70_pf1_model.json`, `headlines.json` (pf1, rv1).*

![f7](figures/dp_uc70_f7_forecast_2027.png)
*His seasons by hand and the 2027 scenario.*

![f8](figures/dp_uc70_f8_run_value.png)
*RV-1 runs in the scenario.*

## 5 · Where the ball goes
The scratch's spray chart, cleaned: house wedge (DR-1), classifiable BIP only, by era. MF-1 CONFIRMED: 21.1% straightaway, #24 of 105 Phillies seasons from the bottom (77th pct); pull 48.4% (66th), oppo 30.5%. The hidden story: up the middle is his best contact (.461 xwOBAcon, 47% hard-hit) and he hits there least; pull side carries the power (70 of his 110 HR on classifiable BIP). Against lefties he goes middle 19% of the time, against righties 22%.

| Direction | BIP | xwOBAcon | Avg EV | Hard-hit | HR |
|---|---|---|---|---|---|
| Pull | 930 | .428 | 89.1 | 40% | 70 |
| Straightaway | 406 | .461 | 89.9 | 47% | 18 |
| Oppo | 587 | .359 | 87.9 | 36% | 22 |

*Career, classifiable BIP. `out/dp_uc70_direction_damage.csv`, `direction_by_year.csv`.*

![f9](figures/dp_uc70_f9_spray_by_era.png)
*The scratch's spray chart, cleaned.*

![f10](figures/dp_uc70_f10_middle_context.png)
*MF-1 among Phillies hitter-seasons.*

## 6 · Velocity, and how hard he hits it
HV-1 HOLDS UP at the house cut: career xwOBA on 95+ fastballs .342 (81st pct of 44 Phillies hitters), a drop of −.035 from below-95 against a pool median −.041. At the scratch's 96: .294 xwOBA on 285 PA vs .383 below it, so the 'more substantial' read is right. HH-1 NOT CONFIRMED: EV90 105.1 (56th pct), hard-hit 40.6% (50th); the barrel rate (11.4%, 83rd) is the standout. Bat speed (BT-1): 70.7 / 70.1 / 70.2 mph 2024–26, mid-pack among about ten tracked Phillies regulars a year; 2026 vs 2024 SAME (z -0.9).

| Fastballs, career | PA | wOBA | xwOBA | Whiff | Hard-hit |
|---|---|---|---|---|---|
| below 95 | 1241 | .374 | .377 | 21.5% | 42.4% |
| 95+ (house) | 458 | .367 | .342 | 23.9% | 45.0% |
| below 96 | 1414 | .384 | .383 | 21.3% | 42.8% |
| 96+ (yours) | 285 | .316 | .294 | 26.4% | 44.3% |

*`out/dp_uc70_hv1_fastball_velo.csv` (also by era); pool `hv1_pool_batters.csv`.*

![f11](figures/dp_uc70_f11_velocity.png)
*HV-1 and the 96 cut.*

![f12](figures/dp_uc70_f12_exit_velocity.png)
*The scratch's EV box plot, cleaned. `out/dp_uc70_ev_bip.csv`.*

## 7 · Your scratch, graded
Bars were filed in the BID (2026-12-04 16:17 ET) before any of these were computed; the T0 probe had printed only the season line.

| HP | Claim | Bar | Result | Verdict |
|---|---|---|---|---|
| HP-01 | *Traditionally hits lefties well* | CR-1 = CRUSHES (vs-LHP xwOBA above the Phillies-RHB median AND split gap above the median gap); PARTIAL -> PARTLY | career vs LHP xwOBA .348 on 917 PA, 66th pct of 93 (median .332); gap +.024 vs median +.029 (46th). He hits lefties well, but not unusually better than righties: vs RHP .323 xwOBA is 66th pct of 59 Phillies RHB-seasons. 2024-26 vs LHP .355 (75th). CR-1 PARTIAL. | **PARTLY** |
| HP-02 | *He could push 35% of 350 PA against LHP (125 vs LHP, 225 vs RHP)* | PT-1: 125/350 inside the 80% band of Phillies RHB seasons with 250-450 PA | 125/350 = 35.7%; band 23.4%-42.7% (median 29.8%, n = 26) = 82-150 PA vs LHP (median 104). Inside the band, above its median. The scratch's own role rule lands close: 75% of the regular righties' LHP PA = 119. The band's 2024-26 coverage check was 50% on 6 seasons (WARN). | **CONFIRMED** |
| HP-03 | *What kind of hitter can I reasonably expect in 125 PA vs LHP and 225 vs RHP?* | PF-1 success criterion (filed): selected model beats B0, B1, B2 on the test set, >= 5% better than B0, 80% PI coverage 70-90% | selected M3: test RMSE 0.0553 vs B2 0.0523; coverage 74%. Published as a range: vs LHP .338-.349 wOBA, vs RHP .317-.328 (four candidate models). | **SCENARIO ONLY** |
| HP-04 | *He does not hit the ball to the middle of the field very much* | MF-1: straightaway share of classifiable BIP at or above the 75th house percentile (75% of pool seasons go up the middle more) | straightaway 21.1% of 1,923 BIP, #24 of 105 (median 23.0%); 77th pct. Pull 48.4%, oppo 30.5%. 2024-26 alone 22.0% (64th): the trait is softer lately. | **CONFIRMED** |
| HP-05 | *Not a huge wOBA/OPS decline on 95+ velo, and still above average* | HV-1: >=95 FB xwOBA >= Phillies-hitter median AND drop no worse than the median drop | >=95 xwOBA .342 (81th pct of 44 Phillies hitters, median .304); drop -.035 vs median -.041. Both legs met. The 96+ cut is printed beside and is descriptive only. | **HOLDS UP** |
| HP-06 | *He can hit the ball pretty hard* | HH-1: career EV90 and hard-hit rate each at or above the 75th percentile of Phillies hitter-seasons | EV90 105.1 (56th), hard-hit 40.6% (50th). Middle of the pool on how hard; top fifth on how well: barrel rate 11.4% (83th). | **NOT CONFIRMED** |
| HP-07 | *Expect him to hit with runners on base X% and RISP X% of the time* | RO-1: Phillies RHB seasons with 250-450 PA (median and 80% band); RISP performance gets no separate projection | men on 45% (37%-48%), RISP 26% (22%-30%) -> 158 and 92 of 350 PA. His career: 43% men on, 24% RISP. RISP vs no-RISP wOBA .313 vs .333: SAME (z -0.5). | **ANSWERED** |
| HP-08 | *The notebook cells (season x stand, season x hand, share scatter, velocity cells)* | reproduced with the client's own functions (IX-1) on the client frame; every gap to the governed number explained | PA gap +45 across season x hand cells = the 43 postseason PA; share scatter frame carries game types D, E, F, L, R, S, W. See the code review for the fixes. | **RECONCILED** |

## 8 · Your code, reviewed

| # | Finding | On this player · fix |
|---|---|---|
| CR-1 | Cells 1-2: `game_type` is commented out of the level but never filtered, so postseason PA sit inside every rate. | 43 postseason PA (2018-24) are in the client's season x hand cells. Filter `df[df.game_type == 'R']` once, at the top, as the Torres scratch did. |
| CR-2 | Cell 3 builds the share scatter on `pos` with every game type: the frame carries spring training (S) and exhibition (E) rows as well as postseason. | game types in the scatter frame: D, E, F, L, R, S, W. Filter `pos` to `game_type == 'R'` before `nresults`; a spring-training PA vs a lefty is not usage. |
| CR-3 | Cell 3 compares Phillies-only seasons (`pos`) with Laureano's full career (`nphl`). | his 2023-25 shares mix two clubs each; the comps' are Phillies PA only. Fine for the usage question (Phillies usage is what is forecast); label the axis 'PA with the club'. |
| CR-4 | The subtitle hard-codes '67 Phillies RHB player-seasons'. | the frame yields 59 Phillies rows plus his 9 seasons. Compute the count in the f-string. |
| CR-5 | Back-of-envelope: 125 + 225 = 350, but 125 / 350 = 35.7%, not 35%. | 35% of 350 is 122.5 PA vs LHP. Carry the share, not the count, as the input. |
| CR-6 | The question says 'at-bats against LHPs in 2026'. | he signed for 2027 (CI-1); 2026 is already in the log. Label the forecast 2027; count PA, not AB. |
| CR-7 | The spray cell plots `loc_x` / `loc_y` straight from `nphl`. | does not run on the parquet schema (AttributeError: 'DataFrame' object has no attribute 'loc_y'). Call `build_bip` (gate -> derive_loc -> hit_direction -> convention assert) first; `.copy()` the slice before adding a column. |
| CR-8 | Velocity cells use FF + SI only, `>= 95` / `>= 96`, every game type. | 95+: yours .361 wOBA on 462 PA vs governed .367 on 458 (regular season, house fastball group). Use `velo_segment` (house cut 94.9 on the fastball group) and print PA; compare xwOBA, not OPS. |
| CR-9 | The EV box plot uses every BIP row incl. postseason and rows with no launch_speed. | 43 postseason PA; EV missing on a handful of BIP. Regular season, `launch_speed.notna()`; add EV90 per season as the summary line (done in F9). |

## Candid data-window & freshness caveats
- The forecast is a scenario. PF-1 failed its filed success bar (the selected model did not beat 'league-average vs LHP' on the 2024–26 test), so no point projection is published; the range is four reasonable regressed models, the band is their interval. The miss is the finding for the forecasting function.
- Small test cell: 42 right-handed-batter-vs-LHP rows. The corpus is 190 hitters (house log + 36 career files), not a league log; survivorship and Phillies selection are built in. No age term (A-2): Statcast lists him at 32 in 2026.
- 350 PA and the 125 / 225 split are the client's inputs (A-3), never forecast. Availability is not modelled: CI-2 (hip surgery) is a reported fact, and the without-2026 line is a sensitivity, not a claim about cause. No medical inference.
- 2027 league constants do not exist: 2026's stand in for wOBA → runs (A-1). Runs are expectations with an 80% band of about ±11 runs.
- Ranks are Phillies frames (hitter-seasons 2015–26 ≥250 PA, 104 seasons; RHB-seasons vs LHP ≥50 PA), never MLB-wide. Laureano was never a Phillie: he is inserted for rank only.
- PT-1 and RO-1 are bands from 26 seasons; PT-1's own 2024–26 coverage check was weak (3 of 6). Read them as plausible ranges.
- The bench comparison in RV-1 is what Bader, Hill, Sosa and Hays actually did (realized, unregressed), so the 'runs over the bench' gap is a floor, not a price.
- WR-1 is park-unadjusted and is not FanGraphs wRC+. Defense and arm are out of scope.

**Carry-ins (labelled, never computed on)**

| CI | Fact | Source |
|---|---|---|
| CI-1 | One-year deal with the Phillies, agreed 2026-12-01, reportedly $10M, pending a physical; 'a 2027 flier' | Philadelphia Inquirer; Fox 29; NBC Sports Philadelphia (2026-12-01) |
| CI-2 | 2026 ended in early June with right-hip labrum surgery; 53 games, .203/.286/.374 | SI / MLB.com / MLB Trade Rumors (2026-06) |
| CI-3 | 2025: .855 OPS, 24 HR in 132 games with Baltimore and San Diego | CBS Sports |
| CI-4 | Likely platoon duty in right field with Brandon Marsh (L); two corner platoons possible with Crawford, Marsh, Laureano, Derek Hill | MLB.com; Yardbarker (2026-12-01) |
| CI-5 | Lockout looming; rosters about to be frozen | Philadelphia Inquirer (2026-12-01) |
| CI-6 | Varsho (L, CF) and Torres (R, 2B) signed in the same 24 hours | UC68, UC69 |

*Receipts: MLB `out/dp_uc70_*`; trail `Agents for Data Products/data-products/uc-pos-029-laureano-acquisition-001/`. Postseason ledger (43 PA) is `out/dp_uc70_postseason_ledger.csv` and enters no rate.*