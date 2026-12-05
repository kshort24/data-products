# 03 · Governance: `uc-pos-029` (UC #70)

## 0 · Rule-1 search (before declaring anything new)
| Object | Found? | Decision |
|---|---|---|
| season_panel, WB-2 slash, XW-1 xwOBA, KP-1 rank insert, hitter_seasons (K54), WR-1, CM-2 cum_slash, BT-1, BS-1, VS-1 (94.9), K48 runs created, IX-1 client frame, K58 game_seq, DR-1 wedge + PA-L1, field_outline, CR-1 | found (K69 → K68 → K67 chain) | **inherited by import** (16) |
| load_subject (K69 fixed to Torres) | found | **generalized** → `load_subject70`, `load_career_file` |
| directional counts at any level | found (dp_uc46 family, notebook-only `direction_rate`) | **generalized** → `direction_counts` (K68 `derive_loc` + `hit_direction`) |
| base states | `risp_conversion` exists in the notebook (outcome-oriented) | **generalized** → `base_state_rows` (exposure only) |
| a house projection / forecasting kernel | **not found** in either plane (Luzardo LightGBM pitch-type agent is classification, not a projection) | PF-1 **new** |
| share-vs-LHP band, base-state band, middle-of-field rank, velocity rank, hard-hit rule, run value of a scenario | not found | PT-1, RO-1, MF-1, HV-1, HH-1, RV-1 **new** (7 with PF-1) |

## 1 · Technical lineage (new objects)
| Object | CDEs (physical) | Transformation |
|---|---|---|
| MF-1 | `type`, `hc_x`, `hc_y`, `stand` | DEN-1 gate (hc notna) → PA-L1 loc → DR-1 wedge (±4.7) → straightaway / classifiable BIP; KP-1 with lower-is-"better" |
| HV-1 | `pitch_type` → PITCH_GROUP fastball, `release_speed`, `estimated_woba_using_speedangle`, `woba_value`, `woba_denom` | segment > 94.9; xwOBA per segment (season_panel); pool = Phillies batters with ≥ 50 PA each side |
| HH-1 | `launch_speed` | EV90 = quantile .9 on BIP; hard-hit ≥ 95 (house); KP-1 |
| PT-1 | `stand`, `p_throws`, `events` | terminal PA rows; per batter-season share vs L; 250–450 PA window; q10/q50/q90 |
| RO-1 | `on_1b`, `on_2b`, `on_3b` | terminal PA rows; any-on / 2B-or-3B; same window and quantiles |
| PF-1 | as WB-2 + XW-1 by `p_throws`; constants `wOBA` | den = AB + uBB + HBP + SF; num = wOBA × den; rel = num / lg wOBA(season); weighted lags 5/4/3; candidates and regression per BID |
| RV-1 | PF-1 output; constants `wOBA`, `wOBAScale`, `R/PA` (2026) | (wOBA − lg) / scale × PA by hand |

## 2 · `kpi-calculator`: specs (as filed in the BID, 16:17 ET) and results
| Object | Bar | Result | Verdict |
|---|---|---|---|
| CR-1 (inherited) | vs-LHP xwOBA > pool median AND gap > median gap | .348 vs .332 (leg A met); +.024 vs +.029 (leg B missed) | **PARTIAL** → HP-01 PARTLY |
| PT-1 | 125/350 inside q10–q90 (250–450 PA RHB seasons) | 35.7% in 23.4%–42.7% (median 29.8%, n 26) | **CONFIRMED** (HP-02); check WARN 3/6 |
| PF-1 | selected beats B0, B1, B2; ≤ 0.95 × B0; coverage 70–90% | M3 test .0553 vs B2 .0523 (leg 1 missed); ≤ .95 × B0 met; coverage 73.8% met | **SCENARIO ONLY** (filed fallback) |
| RO-1 | descriptive band | men on 45% (37–48%), RISP 26% (22–30%); RISP split SAME (z −0.5) | answered (HP-07) |
| RV-1 | descriptive | +2.4 to +5.4 runs over 350 PA (80% band −8.1 to +15.9); bench line +0.9 | — |
| MF-1 | pct ≥ 75 CONFIRMED / ≥ 50 PARTLY | 21.1%, #24 of 105, 77th | **CONFIRMED** (HP-04) |
| HV-1 | 95+ xwOBA ≥ median AND drop ≥ median drop | .342 (81st of 44); −.035 vs −.041 | **HOLDS UP** (HP-05) |
| HH-1 | EV90 and hard-hit each ≥ 75th | 105.1 (56th), 40.6% (50th) | **NOT CONFIRMED** (HP-06); barrel 83rd |

**PF-1 detail (`machine-learning-engineer`).** Corpus 190 hitters / 1,035 season × hand rows; targets with ≥ 30 PA vs the hand and ≥ 50 weighted PA of
history: tune 381 (2017–23), test 135 (2024–26); primary cell (RHB vs LHP) 98 / 42. Constants tuned on all tuning rows (stability; the primary cell is
small), model selected on the primary cell: k_h 1500, k_o 1500*, k_g 8000*, α 0.5 (M2x), ridge α 0.1 (* = top of grid, ML-7). Interval τ² 6.3e-5,
σ² 0.284 (per-PA wOBA variance, as expected). Paired bootstrap vs B2 (2,000 draws): B0 +.016, B1 +.007 (both reliably worse); M1 −.0008, M2 +.0001,
M2x −.0004, M3 +.0031 (all within noise). Secondary rates (OBP, SLG, K%, BB%; M2 form, not gated) beat B0 on the test cell: .047 vs .058, .093 vs .109,
.051 vs .059, .030 vs .053.

## 3 · Defects and corrections (this run)
| # | Where | Finding | Fix |
|---|---|---|---|
| D-1 | forecast corpus | intersecting columns across files dropped `bat_speed` (absent in older career files) → K40 returned an empty frame → KeyError in season_panel | sensor columns reindexed NULL where absent |
| D-2 | forecast, before first run | 2027 projection path did not cover a selected M1 or M3 | wired both; level + gap expressed for every candidate |
| D-3 | figures, before first run | F9 subplot-title expression | simplified |
| D-4 | figures, render QA round 1 | 5 truncated titles / subtitles, 2 legend collisions, 1 annotation overlap, F11 bar order | fixed (round 2 clean) |
| D-5 | ENV-8 | the round-2 figure run was launched in the background and died with the shell call; PDF briefly carried round-1 figures | foreground re-run; caught by PDF QA |
| H-1 | harness | "hip" regex matched "ships", "survivorship" | word boundary |
| B-1 | BID header | said "filed 16:24 ET"; the file stamp is 16:17:45 | corrected everywhere (`07` §6) |
| B-2 | BID text | "37 single-batter career files" | 36 (the 37th is Laureano's own, excluded) |

## 4 · `privacy-watchdog` / `data-tagger`
Public MLB performance data on a public figure; no PII beyond name and MLBAM id. CI-2 (surgery) is publicly reported, used only as a labelled fact; no
inference drawn. **CLEAR for internal**; external after DPO review of C4 (scenario status must travel with any 2027 number). Tags: `domain=pos`,
`sensitivity=internal`, `subject=MLBAM 657656`, `contains_forecast=scenario`.

## 5 · `version-controller`
v1.0.0, new. New provisional objects listed in §2. Changing any filed bar, the PF-1 split, candidate list or selection rule is **breaking**; re-running with
new seasons is non-breaking. The recommended PF-1 re-registration (E-2) will ship as PF-2, not as a silent change to PF-1.
