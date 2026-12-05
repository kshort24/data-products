# uc-pos-029 · Lefties, yes; platoon bat, no: what 350 plate appearances of Ramón Laureano buy
**UC #70 · build `dp_uc70` v1.0.0 · Phillies Offense (`pos`) · Human DPO: Kellen Short · Delivered 2026-12-04 · READY-CONDITIONAL (C1–C8) · harness 65/65 · DQ 28/3/0 · V1–V7 11/11 (+1 table) · PF-1 SCENARIO ONLY**
Acquisition read on the signing (CI-1: one year, reportedly $10M, 2026-12-01, for 2027). Offense only. First `pos` product with a governed forecast
(`machine-learning-engineer`), scoped in Layer 1 as the client asked.

## The answer in five lines
1. **Lefties: PARTLY (CR-1 PARTIAL).** Career xwOBA vs LHP .348, 66th pct of 93 Phillies RHB-seasons, but his split is ordinary: vs RHP he is also 66th pct. A good bat, not a lefty specialist.
2. **125 of 350 PA vs LHP: CONFIRMED (PT-1).** Phillies righties at 250–450 PA saw lefties in 23–43% of PA (median 30%); "75% of a regular" = 119.
3. **2027, scenario only:** .338–.349 wOBA vs LHP, .317–.328 vs RHP (80% bands ±.06 / ±.05); +2 to +5 runs above average in 350 PA; ~92 PA with RISP.
4. **The forecasting function's lesson:** his unregressed history (the scratch's method) and last season both lost to league-average on the 2024–26 test; regressed models tied it; the selected model overfit. Corpus, not algorithm, is the limit (E-2).
5. **Profile:** rarely up the middle (MF-1 CONFIRMED, 77th pct), but that is his best contact; 95 mph barely dents him, 96 does (HV-1 HOLDS UP); EV mid-pool, barrels top fifth (HH-1 NOT CONFIRMED).

## Start here
| If you want | Open |
|---|---|
| the story on paper | `dp_uc70_laureano_acquisition_report.pdf` (11 pages) |
| the story, interactive, with your own PA scenario | `dp_uc70_laureano_acquisition_dashboard.html` (ch 4 slider) |
| what the organization decided and why | `00_dpo_orchestration_record.md` |
| how the forecast was scoped, gated and why it ships as a range | BID §Layer 1 → `03` §2 → `data/dp_uc70_pf1_model_card.json` |
| your claims graded, your code reviewed | report §7–§8 · `06` FAQ |
| the bid, and how it went | `BID_2026-12-04_uc-pos-029-laureano-acquisition.md` → `07` §5 |
| the receipts | MLB `out/dp_uc70_*` (80); key copies in `data/`, figures in `figures/` |

## Package contents
```
00_dpo_orchestration_record.md   framing, gates (G1-G13), capability table, arguments, escalations, conditions
01_strategy_intake.md            ID reservation, predictive-scope gap report (G-1..G-9), source profile, carry-ins, glossary
02_engineering_design.md         data model incl. forecast corpus, joins, EDA, metadata map, dashboard spec
03_governance.md                 Rule-1 search, lineage, specs + results (PF-1 detail), defects, privacy, version
04_engineering_build.md          manifest, environment (ENV-3/5/6/7/8), run order, assertions, receipts
05_quality_certification.md      DQ 28/3/0, harness 65/65 (families A-H), visual audit, catches, certification
06_consumer_success.md           forms, reading paths, personas, scenario snippet, FAQ, catalog entry
07_platform_marketing.md         version, privacy, tripwires, cost, bid vs actual, corrections, marketing line
BID_2026-12-04_uc-pos-029-laureano-acquisition.md
intake/client_prompt_2026-12-04.md  (verbatim prompt + scratch)
uc-pos-029-Ramon Laureano Acquisition 20261201.md            contract (copy; original at MLB root)
uc_ledger_AI_PATCH_uc-pos-029-laureano-acquisition.md        PENDING PASTE (copy at MLB root)
dp_uc70_laureano_acquisition_report.md / .pdf · dp_uc70_laureano_acquisition_dashboard.html
data/ (key receipts incl. PF-1 model + card) · figures/ (F1-F12 PNG)
```
Code lives in the MLB data plane root: `dp_uc70_kernel.py`, `_laureano_acquisition.py`, `_forecast.py`, `_hp.py`, `_build_figs.py`, `_narrative.py`,
`_build_report.py`, `_build_pdf.py`, `_build_dashboard.py`, `_verification.py`, `_pins.json`. EDA at MLB `eda/dp_uc70/`.

## Re-run
```
cd /tmp && export HOME=/tmp/kh70 TMPDIR=/tmp/kh70/tmp     # ENV-5/6/7 on the VM; on the laptop just cd to the MLB root. ENV-8: foreground only.
for s in laureano_acquisition forecast hp build_figs build_report build_pdf build_dashboard verification build_report build_pdf build_dashboard; do python "<MLB>/dp_uc70_$s.py" || break; done
```

## Open items for the DPO
Ratify the seven new objects · E-2 the forecasting function (league pull, PF-2 re-registration) · E-3 ENV-8 into MLB `CLAUDE.md` · E-4 `game_type` filter in
the notebook · ledger paste UC52–UC70.
