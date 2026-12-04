# 07 · Platform & Marketing
**version-controller · privacy-watchdog · data-observability · cost-watchdog · token-economist**

## 1 · Version (`version-controller`)
**v1.0.0 (2026-12-04), first release.** Non-breaking additions to the house: `load_subject69`, `region_counts`, `approach_rates69`, `as1` (widened registry),
`cr1`, `os1`, `lc1`, `ds1`, `sd1`, `bs1`, `tracked_swings` (all new functions in `dp_uc69_kernel.py`; no inherited file edited). **Breaking if changed after
publication:** any filed bar (OS-1 75/50, LC-1 75/50, DS-1 legs, CR-1 floors 50/150, BS-1 reference 2024, AS-1 thresholds), the 2022–24 baseline, the
≥250 PA pool floor. A tripwire below trips → v1.1.0.

## 2 · Privacy (`privacy-watchdog`)
CLEAR for internal use. Public performance data; public reporting for carry-ins. CI-2 ("limited by injuries") appears only as a labelled carry-in and in the
"what the log cannot show" caveat; never joined to a metric. External publish after DPO review of C1 (Phillies-frame ranks) and C6 (WR-1 labelling).

## 3 · Observability: tripwires (`data-observability`)
| # | Tripwire | Action |
|---|---|---|
| T-1 | First 150 PA as a Phillie (2027): chase ≥ 23% (back to his 2022–24 side) | re-run AS-1 / DS-1 with 2027 as the period |
| T-2 | 2027 mean bat speed after 300 tracked swings ≥ 68.4 (2024) or ≤ 66.0 | re-run BS-1; the "watch item" sentence changes |
| T-3 | ≥ 100 PA vs LHP in 2027 | re-score CR-1 with 2027 added; a verdict change is v1.1.0 |
| T-4 | `gleyber.parquet` re-pulled (any row-count change for 2018–26) | re-run the chain; REC-1..4 must still pass |
| T-5 | House `NON_PA` fix for `truncated_pa` lands (UC67 E-2) | TP-1 rule in `load_subject69` becomes redundant; confirm 628 / 420 PA unchanged |

## 4 · Cost (`cost-watchdog`)
Runtime per full chain on the laptop VM ≈ 45 s (build 22 s, now dominated by `load_house` of 271k pool rows plus K59 geometry on the pool; figures 6 s).
Storage: 58 receipts ≈ 4.4 MB (cumulative CSV and PNGs dominate); PDF 2.2 MB; dashboard 288 KB (plotly from CDN). Waste found, ranked: (1) `load_house`
reads every role and game type then filters (UC68 finding, still unapplied: K49/K67 pinned); (2) `zone_region` on all 271k pool rows when only 104
seasons are ranked: filter to eligible batter-seasons first (≈ −40% of build time, not applied in v1.0.0).

## 5 · Bid vs actual (`token-economist`)
Counter = session context consumed, estimated from the turn log (this session exposes no live counter). Clock: RFP 00:46 ET → last receipt 01:22 ET (device file stamps).
| Mark | When (ET) | Evidence | Cumulative tokens (est.) |
|---|---|---|---|
| C1 | 00:46–00:52 | two-plane recon (CLAUDE.md ×2, data-products README, UC68 BID / 00 / 07 / README, UC68 kernel + build + figs + parts of narrative / report / dashboard / harness), scouting-report skill, env (ENV-3, ENV-6), T0 probe, web carry-ins | ≈ 105k |
| C2 | 00:52 | BID + intake filed | ≈ 115k |
| C3 | 00:52–01:03 | kernel (pins 00:56:23), T1 build 24/0/0 after D-4 / D-5, HP grades, D-6 | ≈ 145k |
| C4 | 01:03–01:10 | F1–F10, ENV-7 kaleido crash, 2 render-QA rounds (9 image reads) | ≈ 175k |
| C5 | 01:10–01:14 | narrative module, report, PDF (10 pp) + contact-sheet QA, dashboard + headless test | ≈ 200k |
| C6 | 01:14–01:17 | harness 70/71 → H-1 → 71/71; clean full chain | ≈ 210k |
| C7 | 01:17–01:22 | `00`–`07`, README, contract, ledger patch, copies, reply | **≈ 240k** |

| Phase | Bid | Actual (est.) | Δ |
|---|---|---|---|
| T0 recon + BID | 115k / 12 min | 115k / 6 min | 0% / −50% |
| T1 kernel + build + HP | 45k / 8 | 30k / 11 | −33% / +38% |
| T2 figures + audit + QA | 45k / 8 | 30k / 7 | −33% / −13% |
| T3 dashboard | 12k / 3 | 12k / 2 | 0% / −33% |
| T4 report + PDF | 15k / 4 | 13k / 2 | −13% / −50% |
| T5 harness + DQ + certification | 12k / 4 | 10k / 3 | −17% / −25% |
| D defect discovery (D-4..D-6, H-1, ENV-6, ENV-7) | 12k / 4 | 8k / inside T1–T2 | −33% / n/a |
| T6 `00`–`07`, README, contract, ledger | 30k / 8 | 22k / 5 | −27% / −38% |
| **Total** | **≈ 286k / 51 min** | **≈ 240k / 36 min** | **≈ −16% tokens · −29% time** |

API-equivalent value at list ($10/M in, $50/M out; ≈ 85/15): **≈ $3.8** against a bid of $4.6.

**Calibration:**
- Sixth straight recap/acquisition-class UC under bid on tokens (UC60 −50%, UC61 −55%, UC62 −33%, UC67 −19%, UC68 −19%, UC69 −16%). T0 is the stable fixed cost (third bid in a row within 5%).
- **Where the bid was wrong on time:** T1 ran long (+38%): three build defects (D-4..D-6) each cost a ~2-minute load before the dev cache existed. A cached-loader dev wrapper from the first run would have saved ~5 minutes.
- **Where it was right:** T0 and T3. A carried dashboard shell is assembly; T6 came in under because `00` was settled before the other receipts were written.
- **Rule for the next acquisition read (non-Phillies hitter, PDF + dashboard, ≤ 6 new rules):** T0 110k · T1 35k · T2 35k · T3 12k · T4 13k · T5 10k · D 10k · T6 25k ≈ **250k / 38 min**; start the dev cache at T1.

**Competitive position, restated with actuals:** a shop without this kernel would have answered "limited chase" with CI-3's 18.9% and no population,
read a 13.5% walk rate as better discipline without checking heart-zone swings, and agreed with "meh" on lefties because the career vs-LHP slash looks
ordinary next to a 38-HR 2019. It would also have published the client's .357 OBP for 2026, understating the very skill the hypothesis is about.

## 6 · Corrections in this run
- **B-1 (bid claim):** the BID said the client's `mu_bat_speed` averages "non-competitive and bunt swings with no floor". On `gleyber.parquet` `bat_speed`
  is populated on swings only and the client's mean equals BT-1 exactly (CR-4). The BID text stands as filed; this line corrects it.
- **H-1 (harness, not build):** heart swing rate compared at 1e-9 against a 6-decimal headline; now compared as counts on the CSV receipt.
- **Q-1 (title):** F4's draft title overclaimed ("the on-base corner of every Phillies season since 2015"); now computed from the ranks.
- **F6 legibility:** AS-1 call labels collided with the 2025 / 2026 markers; moved into the axis labels.

## 7 · Marketing line
*"The day the Phillies signed him, the organization graded the notebook's one-line scouting report: on-base yes, slug no, chase near the best of any
Phillies season since 2015, selective rather than passive, and a real weapon against lefties. The one thing to watch is a 2026 swing 1.6 mph slower."*
