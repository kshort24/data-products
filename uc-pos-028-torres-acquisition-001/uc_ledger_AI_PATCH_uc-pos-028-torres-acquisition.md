# Ledger patch: UC #69 / uc-pos-028 (PENDING PASTE into `uc_ledger_AI.md`)

Paste the row into the Tail table and replace the "Next available" line. Paste the UC52–UC68 patches first; they are still pending.

| 69 | `uc-pos-028` | **Gleyber Torres acquisition read: "The eye, not the bat"** (2026-12-04) | Delivered v1.0.0 · READY-CONDITIONAL (C1–C7) · harness 71/71 · DQ 24/0/0 · V1–V7 9/9 | `dp_uc69_*` + `uc-pos-028-Gleyber Torres Acquisition 20261130.md`; primary consumables `dp_uc69_torres_acquisition_report.pdf` and `dp_uc69_torres_acquisition_dashboard.html`. Trail in `Agents for Data Products/data-products/uc-pos-028-torres-acquisition-001/`. First pos UC on K68; first use of K59 zone geometry for hitter swing decisions; first graded one-line client hypothesis |

Pattern inheritance additions (UC69):
- pos spine K68 → **K69** (`load_subject69` parameterises K68's subject loader; `approach_rates69` + widened `as1` bring K59 region rates into AS-1)
- K68 `pl1` → **CR-1** (`cr1`, right-handed mirror). Recommend one hand-parameterised platoon rule next time.
- New, provisional: **OS-1** on-base profile · **LC-1** limited chase · **DS-1** selective-or-passive · **SD-1** swing decisions by zone region · **BS-1** bat-speed trend

Next available: **UC #70 / dp_uc70** (pps `uc-pps-043` · pos `uc-pos-029` · cat `uc-cat-003`) — as of 2026-12-04.

## Findings worth carrying
1. A walk-rate jump needs a heart-of-the-zone check before it is called discipline (DS-1 L1).
2. Run value by zone region locates lost damage; it is not a decision grade (SD-1 caveat).
3. ENV-6: a previous session's `/tmp/khome` can be owned by another uid; use a fresh session-owned HOME. ENV-7: kaleido needs `TMPDIR` on a session-owned dir.
4. Split TP-1 by game type at T0 (6 regular-season rows, 1 postseason here).
5. Start a cached-loader dev wrapper at T1; three build defects each cost a full load here.
