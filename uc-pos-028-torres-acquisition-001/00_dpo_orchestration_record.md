# 00 · DPO Orchestration Record: `uc-pos-028-torres-acquisition-001`

**UC #69 · contract `uc-pos-028` · build `dp_uc69` · v1.0.0 · delivered 2026-12-04 ET**
Value stream: Phillies Offense (`pos`) · Human DPO: Kellen Short · Parent: none (acquisition read; pattern and spine from uc-pos-027 / K68, Varsho, signed the same day)
Status: **READY-CONDITIONAL (C1–C7)** · harness **71 / 71** · DQ **24 PASS / 0 WARN / 0 FAIL** · visual audit **9 / 9** charts + 1 table (N-A)
Run: single session, 2026-12-04 00:46 ET → 01:22 ET. The RFP said to treat the bid as won, so the BID was filed (00:52 ET) and awarded by rule, and the
build continued without a stop. Scouting-report skill loaded at T0 (voice and report skeleton); UC68's package and code read as the house pattern.

---

## 1 · The ask and how we framed it
One message: a self-described "weakly fleshed out" use case on Gleyber Torres, three openings (lefties, the last two years' approach, swing decisions),
two asides in the code (bat speed, velocity), three notebook cells, and one working hypothesis: **"High OBP but limited SLG. Limited chase. Does he crush
lefties? Meh."** Plus the standing RFP (MLB data plane, `00`–`07` here, scouting-report voice, PDF, dashboard if it makes sense, bid treated as won).

The organization read it as **four jobs**:
1. **Answer the buyer's question, which the client wrote himself:** *who will Gleyber the hitter be?* The Phillies signed him on 2026-11-30 (CI-1).
2. **Turn the hypothesis into four pre-registered bars and grade it** (OS-1 high OBP / limited SLG, LC-1 limited chase, CR-1 crush lefties). Filed at 00:52 ET,
   before any rank was computed; the BID discloses which values had been seen.
3. **Give the openings a spine.** "How his approach changed" became DS-1, which asks the question a walk-rate jump begs: *selective or passive?* "Swing
   decisions" became SD-1, swing/take by zone region with run value, on the house K59 geometry rather than a new one.
4. **Reproduce the notebook, then review it.** Three cells reproduced with the client's own functions (IX-1); two known house defects found (TP-1, REC-2).

## 2 · Delivery plan (departments actually engaged)
| Layer | Agent / capability | What it did here |
|---|---|---|
| Strategy & Intake | `use-case-validator` | 6 gaps, 0 blocking (`01` §2) |
| | `source-system-profiler` | id-locked subject file (20,260 pitches; 61 files carry his id, all de-dupe); pool = house `pos` 2015–26 |
| | `domain-steward-proxy` | carry-ins CI-1..CI-6 (signing, 2026 line, chase/BB, NYY BB%, lineup tilt, infield) |
| | `business-glossary-agent` | OS-1, LC-1, DS-1, SD-1, CR-1, BS-1 (provisional) |
| Engineering Design | `data-architect` · `eda-agent` · `join-validator` · `metadata-mapper` · `dashboard-specifier` | subject + two pools, EDA to file, no joins beyond K-level merges (asserted DEF-1), 6-chapter spec |
| Governance | `kpi-calculator` · `technical-lineage-builder` · `privacy-watchdog` / `data-tagger` · `version-controller` | Rule-1 table, specs in the BID before code, 3 new pins over K68 + K59 chains, privacy CLEAR internal, v1.0.0 |
| Engineering Build | `data-engineer` | 9 scripts in the MLB root (1,804 lines); 58 receipts in `out/` |
| Quality & Certification | `dq-rule-definer` / `data-quality-engineer` · `certification-agent` | DQ 24/0/0, harness 71/71 (families A–G), V1–V7 audit, headless dashboard test |
| Consumer Success | `consumer-onboarding-agent` · `analytics-enabler` · `query-builder` | answers table, reading paths, personas, SD-1 snippet, code review, FAQ (`06`) |
| Platform & Marketing | `cost-watchdog` · `token-economist` · `data-observability` | tripwires, cost, bid vs actual (`07`) |

**Not engaged:** `machine-learning-engineer` (nothing is forecast), `semantic-modeler` beyond the six specs. No Artifact published (not requested; offered in the reply).

## 3 · Governance gate checks
| Gate | Result |
|---|---|
| G1 · Entity locked to MLBAM id | PASS: 650402; name used only to reproduce the client frame (EN-3: identical 20,260 rows) |
| G2 · Rule-1 search before declaring anything new | PASS: `03` §0 (6 new, 17 found and inherited, 4 found-and-generalized) |
| G3 · Locked KPIs inherited, not re-derived | PASS: `dp_uc68_kernel` (its K67 chain) + `dp_uc59_kernel` (K57 + K8 geometry), frozen in `dp_uc69_pins.json` at 00:56:23 ET, after the BID |
| G4 · No inherited file edited | PASS: every generalization is a new function in `dp_uc69_kernel.py` |
| G5 · Small samples print denominators | PASS: 2026 = 420 PA; Detroit vs LHP = 301 PA; 2026 95+ = 91 PA; bat-speed pool ≈ 10 regulars a year, said |
| G6 · Superlatives name their population | PASS: "of 105 Phillies hitter-seasons 2015–26 (≥250 PA), Torres inserted"; "93 Phillies RHB-seasons vs LHP (≥50 PA)" |
| G7 · Carry-ins labelled, never computed on | PASS: CI-1..CI-6; harness G (LC-1 uses the governed value, not CI-3's 18.9%) |
| G8 · Pre-registration is not prediction | PASS: all six grade the past; seen values disclosed in the BID |
| G9 · Every published number reconciles to a receipt | PASS: one narrative module for report and dashboard; harness F (21 string checks) |
| G10 · Client claims graded, not overwritten | PASS: HP-01..HP-04 graded, HP-05 cells reproduced first |
| G11 · Anchor pinned | PASS: house 2026-10-01; subject file ends 2026-09-22 |
| G12 · No medical inference | PASS: harness F regex; CI-2 "limited by injuries" appears only labelled |

## 4 · Capability fulfilment
| Asked for | Delivered as | Where |
|---|---|---|
| "Tell me something about Gleyber Torres" | bottom line + "your questions, answered" table | report top, dashboard story |
| "High OBP but limited SLG" | **OS-1 CONFIRMED** (OBP 89th pct, SLG 18th) | report §2, F4 |
| "Limited chase" | **LC-1 CONFIRMED** (17.8%, #2 of 105) | report §3, F5 |
| "How his approach has changed the last two years" | AS-1 Detroit vs 2022–24, **DS-1 SELECTIVE** | report §3, F6 |
| "Something about his swing decisions" | **SD-1** by zone region with run value + a region inspector in the dashboard | report §4, F7 |
| "Does he crush lefties? Meh." | **CR-1 CRUSHES** → HP-04 NOT CONFIRMED | report §5, F8 |
| "How has his bat speed been? How does he handle velo?" | BT-1 + **BS-1 CHANGED** (2026), EV90 context; VS-1 table + F10 | report §6, F9–F10 |
| The three code cells | reproduced (IX-1) + reconciled (HP-05) + reviewed (CR-1..CR-8) | report §7–8, `06` FAQ |
| PDF, governed package, dashboard | 10-page PDF; this folder; dashboard tested headless | here |
| Receipts `00`–`07`, bid with tokens and time | this folder; `BID_…`; actuals in `07` §5 | here |

## 5 · The finding, in the DPO's words
The Phillies signed an on-base second baseman, not a slugger. In Detroit his OBP would rank in the top eighth of Phillies seasons since 2015 and his
slugging in the bottom fifth, and his chase rate would be the second-lowest of any of them. The walk-rate jump is not passivity: he cut chases by seven
points and kept swinging at three of every four pitches in the heart of the zone, the same as 2022–24. What he gave up is damage: borderline strikes now
go by, and the swings he does take at hittable pitches earned less in Detroit than in New York. The client's one miss is the lefty question: for his whole
career he has been a top-fifth Phillies right-handed bat against left-handed pitching, louder in Detroit, which matters in a lineup where lefties took 57%
of the PA. The thing to watch is the bat: 2026 was his slowest tracked swing (−1.6 mph on 2024, BS-1 CHANGED) and his softest top-end contact. Nothing is forecast.

## 6 · Where the organization argued with itself
**Which baseline is "the last two years" measured against?** `kpi-calculator` wanted the whole Yankee career (it matches CI-4's 9.1%). `domain-steward-proxy`:
2018–19 includes a 38-HR season and 2020 is 60 games, so the baseline should be the hitter he was just before Detroit. **Resolution:** 2022–24 governs,
2018–24 printed as a sensitivity. DS-1 is SELECTIVE on both, so the choice does not change the answer.

**Is DS-1 just a re-label of "chase went down"?** `eda-agent` argued the gate (chase down) carries the verdict. `kpi-calculator`: the three legs are what
separate selective from passive; a hitter who stops swinging at everything also chases less. **Resolution:** kept as filed; the heart-swing leg is the one
that could have failed and did not (−0.3 pts, z −0.2). The 2026-alone call is also SELECTIVE, with heart swing *up* 2.7 pts.

**Should SD-1 carry a verdict?** `product-narrator` wanted "good decisions / bad decisions". `semantic-modeler`: delta_run_exp on a swing includes contact
quality, so a decision metric built on it is part decision, part damage. **Resolution:** descriptive only; the caveat says so; the report uses it to locate
the lost damage (heart swings), which is the claim it can carry.

**The BID claimed `mu_bat_speed` was a trap.** On this file `bat_speed` is populated on swings only, so the client's mean equals BT-1 to the decimal.
**Resolution:** CR-4 says so; the BID claim is recorded as a correction in `07` §6, not rewritten.

## 7 · Escalations to the human DPO
1. **E-1 · Ratify** OS-1, LC-1, DS-1, SD-1, CR-1, BS-1 (first use). Recommend CR-1 and PL-1 merge into one hand-parameterised platoon rule in the next pos kernel.
2. **E-2 · Legacy `nresults` (TP-1 and REC-2) is still in the client notebook** (CR-1, CR-2; UC68 E-3 still open). On Torres it understates OBP by up to .007,
   which is the skill the hypothesis is about.
3. **E-3 · ENV-6 and ENV-7 (new):** a stale `/tmp/khome` owned by another uid, and kaleido's Chromium aborting (`OnNoMemory` in FieldTrial shared memory)
   unless `TMPDIR` points at a session-owned directory. Add both to the MLB `CLAUDE.md` setup line with ENV-3/4/5.
4. **E-4 · Ledger.** `uc_ledger_AI_PATCH_uc-pos-028-torres-acquisition.md` is a **pending paste** (copies here and at the MLB root). UC52–UC68 patches are still pending.
5. **E-5 · Decision ownership.** No contract, roster, lineup or defensive recommendation is made. CI-1, CI-5, CI-6 are carry-ins.
6. **E-6 · Commit.** Not made; not requested.

## 8 · Publish recommendation
**READY-CONDITIONAL. Internal audience (front office, hitting department, pro scouting).**
- **C1** Ranks are Phillies-frame (2015–26, ≥250 PA), never MLB-wide; population and n on every superlative.
- **C2** Carry-ins are reported facts, never computed on. Contract and the 2026 injury note are carry-ins only.
- **C3** OS-1, LC-1, DS-1, SD-1, CR-1, BS-1 are provisional (first use). Changing a filed bar is breaking.
- **C4** OS-1 and DS-1 leg L2 rest on values seen (or carried in) before filing; disclosed in the BID. Their verdicts are descriptive, not test results.
- **C5** SD-1 run value mixes decision and contact quality; it locates value, it does not grade skill.
- **C6** WR-1 is park-unadjusted, not FanGraphs wRC+, and has no FanGraphs reference for Torres in this run.
- **C7** Bat-speed percentiles rest on about ten Phillies regulars a year; read them as "slower than most", not as a precise percentile.

External publication: after DPO review of C1 and C6.
