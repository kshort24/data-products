# 02 · Engineering Design

## 1 · Data model (`data-architect`)
Grain: one row per pitch (Statcast), entity = `batter` 650402, regular season for rates. Derived columns on the subject frame (`load_subject69`): `era`
(2018-21 · 2022-24 · 2025 · 2026), `det` (2018-21 · 2022-24 · DET 2025-26), `region` (K59), `pitch_group`, `velo_seg` (K57), `team`, `game_seq` (K58).
Two comparison populations, both from the house log, regular season, the subject never inside:
- **Hitter pool** = Phillies batter-seasons 2015–26 with ≥250 PA (K54 `hitter_seasons`, + K56 pull-air, K48 runs on watch, K59 region counts, EV90). 104 rows.
- **CR-1 pool** = Phillies right-handed batter-seasons × pitcher hand (season_panel), floors 50 PA vs LHP / 150 vs RHP. 93 / 58 rows.
Aggregation grains: season, era, Detroit vs baseline, pitcher hand × (season, era, Detroit), region × period, velo segment × period.

## 2 · Joins (`join-validator`)
No cross-table joins on pitch rows. All merges are aggregate-to-aggregate on (`game_year`), (`era`), (`det`), (`batter`, `game_year`) or (`p_throws`), each
one-to-one by construction. Asserted: **DEF-1** (subject through `season_panel` = subject through the pool's `hitter_seasons` on OBP, SLG, chase, BB%, K%,
xwOBA for every season), so the subject and the pool are ranked on one definition. One merge collision found at T1 (`season_panel` already carries
`swing_rate` / `bat_speed_mu`), fixed by merging only absent columns before any receipt was written (`04` §4).

## 3 · EDA (`eda-agent`)
Profiles to file (`eda/dp_uc69/`). Notes that shaped design: 2020 = 160 PA (ineligible for KP-1 at ≥250; printed); 2026 = 420 PA (eligible, named on
every single-season line); the Detroit vs-LHP line is 301 PA; tracked bat speed is near-complete from 2024; in 2025–26 only 4 of 11 vs-LHP pitch-type
cells reach 30 PA (median 27), so pitch-type grain vs LHP was not built (census `bl1_pitch_type_census_det.csv`).

## 4 · Metadata map (`metadata-mapper`)
| Published term | Physical source | Function |
|---|---|---|
| PA, AVG, OBP, SLG, wOBA | `events`, `woba_value`, `woba_denom`, constants | WB-2 `nresults_unrounded` via `season_panel` |
| xwOBA | `estimated_woba_using_speedangle`, `woba_value`, `woba_denom` | XW-1 |
| Chase, swing, whiff, zone | `description`, `zone`, `pitch_type` | `cell_panel` (K60/K67) |
| Heart / edge / waste | `plate_x`, `plate_z`, `sz_top`, `sz_bot` | K59 `zone_region` (K8 geometry) |
| Decision run value | `delta_run_exp` | SD-1 (new) |
| Bat speed | `bat_speed`, `description` | K40 BT-1 (tracked swings) |
| EV90, hard-hit | `launch_speed`, `type` | season_panel / build |
| Velo segment | `release_speed` | K57 VS-1 (> 94.9) |

## 5 · Dashboard spec (`dashboard-specifier`)
Hand-built page, UC68 shell (dp_uc62 CSS verbatim), plotly from the pinned CDN. Masthead with verdict chips (OS-1, LC-1, DS-1, CR-1) and status; five
tiles (Detroit OBP, Detroit chase, heart swing rate, xwOBA vs LHP, 2026 bat speed); season inspector (9 seasons); seven tabs: story (+ "your questions,
answered"), six chapters (each: lede, table, figures F2–F10), receipts (HP grades, code review, carry-ins, caveats). **New: a region inspector** (SD-1
period selector → swing / whiff / runs per 100 by region with the change vs 2022–24). The UC68 spray animation is not carried (no spray chart).
