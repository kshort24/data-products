# uc-pos-028 · The eye, not the bat: what the Phillies signed in Gleyber Torres
**UC #69 · build `dp_uc69` v1.0.0 · Phillies Offense (`pos`) · Human DPO: Kellen Short · Delivered 2026-12-04 · READY-CONDITIONAL (C1–C7) · harness 71/71 · DQ 24/0/0 · V1–V7 9/9 (+1 table)**
Acquisition read on the signing (CI-1: one year, $12M, 2026-11-30). Offense only. Graded against the client's hypothesis: *"High OBP but limited SLG. Limited chase. Does he crush lefties? Meh."*

## The answer in five lines
1. **OS-1 CONFIRMED:** Detroit (2025–26) OBP .361, #12 of 105 Phillies hitter-seasons since 2015 (89th pct); SLG .378, #86 (18th); ISO .120.
2. **LC-1 CONFIRMED:** chase 17.8%, #2 of 105; only McCutchen 2019 chased less.
3. **DS-1 SELECTIVE:** chase −7.0 pts, BB% +4.6, heart-of-the-zone swing rate unchanged (75.3% → 75.0%). The cost: borderline strikes taken, less damage on heart swings (SD-1).
4. **CR-1 CRUSHES** (the "meh" does not hold): career xwOBA vs LHP .370, 83rd pct of 93 Phillies RHB-seasons; Detroit .394 (90th), .402 OBP.
5. **Watch the bat:** 2026 bat speed 66.7 mph, −1.6 on 2024 (BS-1 CHANGED); EV90 100.3. Nothing is forecast; no medical inference.

## Start here
| If you want | Open |
|---|---|
| the story on paper | `dp_uc69_torres_acquisition_report.pdf` (10 pages) |
| the story, interactive | `dp_uc69_torres_acquisition_dashboard.html` (season + region inspectors) |
| what the organization decided and why | `00_dpo_orchestration_record.md` |
| your hypothesis graded, your code reviewed | report §7–§8 · `06` FAQ |
| the bid, and how it went | `BID_2026-12-04_uc-pos-028-torres-acquisition.md` → `07` §5 |
| the receipts | MLB `out/dp_uc69_*` (58); key copies in `data/`, figures in `figures/` |

## Package contents
```
00_dpo_orchestration_record.md   framing, gates, capability table, arguments, escalations, conditions
01_strategy_intake.md            ID reservation, gaps, source profile, carry-ins, glossary
02_engineering_design.md         data model, joins, EDA, metadata map, dashboard spec
03_governance.md                 Rule-1 search, lineage, OS-1/LC-1/DS-1/SD-1/CR-1/BS-1 specs + results, defects, privacy, version
04_engineering_build.md          manifest, environment (ENV-3/5/6/7), run order, assertions, receipts
05_quality_certification.md      DQ 24/0/0, harness 71/71, visual audit + headless test, catches, certification
06_consumer_success.md           forms, reading paths, personas, SD-1 snippet, FAQ, catalog entry
07_platform_marketing.md         version, privacy, tripwires, cost, bid vs actual, corrections, marketing line
BID_2026-12-04_uc-pos-028-torres-acquisition.md
intake/client_prompt_2026-12-04.md
uc-pos-028-Gleyber Torres Acquisition 20261130.md           contract (copy; original at MLB root)
uc_ledger_AI_PATCH_uc-pos-028-torres-acquisition.md         PENDING PASTE (copy at MLB root)
dp_uc69_torres_acquisition_report.md / .pdf · dp_uc69_torres_acquisition_dashboard.html
data/ (key receipts) · figures/ (F1–F10 PNG)
```
Code lives in the MLB data plane root: `dp_uc69_kernel.py`, `_torres_acquisition.py`, `_hp.py`, `_build_figs.py`, `_narrative.py`, `_build_report.py`,
`_build_pdf.py`, `_build_dashboard.py`, `_verification.py`, `_pins.json`. EDA at MLB `eda/dp_uc69/`.

## Re-run
```
cd /tmp && export HOME=/tmp/kh69 TMPDIR=/tmp/kh69/tmp     # ENV-5/6/7 on the VM; on the laptop just cd to the MLB root
for s in torres_acquisition hp build_figs build_report build_pdf build_dashboard verification build_report build_pdf build_dashboard; do python "<MLB>/dp_uc69_$s.py" || break; done
```

## Open items for the DPO
Ratify OS-1 / LC-1 / DS-1 / SD-1 / CR-1 / BS-1 · E-2 legacy `nresults` (TP-1, REC-2) in the client notebook · E-3 ENV-6 / ENV-7 into MLB `CLAUDE.md` · ledger paste UC52–UC69.
