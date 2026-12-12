# 00 · DPO Orchestration Record: `uc-pos-030-kingery-phillies-career-recap-001`

**UC #72 · contract `uc-pos-030` · build `dp_uc72` · v1.0.0 · delivered 2026-12-12 ET**
Value stream: Phillies Offense (`pos`) · Human DPO: Kellen Short · Parent: none (inherits the K67 career-retrospective kernel from uc-pos-026)
Status: **READY-CONDITIONAL (C1–C7)** · harness **57 / 57** · DQ **14 PASS / 0 WARN / 0 FAIL** · visual audit **8 / 8** figures · house selftest 11/11
Run: single session. The RFP said to treat the bid as won, so the BID was filed (23:41 ET) and awarded by rule, and the build continued without a stop. Scouting-report skill loaded at T0.

---

## 1 · The ask and how we framed it
One message: a career recap of Scott Kingery as a Phillie; five things the client noticed (Fried, the 2019 first half and the All-Star case, silly outfield assists,
2018 bunts, the April 2018 Reds series); a fact (his lone 2026 hit came against the Phillies); clips the client has pulled for an "Ode to Scott Kingery" video;
a PDF, a fully governed package, an interactive dashboard if it makes sense, and ideally prose, data and embedded video in one stop.

The organization read it as **four jobs**:
1. **Grade the memories.** Six claims became HP-01..HP-06, each with a bar filed before its number existed.
2. **Tell the career honestly.** One good season inside four, measured in the Phillies frame, with the 2020 results-vs-contact gap and the 19-PA 2021 left in.
3. **Hand the editor a play list.** The moments ledger (ML-1) keys every cited play to `game_pk` + at-bat with a clip-slot file name, so the client's cuts drop
   straight into the dashboard. This is the bridge between the analysis and the video, and the reason the dashboard "makes sense".
4. **Answer the All-Star question only as far as the plane allows.** No league log: a Phillies-frame case, said so on every surface.

## 2 · Delivery plan (departments actually engaged)
| Layer | Agent / capability | What it did here |
|---|---|---|
| Strategy & Intake | `use-case-validator` | 8 gaps, 0 blocking (`01` §2) |
| | `source-system-profiler` | id-locked frame: 4,480 regular-season pitches 2018–21 (1,125 PA); 2026 = 15 Phillies-pitching rows (4 PA) |
| | `domain-steward-proxy` | 9 carry-ins (CI-1..CI-9); Fried and Realmuto ids by `des` name-parse (EN-3/EN-4); IB-1 found |
| | `business-glossary-agent` | FR-1, AS-0/AS-1, OA-1, BU-1, PO-1, ML-1, PW-1, CU-1 scoped (`01` §4) |
| Engineering Design | `data-architect` · `eda-agent` · `join-validator` · `metadata-mapper` · `dashboard-specifier` | subject + Phillies pools + moments model; EDA to file; joins asserted; 10-chapter dashboard spec with clip slots |
| Governance | `kpi-calculator` · `technical-lineage-builder` · `privacy-watchdog` / `data-tagger` · `version-controller` | Rule-1 table; specs in the BID before code; 3 new pins over K67's 25-file chain; privacy CLEAR internal; v1.0.0 |
| Engineering Build | `data-engineer` | 9 scripts in the MLB root; 54 receipts in `out/` (incl. QA sheets); clip folder `dp_uc72_clips/` |
| Quality & Certification | `dq-rule-definer` / `data-quality-engineer` · `certification-agent` | DQ 14/0/0; harness 57/57 (families A–K); D-1 found at T1 |
| Consumer Success | `consumer-onboarding-agent` · `analytics-enabler` · `query-builder` · `product-narrator` | reading paths, personas, the editor's workflow, snippet, FAQ (`06`) |
| Platform & Marketing | `cost-watchdog` · `token-economist` · `data-observability` | tripwires, cost, bid vs actual, calibration (`07`) |

**Not engaged:** `machine-learning-engineer` (nothing forecast) · `semantic-modeler` beyond the new specs. No Artifact was published: local video files cannot play from a hosted page (offered in the reply).

## 3 · Governance gate checks
| Gate | Result |
|---|---|
| G1 · Entity locked to MLBAM id | PASS: 664068; Fried 608331 and Realmuto 592663 resolved by `des` name-parse, asserted unique (EN-3/EN-4) |
| G2 · Rule-1 search before declaring anything new | PASS: `03` §0 (8 new; K67 chain, `cumulative_metric`, EC-2, GW-1, `field_outline`, `recap_viz` inherited) |
| G3 · Locked KPIs inherited, not re-derived | PASS: `dp_uc67_kernel` (+ its 25-file chain) and `cumulative_metric.py`, frozen in `dp_uc72_pins.json` at 23:45:55 ET, after the BID |
| G4 · No inherited file edited | PASS: D-1 is handled by passing a house-weight metric to `cumulative_frame`, not by editing `METRICS` |
| G5 · Small samples print denominators | PASS: Fried 15 PA, first half 218 PA, 2021 19 PA, 2026 4 PA, every month and window |
| G6 · Superlatives name their population | PASS: "of 106 Phillies first halves 2015–26 (≥150 PA)", "of 15 Phillies hitters vs Fried (≥10 PA)", "of 220 Phillies hitter-seasons (≥50 PA)" |
| G7 · Carry-ins labelled, never computed on | PASS: CI-1..CI-9; harness J checks every one is cited |
| G8 · Pre-registration is not prediction | PASS: all six claims graded on the past; disclosure of what the T0 probe saw (`BID`) |
| G9 · Every published number reconciles to a receipt | PASS: one narrative module; hardcoded prose numbers replaced with receipt reads at T4 (one was wrong: 75 → 76 PA) |
| G10 · Client claims graded, not overwritten | PASS: 7 HP rows (HP-02 split into awesome / All-Star) |
| G11 · Anchor pinned | PASS: 2026-10-01 |
| G12 · No medical inference | PASS: harness J regex; absences only as carry-in dates (CI-9) |
| G13 · No video read, moved or hosted | PASS: clip slots are file names; the dashboard plays local files in place via relative paths or object URLs |

## 4 · Capability fulfilment
| Asked for | Delivered as | Where |
|---|---|---|
| Career recap as a Phillie | season panel, CU-1 curves, KP-1 ranks, positions, GW-1, home runs | report §1–§2, §5–§6 |
| "He crushed Max Fried" | FR-1 + HP-01 **CONFIRMED** | report §4, F4 |
| "Awesome first half of 2019, deserved to be an All-Star" | AS-1 + HP-02a **CONFIRMED**, HP-02b **PARTLY** (Phillies frame) | report §3, F3 |
| "A few silly outfield assists" | OA-1 + HP-03 **CONFIRMED** | report §5, F6 |
| "Laid down some bunts in 2018" | BU-1 + HP-04 **CONFIRMED** | report §5, F7 |
| "Started hot vs the Reds in April" | RS-1 + HP-05 **PARTLY** (all three plays; the line missed the "hot" bar) | report §1, F1 |
| "Lone 2026 hit came against the Phillies" | EP-1 + HP-06 **CONFIRMED** | report §7 |
| PDF | `dp_uc72_kingery_ode_report.pdf` (9 pp) | here + MLB root |
| Interactive dashboard, prose + data + embedded video | `dp_uc72_kingery_ode_dashboard.html`: 10 chapters, 8 figures, a `<video>` slot per moment, folder picker, reel player | MLB root (+ copy here) |
| Video support | ML-1 ledger (55 moments, 51 plays, 16 featured) + `dp_uc72_clips/README_clip_slots.md` | MLB root; `data/` |
| Receipts `00`–`07`, bid with tokens and time | this folder; `BID_…`, actuals in `07` §5 | here |

## 5 · The finding, in the DPO's words
Scott Kingery's Phillies career was one good season inside four, and the good season had an All-Star first half. 2019 (.329 wOBA, 19 HR) ranks 71st of 220 Phillies
hitter-seasons since 2015; its first half (.369 on 218 PA) ranks 10th of 106 Phillies first halves, and it out-hit J.T. Realmuto, the club's All-Star, on results.
He did crush Max Fried (6-for-15, two homers, the longest and hardest of his Phillies career among them). The silly assists were line drives caught with runners
doubled off. In 2018 he bunted 5-for-5. The Reds series was everything the client remembered and one thing he didn't (the 12th-inning walk-off sac fly), but his
line through it was .335, not "hot" by the bar. And every plate appearance he took in 2026 came against the Phillies, the hit off José Alvarado.

## 6 · Where the organization argued with itself
**Can 15 PA "crush" anyone?** `kpi-calculator`: the bar was filed and all three parts were met. `certification-agent`: 15 PA cannot carry a superlative alone.
**Resolution:** CONFIRMED ships with the sample on every line and the xwOBA (.468) beside it, which says the contact earned it. Condition C4.

**Did he deserve to be an All-Star?** `product-narrator` wanted CONFIRMED: he beat Realmuto's wOBA in both cuts. `kpi-calculator` pointed at the filed bar, which needed
xwOBA too, and the full-half xwOBA lost by .001 (.341 vs .342). **Resolution:** the rule wins: PARTLY, in the Phillies frame, with the playing-time gap (218 vs 337 PA) printed.

**Was the Reds series "hot"?** `product-narrator`: the season line peaked at .383 the night of the grand slam. `kpi-calculator`: the bar was the line at the end of the
series, .335. **Resolution:** PARTLY. The peak and the walk-off sac fly (found by GW-1, not asked for) ship in the prose.

**Fix `cumulative_metric` or route around it (D-1)?** `data-engineer` proposed a one-line fix to `METRICS["woba"]`. `version-controller`: that changes every published
cumulative wOBA chart with a null-denominator PA, so it is breaking and not ours to ship. **Resolution:** CU-1 passes a house-weight metric (the report's own
wOBA basis, endpoints reconciled to 1e-9); the defect is receipted and escalated (E-2).

**Publish the dashboard as an Artifact?** `analytics-enabler`: yes, shareable. `privacy-watchdog` / `product-narrator`: the point of the page is the client's local clips,
which a hosted page cannot read from his disk except through the folder picker. **Resolution:** file delivery; the reply offers a hosted copy.

## 7 · Escalations to the human DPO
1. **E-1 · Ratify** FR-1, AS-0/AS-1, OA-1, BU-1, PO-1, ML-1, PW-1 and CU-1 (first use). Recommend ML-1 as a standing `pos`/`pps` recap object (every career recap is also a highlight reel).
2. **E-2 · D-1 (house-wide).** `cumulative_metric.METRICS["woba"]` adds Statcast `woba_value` on PAs whose `woba_denom` is null (bunts among them). Kingery 2018: .274 vs .262 (WB-1).
   Recommend fixing the numerator to `woba_value.where(woba_denom > 0, 0)` as a **breaking** change via `version-controller`, with a re-run list of prior cumulative-wOBA consumers.
3. **E-3 · IB-1.** Automatic intentional walks (2018–25) have no pitch row, so the house log lacks them (0 `intent_walk` rows 2018–25; 30 in 2026). Every governed OBP in that
   range can read a little low. Recommend a CI-style IBB carry-in column or a note in the house `CLAUDE.md`.
4. **E-4 · AS-0 into `eras.json`.** ASG dates 2015–25 live in `dp_uc72_kernel.ASG` (carry-in CI-5). Recommend promoting them to the SD-2 registry beside `asb_2026`.
5. **E-5 · ENV-5 recurrence.** Importing the K-chain with the MLB root as cwd fails on the VM (stat of a relative Windows path → permission denied in K52's path probe). Run from `/tmp`.
6. **E-6 · Ledger.** `uc_ledger_AI_PATCH_uc-pos-030-kingery-phillies-career-recap.md` is a **pending paste** (copies here and at the MLB root). UC52–UC71 patches still pending.
7. **E-7 · The client's clips.** Never read. The dashboard expects them in `dp_uc72_clips/` beside it (or any folder via the picker, or `?clips=<path>/`).
8. **E-8 · Commit.** Not made; not requested.

## 8 · Publish recommendation
**READY-CONDITIONAL. Internal audience (front office, broadcast / content, the client's video).**
- **C1** Ranks are Phillies-frame (2015–26), never MLB-wide; the All-Star case is a Phillies-frame case.
- **C2** Carry-ins are reported facts, never computed on.
- **C3** FR-1, AS-1, OA-1, BU-1, PO-1, ML-1, PW-1 and CU-1 are provisional (first use). Changing a filed bar is breaking.
- **C4** Small samples: Fried 15 PA; 2021 19 PA; 2026 4 PA. Read direction and contact, not decimals.
- **C5** D-1 is routed around in this build only; inherited cumulative-wOBA charts elsewhere still carry it (E-2).
- **C6** Disclosure: the T0 probe saw the 15 Fried event strings, the three assist strings, the bunt counts and rough slashes before the bars were filed (BID).
- **C7** The video surface is slots, not clips. Anything the client puts in `dp_uc72_clips/` is outside certification.

External publication: after DPO review of C5–C7. Clips of MLB broadcast footage are the client's to clear for any audience beyond internal use.
