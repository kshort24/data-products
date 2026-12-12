# Ledger patch: UC #72 / uc-pos-030 (PENDING PASTE into `uc_ledger_AI.md`)

Paste the row into the Tail table and replace the "Next available" line. Paste the UC52–UC71 patches first; they are still pending.

| 72 | `uc-pos-030` | **Scott Kingery Phillies career recap: "An Ode to Scott Kingery"** (2026-12-12) | Delivered v1.0.0 · READY-CONDITIONAL (C1–C7) · harness 57/57 · DQ 14/0/0 · V1–V7 8/8 · HP 5 CONFIRMED / 2 PARTLY | `dp_uc72_*` + `uc-pos-030-Scott Kingery Phillies Career Recap 20261211.md`; consumables `dp_uc72_kingery_ode_report.pdf` and `dp_uc72_kingery_ode_dashboard.html`; moments ledger `out/dp_uc72_ml1_moments_ledger.csv`; clip slots `dp_uc72_clips/`. Trail in `Agents for Data Products/data-products/uc-pos-030-kingery-phillies-career-recap-001/` |

Pattern inheritance additions (UC72):
- pos career spine **K72** (`dp_uc72_kernel`: imports K67 and `cumulative_metric`; Section B `subject` / `terminal` / `phi_fielding`)
- New, provisional: **FR-1** head-to-head · **PW-1** pooled wOBA · **AS-0** ASG registry · **AS-1** first-half case · **OA-1** OF assists (id-credited, classed) · **BU-1** bunt attempts · **PO-1** positions · **CU-1** house-weight cumulative metric · **ML-1** moments ledger with clip slots
- Dashboard: first clip layer (video slot per moment, folder picker, reel player) over the house shell
- Defects / notes: **D-1** `cumulative_metric` wOBA numerator counts null-denominator PAs (escalated, breaking fix) · **IB-1** automatic IBB absent 2018–25

Next available: **UC #73 / dp_uc73** (pps `uc-pps-043` · pos `uc-pos-031` · cat `uc-cat-003` · def `uc-def-004`) — as of 2026-12-12.

## Findings worth carrying
1. Grade memories against bars filed first: two of six came back PARTLY because the bar said so, and both are better stories for it.
2. A career recap is also a highlight reel: key every cited play to `game_pk` + at-bat and give it a slot name, and the analysis becomes an edit list.
3. Do not trust a house chart's metric on bunts: Statcast nulls their denominators (D-1).
4. Answer "deserved to be an All-Star" only as far as the plane can see, and print the playing time.
