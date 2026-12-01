# 06 · Consumer Success

## 1 · Product forms
| Form | File | For |
|---|---|---|
| Reader report (11 pp) | `dp_uc68_varsho_acquisition_report.pdf` (+ `.md`) | front office, pro scouting: read in ten minutes |
| Interactive dashboard | `dp_uc68_varsho_acquisition_dashboard.html` | hitting department, analysts: hover every cell, inspect any season |
| Receipts | MLB `out/dp_uc68_*` (52); key copies in `data/`, `figures/` | analysts re-using a number |

## 2 · Reading paths
- **Two minutes:** report Bottom line (5 bullets) → F5 (the client's chart, governed) → F7 (lefties).
- **Ten minutes:** add §3 (F6 approach, F10 swing path) and §8 (your notebook, graded).
- **The analyst:** dashboard Receipts tab → `as1_calls.csv` → `dp_uc68_kernel.APPROACH` to reuse the rule on another hitter.

## 3 · Persona notes
- **Front office:** the one-year deal buys a bet on the 2025 swing. Watch bat speed / fast-swing rate and the zone rate pitchers give him in April; both are
  in the log within a few weeks. No projection is offered.
- **Hitting department:** 2026's problem was expansion, not whiff: chase 36.5% with OOZ contact 65.8%. The 2025 version swung harder at strikes (IZ whiff
  rose, barrels nearly doubled). That is a swing-decision conversation, not a contact one.
- **Lineup / matchups:** PL-1 PLATOON RISK. Career vs LHP xwOBA .264 (30th pct of 43 Phillies LHB-seasons). His .252 average vs lefties is singles.
- **Pro scouting:** pull-side air is his signature (top-7 Phillies-season pull-air rate every year 2022–25); 2026's 22.5% was the exception.

## 4 · Worked example: AS-1 on any hitter (`query-builder`)
```python
import dp_uc68_kernel as K
d = K.load_subject()                          # or any id-locked pitch frame with an 'era' label
ap = K.approach_rates(["era"], d).set_index("era")
for r in ["pitches_per_pa"] + list(K.APPROACH):
    c = K.as1(ap.loc["2025"], ap.loc["2020-24"], r)
    print(r, f"{100*c['delta']:+.1f} pts" if c["unit"] == "pts" else f"{c['delta']:+.2f}", c["call"])
```
Swap `load_subject` for `K.load_pool()` filtered to a `batter` id to run it on a Phillie.

## 5 · FAQ
- **Why is his 2025 SLG .548 here and .556 in the notebook?** .548 is what the notebook's own code, the governed functions and the public line all say. The
  .556 does not reproduce from any source in reach (HP-04).
- **Why 6th, not 5th, in barrel rate?** At the governed 15.9% Schwarber 2023 (16.4%) sits above him; at the notebook's 16.5% he would be 5th (HP-07).
- **Why is OBP .284 here and .280 in the notebook?** Legacy `measure_calcs` divides OBP by PA (REC-2, CR-1).
- **Why does 2026 show 527 PA in the notebook?** The legacy PA rule counts a `truncated_pa` row (TP-1, CR-2); FanGraphs and the governed line say 526.
- **Why level change and not % change?** A % change divides each rate by its own base, so low-base rates look like big movers. Points keep one scale.
- **Is WR-1 wRC+?** It is the wRC+ formula without a park factor. It lands within 3 of FanGraphs in 2026 (76 vs 78) and matches on the career (95).
- **Is he injured?** The log does not say. CI-3 and CI-5 are public reports, kept apart from the numbers.

## 6 · Catalog entry
`uc-pos-027` · Daulton Varsho acquisition read (offense) · UC #68 · `dp_uc68` v1.0.0 · READY-CONDITIONAL (C1–C7) · internal · questions: which Varsho
(2025 vs 2026 vs career), power in Phillies terms, approach change and carry-over, platoon fit, hand × pitch group, four threads · new objects AS-1, FS-1,
ST-1, PL-1, SH-1, WR-1 (provisional) · owner Kellen Short.
