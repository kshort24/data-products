# uc-pos-027 · Two Varshos, one year: what the Phillies signed
**UC #68 · build `dp_uc68` v1.1.0 (2026-12-03: client markups on F2/F5/F9, `07` §6b) · Phillies Offense (`pos`) · Human DPO: Kellen Short · Delivered 2026-12-01 · READY-CONDITIONAL (C1–C7) · harness 63/63 · DQ 20/0/0 · V1–V7 9/9 (+1 table)**
Acquisition read on the day of the signing (CI-1: one year, $12M). Offense only; defense out of scope by agreement.

## The answer in five lines
1. **2025 was real contact on a harder swing:** barrel 15.9% (#6) and SLG .548 (#3) of 105 Phillies hitter-seasons since 2015 (≥250 PA); swing +5.1 pts, bat speed 73.5 mph; FS-1 STRONG.
2. **2026 was a different hitter:** zone 46.2% (pitchers stopped throwing strikes), chase 36.5% (+7.9 pts, z 5.0), barrels back to a Phillies-median 6.9%, SLG .355 (#92). ST-1 MIXED.
3. **The on-base floor never moved:** OBP .281–.318 every season; WR-1 wRC+ 122 (2025) / 76 (2026) / 95 career (FanGraphs carry-in 78 / 95).
4. **PL-1 PLATOON RISK:** career xwOBA vs LHP .264, 30th percentile of 43 Phillies LHB-seasons; his .252 vs lefties is singles (4.2% barrels).
5. **The bet:** the 2025 swing comes back. Watch fast-swing rate and zone rate in April. Nothing is forecast.

## Start here
| If you want | Open |
|---|---|
| the story on paper | `dp_uc68_varsho_acquisition_report.pdf` (11 pages) |
| the story, interactive | `dp_uc68_varsho_acquisition_dashboard.html` |
| what the organization decided and why | `00_dpo_orchestration_record.md` |
| your notebook graded, your code reviewed | report §8–§9 · `06` FAQ |
| the bid, and how it went | `BID_2026-11-30_uc-pos-027-varsho-acquisition.md` → `07` §5 |
| the receipts | MLB `out/dp_uc68_*` (52); key copies in `data/`, figures in `figures/` |

## Package contents
```
00_dpo_orchestration_record.md   framing, gates, capability table, arguments, escalations, conditions
01_strategy_intake.md            ID reservation, gaps, source profile, carry-ins, glossary
02_engineering_design.md         data model, joins, EDA, metadata map, dashboard spec
03_governance.md                 Rule-1 search, lineage, AS-1/FS-1/ST-1/PL-1/SH-1/WR-1 specs, defects, privacy
04_engineering_build.md          manifest, environment (ENV-3/ENV-4), run order, assertions, receipts
05_quality_certification.md      DQ 20/0/0, harness 63/63, visual audit, catches, certification
06_consumer_success.md           forms, reading paths, personas, AS-1 snippet, FAQ, catalog entry
07_platform_marketing.md         version, privacy, tripwires, cost, bid vs actual, corrections, marketing line
BID_2026-11-30_uc-pos-027-varsho-acquisition.md
intake/client_prompt_2026-11-30.md · intake/client_notebook_2026-11-30.md · intake/client_markup_2026-12-03_*.jpg (v1.1.0)
uc-pos-027-Daulton Varsho Acquisition 20261130.md          contract (copy; original at MLB root)
uc_ledger_AI_PATCH_uc-pos-027-varsho-acquisition.md         PENDING PASTE (copy at MLB root)
dp_uc68_varsho_acquisition_report.md / .pdf · dp_uc68_varsho_acquisition_dashboard.html
data/ (key receipts) · figures/ (F1–F10 PNG)
```
Code lives in the MLB data plane root: `dp_uc68_kernel.py`, `_varsho_acquisition.py`, `_hp.py`, `_build_figs.py`, `_narrative.py`, `_build_report.py`,
`_build_pdf.py`, `_build_dashboard.py`, `_verification.py`, `_pins.json`. EDA at MLB `eda/dp_uc68/`.

## Re-run
```
cd "C:\Users\Kellen\OneDrive\Documents\Python Scripts\MLB"
python dp_uc68_varsho_acquisition.py && python dp_uc68_hp.py && python dp_uc68_build_figs.py && python dp_uc68_build_report.py && python dp_uc68_build_pdf.py && python dp_uc68_build_dashboard.py && python dp_uc68_verification.py && python dp_uc68_build_report.py && python dp_uc68_build_pdf.py && python dp_uc68_build_dashboard.py
```

## Open items for the DPO
Ratify AS-1 / FS-1 / ST-1 / PL-1 / SH-1 / WR-1 · E-2 the client's unreproducible 2025 numbers · E-3 point legacy `nresults` at WB-2 · E-4 ENV-3/ENV-4 into MLB `CLAUDE.md` · ledger paste UC52–UC68.
