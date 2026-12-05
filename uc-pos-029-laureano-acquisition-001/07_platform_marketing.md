# 07 · Platform & Marketing: `uc-pos-029` (UC #70)

## 1 · Version (`version-controller`)
v1.0.0, new product. Provisional objects: MF-1, HV-1, HH-1, PT-1, RO-1, RV-1, PF-1 protocol. Breaking if changed: any filed bar, PF-1's split, candidate
list, selection rule or success bar. Non-breaking: re-running with new seasons. Planned: **PF-2** (re-registered forecast, E-2) ships as a new object.

## 2 · Privacy (`privacy-watchdog`)
CLEAR for internal. CI-2 is a public report and is never computed on. External use requires the scenario status (C4) to travel with any 2027 number.

## 3 · Tripwires (`data-observability`)
| # | Watch | Trigger | Action |
|---|---|---|---|
| T-1 | his share of PA vs LHP in 2027 | outside 23–43% after 150 PA | re-read PT-1; the role differs from the scenario |
| T-2 | wOBA vs LHP / RHP in 2027 | outside the 80% band at the season's PA | expected 1 time in 5 per hand; two misses in the same direction → re-open PF-1 |
| T-3 | 96+ fastballs | xwOBA < .250 on ≥ 60 PA | velocity book for opponents (HV-1 cut 96) |
| T-4 | straightaway share | > 25% on ≥ 150 BIP | MF-1 profile changing (his best contact goes there) |
| T-5 | forecasting corpus | league batter-season pull lands | re-register as PF-2 (E-2) |

## 4 · Cost (`cost-watchdog`)
Forecast module dominates runtime (≈ 150 s; the grid is 7 + 56 + 35 + 48 evaluations over ~380 rows in pure Python). A vectorised `predict` would cut it
~10×; not worth it at this corpus size. No storage concern (80 receipts, ≈ 7 MB with PNGs).

## 5 · Bid vs actual (`token-economist`)
Counter = session context consumed, estimated from the turn log (this session exposes no live counter). Clock: RFP 16:10 ET → last receipt 16:54 ET (device file stamps).

| Mark | When (ET) | Evidence | Cumulative tokens (est.) |
|---|---|---|---|
| C1 | 16:10–16:17 | two-plane recon (both `CLAUDE.md`, data-products README, UC69 README / BID / 00 / 07, UC69 kernel + build + narrative + report + PDF + part of figs / dashboard / harness, K68 kernel), ML + scouting skills, ENV-3/6/7, T0 probe, web carry-ins, Layer-1 scoping, BID | ≈ 120k |
| C2 | 16:17–16:24 | kernel (pins 16:22:13), descriptive build 21/1/0 first run | ≈ 140k |
| C3 | 16:24–16:33 | forecast: D-1, gate result (SCENARIO ONLY), bootstrap + candidate range added, 3 runs | ≈ 165k |
| C4 | 16:33–16:41 | HP grades, F1–F12, render QA round 1 (4 image reads), D-4 | ≈ 195k |
| C5 | 16:41–16:45 | narrative, report, PDF (11 pp), dashboard + slider | ≈ 215k |
| C6 | 16:45–16:48 | harness 64 → H-1 → 65/65; PDF QA caught D-5 (ENV-8); foreground re-run; clean chain | ≈ 230k |
| C7 | 16:48–16:54 | B-1 timestamp correction, `00`–`07`, README, contract, ledger patch, copies, reply | **≈ 255k** |

| Phase | Bid | Actual (est.) | Δ |
|---|---|---|---|
| T0 recon + scoping + BID | 125k / 14 min | 120k / 7 | −4% / −50% |
| T1 kernel + descriptive build + HP | 45k / 10 | 20k / 7 | −56% / −30% |
| T1F forecast | 55k / 15 | 25k / 9 | −55% / −40% |
| T2 figures + audit + QA | 45k / 10 | 30k / 8 | −33% / −20% |
| T3 dashboard | 15k / 4 | 8k / 2 | −47% / −50% |
| T4 report + PDF | 16k / 5 | 12k / 2 | −25% / −60% |
| T5 harness + DQ + certification | 15k / 5 | 15k / 3 | 0% / −40% |
| D defect discovery (D-1..D-5, H-1, B-1, B-2, ENV-8) | 15k / 5 | inside T1F–T5 | n/a |
| T6 `00`–`07`, README, contract, ledger | 30k / 8 | 25k / 6 | −17% / −25% |
| **Total** | **≈ 361k / 76 min** | **≈ 255k / 44 min** | **≈ −29% tokens · −42% time** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85 / 15) ≈ **$4.1** against a $5.8 bid. **What the bid got wrong:** the forecast was priced as if it
needed a long tuning loop; the pre-registered protocol made it one fit, one test read and a fallback, which is cheaper *and* more defensible. T6 ran long
because the gate result had to be explained honestly in four places (`00` §5–7, `03` §2, `06` FAQ, report §4). **Rule for the next forecast UC:** price the
forecast at ≈ 30k / 10 min when the protocol is filed in the BID, plus ≈ 10k for writing up a failed gate.

## 6 · Corrections (recorded, not rewritten)
- **B-1** The BID header said "FILED 16:24 ET"; the file stamp is **16:17:45 ET**. Corrected in the BID and in every script docstring and report line that cited it.
  The ordering that matters is unchanged: BID 16:17:45 → pins 16:22:13 → first model fit ≈ 16:25.
- **B-2** The BID said "37 single-batter career files"; the corpus uses **36**: the 37th is Laureano's own, excluded by ML-1.
- **Post-hoc, not used:** M1 would have passed every leg of the bar on test (RMSE .0516 < B2 .0523; ≤ .95 × B0; coverage not computed for M1). The filed
  rule selected M3; swapping after the test read would void the bar. M1 is the recommended pre-selection for PF-2.

## 7 · Marketing line
*"We built the forecast the scratch asked for, tested it against the methods a notebook would use, and told you when it wasn't good enough. 125 PA vs
lefties is the right call; the 2027 line is a range; and 'his history alone' loses to league-average."*
