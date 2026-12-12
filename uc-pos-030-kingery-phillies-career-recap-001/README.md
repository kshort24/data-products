# uc-pos-030 · An Ode to Scott Kingery
**UC #72 · build `dp_uc72` v1.0.0 · Phillies Offense (`pos`) · Human DPO: Kellen Short · Delivered 2026-12-12 · READY-CONDITIONAL (C1–C7) · harness 57/57 · DQ 14/0/0 · V1–V7 8/8**
A Phillies career recap (2018–21) and the 2026 epilogue, with the client's six memories graded against bars filed first, and a moments ledger that turns the analysis
into a play list for his "Ode to Scott Kingery" video.

## The answer in six lines
1. **One good season inside four:** 2019 .329 wOBA, 19 HR (71st of 220 Phillies hitter-seasons since 2015); career .284 on 1,125 PA.
2. **Fried: CONFIRMED.** 6-for-15, 2 HR (one inside the park), wOBA .493, #3 of 15 Phillies; his longest and hardest Phillies homer (437 ft, 111.4 mph) came off Fried.
3. **First half 2019: awesome CONFIRMED, All-Star PARTLY (Phillies frame).** .369 wOBA on 218 PA, 10th of 106 Phillies first halves; out-hit Realmuto on results, tied him on xwOBA.
4. **Silly assists: CONFIRMED.** 3 OF assists, 2 of them caught liners with the runner doubled off. **Bunts: CONFIRMED.** 2018: 5 bunts in play, 5 hits.
5. **Reds series: PARTLY.** HR 4/9, grand slam 4/10, assist at home 4/11 (and a 12th-inning walk-off sac fly), but .335 through the series, under the .350 "hot" bar.
6. **2026: CONFIRMED.** All 4 of his 2026 PA came against the Phillies; the hit was a single off José Alvarado.

## Start here
| If you want | Open |
|---|---|
| the story on paper | `dp_uc72_kingery_ode_report.pdf` (9 pages) |
| prose, charts and your clips in one page | MLB root `dp_uc72_kingery_ode_dashboard.html` (+ clips in `dp_uc72_clips/`) |
| the play list for the edit | `data/dp_uc72_ml1_moments_ledger.csv` · `data/dp_uc72_clip_slots.md` |
| what the organization decided and why | `00_dpo_orchestration_record.md` |
| your claims graded | report §9 · `03` §2 |
| the bid, and how it went | `BID_2026-12-11_uc-pos-030-kingery-phillies-career-recap.md` → `07` §5 |
| the receipts | MLB `out/dp_uc72_*`; key copies in `data/`, figures in `figures/` |

## Package contents
```
00_dpo_orchestration_record.md   framing, gates (G1-G13), capability table, arguments, escalations E-1..E-8, conditions C1-C7
01_strategy_intake.md            ID reservation, gap report, source profile, glossary, carry-ins
02_engineering_design.md         model, joins, EDA, metadata map, dashboard + clip-layer spec
03_governance.md                 Rule-1 search, lineage, specs + results, defects D-1..D-4 + IB-1, privacy, version
04_engineering_build.md          manifest, environment, run order, assertions, receipts
05_quality_certification.md      DQ 14/0/0, harness 57/57 (families A-K), visual audit, catches, certification
06_consumer_success.md           forms, reading paths, the editor's workflow, personas, snippet, FAQ, catalog entry
07_platform_marketing.md         version, privacy, tripwires, cost, bid vs actual, corrections, marketing line
BID_2026-12-11_uc-pos-030-kingery-phillies-career-recap.md
intake/client_prompt_2026-12-11.md   (verbatim prompt)
uc-pos-030-Scott Kingery Phillies Career Recap 20261211.md   contract (copy; original at MLB root)
uc_ledger_AI_PATCH_uc-pos-030-kingery-phillies-career-recap.md   PENDING PASTE (copy at MLB root)
dp_uc72_kingery_ode_report.md / .pdf · dp_uc72_kingery_ode_dashboard.html (copy; clips resolve beside the MLB-root original)
data/ (key receipts) · figures/ (F1-F8 PNG)
```
Code lives in the MLB data plane root: `dp_uc72_kernel.py`, `_kingery_recap.py`, `_build_figs.py`, `_narrative.py`, `_build_report.py`, `_build_pdf.py`, `_build_dashboard.py`,
`_verification.py`, `_pins.json`. EDA at MLB `eda/dp_uc72/`. The report `.md` in this folder points at `figures/`; the MLB copy points at `out/`.

## Re-run
```
cd /tmp && export HOME=/tmp/kh72 TMPDIR=/tmp/kh72/tmp     # ENV-5/6/7 on the VM; on the laptop just cd to the MLB root. ENV-8: foreground only.
for s in kingery_recap build_figs build_report build_pdf build_dashboard verification; do python "<MLB>/dp_uc72_$s.py" || break; done
```

## Open items for the DPO
Ratify the eight objects (E-1) · D-1 fix as a breaking house change (E-2) · IB-1 note (E-3) · AS-0 into `eras.json` (E-4) · ENV-5 (E-5) · ledger paste UC52–UC72 (E-6) · drop the cuts into `dp_uc72_clips/`.
