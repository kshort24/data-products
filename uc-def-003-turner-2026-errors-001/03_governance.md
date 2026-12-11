# 03 · Governance: `uc-def-003` (UC #71)

## 0 · Rule-1 search (before declaring anything new)
| Need | Found in the plane | Decision |
|---|---|---|
| house loader, TP-1, anchor | K67 `load_house` (→ K49 LP-1, K58 columns) | **inherit by import** (pinned) |
| spray coordinates | K61 `derive_loc` (PA-L1) via K67 | **inherit by import** |
| field geometry | K67 `field_outline` | **inherit by import** |
| neighbor search | client `November 2025.ipynb` cell 70 `find_similar_hits` | **inherit by extraction** (IX-1, K51 `extract`) |
| expected-outs summary | client notebook cell 90 `defensive_metrics` | **inherit by extraction**; called with the cell-109 out list |
| SS out list | notebook cell 109 `outs = [...]` | literal copy, asserted present in cell 109 (IX-2) |
| xFP = 1 − xBA | UC-DEF-001 / `uc-def-002` brief | reused as a column, no function needed |
| error attribution, base-state detector, reconciliation, scoring-change candidates, taxonomy, rate, shift bend, cluster, run cost, zone conversion | none | **new** (EC-1, GS-1, RC-1, SC-1, ET-1, ER-1, SH-1, CL-1, RV-1, XO-2) |

## 1 · Technical lineage (new objects)
| Object | Source columns | Transformation |
|---|---|---|
| EC-1 | `des`, `fielder_6`, `pitch_number` | last pitch of the PA; regex `(fielding|throwing|missed catch) error by shortstop ([^,.]+)`; `ss_id = fielder_6` |
| GS-1 | `on_1b..3b`, `bat_score`, `outs_when_up`, `type` | pitch k vs k+1 within a PA, no ball in play; runner-id moves; big = ≥ 2 bases or scores from 1st/2nd |
| RC-1 | EC-1, GS-1 (client-confirmed), CI-1..CI-4 | counts by window (≤ 7/20, 7/21–8/24, > 8/24) against dated carry-ins |
| ET-1 | `des`, `events`, `type` | play type by ordered rules: non-batted → force/DP → runner-advance on a hit → fielder's choice → batter reaches |
| ER-1 | EC-1, `hit_location`, `fielder_6` | errors / SS-credited balls × 100 per season × shortstop |
| XO-1 | `launch_speed`, `launch_angle`, `hit_distance_sc`, `events`, `loc_x`, `if_fielding_alignment`, `bb_type` | `find_similar_hits` on the searcher; out share; NaN below 10 neighbors; Σ over fielded balls |
| XO-2 | same | Σ over every zone grounder while the subject played SS |
| SH-1 | `hit_location`, `loc_x`, `stand`, `if_fielding_alignment` | shares by era × side |
| CL-1 | ledger dates, SS-credited ball dates | max 14-day count; 10,000 draws without replacement (seed 71) |
| RV-1 | `bat_score`, `post_bat_score`, `delta_run_exp` | max post score in the half-inning − score at the error pitch |

## 2 · `kpi-calculator`: specs (as filed in the BID, 13:43 ET) and results
| Spec | Bar / rule | Result |
|---|---|---|
| HP-01 | 19 → CONFIRMED; variant reproduces 19 with others' errors → PARTLY | **PARTLY** (17 exact; 19 with `error` + `shortstop Trea Turner`; extras: Bohm 5/20, Sosa 9/25) |
| HP-02 | GS-1 flags 7/27 bottom 1 with Turner at SS | **CONFIRMED** (AB 8, pitch 1; runner scored) |
| HP-03 | no `des` row | **CONFIRMED** (0 rows); footprint AB 16, pitches 3→4, 1→2 |
| RC-1 | 21 = found + unaccounted | 17 + 1 + 1 + **2** (≤ 7/20: 1; 7/21–8/24: 1; after 8/24: 0) |
| ER-1 | rank in pool, n named | 3.67 per 100, 6th of 13 (4.54 at official 21 → 5th); Standard-only 3.82, 6th of 11 |
| XO-1 classes | routine ≥ .75 etc. | 9 routine, 1 makeable, 0 tough of 10 estimated |
| SH-1 | ≥ 5 pts on either share, LHB | **CONFIRMED** (right of 2B 28.4% → 20.8%; 3B share 30.7% → 32.0%) |
| CL-1 | p < .05 → real cluster | **within chance** (5 in 7/16–7/29, p = .34; median simulated max 4) |
| RV-1 | descriptive | 6 of 18 followed by runs, 18 runs; Statcast run value on the plays +6.2 |
| SC-1 | descriptive | 23 hits at ≥ .75 (16 ≤ 7/20, 2 in 7/21–8/24, 5 after) |
| XO-2 | **added after filing**, descriptive | 2026 −18.2 outs on 493 zone grounders (2023 +7.8, 2024 −9.4, 2025 +10.2) |

## 3 · Defects and corrections (this run)
- **D-1 EC-2 (data).** First all-years run counted pre-2026 errors once per pitch (Gregorius 2021: 54). Fixed in `ec1`/`client_filters` by the terminal-row rule; asserted in the harness (E family).
- **D-2 UC name** (`UC` undefined in the EDA call) — build stopped before writing headlines; fixed (`K.UC`).
- **D-3 `next_worst`** picked the second row of the pool; replaced by `pool_worst` + `official21_per100`.
- **D-4 figures:** audit V5 failed on numpy arrays in bars (passed as lists); F6 failed V2 (no context series, renamed); F2 infield arc centred on home (moved to the mound); F3 dot sizes scaled within each series (now one scale); F6 legend over a subplot title.
- **D-5 PDF (RQ-3):** python-markdown merged lists into the preceding paragraph; the report builder now inserts the blank line. Caught by contact-sheet QA.
- **D-6 narrative:** "rose each way you cut it" and "4 or more half the time" were not what the receipts say; rewritten from the receipts before PDF.
- **B-1 BID G-1:** the "1 spring-training play" did not exist (see `01` §2, `07` §6).

## 4 · `privacy-watchdog` / `data-tagger`
Public MLB play-by-play and Statcast fields about players in their professional role; no PII beyond names already public. The client's two play
narratives are his own recollections, labelled. **CLEAR for internal use.** Tags: `domain=def`, `subject=player-season`, `sensitivity=internal`,
`dp=uc-def-003`. External use: see `00` §8 (C1–C3 are about misreading, not privacy).

## 5 · `version-controller`
v1.0.0 (new product). Breaking changes in future: any filed bar (routine .75, ≥ 150 balls, 14-day window, GS-1 "big" rule, MIN_NEIGHBORS 10); the
EC-1 terminal-row rule. Non-breaking: adding candidates once video confirms them (they move from candidate to ledger with a source class of their own).
