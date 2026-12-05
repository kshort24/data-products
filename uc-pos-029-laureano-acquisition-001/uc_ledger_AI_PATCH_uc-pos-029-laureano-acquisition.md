# Ledger patch: UC #70 / uc-pos-029 (PENDING PASTE into `uc_ledger_AI.md`)

Paste the row into the Tail table and replace the "Next available" line. Paste the UC52–UC69 patches first; they are still pending.

| 70 | `uc-pos-029` | **Ramón Laureano acquisition read: "Lefties, yes; platoon bat, no"** (2026-12-04) | Delivered v1.0.0 · READY-CONDITIONAL (C1–C8) · harness 65/65 · DQ 28/3/0 · V1–V7 11/11 · PF-1 SCENARIO ONLY | `dp_uc70_*` + `uc-pos-029-Ramon Laureano Acquisition 20261201.md`; primary consumables `dp_uc70_laureano_acquisition_report.pdf` and `dp_uc70_laureano_acquisition_dashboard.html`; model card `out/dp_uc70_pf1_model_card.json`. Trail in `Agents for Data Products/data-products/uc-pos-029-laureano-acquisition-001/`. First pos UC with a pre-registered, gated forecast (first `machine-learning-engineer` engagement on pos) |

Pattern inheritance additions (UC70):
- pos spine K69 → **K70** (`load_subject70`, `load_career_file` for any single-batter career file; `direction_counts`; `base_state_rows`)
- New, provisional: **MF-1** middle of the field · **HV-1** high velocity · **HH-1** hits it hard · **PT-1** share vs LHP band · **RO-1** base-state exposure · **RV-1** scenario run value · **PF-1** forecast protocol (BID-filed brief, two naive baselines + pool mean, single test read, filed fallback)

Next available: **UC #71 / dp_uc71** (pps `uc-pps-043` · pos `uc-pos-030` · cat `uc-cat-003`) — as of 2026-12-04.

## Findings worth carrying
1. File the forecast's success bar and fallback in the BID. Here it turned a confident point projection into an honest range and graded the client's own method.
2. Always include "last season" and "his history, unregressed" as baselines: they lost by 16 and 7 points of RMSE to league-average.
3. Pre-select the simplest regressed model; a learned model must win an inner time split by > 2% to be chosen (M3 won tuning and overfit).
4. The forecasting function's limit is the corpus (190 hitters); the league batter-season pull is the unlock (also for the Hoskins counterfactual).
5. ENV-8: background jobs on the device VM die with the shell call; run builds in the foreground (≤ 175 s) and QA the PDF after the last figure run.
