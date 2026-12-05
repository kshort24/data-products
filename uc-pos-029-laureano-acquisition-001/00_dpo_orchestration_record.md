# 00 · DPO Orchestration Record: `uc-pos-029-laureano-acquisition-001`

**UC #70 · contract `uc-pos-029` · build `dp_uc70` v1.0.0 · delivered 2026-12-04 ET**
Value stream: Phillies Offense (`pos`) · Human DPO: Kellen Short · Parent: none (acquisition read; spine from uc-pos-028 / K69, Torres, signed the same 24 hours)
Status: **READY-CONDITIONAL (C1–C8)** · harness **65 / 65** · DQ **28 PASS / 3 WARN / 0 FAIL** · visual audit **11 / 11** charts + 1 table (N-A) · PF-1 **SCENARIO ONLY**
Run: single session, 2026-12-04 16:10 ET → 16:54 ET (44 min). The RFP said to treat the bid as won, so the BID was filed (16:17 ET) and awarded by rule. The scoping
summary was sent to the client at filing so he could redirect; he did not, and the build continued. Scouting-report skill and `machine-learning-engineer`
skill loaded at T0; UC69's package and code read as the house pattern.

---

## 1 · The ask and how we framed it
A Laureano acquisition read "somewhere between Torres and Varsho" in depth, a scratch file of notebook cells and comments, the standing RFP, and one new
instruction: **during the early validation steps, scope the predictive use case hinted at in the scratch before building, because the forecasting
function lacks the maturity of the rest of the org.**

The organization read it as **five jobs**:
1. **Scope the forecast first (Layer 1).** The scratch hides three different "how much" questions (G-2): total PA (a roster decision), share vs LHP, and
   the client's 350 / 125 / 225. The org forecasts only what data can speak to (PT-1 share, PF-1 quality by hand, RO-1 base states, RV-1 runs) and
   takes 350 PA as the client's input. The season was relabelled 2027 (G-1). The `machine-learning-engineer` brief (target, features, time-aware split,
   seven candidates, metric, **success bar**, fallback) was written into the BID before any model existed.
2. **Answer the buyer's question:** what do 350 PA of Laureano buy, and how many of them come against lefties?
3. **Grade the scratch's six claims** on bars filed before computing (CR-1 inherited; MF-1, HV-1, HH-1 new; HP-02 on PT-1; HP-07 RO-1).
4. **Clean the scratch's three charts** (share scatter, spray chart, EV box plot) into governed figures.
5. **Reproduce and review the scratch's code** (IX-1).

## 2 · Delivery plan (departments actually engaged)
| Layer | Agent / capability | What it did here |
|---|---|---|
| Strategy & Intake | `use-case-validator` | 9 gaps (G-1..G-9), 0 blocking; the predictive scope settled in the BID (`01` §2) |
| | `source-system-profiler` | id-locked subject file (12,454 pitches); pool = house `pos` 2015–26; forecast corpus = house + 36 single-batter career files |
| | `domain-steward-proxy` | carry-ins CI-1..CI-6 (signing, 2026 surgery, 2025 line, platoon role, lockout, same-day signings) |
| | `business-glossary-agent` | MF-1, HV-1, HH-1, PT-1, RO-1, RV-1, PF-1 (provisional) |
| Engineering Design | `data-architect` · `eda-agent` · `join-validator` · `metadata-mapper` · `dashboard-specifier` | subject + three pools + forecast corpus; EDA to file; one base-state join (PA keys, asserted); 6-chapter spec with a scenario slider |
| Governance | `kpi-calculator` · `technical-lineage-builder` · `privacy-watchdog` / `data-tagger` · `version-controller` | Rule-1 table; specs in the BID before code; pins over K69; privacy CLEAR internal; v1.0.0 |
| Engineering Build | `data-engineer` · **`machine-learning-engineer`** | 10 scripts in the MLB root (2,415 lines); 80 receipts in `out/`; PF-1 model artifact + model card |
| Quality & Certification | `dq-rule-definer` / `data-quality-engineer` · `certification-agent` | DQ 28/3/0, harness 65/65 (families A–H), V1–V7 audit, PDF contact-sheet QA, dashboard JS syntax check |
| Consumer Success | `consumer-onboarding-agent` · `analytics-enabler` · `query-builder` | answers table, reading paths, personas, scenario snippet, code review, FAQ (`06`) |
| Platform & Marketing | `cost-watchdog` · `token-economist` · `data-observability` | tripwires, cost, bid vs actual (`07`) |

**Engaged for the first time on a `pos` read:** `machine-learning-engineer` (its output contract is `out/dp_uc70_pf1_model_card.json`). **Not engaged:**
`semantic-modeler` beyond the seven specs. No Artifact published (not requested; offered in the reply).

## 3 · Governance gate checks
| Gate | Result |
|---|---|
| G1 · Entity locked to MLBAM id | PASS: 657656; the name is used only to reproduce the client frame (EN-3: identical 12,454 rows) |
| G2 · Rule-1 search before declaring anything new | PASS: `03` §0 (7 new, 16 inherited, 3 generalized) |
| G3 · Locked KPIs inherited, not re-derived | PASS: `dp_uc69_kernel` imported, pins frozen in `dp_uc70_pins.json` at 16:22:13 ET, after the BID (16:17:45) |
| G4 · No inherited file edited | PASS: every generalization is a new function in `dp_uc70_kernel.py` |
| G5 · Small samples print denominators | PASS: 2026 = 206 PA; 2026 vs LHP 55 PA; test cell 42 rows; PT-1 26 seasons; 96+ = 285 PA |
| G6 · Superlatives name their population | PASS: "of 105 Phillies hitter-seasons 2015–26 (≥250 PA)"; "93 Phillies RHB-seasons vs LHP (≥50 PA)"; "44 Phillies hitters (≥50 PA on 95+)" |
| G7 · Carry-ins labelled, never computed on | PASS: CI-1..CI-6; harness H (every 'hip' mention sits beside CI-2) |
| G8 · Pre-registration is not prediction, **and prediction is pre-registered** | PASS: six claim bars + the PF-1 success bar filed before computing; the forecast gate failed and the filed fallback (SCENARIO ONLY) was applied |
| G9 · Every published number reconciles to a receipt | PASS: one narrative module for report and dashboard; harness G (11 string checks) |
| G10 · Client claims graded, not overwritten | PASS: HP-01..HP-07 graded; HP-08 cells reproduced first |
| G11 · Anchor pinned | PASS: house 2026-10-01; subject file ends 2026-05-30 |
| G12 · No medical inference, no availability forecast | PASS: harness H regex; the without-2026 line is labelled a sensitivity |
| **G13 · No leakage in the forecast (new)** | PASS: subject excluded (ML-1); lags < t asserted per row (ML-2); expanding pool means; test read once (ML-3) |

## 4 · Capability fulfilment
| Asked for | Delivered as | Where |
|---|---|---|
| Scope the predictive use case first | BID §Layer 1: gaps, modeling brief, success bar, fallback; summary sent to the client at filing | BID, `01` §2 |
| "Traditionally hits lefties well" | **CR-1 PARTIAL → HP-01 PARTLY** | report §2, F4 |
| "How many at-bats vs LHP… Bohm / J.T. / Casty… 75% of the regulars" | **PT-1** band + the scratch's role scenarios | report §3, F5 |
| "350 PA, 35% vs LHP (125 / 225)" | **HP-02 CONFIRMED** (inside the band, above its median) | report §3 |
| "What kind of hitter can I reasonably expect" | **PF-1 SCENARIO ONLY**: range by hand, interval, secondary line, RV-1 runs; scenario slider | report §4, F6–F8, dashboard |
| "Runners on X%, RISP X%… run creation" | **RO-1** exposure + RISP split test + RV-1 | report §3–4 |
| Spray chart cleaned, "story hidden within" | **MF-1 CONFIRMED** + direction damage: the middle is his best contact | report §5, F9–F10 |
| 95 / 96 mph checks | **HV-1 HOLDS UP** at 95; 96 descriptive (a real fall) | report §6, F11 |
| "He can hit the ball pretty hard" + box plot | **HH-1 NOT CONFIRMED** (barrels top fifth) | report §6, F12 |
| The scratch's code | reproduced (IX-1) + reconciled (HP-08) + reviewed (CR-1..CR-9) | report §7–8, `06` FAQ |
| PDF, governed package, dashboard | 11-page PDF; this folder; dashboard with scenario slider | here |
| Receipts `00`–`07`, bid with tokens and time | this folder; `BID_…`; actuals in `07` §5 | here |

## 5 · The finding, in the DPO's words
The Phillies signed a good right-handed bat for a platoon-shaped job, not a lefty specialist. He hits left-handers well (66th percentile of Phillies righty
seasons) and right-handers nearly as well (66th), so his split is ordinary. 125 of 350 PA against lefties is a sound call: it sits inside what Phillies righties in
that PA range have seen, and the scratch's own "75% of a regular" rule lands at 119. In that scenario he looks like a .338–.349 wOBA hitter against lefties
and .317–.328 against righties, about +2 to +5 runs above average, a few runs better than the bench line. That is a range, not a forecast, and the reason is the
most useful thing this package delivers: held to a bar filed before it was fit, **the forecasting function could not beat "everyone is league-average against
lefties"** on 42 test seasons. Unregressed history, which the scratch asked for, lost clearly. Regressed models tied. The function's limit is its corpus, not
its algorithm. The profile claims mostly hold: he rarely goes up the middle (though his best contact goes there), 95 mph barely dents him, 96 does, and
he hits the ball hard enough rather than exceptionally hard, with a top-fifth barrel rate.

## 6 · Where the organization argued with itself
**Should 350 PA be forecast?** `machine-learning-engineer` offered a playing-time model. `use-case-validator`: total PA depends on health, roster and
lineup decisions the data cannot see, and CI-2 makes health the dominant term; forecasting it would be a medical inference by the back door.
**Resolution:** 350 is the client's input (A-3); the org forecasts the share and the quality conditional on it.

**Which model should be pre-selected?** `kpi-calculator` wanted M2 (the sabermetric standard) named in advance. `machine-learning-engineer` wanted the
tuning winner, as the skill's selection practice. **Resolution:** the tuning winner, filed. It was ridge (M3), it overfit, and it lost to B2. The org did not
swap in M1 after reading the test set, though M1 would have passed (`07` §6). Swapping would have made the bar meaningless. Re-registration with a simpler
selection rule is E-2.

**Ship nothing, or ship a range?** `certification-agent` argued a failed gate means no 2027 numbers at all. `product-narrator`: the client asked a planning
question and the regressed candidates agree within ±.006 wOBA. **Resolution:** the BID's filed fallback (SCENARIO ONLY: ranges, no point line) was applied
as written. The selected model's own numbers appear once, labelled "the filed call".

**Is "hits lefties well" confirmed or not?** `eda-agent`: he is above the median vs LHP, so yes. `kpi-calculator`: CR-1 has two legs on purpose; "traditionally
hits lefties well" means better vs LHP, not just good. **Resolution:** PARTIAL as filed, and the report says why: he hits righties too.

**The tuning grid hit its ceiling (ML-7).** k_o and k_g finished at the top of the grid. Widening after the test read would contaminate the test.
**Resolution:** recorded as a WARN and carried into E-2.

## 7 · Escalations to the human DPO
1. **E-1 · Ratify** MF-1, HV-1, HH-1, PT-1, RO-1, RV-1 and the PF-1 protocol (first use).
2. **E-2 · The forecasting function (the client's stated concern).** The binding constraint is **corpus**: 190 hitters, 1,035 season × hand rows, 42 test rows in
   the primary cell. Recommendations: (a) the league batter-season pull (it also unblocks the Hoskins 2023 counterfactual); (b) re-register PF-1 with a
   simplicity-first selection rule (take the simplest regressed model unless a learned one wins an inner time split by > 2%) and a wider regression grid;
   (c) keep the two-baseline bar (last season and unregressed history) in every future forecast UC. Those two lost here by 16 and 7 points of RMSE, and they are the methods a notebook reaches for first.
3. **E-3 · ENV-8 (new):** background (`nohup … &`) jobs on the device VM stop when the `device_bash` call returns; a figure re-run silently did not
   happen and the PDF briefly carried stale figures (caught by PDF QA). Add with ENV-3..7 to the MLB `CLAUDE.md`: run builds in the foreground, ≤ 175 s.
4. **E-4 · The client's `pos` frame carries spring training (S) and exhibition (E) rows** (CR-2), and the scratch's cells 1–2 and velocity cells carry postseason (CR-1, CR-8).
   Filter `game_type == 'R'` at load in the notebook.
5. **E-5 · Ledger.** `uc_ledger_AI_PATCH_uc-pos-029-laureano-acquisition.md` is a **pending paste** (copies here and at the MLB root). UC52–UC69 patches are still pending.
6. **E-6 · Decision ownership.** No contract, roster, lineup, defensive or health view is offered. CI-1, CI-2, CI-4 are carry-ins.
7. **E-7 · Commit.** Not made; not requested.

## 8 · Publish recommendation
**READY-CONDITIONAL. Internal audience (front office, hitting department, pro scouting, lineup construction).**
- **C1** Ranks are Phillies frames (2015–26), never MLB-wide; population and n on every superlative.
- **C2** Carry-ins are reported facts, never computed on. No medical inference; no availability forecast.
- **C3** MF-1, HV-1, HH-1, PT-1, RO-1, RV-1 and the PF-1 protocol are provisional (first use). Changing a filed bar is breaking.
- **C4** **PF-1 is SCENARIO ONLY.** No 2027 point projection may be quoted without its range and band; the selected model's value is "the filed call", not a forecast.
- **C5** 350 / 125 / 225 are the client's inputs (A-3); 2026 constants stand in for 2027 (A-1); no aging term (A-2).
- **C6** PT-1 and RO-1 are bands from 26 seasons; PT-1's own 2024–26 check covered 3 of 6 (WARN).
- **C7** RV-1's bench comparison is realized and unregressed: read the gap as a floor.
- **C8** WR-1 is park-unadjusted, not FanGraphs wRC+.

External publication: after DPO review of C1, C4 and C7.
