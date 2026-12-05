# 01 · Strategy & Intake: `uc-pos-029` (UC #70)

## 1 · ID reservation and collision check (16:14 ET)
UC69's ledger patch reserves **UC #70 / dp_uc70 · pos `uc-pos-029`**. No `dp_uc70*` in the MLB root or `out/`, no `uc-pos-029` folder, no `dp_uc70` / `uc-pos-029` /
`UC #70` string in either plane outside that reservation. Reserved.

## 2 · `use-case-validator`: gap report (focus: the predictive use case, as instructed)
**Verdict: GO, 0 blocking, 9 non-blocking, all resolved in the BID before build.**

| Gap | Class | Finding | Resolution |
|---|---|---|---|
| G-1 season label | non-blocking | the scratch says 2026; he signed for 2027 (CI-1) and 2026 is in the log | forecast season 2027 everywhere |
| G-2 three "how much" questions | non-blocking (would have been blocking if unresolved) | total PA, share vs LHP, the client's 350 / 125 / 225 | total PA = client input (A-3); share forecast (PT-1); 125 / 225 graded (HP-02) |
| G-3 at-bats vs PA | non-blocking | used interchangeably | PA throughout |
| G-4 "solely off his historical performance" | non-blocking | the unregressed method is a baseline to beat, not a method | his history is the only *input*; regression learned from other hitters; B1 printed |
| G-5 comp-set frames | non-blocking | `pos` (Phillies PA) beside `nphl` (full career) | kept for PT-1 (Phillies usage is the target); code-review row CR-3 |
| G-6 RISP | non-blocking | exposure vs skill | exposure forecast (RO-1); skill tested for noise, not projected |
| G-7 health | non-blocking, sensitive | 2026 ended with hip surgery (CI-2) | no medical inference, no availability model; without-2026 line = sensitivity |
| G-8 run environment | non-blocking | no 2027 constants | 2026 stand in (A-1) |
| G-9 schedule | non-blocking | lockout (CI-5) | full 2027 schedule assumed (A-4) |

**Predictive scope, settled:** PF-1 (hero model: 2027 wOBA by pitcher hand), PT-1 (share vs LHP conditional on total PA), RO-1 (base-state exposure), RV-1
(runs). The `machine-learning-engineer` refuses a brief without a success criterion; the BID carries one (beat B0, B1, B2; ≥ 5% under B0; 80% coverage
70–90%), a selection rule, a single test read and a fallback (SCENARIO ONLY).

## 3 · `source-system-profiler`
| Source | Rows | Window | Fitness |
|---|---|---|---|
| `data/opponents/laureano.parquet` | 12,454 pitches (R 12,275 · post 179) | 2018-08-03 → 2026-05-30 | FIT · one batter id · TP-1 2 rows · bat tracking from 2024 (≥ 93% of swings) |
| House log `data/phillies/phils_2015..2026` (K67 `load_house`, batting, R) | 271,262 pitches | 2015–26 | FIT · pools: 104 hitter-seasons ≥ 250 PA; 93 RHB-seasons vs LHP ≥ 50 PA; 26 RHB seasons at 250–450 PA |
| Forecast corpus = house + 36 single-batter career files in `data/opponents/` (Laureano's excluded) | 561,855 pitches | 2015–26 | FIT for a backtest; **thin**: 190 hitters, 1,035 season × hand rows |
| `wOBA and FIP Constants.csv` | 1 row / season | 2015–26 | FIT; no 2027 row (A-1) |

EDA to file: `eda/dp_uc70/subject_r.md`, `eda/dp_uc70/pool_pos_r.md` (MLB `CLAUDE.md`; nothing printed to context).

## 4 · `domain-steward-proxy`: carry-ins (labelled, never computed on)
| CI | Fact | Source |
|---|---|---|
| CI-1 | One-year deal with the Phillies agreed 2026-12-01, reportedly $10M, pending a physical; "a 2027 flier" | Inquirer; Fox 29; NBC Sports Philadelphia |
| CI-2 | 2026 ended in early June with right-hip labrum surgery; 53 games, .203/.286/.374 | SI; MLB.com; MLB Trade Rumors |
| CI-3 | 2025: .855 OPS, 24 HR in 132 games (BAL, SD) | CBS Sports |
| CI-4 | Likely platoon duty in RF with Marsh (L); two corner platoons possible (Crawford, Marsh, Laureano, Hill) | MLB.com; Yardbarker |
| CI-5 | Lockout looming; rosters about to freeze | Inquirer |
| CI-6 | Varsho (L, CF) and Torres (R, 2B) signed in the same 24 hours | UC68, UC69 |

Reconciliations: REC-1 (2026 line = CI-2 exactly), REC-2 (2025 OPS .8547 vs .855), REC-3 (2025 HR 24) all PASS.

## 5 · `business-glossary-agent` (provisional terms)
| Term | Definition |
|---|---|
| **PT-1 share vs LHP** | Share of a right-handed hitter's PA (regular season, with the club) against left-handed pitching. Forecast as the 10th / 50th / 90th percentile of Phillies RHB seasons with 250–450 total PA. |
| **RO-1 base-state exposure** | Share of PA with any runner on (men on) and with a runner on 2B or 3B (RISP), read at the PA's terminal pitch. Same population and quantiles as PT-1. |
| **PF-1 performance forecast** | Season-t wOBA vs each pitcher hand, from seasons t−1..t−3 with weights 5/4/3, relative to league wOBA, regressed to the corpus mean; protocol and bar in the BID. |
| **Scenario range** | When PF-1 fails its bar: the min–max of the four regressed candidates (M1, M2, M2x, M3) at the client's PA, with the selected model's 80% interval around it. |
| **RV-1 run value** | wRAA = (wOBA − league wOBA) / wOBA scale × PA, by hand, summed (2026 constants). |
| **MF-1 middle of the field** | Straightaway share of classifiable BIP (DR-1 wedge, DEN-1); percentile = share of Phillies hitter-seasons that go up the middle more. |
| **HV-1 high velocity** | Career xwOBA on fastballs > 94.9 mph vs the Phillies-hitter median, and its drop from < 95 vs the median drop. |
| **HH-1 hits it hard** | Career EV90 and hard-hit rate each ≥ 75th percentile of Phillies hitter-seasons. |
