# 03 · Governance: `uc-pos-030` (UC #72)

## 0 · Rule-1 search (before declaring anything new)
| Need | Found in the plane | Decision |
|---|---|---|
| loader, TP-1, anchor, wOBA weights, `season_panel`, `hitter_seasons`, `house_percentile`, `battedball_profile`, `woba_statcast` | K67 (→ K61 → K60 → K58 → K57 … chain) | **inherit by import** (pinned) |
| GW-1 `game_table` / `pa_table` / `deciding_pa` | K67 (uc-pos-026) | **inherit by import** |
| field sketch, `derive_loc` | K67 `field_outline`, K61 PA-L1 | **inherit by import** |
| cumulative-by-PA chart + frame | `cumulative_metric.py` (house cumulative-metric-chart skill) | **inherit by import**; `METRICS["woba"]` not used (D-1) |
| terminal-row `des` rule | uc-def-003 EC-2 | **inherit as a function** (`terminal`) |
| V1–V7 audit, eras registry | `phillies_dp.recap_viz` | **inherit by import** |
| head-to-head, half splits + ASG dates, OF-assist parse, bunt attempts, positions, moments ledger, pooled wOBA, house-weight cumulative metric | none | **new**: FR-1, AS-0/AS-1, OA-1, BU-1, PO-1, ML-1, PW-1, CU-1 |

## 1 · Technical lineage (new objects)
| Object | Source columns | Transformation |
|---|---|---|
| FR-1 | `pitcher`, `events`, atoms | `bat_all[pitcher == 608331]` 2017–26 → `season_panel(["batter","game_year"])` → PW-1 pool; rank among ≥10 PA |
| PW-1 | `season_panel` atoms + `wOBA and FIP Constants.csv` | num = wBB·uBB + wHBP·HBP + w1B·1B + w2B·2B + w3B·3B + wHR·HR; den = AB + uBB + SF + HBP; asserted vs `season_panel` |
| AS-1 | `game_date`, `game_year` | `half()` by AS-0; pool = 1H ≥150 PA, 2020 excluded; Kingery / Realmuto / Harper on ≤ 6/30 and < 7/9 |
| OA-1 | `des`, `fielder_7/8/9` | terminal rows; regex with a fielder-position target and single-spaced names; id on the named position decides credit; class by "(lines|flies|pops) into a (double|triple) play" |
| BU-1 | `description`, `type`, `des`, `events` | attempt = bunt pitch classes ∪ (type X ∧ "bunt" in `des`); hit = in play ∧ hit event |
| PO-1 | `fielder_3..9` | distinct `game_pk` per position per season |
| CU-1 | `events`, `game_year` | `cumulative_frame(d, cu1_metric(W), reconcile=season_panel woba, tol=1e-9)` |
| ML-1 | terminal rows | `moment()` per cited play; `clip_slot = dp_uc72_clips/<id>_<slug>.mp4`; `featured` = cited in the report |

## 2 · Specs and results (`kpi-calculator`; bars filed 23:41 ET)
| HP | Bar | Result | Verdict |
|---|---|---|---|
| HP-01 Fried | wOBA ≥ .400 ∧ top-3 of Phillies ≥10 PA ∧ ≥ .100 over career | .493; #3 of 15; +.209 | **CONFIRMED** |
| HP-02a awesome | 1H wOBA ≥ .350 ∧ top quartile of Phillies first halves | .369; #10 of 106 (90th pct) | **CONFIRMED** |
| HP-02b All-Star (Phillies frame) | beat Realmuto on wOBA and xwOBA, on both cuts | 3 of 4 (full-half xwOBA .341 vs .342) | **PARTLY** |
| HP-03 silly assists | 2–5 OF assists ∧ majority double-offs | 3; 2 double-offs | **CONFIRMED** |
| HP-04 2018 bunts | ≥3 in play in 2018 ∧ most attempts of his seasons | 5 in play (5 hits); 19 attempt pitches | **CONFIRMED** |
| HP-05 Reds series | HR ∧ grand slam ∧ OA in April 2018 vs CIN ∧ season wOBA at series end ≥ .350 | all three plays; .335 (40 PA) | **PARTLY** |
| HP-06 2026 | exactly one hit, Phillies in the field, = CI-1 | 1 H in 4 PA, all vs PHI | **CONFIRMED** |

## 3 · Defects found (`data-quality-engineer`)
- **D-1 (inherited, house-wide):** `cumulative_metric.METRICS["woba"]` counts `woba_value` where `woba_denom` is null. Receipt `out/dp_uc72_d1_cumulative_metric_defect.csv`
  (2018: .274 vs .262; 9 null-denominator PAs). Routed around (CU-1); escalated E-2.
- **D-2 (ours, T1):** the first OA-1 regex let the name group run into runner text ("Scott Kingery.   Justin Bour to 3rd"), crediting 65 "assists". Fixed by requiring a
  fielder-position throw target and single-spaced names; 3 remain, each checked against the fielder id (harness D).
- **D-3 (ours, T4):** five prose numbers were typed, not read; one was wrong (75 PA before June 2019; the receipt says 76). All now read from receipts.
- **D-4 (ours, T2):** F2's season categories collapsed onto one tick (RQ-3, known); fixed with the explicit range. Long subtitles ran off the PNG; `base()` now wraps them.
- **IB-1 (house data note):** automatic IBB have no pitch row 2018–25; PA −1 and OBP ≤ .002 low in 2018 and 2019 against CI-1. Escalated E-3.

## 4 · Privacy (`privacy-watchdog`) and tags (`data-tagger`)
**CLEAR, internal.** Public player-performance data. No health inference: absences appear only as carry-in dates (CI-9), and the 2020 gap is described, not explained.
The clip slots reference the client's own copies of broadcast footage; clearance for any audience beyond internal use is the client's (`00` C7).
Tags: domain `pos` · subject `player-career` · sensitivity `internal` · product `uc-pos-030`.

## 5 · Version (`version-controller`)
v1.0.0, new product. **Breaking** if changed after publication: any HP bar, FR_MIN_PA, HALF_MIN_PA, GW_MIN_PA, AS-0 dates, the OA-1 class rule, slot names in ML-1
(the client's files are named after them). **Non-breaking:** adding moments with new ids, a clip-folder override, wording.
