# 04 · Engineering Build: `uc-def-003` (UC #71)

## 1 · Manifest (MLB data plane root)
| File | Lines | Role |
|---|---|---|
| `dp_uc71_kernel.py` | 254 | pins (K67, K51, notebook), IX-1 extraction, EC-1, GS-1, XO helpers, CL-1, RV-1 |
| `dp_uc71_turner_errors.py` | 325 | T1 build: every receipt, headlines, EDA to file |
| `dp_uc71_build_figs.py` | 214 | T2 F1–F8, V1–V7 audit |
| `dp_uc71_narrative.py` | 46 | one narrative source (report + map) |
| `dp_uc71_build_report.py` | 269 | T4 reader report (markdown) |
| `dp_uc71_build_pdf.py` | 42 | markdown → PDF (weasyprint), carried from UC70; page cap 16 |
| `dp_uc71_build_map.py` | 55 | T3 interactive map |
| `dp_uc71_verification.py` | 176 | T5 harness + DQ scorecard |
| `dp_uc71_pins.json` | — | frozen 2026-12-11 13:47:10 ET (after the BID) |
Consumables: `dp_uc71_turner_errors_report.md` / `.pdf` (12 pp), `dp_uc71_turner_errors_map.html`. Receipts: 42 files `out/dp_uc71_*`. EDA: `eda/dp_uc71/`.
Contract: `uc-def-003-Trea Turner 2026 Errors 20261211.md` (MLB root; copy here). Ledger patch: `uc_ledger_AI_PATCH_uc-def-003-turner-2026-errors.md`.

## 2 · Environment
- **ENV-3:** `/sessions` space; pip to a session-owned home. **ENV-5:** run from `/tmp` with absolute paths. **ENV-6/7:** `HOME=/tmp/kh71`,
  `TMPDIR=/tmp/kh71/tmp`. **ENV-8:** foreground, `timeout 175`. `requirements-render.txt` installed at T0 (pandas 2.2.3, plotly 6.0.1, kaleido 0.2.1,
  weasyprint 70.0, pyarrow 24.0.0).
- **ENV-9 (new, minor):** `pip install -r` cannot read the requirements file through the mount after `HOME` is redirected (permission denied on the
  session path); copy it to `/tmp/kh71/req.txt` first, or resolve the mount path before exporting `HOME`.

## 3 · Run order
```
cd /tmp && export HOME=/tmp/kh71 TMPDIR=/tmp/kh71/tmp     # on the laptop: cd to the MLB root
for s in turner_errors build_figs build_report build_pdf build_map verification; do python "<MLB>/dp_uc71_$s.py" || break; done
```
Build ≈ 26 s (house log load + XO-1 search ≈ 2,600 balls); figures ≈ 20 s; PDF ≈ 10 s; harness ≈ 40 s.

## 4 · In-build assertions
Lineage pins (K67's own 27-file chain included) · IX-2 out-list literal in cell 109 · EN-2 key unique · anchor · PA-L1 convention · EC-1 subject
name cross-check 17/17 · Miami flagged by GS-1 · V1–V7 on every figure · PDF section guard + page cap · figure files exist before PDF.

## 5 · Receipts copied into this package
`data/`: ledger, reconciliation (+ unaccounted), HP-01 filters, GS-1 big / candidates / New York footprint, SC-1 candidates, ER-1 pool (+ Standard-only,
all seasons), XO by season, SH-1, CL-1 (month, simulation), verification, DQ scorecard, visual audit, headlines, figure specs, pins.
`figures/`: F1–F8 PNG. Full set (42) in MLB `out/dp_uc71_*`.
