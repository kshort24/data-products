# Ledger patch: UC #71 / uc-def-003 (PENDING PASTE into `uc_ledger_AI.md`)

Paste the row into the Tail table and replace the "Next available" line. Paste the UC52–UC70 patches first; they are still pending.

| 71 | `uc-def-003` | **Trea Turner 2026 errors: "Twenty-one errors, nineteen found"** (2026-12-11) | Delivered v1.0.0 · READY-CONDITIONAL (C1–C7) · harness 43/43 · DQ 8/7/0 · V1–V7 8/8 · RC-1 19 of 21 | `dp_uc71_*` + `uc-def-003-Trea Turner 2026 Errors 20261211.md`; primary consumables `dp_uc71_turner_errors_report.pdf` and `dp_uc71_turner_errors_map.html`; ledger `out/dp_uc71_error_ledger.csv`. Trail in `Agents for Data Products/data-products/uc-def-003-turner-2026-errors-001/`. First built `def` product |

Pattern inheritance additions (UC71):
- def spine **K71** (`dp_uc71_kernel`: imports K67 loader/geometry, K51 extractor; IX-1 from `November 2025.ipynb`: `find_similar_hits`, `defensive_metrics`)
- New, provisional: **EC-1** error attribution (terminal-row rule) · **GS-1** base-state detector · **RC-1** reconciliation · **SC-1** scoring-change candidates · **ET-1** taxonomy · **ER-1** error rate · **XO-1** neighbor expected outs (not OAA) · **XO-2** zone conversion · **SH-1** shift bend · **CL-1** cluster test · **RV-1** runs after
- Data note **EC-2**: house `des` is on every pitch 2015–25 and on the last pitch only in 2026; read the terminal row for any `des` count.

Next available: **UC #72 / dp_uc72** (pps `uc-pps-043` · pos `uc-pos-030` · cat `uc-cat-003` · def `uc-def-004`) — as of 2026-12-11.

## Findings worth carrying
1. Reconcile a count before analyzing it: the client's string found 17, a looser one 19, and two of those were other fielders' errors.
2. Read the base state, not just the text: the Miami error has no words in the data; GS-1 finds it and lists the plays like it.
3. Rate before total: 21 errors was the most in MLB, but per ball fielded his 2023 and 2024 were as bad.
4. A neighbor proxy that only sees balls the fielder reached is positive by construction; add the balls he did not reach (XO-2).
5. Audit the shift before comparing eras; here it changed the frame, not the answer.
