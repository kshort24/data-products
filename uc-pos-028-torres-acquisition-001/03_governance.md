# 03 · Governance

## 0 · Rule-1 search before declaring anything new
Searched both planes (kernels `dp_uc40`…`dp_uc68`, `phillies_dp`, the UC68 package) for every object this use case needed. **17 found and inherited, 4
found and generalized, 6 new.**
| # | Need | Found | Decision |
|---|---|---|---|
| 1 | Slash line, wOBA | WB-2 `nresults_unrounded` via K67 `season_panel` | inherit |
| 2 | xwOBA | XW-1 `xwoba_pa` | inherit |
| 3 | Swing / chase / whiff / zone | `cell_panel` (K60 → K67) | inherit |
| 4 | Approach registry (num/den per rate) | K68 `approach_rates` + `APPROACH` | inherit |
| 5 | Change calls | K60 `ch1`, K68 `as1` / `call_from_z` / `leg_met` (AS-1) | inherit |
| 6 | wRC+ | K68 `wr1` / `wr1_pooled` (WR-1) | inherit |
| 7 | Ranks with the subject inserted | KP-1 `house_percentile`, K68 `rank_in_pool` | inherit |
| 8 | Phillies hitter-seasons | K54 `hitter_seasons` | inherit |
| 9 | Pull-air | K56 `pull_air` | inherit |
| 10 | Runs on watch | K48 `runs_created` | inherit |
| 11 | Cumulative lines | K61 `pa_ledger` / `cum_slash` (CM-2) | inherit |
| 12 | Bat tracking | K40 `bat_tracking` (BT-1) | inherit |
| 13 | 95+ fastballs | K57 `velo_segment` (VS-1) | inherit |
| 14 | Client's own functions and frame | K51 `extract` (IX-1), K68 `client_frame_np` | inherit |
| 15 | House pool + TP-1 rule | K67 `load_house` via K68 `load_pool` | inherit |
| 16 | Zone regions (heart / edge / waste) | K59 `zone_region` (K8 `_dist_to_zone_edge`, `PLATE_HALF`, `BALL_FT`) | inherit (new pin) |
| 17 | Game order, doubleheaders | K58 `game_seq` (DH-1) | inherit |
| B1 | Subject loader | K68 `load_subject` (fixed to Varsho) | generalize → `load_subject69` |
| B2 | Platoon rule | K68 `pl1` (left-handed weakness) | generalize → `cr1` (right-handed strength) |
| B3 | Region rates in AS-1 | — | generalize → `approach_rates69` (+ K59 counts) |
| B4 | AS-1 over the widened registry | K68 `as1` reads K68's registry | generalize → `as1` (P/PA delegated unchanged) |
| N1–N6 | OS-1, LC-1, DS-1, SD-1, CR-1 verdict bars, BS-1 | none in either plane | **new**, specs below, filed in the BID at 00:52 ET |
Not found anywhere and not built: a league-wide hitter log (ranks stay Phillies-frame), park factors (WR-1 stays park-unadjusted).

## 1 · Inheritance (`technical-lineage-builder`)
`dp_uc69_kernel.py` imports `dp_uc68_kernel` and `dp_uc59_kernel` by module; `dp_uc69_pins.json` (frozen 00:56:23 ET, after the BID) pins
`dp_uc68_kernel.py` 23fc059f5be74655 · `dp_uc59_kernel.py` 936c82239dadfbbf · `dp_uc68_pins.json` a1ad715aa2392b47; `assert_lineage()` re-asserts K68's
and K59's own chains beneath (32 files in all, DQ LIN-1). No inherited file was edited.

## 2 · New KPI specs (`kpi-calculator`; bars written into the BID at 00:52 ET, before code)
### OS-1 on-base profile (provisional)
Population: Phillies hitter-seasons 2015–26, regular season, ≥250 PA (104). Subject line: Detroit 2025–26 pooled (1,048 PA), inserted for rank only.
Leg A OBP house percentile ≥ 75 · Leg B SLG house percentile ≤ 50. Both CONFIRMED · one PARTLY · none NOT CONFIRMED. Seen at filing: OBP / SLG values.
**Result: A 89th (.361, #12 of 105), B 18th (.378, #86) → CONFIRMED.**
### LC-1 limited chase (provisional)
Same population, lower is better; house percentile = share of pool seasons chasing more. ≥ 75 CONFIRMED · ≥ 50 PARTLY · else NOT CONFIRMED. Carry-in seen: CI-3.
**Result: 17.8%, 99th, #2 of 105 → CONFIRMED** (2022–24: 24.8%, 80th).
### DS-1 discipline shift: selective or passive (provisional)
Detroit vs 2022–24 on AS-1 calls. Gate L0: chase down, ≥ LEANS, else NO SHIFT. L1 heart swing rate not CHANGED down · L2 BB% up ≥ LEANS · L3 K% not CHANGED
up. 3 SELECTIVE · 2 MOSTLY SELECTIVE · ≤1 PASSIVE. **Result: L0 chase −7.0 pts (z −6.4); L1 heart −0.3 (z −0.2) ✓; L2 BB +4.6 (z +3.9) ✓; L3 K −1.6
(z −1.1) ✓ → SELECTIVE.** Also SELECTIVE for 2025 alone, 2026 alone, and Detroit vs 2018–24.
### SD-1 swing decisions by zone region (provisional, descriptive)
Region = K59 `zone_region` on per-pitch geometry. Per period × region: pitches, share, swing rate, whiff rate (per swing), runs per 100 pitches =
100 × Σ `delta_run_exp` / pitches in region, split swing / take, batter's side. Unlocated pitches excluded (0.36%). No verdict.
### CR-1 does he crush lefties? (provisional; PL-1 mirrored)
Pool: Phillies RHB-seasons 2015–26 with ≥50 PA vs LHP (93). Leg A career xwOBA vs LHP > pool median. Leg B split gap (vs LHP − vs RHP) > pool median gap (58
seasons with ≥50 vs LHP and ≥150 vs RHP). Both CRUSHES · one PARTIAL · none NO. **Result: A .370 > .332 (83rd pct, #16 of 94); B +.042 > +.029 (63rd)
→ CRUSHES.** Sensitivity, Detroit only: .394 (90th), gap +.063 (87th) → CRUSHES.
### BS-1 bat-speed trend (provisional)
Mean bat speed per tracked swing (K40 swing set), year vs 2024, Welch t on AS-1 thresholds. **Result: 2025 +0.2 mph (z +0.7, SAME); 2026 −1.6 mph
(z −5.4, CHANGED).**

## 3 · Lineage to the published numbers
```
gleyber.parquet ─ load_subject69 (id lock, K49 weights, TP-1, eras, K59 region) ─┬─ season_panel / approach_rates69 ─ season_panel.csv, approach_*.csv, as1_calls.csv ─ OS-1/LC-1 inputs, DS-1
                                                                                ├─ sd1 ─ sd1_regions.csv ─ F7, report §4
                                                                                ├─ bat_tracking / tracked_swings ─ bat_tracking.csv, BS-1 ─ F9
                                                                                ├─ pa_ledger / cum_slash ─ cumulative_by_pa.csv ─ F2/F3 (CM-1)
                                                                                └─ velo_segment ─ vs1_fastball_velo.csv ─ F10
phils_2015..2026.parquet ─ load_pool ─┬─ hitter_seasons (+K56, K48, K59 counts, EV90) ─ pool_hitter_seasons_250.csv ─ kp1_ranks.csv ─ OS-1, LC-1 ─ F4/F5
                                      └─ RHB season_panel × p_throws ─ cr1_pool_rhb_by_hand.csv ─ CR-1 ─ F8
opponents/*.parquet (name filter, client frame) ─ IX-1 legacy functions ─ client_cell1..3.csv ─ client_reconciliation.csv (HP-05), code_review.csv
headlines.json ─ dp_uc69_narrative ─ report.md / .pdf, dashboard.html            dp_uc69_verification (independent) ─ verification.csv 71/71
```

## 4 · Defects found (catches)
| # | What | Where | Fixed in |
|---|---|---|---|
| D-1 | Legacy `nresults` counts `truncated_pa` as PA (TP-1): +6 PA across 2021/22/24/25 | client notebook | reported (CR-1, E-2) |
| D-2 | Legacy OBP denominator (REC-2): OBP up to .007 low | client notebook | reported (CR-2, E-2) |
| D-3 | `hr_rate`, `pull_air_rate` selected but not produced by the shown merges | client notebook | reported (CR-6) |
| D-4 | Merge collision: `season_panel` already carries `swing_rate`, `bat_speed_mu` | build T1 | merge only absent columns (before any receipt) |
| D-5 | `r.median` resolved to the pandas method in a JSON row | build T1 | `r["median"]` |
| D-6 | HP-05 compared PA gaps to TP-1 rows of every game type (7) instead of regular season (6) | `dp_uc69_hp.py` | `tp1_rows_r` added to the headline |
| H-1 | Harness compared a 6-decimal headline at 1e-9 | `dp_uc69_verification.py` | compare counts on the CSV receipt (`05` §4) |

## 5 · Privacy (`privacy-watchdog`) and tagging (`data-tagger`)
Public performance data on a public figure; no PII beyond name and MLBAM id. CI-2's injury note is a labelled carry-in, never joined to a metric. Tags:
`domain=Phillies Offense` · `subject_area=hitting, plate discipline, bat tracking` · `sensitivity=internal` · `product=uc-pos-028`. **CLEAR for internal use.**

## 6 · Version (`version-controller`)
v1.0.0, first release. Non-breaking additions to the house: `load_subject69`, `region_counts`, `approach_rates69`, `as1` (widened), `cr1`, `os1`, `lc1`,
`ds1`, `sd1`, `bs1`, `tracked_swings` (all new functions in `dp_uc69_kernel.py`). **Breaking if changed after publication:** any filed bar, the 2022–24
baseline, the ≥250 PA pool floor, the CR-1 floors 50/150, the BS-1 reference year.
