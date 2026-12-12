# 05 · Quality & Certification: `uc-pos-030` (UC #72)

## 1 · DQ scorecard (`data-quality-engineer`): **14 PASS / 0 WARN / 0 FAIL**
| Rule | Dim. | Value | Status | Note |
|---|---|---|---|---|
| LIN-1 lineage | lineage | 28 files pinned | PASS | K67 chain + `cumulative_metric` + K67 pins file |
| ANC-1 anchor | timeliness | 2026-10-01 | PASS | |
| ENT-1 entity lock | validity | 664068; 0 dup keys | PASS | |
| ENT-2 name cross-check | consistency | 0.988 | PASS | the rest are runner-event rows |
| REG-1 regular season | validity | R only | PASS | no non-regular rows exist for him |
| SEA-1 seasons | completeness | 2018–21 + 4 PA in 2026 | PASS | |
| REC-1 counting stats vs CI-1 | accuracy | AB/H/HR/2B exact, 4 of 4 seasons | PASS | |
| REC-1b PA / OBP vs CI-1 | accuracy | −1 PA in 2018 and 2019 | PASS | explained by IB-1 (automatic IBB have no pitch) |
| AB-1 appearances | completeness | 324 = CI-1 | PASS | PA + field + pinch-run games |
| CU-1 cumulative endpoints | consistency | 4 seasons, 1e-9 | PASS | house-weight metric (D-1) |
| OA-1 credit | consistency | 81 Phillies OF assists, 1 row per PA × fielder | PASS | after D-2 |
| GW-1 | consistency | 927 / 927 wins | PASS | |
| EP-1 2026 | accuracy | 4 PA, 1 H, all vs PHI = CI-1 | PASS | |
| ML-1 | uniqueness | 55 moments, 51 plays, unique slots | PASS | |

## 2 · Independent harness (`dp_uc72_verification.py`): **57 / 57**
Re-reads the raw parquet and the constants CSV directly; no kernel, no `cumulative_metric`.
| Family | Checks | What it proves |
|---|---|---|
| A season panel | 14 | PA/AB/H/HR/2B per season = panel; AB/H/HR/2B = B-Ref; house wOBA from raw events per season; career PA, HR, pooled wOBA |
| B Fried | 6 | Fried id by name-parse; 15 PA / 6 H / 2 HR; wOBA; one inside-the-park; rank 3 of 15 from raw; longest + hardest HR came off Fried |
| C first half | 5 | 218 PA / 11 HR; wOBA; Realmuto's half from raw; rank = pool order; pool rules |
| D assists | 3 | three dates; two caught liners; fielder id on the named position |
| E bunts | 2 | 2018: 19 / 5 / 5; 2018 is his busiest bunting season |
| F Reds series | 3 | HR 4/9, slam 4/10; the 12th-inning walk-off sac fly 4/11; .335 through the series, under .350 |
| G 2026 | 2 | 4 PA / 1 H / all Phillies-pitching rows; the hit off Alvarado |
| H GW-1 | 2 | one per win from raw; Kingery 8 |
| I moments | 4 | every moment is a real play on its date; counts by kind; slots unique and namespaced; README lists every slot |
| J surfaces | 14 | key strings; no MLB-wide claim; every carry-in cited; no health inference; CDN pin; a card per moment; PDF fresh |
| K defects | 2 | D-1 reproduced; PO-1 SS games from raw |

## 3 · Visual audit (V1–V7, `phillies_dp.recap_viz.audit`): **8 / 8 charts PASS**
F1 cumulative (house `fig_cumulative_metric`), F2–F8 discrete. Render QA: figure contact sheet (`out/dp_uc72_fig_contact_sheet.png`) and a re-check of F1–F3
(`out/dp_uc72_fig_qa2.png`); PDF contact sheet (`out/dp_uc72_pdf_contact_sheet.png`) and pages 2, 5–6 at 55 dpi after the fixes. Dashboard: `node --check` on the page
script; headless Chromium on a staged copy with one generated test clip in its slot (the slot filled in both places it appears, the counter read "1 of 55", no page errors).

## 4 · Catches that changed the product
1. **D-1**: the house cumulative wOBA was inflated by bunts with null Statcast denominators; F1 would have shown a .274 rookie year.
2. **D-2**: 65 "assists" became 3; without the id check the "silly assists" claim would have been graded on runner-advance text.
3. **The walk-off**: GW-1 surfaced the 4/11/2018 12th-inning sac fly, which the client did not mention and now has a clip slot.
4. **The bar held twice**: HP-02b and HP-05 are PARTLY because the filed bars said so, not because the story was weaker.
5. **D-3**: a hand-typed number in the prose was wrong by one; every prose number now comes from a receipt.

## 5 · `certification-agent`: **READY-CONDITIONAL (C1–C7)**
All artifacts present and consistent: BID with pre-registration, pins after the BID, receipts, harness 57/57, DQ 0 FAIL, V1–V7 8/8, privacy CLEAR internal, version v1.0.0,
conditions C1–C7 in `00` §8. Not "ready" unconditionally because eight objects are provisional, one inherited defect is routed around rather than fixed, and the
video surface depends on files outside the plane.
