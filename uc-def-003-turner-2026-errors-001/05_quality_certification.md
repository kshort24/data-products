# 05 · Quality & Certification: `uc-def-003` (UC #71)

## 1 · DQ scorecard (`data-quality-engineer`): **8 PASS / 7 WARN / 0 FAIL**
| Rule | Dim. | Value | Status | Note |
|---|---|---|---|---|
| EN-1 entity lock | validity | 607208 | PASS | |
| EN-2 key unique (2026 R pitching) | uniqueness | 0 | PASS | |
| GT-1 regular season | validity | R | PASS | no Turner error text in spring/postseason |
| AN-1 anchor | timeliness | 2026-10-01 | PASS | |
| EC-1 subject name cross-check | consistency | 17/17 | PASS | |
| EC-1 all-years name cross-check | consistency | 0.938 | WARN | spelling forms of the same id; counts use the id |
| EC-2 `des` storage | consistency | every pitch 2015–25; last pitch 2026 | WARN | terminal-row rule (D-1) |
| RC-1 official vs found | completeness | 19/21 | WARN | 2 unaccounted, bounded by CI-2/CI-3 |
| XO-1 no-estimate share | completeness | 0.142 | WARN | < 10 neighbors; excluded from both sides of OAE |
| CDE completeness (EV/LA/dist) | completeness | 0.993 | PASS | |
| IX-1 segments pinned | lineage | 2 | PASS | |
| IX-2 out list in cell 109 | lineage | True | PASS | |
| HP-04 notebook reproduction | consistency | sign/order match | WARN | levels differ (report §5) |
| ER-1 text vs reported official 2024 | accuracy | 17 vs 13 | WARN | scoring changes; one source |
| BID G-1 spring row | accuracy | 1 → 0 | WARN | corrected (`07` §6) |

## 2 · Independent harness (`dp_uc71_verification.py`): **43 / 43**
Re-reads the raw parquet directly (not through the kernel) where a number can be recomputed another way.
| Family | Checks | What it proves |
|---|---|---|
| A EC-1 | 3 | 17 from raw; ledger sources; nothing outside R |
| B HP-01 | 3 | 17 exact; 19 loose; extras are Bohm's and Sosa's |
| C Miami / GS-1 | 5 | runner on before, gone after, +1 run, Turner at SS; 6 big moves with him at SS |
| D RC-1 | 4 | arithmetic and the three windows |
| E ER-1 | 7 | 463 balls; 3.67 and 4.54; rank 5 at 21; 2023 = 23 and 2025 = 8 from raw; EC-2 in 2021 |
| F XO | 3 | numpy re-implementation of the neighbor search on 25 random balls (max diff 0); XO-1 and XO-2 2026 |
| G SH-1 | 1 | LHB right-of-2B delta (tolerance 0.15 pt: the build takes the delta from 4-dp shares; first run failed at 0.1, H-1) |
| H CL-1 | 2 | observed max by a plain loop; p re-simulated with another seed (±.02) |
| I RV-1 | 1 | 18 runs from raw |
| J report | 12 | key strings present; XO never equated with OAA; every carry-in cited |
| K map | 2 | 19 ledger rows; CDN pin, no inline plotly |

## 3 · Visual audit (V1–V7, `phillies_dp.recap_viz.audit`): **8 / 8 charts PASS**
F1 cumulative (V1 by `cumulative`), F2–F8 discrete. Render QA: all eight PNGs read; PDF contact sheet (`out/dp_uc71_pdf_contact_sheet.png`) and page 1–2
read at 80 dpi; map JS syntax-checked with `node --check` and executed against a stub.

## 4 · Catches that changed the product
1. **EC-2** (D-1): without it every pre-2026 season comparison would be wrong by a factor of 2–4.
2. **HP-01's looser filter**: the extra two rows are other players' errors; the report shows them so the client can check his own filter.
3. **The Miami run**: the client remembered an advance; the base state says the runner scored. Reported as a correction.
4. **The rank reversal**: the total says "worst"; the rate says "6th of 13". The bottom line leads with the rate.
5. **D-6**: two sentences that overstated the receipts were rewritten before the PDF.

## 5 · `certification-agent`: **READY-CONDITIONAL (C1–C7)**
All artifacts present and consistent: BID with pre-registration, pins after the BID, 42 receipts, harness 43/43, DQ 0 FAIL, V1–V7 8/8, privacy CLEAR
internal, version v1.0.0, conditions C1–C7 in `00` §8. Not "ready" unconditionally because two of 21 errors are unaccounted and every new object is provisional.
