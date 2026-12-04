# 04 · Engineering Build

## 1 · Manifest (MLB data plane root; code lives in the data plane per the RFP)
| File | Role | Lines |
|---|---|---|
| `dp_uc68_kernel.py` | governed kernel: Section A names from K67/K51/K57, Section B loaders, Section C rules (AS-1 … WR-1) | 304 |
| `dp_uc68_pins.json` | four sha256 pins, frozen 23:55:57 ET | – |
| `dp_uc68_varsho_acquisition.py` | T1 build → receipts, headlines, DQ scorecard | 327 |
| `dp_uc68_hp.py` | grades HP-01..HP-15 from receipts only | 153 |
| `dp_uc68_build_figs.py` | F1–F10 (JSON + PNG), V1–V7 audit | 316 |
| `dp_uc68_narrative.py` | the one narrative module (report + dashboard) | 147 |
| `dp_uc68_build_report.py` / `dp_uc68_build_pdf.py` | reader report md → PDF (11 pp) | 178 / 42 |
| `dp_uc68_build_dashboard.py` | dashboard (house shell from dp_uc62/67) | 183 |
| `dp_uc68_verification.py` | independent harness, families A–G | 191 |
Total 1,841 lines across 9 scripts. sha256 (first 12): kernel `fe71c28e628a`. Deliverables: `dp_uc68_varsho_acquisition_report.md/.pdf`,
`dp_uc68_varsho_acquisition_dashboard.html`; contract `uc-pos-027-Daulton Varsho Acquisition 20261130.md`; ledger patch.

## 2 · Environment
Laptop VM via the device bridge, Python 3.10.12. `requirements-render.txt` installed at T0 with `pip --target /tmp/pylib` and `TMPDIR=/tmp`:
plotly 6.0.1 · pandas 2.2.3 · numpy 2.2.5 · kaleido 0.2.1 · weasyprint 70.0 (pins honoured). **ENV-3 (5th recurrence):** `/sessions` 100% full, so
pip cannot use `$HOME`. **ENV-4 (new):** kaleido's Chromium aborts with `HOME` on that volume; every figure/PDF step runs with `HOME=/tmp/khome`.

## 3 · Run order
```
cd "C:\Users\Kellen\OneDrive\Documents\Python Scripts\MLB"
python dp_uc68_varsho_acquisition.py && python dp_uc68_hp.py && python dp_uc68_build_figs.py && python dp_uc68_build_report.py && python dp_uc68_build_pdf.py && python dp_uc68_build_dashboard.py && python dp_uc68_verification.py && python dp_uc68_build_report.py && python dp_uc68_build_pdf.py && python dp_uc68_build_dashboard.py
```
(The second report/PDF/dashboard pass stamps the harness result. On the cloud VM prefix figure/PDF steps with `HOME=/tmp/khome PYTHONPATH=/tmp/pylib`.)
Full clean re-run completed twice in this session (00:08 and after the TP-1 DQ fix); outputs identical apart from the DQ detail text.

**ENV-5 (v1.1.0):** run from a working directory outside the OneDrive mount (`cd /tmp`, absolute script paths); the inherited K52 path probe raises `PermissionError` on a relative Windows path inside it.

## 4 · Build-time assertions
Lineage (4 pins + K67 chain) · entity lock (one id) · EN-2 no PITCH_KEY duplicates · anchor · AS-1 OBP numerator/denominator reproduce WB-2 OBP ·
pa_ledger carries terminal-pitch columns · PA-L1 LHB convention (pulled grounders +x) · CM-1 cumulative endpoints · every chart passes V1–V7 before
it is written · PDF section guard (no heading lost in rendering) and page cap 16 · dashboard: plotly from the pinned CDN, never inlined.

## 5 · Receipts (`out/dp_uc68_*`, 52 files)
Tables: season_panel · team_2026 · cumulative_by_pa · pool_hitter_seasons_250 · pool_top_slg · pool_top_barrel · kp1_ranks · approach_by_era ·
approach_by_year · as1_calls · bat_tracking · client_cells_by_year · client_approach_2025_vs_other · platoon_by_year · platoon_by_era · platoon_career ·
pa_share_vs_lhp_by_year · pl1_pool_lhb_by_hand · lineup_2026_side · hand_group_2025_2026 · hand_2025_2026 · vs1_fastball_velo · bl1_pitch_type_census ·
spray · postseason_ledger · hp_grades · dq_scorecard · verification · visual_audit. JSON: headlines · figure_specs · field_outline. Figures: F1–F10 JSON + PNG.
Key copies in this folder's `data/` and `figures/`.

## 6 · Reuse
Carried without edits: K67 chain, K51 IX-1, K57 VS-1, K40 BT-1, K61 CM-2, dp_uc62/67 dashboard CSS and shell, dp_uc67 PDF builder (RQ-2 guard).
Reusable for the next acquisition read: `load_subject` (any opponents-only hitter), `as1` + `APPROACH` registry, `pl1` (any LHB; swap `stand`), `wr1`.
