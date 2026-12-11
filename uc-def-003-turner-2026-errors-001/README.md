# uc-def-003 · Twenty-one errors, nineteen found: Trea Turner's 2026 at shortstop
**UC #71 · build `dp_uc71` v1.0.0 · Phillies Defense (`def`) · Human DPO: Kellen Short · Delivered 2026-12-11 · READY-CONDITIONAL (C1–C7) · harness 43/43 · DQ 8/7/0 · V1–V7 8/8 · RC-1 19 of 21**
The first built product in the Defense stream. An error ledger reconciled to the official 21, the errors classified and priced, and the season placed
against his own and the Phillies' shortstop history on a frame the shift has not bent. Your November 2025 infield functions, extracted and reviewed.

## The answer in five lines
1. **19 of 21 located:** 17 in the play text, 1 only in the base state (Miami 7/27: the runner scored), 1 carry-in (New York 6/26). Missing: one ≤ 7/20, one 7/21–8/24; video list attached. Your "19" is a looser filter that adds a Bohm and a Sosa error (HP-01 PARTLY).
2. **Ordinary plays:** 9 of 10 estimated errors were routine (≥ .75 out probability); routine-ball error rate 4.7 per 100, his worst Phillies season. 7 of 19 were throws; 2 pivot throws cost 8 runs.
3. **Not his worst by rate:** 3.7 per 100 SS-credited balls (4.5 at the official 21), 6th (5th) of 13 Phillies SS seasons since 2015, level with his 2023–24. Volume (154 games) made the total.
4. **Range slipped too:** −18 outs vs neighbor expectation on 493 zone grounders, worst of his four seasons; same direction as Statcast OAA −10 (CI-1). A proxy, not OAA.
5. **July (5 errors in 14 days) is within chance (p = .34)** for a season at his rate. Shift: CONFIRMED for the old pool (LHB), irrelevant to his own post-ban seasons.

## Start here
| If you want | Open |
|---|---|
| the story on paper | `dp_uc71_turner_errors_report.pdf` (12 pages) |
| every error on the field, with the play | `dp_uc71_turner_errors_map.html` |
| the ledger to re-cut | `data/dp_uc71_error_ledger.csv` (`06` §4 for snippets) |
| the two missing errors | report §1 · `data/dp_uc71_gs1_candidates.csv` · `data/dp_uc71_sc1_candidates.csv` |
| what the organization decided and why | `00_dpo_orchestration_record.md` |
| your claims graded, your notebook reviewed | report §1, §9 · `03` §2 |
| the bid, and how it went | `BID_2026-12-11_uc-def-003-turner-2026-errors.md` → `07` §5 |
| the receipts | MLB `out/dp_uc71_*` (42); key copies in `data/`, figures in `figures/` |

## Package contents
```
00_dpo_orchestration_record.md   framing, gates (G1-G13), capability table, arguments, escalations, conditions
01_strategy_intake.md            ID reservation, gap report, source profile (EC-2), carry-ins CI-1..CI-7, glossary
02_engineering_design.md         model, joins, EDA, metadata map, map spec
03_governance.md                 Rule-1 search, lineage, specs + results, defects D-1..D-6, privacy, version
04_engineering_build.md          manifest, environment (ENV-3/5/6/7/8, ENV-9 new), run order, assertions, receipts
05_quality_certification.md      DQ 8/7/0, harness 43/43 (families A-K), visual audit, catches, certification
06_consumer_success.md           forms, reading paths, personas, query snippet, FAQ, catalog entry
07_platform_marketing.md         version, privacy, tripwires, cost, bid vs actual, corrections, marketing line
BID_2026-12-11_uc-def-003-turner-2026-errors.md
intake/client_prompt_2026-12-11.md   (verbatim prompt)
uc-def-003-Trea Turner 2026 Errors 20261211.md         contract (copy; original at MLB root)
uc_ledger_AI_PATCH_uc-def-003-turner-2026-errors.md   PENDING PASTE (copy at MLB root)
dp_uc71_turner_errors_report.md / .pdf · dp_uc71_turner_errors_map.html
data/ (key receipts) · figures/ (F1-F8 PNG)
```
Code lives in the MLB data plane root: `dp_uc71_kernel.py`, `_turner_errors.py`, `_build_figs.py`, `_narrative.py`, `_build_report.py`, `_build_pdf.py`,
`_build_map.py`, `_verification.py`, `_pins.json`. EDA at MLB `eda/dp_uc71/`. The report `.md` in this folder points at `figures/`; the MLB copy points at `out/`.

## Re-run
```
cd /tmp && export HOME=/tmp/kh71 TMPDIR=/tmp/kh71/tmp     # ENV-5/6/7 on the VM; on the laptop just cd to the MLB root. ENV-8: foreground only.
for s in turner_errors build_figs build_report build_pdf build_map verification; do python "<MLB>/dp_uc71_$s.py" || break; done
```

## Open items for the DPO
Ratify the eleven objects · E-2 video for the candidates · E-3 offer to `uc-def-002` OD-2 · E-4 expected-outs model as a future `def` UC · E-5 EC-2 into
MLB `CLAUDE.md` · ledger paste UC52–UC71.
