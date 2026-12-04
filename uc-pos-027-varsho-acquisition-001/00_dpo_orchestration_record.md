# 00 · DPO Orchestration Record: `uc-pos-027-varsho-acquisition-001`

**UC #68 · contract `uc-pos-027` · build `dp_uc68` · v1.1.0 (2026-12-03, presentation revision, `07` §6b) · v1.0.0 delivered 2026-12-01 ET**
Value stream: Phillies Offense (`pos`) · Human DPO: Kellen Short · Parent: none (acquisition read; pattern from uc-pos-008 Arraez, spine from uc-pos-026 / K67)
Status: **READY-CONDITIONAL (C1–C7)** · harness **63 / 63** · DQ **20 PASS / 0 WARN / 0 FAIL** · visual audit **9 / 9** charts + 1 table (N-A)
Run: single session, 2026-11-30 23:43 ET → 2026-12-01. The RFP said to treat the bid as won, so the BID was filed (23:52 ET) and awarded by rule, and
the build continued without a stop. Scouting-report, cumulative-metric-chart and phillies-data-analyst skills loaded at T0; MLB `uc-house-format` card read.

---

## 1 · The ask and how we framed it
One message, the day of the signing (CI-1): the client's notebook markdown on Daulton Varsho (season KPI table, cumulative charts, a SLG-vs-barrel
context chart with two `{}` blanks, a 2025 approach comparison, a spray chart, platoon cells, four unfinished threads) plus the standing RFP, with an
explicit instruction to *amplify* the client's work, review the code, and leave defense out.

The organization read it as **five jobs**:
1. **Answer the buyer's question, not the notebook's order:** *which Varsho did the Phillies sign?* The 2025 hitter, the 2026 hitter, or the career one.
2. **Keep the client's charts, govern their numbers.** Every client cell is reproduced with his own legacy functions (IX-1) before it is graded; the
   governed number then replaces it, with the gap explained (HP-01..HP-15).
3. **Pre-register the judgment calls.** "Swing for the fences" (FS-1), "did it stick" (ST-1), "another lefty bat" (PL-1), "shielded?" (SH-1) were filed
   in the BID before they were computed; 3 of FS-1's 4 legs were seen at T0 and the BID says so.
4. **Pick up the four threads without inflating.** Three built (swing path, 95+ velocity, pull-air vs Phillies hitters); pitch-type grain declined on a
   receipted cell census (BL-1).
5. **Review the code as code.** Nine findings (CR-1..CR-9), two of them known house defects (REC-2 OBP, TP-1) the client's legacy functions still carry.

## 2 · Delivery plan (departments actually engaged)
| Layer | Agent / capability | What it did here |
|---|---|---|
| Strategy & Intake | `use-case-validator` | 7 gaps, 0 blocking (`01` §2) |
| | `source-system-profiler` | id-locked subject file (11,692 pitches; 6 files carry the name, all de-dupe); pool = house `pos` 2015–26 |
| | `domain-steward-proxy` | carry-ins CI-1..CI-6 (signing, trade, 2025 availability, FanGraphs line, wrist surgery, lineup tilt) |
| | `business-glossary-agent` | AS-1, FS-1, ST-1, PL-1, SH-1, WR-1 (provisional) |
| Engineering Design | `data-architect` · `eda-agent` · `join-validator` · `metadata-mapper` · `dashboard-specifier` | subject + pool model, EDA to file, no joins beyond K-level merges (asserted), 5-chapter spec |
| Governance | `kpi-calculator` · `technical-lineage-builder` · `privacy-watchdog` / `data-tagger` · `version-controller` | Rule-1 table, specs in the BID before code, 4 new pins over K67's chain, privacy CLEAR internal, v1.0.0 |
| Engineering Build | `data-engineer` | 9 scripts in the MLB root (1,841 lines); 52 receipts in `out/` |
| Quality & Certification | `dq-rule-definer` / `data-quality-engineer` · `certification-agent` | DQ 20/0/0, harness 63/63 (families A–G), V1–V7 audit |
| Consumer Success | `consumer-onboarding-agent` · `analytics-enabler` · `query-builder` | reading paths, personas, AS-1 snippet, code review, FAQ (`06`) |
| Platform & Marketing | `cost-watchdog` · `token-economist` · `data-observability` | tripwires, cost, bid vs actual (`07`) |

**Not engaged:** `machine-learning-engineer` (nothing is forecast; the buyer's question is descriptive), `semantic-modeler` beyond the six specs.
No Artifact published (not requested; offered in the reply).

## 3 · Governance gate checks
| Gate | Result |
|---|---|
| G1 · Entity locked to MLBAM id | PASS: 662139; name used only to reproduce the client frame |
| G2 · Rule-1 search before declaring anything new | PASS: `03` §0 (6 new, 14 found and inherited, 1 found-and-generalized) |
| G3 · Locked KPIs inherited, not re-derived | PASS: `dp_uc67_kernel` (pins K61 chain + K48 + K62 + K37) + K51 IX-1 + K57 VS-1, frozen in `dp_uc68_pins.json` at 23:55:57, after the BID |
| G4 · No inherited file edited | PASS: every generalization is a new function in `dp_uc68_kernel.py` |
| G5 · Small samples print denominators | PASS: 2025 = 271 PA everywhere; hand × group cells flag < 30 PA; vs-LHP 2025 = 56 PA |
| G6 · Superlatives name their population | PASS: "of 105 Phillies hitter-seasons 2015–26 (≥250 PA), Varsho inserted"; "43 Phillies LHB-seasons vs LHP (≥50 PA)" |
| G7 · Carry-ins labelled, never computed on | PASS: CI-1..CI-6; harness G (71 G, $12M) |
| G8 · Pre-registration is not prediction | PASS: FS-1/ST-1/PL-1/SH-1 grade the past; disclosure of seen legs in the BID |
| G9 · Every published number reconciles to a receipt | PASS: one narrative module; harness F (16 string checks) |
| G10 · Client claims graded, not overwritten | PASS: 15 HP rows, legacy cells reproduced first |
| G11 · Anchor pinned | PASS: house 2026-10-01; subject file ends 2026-09-19 (CI-5 context, no inference) |
| G12 · No medical inference | PASS: harness F regex; CI-3/CI-5 and the BT-1 caption say what the log cannot show |

## 4 · Capability fulfilment
| Asked for | Delivered as | Where |
|---|---|---|
| KPI table (16 KPIs, wRC+ "if possible") | F1 table + report table; wRC+ as **WR-1** (park-unadjusted) beside the FanGraphs carry-in | report §1 |
| Cumulative wOBA and OPS ("unless SLG/HH% is better") | F2, F3; **F4 cumulative barrel rate** is the better chart for this player, and the report says why | report §1 |
| SLG-vs-barrel context chart + the `{}` blanks | F5 governed; blanks = **98th** and **95%**; 2015 vs 2020 answered (ranks unchanged) | report §2 |
| Approach 2025 vs other years, level vs % change | F6 level change coloured by AS-1; FS-1 / ST-1; 2026 added | report §3 |
| Spray chart | F9 pulled air balls in the house field outline, 2020–24 / 2025 / 2026 | report §3 |
| Platoon (career, 2025, 2026 by pitch group) | F7 vs Phillies LHB pool (PL-1), SH-1, F8 hand × group | report §4–5 |
| The four threads | BT-1 (F10), VS-1 (table), pull-air vs Phillies (F9 + KP-1); pitch type declined (BL-1) | report §6 |
| Thorough review of markdown and code | HP-01..HP-15 + CR-1..CR-9 | report §8–9, `06` |
| Receipts `00`–`07`, bid with tokens and time | this folder; `BID_…`; actuals in `07` §5 | here |
| Scouting-report voice | bottom line first, warning box, PA on small lines, caveats last | report |

## 5 · The finding, in the DPO's words
The Phillies signed a .290-OBP left-handed bat whose value moves with his power, and both versions of the power are on tape. In 2025 he swung more
and harder (bat speed up ~1.8 mph, half his swings ≥75 mph) and barreled 15.9% of his balls in play, the 6th-best rate and the 3rd-best slugging of
any Phillies season since 2015; FS-1 calls "swing for the fences" STRONG. In 2026 pitchers took the zone away and he expanded: chase 36.5%, whiff down,
barrels back to a Phillies-median 6.9%, slugging in the bottom dozen; ST-1 MIXED. The on-base line never moved in either year. Against left-handed
pitching he has been a below-median Phillies lefty for his whole career (PL-1 PLATOON RISK), and he joins a lineup where lefties took 57% of the PA.
The one-year deal is a bet that the 2025 swing comes back; this product names the two measurables that would show it first and forecasts nothing.

## 6 · Where the organization argued with itself
**Should 2026 be in the baseline?** The client compared 2025 with "all other years". `kpi-calculator` argued 2026 contaminates a "what changed in 2025"
test with the after-period. **Resolution:** governed baseline 2020–24; the client frame is reproduced for grading (HP-09 9/9) and printed as a sensitivity.
Four of his nine moves fall inside noise on the governed baseline; the report says so without calling his arithmetic wrong.

**% change or level change?** `product-narrator` liked the client's % chart (it makes 2025 look bigger). `dashboard-specifier`: a % change divides by
each rate's own base, so the chart ranks metrics by how small they are. **Resolution:** level change in points, coloured by AS-1, P/PA in its own unit.
The client's bar idea is kept; only the scale changed.

**Is PL-1 a fair verdict on 3 career PA per week vs lefties?** `domain-steward-proxy` noted leg B (the split gap) is narrow (.043 vs a .036 median,
rank 23 of 41). **Resolution:** the filed rule stands (both legs met → PLATOON RISK); the report prints both legs and calls leg B the narrower one.

**The harness disagreed with the build on 2021 xwOBA (.329 vs .325).** `data-quality-engineer` traced it to the *harness*: it counted three PA ends
with no `woba_denom` in the numerator. XW-1 (the inherited spec) excludes them. **Resolution:** harness corrected to the spec (H-1, `05` §4); build unchanged.

## 7 · Escalations to the human DPO
1. **E-1 · Ratify** AS-1, FS-1, ST-1, PL-1, SH-1, WR-1 (first use). Recommend AS-1 (the ch1 widening) into the next pos kernel; it is the house answer to "% or level change".
2. **E-2 · Client numbers.** The notebook's .556 SLG, 16.5% barrel and 64 G do not reproduce from the notebook's own code on today's file (.548 / 15.9% / 67)
   or from public sources (.548 / 15.9% / 71). HP-04/05/01. If they came from another tool, that tool is worth a look.
3. **E-3 · Legacy functions in the client notebook still carry REC-2 (OBP over PA) and TP-1** (CR-1, CR-2). Recommend pointing `nresults` at `nresults_unrounded`.
4. **E-4 · ENV-3 recurrence (5th) and ENV-4 (new):** pip on the laptop VM needs `TMPDIR` and a `--target` off the full `/sessions` volume; **kaleido crashes unless
   `HOME` is moved off it too**. Add both to the MLB `CLAUDE.md` setup line.
5. **E-5 · House pool gap:** the 2024 Phillies log has no `attack_angle` (F-1). BT-1 comparisons for 2024 are bat-speed only.
6. **E-6 · Ledger.** `uc_ledger_AI_PATCH_uc-pos-027-varsho-acquisition.md` is a **pending paste** (copies here and at the MLB root). UC52–UC67 patches are still pending.
7. **E-7 · Decision ownership.** No contract, roster or lineup recommendation is made. The signing (CI-1) and lineup tilt (CI-6) are carry-ins.
8. **E-8 · Commit.** Not made; not requested.

## 8 · Publish recommendation
**READY-CONDITIONAL. Internal audience (front office, hitting department, pro scouting).**
- **C1** Ranks are Phillies-frame (2015–26, ≥250 PA), never MLB-wide; population and n on every superlative.
- **C2** Carry-ins are reported facts, never computed on. Contract, WAR, RBI, FanGraphs wRC+ are carry-ins only.
- **C3** AS-1, FS-1, ST-1, PL-1, SH-1, WR-1 are provisional (first use). Changing a filed bar is breaking.
- **C4** 2025 = 271 PA; 2025 vs-LHP = 56 PA; hand × group cells under 30 PA are flagged. Read direction, not decimals.
- **C5** FS-1 had 3 of 4 legs seen before filing (disclosed); its verdict is descriptive, not a test result.
- **C6** WR-1 is park-unadjusted and is not FanGraphs wRC+; labelled at every use.
- **C7** The spray chart uses the house CBP sketch for shape only; Varsho's batted balls came from other parks.

External publication: after DPO review of C1 and C6.
