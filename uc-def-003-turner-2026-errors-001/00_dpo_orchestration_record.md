# 00 · DPO Orchestration Record: `uc-def-003-turner-2026-errors-001`

**UC #71 · contract `uc-def-003` · build `dp_uc71` v1.0.0 · delivered 2026-12-11 ET**
Value stream: Phillies Defense (`def`), subject fielded on Phillies-pitching rows · Human DPO: Kellen Short · Parent: none (first *built* `def` product;
siblings `uc-def-001` Hill web gem and `uc-def-002` lapse card are Layer-1 holds)
Status: **READY-CONDITIONAL (C1–C7)** · harness **43 / 43** · DQ **8 PASS / 7 WARN / 0 FAIL** · visual audit **8 / 8** charts · RC-1 **19 of 21 located**
Run: single session, 2026-12-11 13:36 ET → 14:06 ET (30 min). The RFP said to treat the bid as won, so the BID was filed (13:43 ET) and awarded by rule.
Scouting-report skill loaded at T0 (house voice: bottom line first, data-window box up top, n on every small sample, candid caveats last).

---

## 1 · The ask and how we framed it
An exploratory infield-defense read built on one fact (21 errors) and three claims about where those errors sit in the data, with instructions to take
inspiration from the November 2025 notebook and to respect the shift. The organization read it as **five jobs**:
1. **Reconcile before analyzing.** Test the client's "19", find the Miami play, look for the New York pickoff, and say plainly what is missing (RC-1).
2. **Classify the errors** (ET-1): kind, play, place, difficulty (XO-1 per error, 1 − xBA), cost (RV-1).
3. **Place 2026** against his own seasons and Phillies shortstops 2015–26 (ER-1), on a frame the shift has not bent (SH-1).
4. **Look past the errors** to range (XO-1, the notebook method; XO-2, the notebook's stated open problem) and to the July streak (CL-1).
5. **Reproduce and review the notebook's code** (IX-1 extraction, CR-1..CR-7).

## 2 · Delivery plan (departments actually engaged)
| Layer | Agent / capability | What it did here |
|---|---|---|
| Strategy & Intake | `use-case-validator` | 9 gaps (G-1..G-9), 0 blocking; the reconciliation framed in the BID (`01` §2) |
| | `source-system-profiler` | house log 2015–26, 162 games, key unique; `des` storage change found (EC-2) |
| | `domain-steward-proxy` | carry-ins CI-1..CI-7 (official totals, OAA, dated milestones, the two client plays) |
| | `business-glossary-agent` | 10 provisional terms (`01` §5) |
| Engineering Design | `data-architect` · `eda-agent` · `join-validator` · `metadata-mapper` · `dashboard-specifier` | play grain, one self-join (pitch k → k+1), EDA to file, a one-page map spec |
| Governance | `kpi-calculator` · `technical-lineage-builder` · `privacy-watchdog` / `data-tagger` · `version-controller` | specs filed before code; pins after the BID; privacy CLEAR internal; v1.0.0 |
| Engineering Build | `data-engineer` | 8 scripts in the MLB root (1,381 lines); 42 receipts in `out/` |
| Quality & Certification | `dq-rule-definer` / `data-quality-engineer` · `certification-agent` | DQ 8/7/0, harness 43/43, V1–V7, PDF contact-sheet QA, map JS syntax check |
| Consumer Success | `consumer-onboarding-agent` · `analytics-enabler` · `query-builder` | reading paths, personas, query snippet, FAQ (`06`) |
| Platform & Marketing | `cost-watchdog` · `token-economist` · `data-observability` | tripwires, cost, bid vs actual (`07`) |

**Not engaged:** `machine-learning-engineer` (no prediction asked; the notebook's own "train an ML model to predict expected outs?" is logged as E-4, not built).
No Artifact published (not requested).

## 3 · Governance gate checks
| Gate | Result |
|---|---|
| G1 · Entity locked to MLBAM id | PASS: 607208 at `fielder_6`; the name is used only to reproduce the client's string |
| G2 · Rule-1 search before declaring anything new | PASS: `03` §0 (10 new, 4 inherited by import, 2 by extraction) |
| G3 · Locked functions inherited, not re-derived | PASS: K67 / K51 imported; notebook segments extracted and pinned in `dp_uc71_pins.json` at 13:47:10 ET, after the BID (13:43) |
| G4 · No inherited file edited | PASS: the notebook was read, never run or edited |
| G5 · Small samples print denominators | PASS: 18 located errors; 10 estimated; 37 balls in the July window; 13 pool seasons |
| G6 · Superlatives name their population | PASS: "Phillies shortstop seasons 2015–26 with ≥150 SS-credited balls (n = 13)"; "his four Phillies seasons" |
| G7 · Carry-ins labelled, never computed on | PASS: CI-1..CI-7; the official 21 appears only as a reference rate, labelled |
| G8 · Pre-registration is not prediction | PASS: bars filed 13:43 ET; T0 disclosure lists what was seen; XO-2 labelled as a post-filing addition |
| G9 · Every published number reconciles to a receipt | PASS: one narrative module for the report and the map; harness family J |
| G10 · Client claims graded, not overwritten | PASS: HP-01 PARTLY, HP-02 CONFIRMED (corrected: the runner scored), HP-03 CONFIRMED for text |
| G11 · Anchor pinned | PASS: house log ends 2026-10-01 |
| **G12 · A proxy is never called OAA (def-stream rule, from UC#4 / UC-DEF-001)** | PASS: harness J regex; "not OAA" on every XO figure and table |
| **G13 · Nothing is charged that the data does not charge (new)** | PASS: GS-1 and SC-1 publish *candidates*; neither adds to the count |

## 4 · Capability fulfilment
| Asked for | Delivered as | Where |
|---|---|---|
| "19 can be identified by filtering `des`" | **HP-01 PARTLY**: 17 by the string; 19 by a looser filter that adds a Bohm and a Sosa error | report §1, `data/…hp01_client_filters.csv` |
| The Miami play "is in the statcast data too" | **HP-02 CONFIRMED** via GS-1 (no text; the runner scored) | report §1 |
| The New York pickoff "is not in the data" | **HP-03 CONFIRMED** for text; base-state footprint printed | report §1 |
| Insight into the 21 errors | ledger (19 rows) + taxonomy + difficulty + cost + timing | report §1–3, §7–8, appendix, map |
| "Take inspiration from" the Nov 2025 functions | `find_similar_hits` / `defensive_metrics` extracted verbatim; XO-1 = cell 113; XO-2 = the cell-93 open problem | report §3, §5, §9 |
| Contextualize and frame his defense | ER-1 (own seasons + Phillies SS pool), XO-1/XO-2 range, CI-1 OAA | report §4–5 |
| The shift caveat | **SH-1 CONFIRMED** (7.7 pts, LHB); post-ban frame first, Standard-only sensitivity | report §6, F6 |
| MLB data plane, coding standards | `dp_uc71_*` in the MLB root; EDA to file; plotly CDN pin; ENV-3..8 | `04` |
| Receipts `00`–`07`, bid with tokens and time | this folder; `BID_…`; actuals in `07` §5 | here |
| Scouting-report voice | PDF (12 pp) + interactive map | here |

## 5 · The finding, in the DPO's words
Nineteen of Turner's 21 errors can be placed: seventeen in the play text, one only in the base state (in Miami the runner came all the way home), and
the New York pickoff from memory. Two are missing, one on or before 7/20 and one between 7/21 and 8/24, and the build
names the plays most likely to be them. What the errors were is clear: ordinary grounders in the heart of the position and throws, two of them on
double-play turns that cost eight runs. His error rate on routine balls was the worst of his four Phillies seasons. But the headline total overstates
how unusual 2026 was: per ball fielded, his 2023 and 2024 were as bad, and he played 154 games at short. The more worrying signal is the one beyond
the errors: on every grounder in his zone, the left side converted about 18 fewer outs than similar balls usually yield, the worst of his four
seasons, which agrees with Statcast's −10 OAA. July looked like a collapse; arithmetically, a bad-hands season produces a July like that about a
third of the time.

## 6 · Where the organization argued with itself
**Is the client's "19" wrong?** `use-case-validator`: the string returns 17. `domain-steward-proxy`: the client may have run a different filter on a
different frame. **Resolution:** HP-01 graded PARTLY, and the looser filter that reproduces 19 is printed with its two rows, so the client can check
which one he ran. No claim is made about which.

**Should the base-state footprints count?** `eda-agent` wanted the five GS-1 candidates before 7/20 added to "close" the ledger. `certification-agent`:
a catcher's throwing error leaves the same footprint. **Resolution:** G13. Candidates are published for video; the count stays at 19.

**Which XO to lead with?** The client's notebook method (XO-1) is positive every year by construction. `kpi-calculator` wanted to drop it; the
`analytics-enabler` argued that the client's method, reproduced and explained, is the more useful object. **Resolution:** both, XO-1 read
year-over-year only, XO-2 labelled as a post-filing descriptive addition.

**Which comparison frame?** `data-architect` proposed the full 2015–26 pool; SH-1 came back CONFIRMED. **Resolution:** post-ban (his own four seasons)
is the primary frame; the full pool is shown, and the Standard-alignment-only sensitivity does not change the read (6th of 11).

**Is 2026 "his worst"?** The narrative instinct (21 errors, most in MLB) says yes. ER-1 says no by rate. **Resolution:** the report leads with the rate
and gives the volume explanation, and shows 2026 at the official 21 beside the text count.

## 7 · Escalations to the human DPO
1. **E-1 · Ratify** EC-1, GS-1, RC-1, SC-1, ET-1, ER-1, XO-1, XO-2, SH-1, CL-1, RV-1 (first use; provisional).
2. **E-2 · Close the ledger on video:** five GS-1 candidates before 7/20 and the SC-1 hits in the 7/21–8/24 window (7/20 Pages, 8/19 Sanoja, 8/24 Rodríguez).
3. **E-3 · `uc-def-002` OD-2 ("error cross-referencing"):** EC-1 + GS-1 + RC-1 are a working answer. Offered, not ruled; `uc-def-002` stays on hold until you decide.
4. **E-4 · The notebook's open questions** (cell 93): XO-2 answers "balls that get past"; "train an ML model for expected outs" is a candidate `def`
   use case for `machine-learning-engineer`, blocked on the same league pull as the Hoskins counterfactual.
5. **E-5 · EC-2 in the house rules:** before 2026 the house log stores `des` on every pitch, from 2026 on the last pitch only. Any `des` count must read
   the terminal row. Add to the MLB `CLAUDE.md` data notes.
6. **E-6 · Decision ownership.** No roster, position or effort view is offered. CI-1 reports Dombrowski's plan; it is not evaluated.
7. **E-7 · Ledger paste and commit.** `uc_ledger_AI_PATCH_uc-def-003-turner-2026-errors.md` is a pending paste (UC52–UC70 still pending). No commit made; not requested.

## 8 · Publish recommendation
**READY-CONDITIONAL. Internal audience (infield coaching, manager, front office, the client).**
- **C1** XO-1 / XO-2 are neighbor proxies from Phillies games; never quoted as OAA.
- **C2** The 21, the 15-by-7/20, the 20th-on-8/24 and OAA −10 are carry-ins; the two unaccounted errors stay unaccounted until video says otherwise.
- **C3** GS-1 and SC-1 rows are candidates; no candidate is called an error.
- **C4** Season error counts are text-scored (EC-1); ranks name the Phillies 2015–26 pool and n. Never MLB-wide.
- **C5** "SS-credited balls" are not chances; per-100 rates are an index.
- **C6** RV-1 runs are an unearned-run proxy, not the official split.
- **C7** All eleven objects are provisional; changing a filed bar is breaking.

External publication: after DPO review of C1–C3 (a public reader will read "proxy" as "OAA" and "candidate" as "error").
