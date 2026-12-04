# Ledger patch: UC #68 / uc-pos-027 (PENDING PASTE into `uc_ledger_AI.md`)

Paste the row into the Tail table and replace the "Next available" line. Paste the UC52–UC67 patches first; they are still pending.

| 68 | `uc-pos-027` | **Daulton Varsho acquisition read: "Two Varshos, one year"** (2026-11-30) | Delivered v1.1.0 · READY-CONDITIONAL (C1–C7) · harness 63/63 · DQ 20/0/0 · V1–V7 9/9 | `dp_uc68_*` + `uc-pos-027-Daulton Varsho Acquisition 20261130.md`; primary consumables `dp_uc68_varsho_acquisition_report.pdf` and `dp_uc68_varsho_acquisition_dashboard.html`. Trail in `Agents for Data Products/data-products/uc-pos-027-varsho-acquisition-001/`. First acquisition read on the K67 spine; first opponents-only subject loader; first pre-registered platoon-fit rule |

Pattern inheritance additions (UC68):
- pos spine K67 → **K68** (`load_subject` generalizes K61 `load_career` to an opponents-only subject, TP-1 re-applied)
- K60 `ch1` → **AS-1** (direction + Welch t for P/PA; level change in points, the house answer to "% or level change")
- New, provisional: **FS-1** swing for the fences · **ST-1** carry-over · **PL-1** platoon risk vs Phillies LHB pool · **SH-1** shielding · **WR-1** wRC+ (park-unadjusted)
- IX-1 (UC51) used for HP reproduction of a client's legacy cells (third use)

Next available: **UC #69 / dp_uc69** (pps `uc-pps-043` · pos `uc-pos-028` · cat `uc-cat-003`) — as of 2026-12-01.

## Findings worth carrying
1. Reproduce a client's quoted numbers with IX-1 before grading them: here none of .556 / 16.5% / 64 G came from the client's own code.
2. A "what changed in year X" baseline must not contain the years after X.
3. ENV-4: kaleido needs `HOME` off the full `/sessions` volume (`HOME=/tmp/khome`), in addition to ENV-3's pip `TMPDIR`.
4. The house 2024 log has no `attack_angle`; bat-tracking pools for 2024 are bat speed only.
5. Write the harness from the inherited spec, not from memory of it (H-1).
