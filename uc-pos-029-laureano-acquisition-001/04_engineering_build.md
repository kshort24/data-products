# 04 · Engineering Build: `uc-pos-029` (UC #70)

## 1 · Manifest (MLB data plane root)
| Script | Lines | Role |
|---|---|---|
| `dp_uc70_kernel.py` | 200 | K70: imports K69 (pinned); Section B loaders / direction counts / base states; Section C rules MF-1, HV-1, HH-1, PT-1, RV-1 |
| `dp_uc70_laureano_acquisition.py` | 421 | T1 descriptive build: season panel, CM-2, KP-1, CR-1, PT-1, RO-1, MF-1, HV-1, HH-1, BT-1, IX-1 client cells, DQ |
| `dp_uc70_forecast.py` | 462 | T1F `machine-learning-engineer`: corpus, candidates, tuning, selection, single test read, interval, bootstrap, 2027 scenario, RV-1, model artifact + card |
| `dp_uc70_hp.py` | 129 | HP-01..HP-08 grades, client reconciliation, code review |
| `dp_uc70_build_figs.py` | 378 | F1–F12, V1–V7 audit |
| `dp_uc70_narrative.py` | 185 | the one narrative module |
| `dp_uc70_build_report.py` · `_build_pdf.py` · `_build_dashboard.py` | 162 · 42 · 215 | report md → PDF (11 pp) · dashboard (401 KB, CDN plotly) |
| `dp_uc70_verification.py` | 221 | independent harness, families A–H |
| `dp_uc70_pins.json` | — | K69 kernel + pins, frozen 16:22:13 ET |

Line counts as stored on disk (`wc -l`). Receipts: **80 files** `out/dp_uc70_*` (CSV, JSON, PNG). EDA: `eda/dp_uc70/` (2 reports + QA contact sheets).

## 2 · Environment
- **ENV-3 (7th recurrence):** `/sessions` full; pip installs to a session-owned home.
- **ENV-5:** run from `/tmp` with absolute script paths.
- **ENV-6 / ENV-7:** fresh `HOME=/tmp/kh70`, `TMPDIR=/tmp/kh70/tmp` (kaleido rendered first time).
- **ENV-8 (new):** a `nohup … &` job on the device VM is stopped when the `device_bash` call returns. Builds run in the foreground with `timeout 175`.
- Packages: `requirements-render.txt` + scikit-learn 1.7.2 (ridge candidate only).

## 3 · Run order
```
cd /tmp && export HOME=/tmp/kh70 TMPDIR=/tmp/kh70/tmp            # ENV-5/6/7 on the VM; on the laptop just cd to the MLB root
for s in laureano_acquisition forecast hp build_figs build_report build_pdf build_dashboard verification build_report build_pdf build_dashboard; do
  python "<MLB>/dp_uc70_$s.py" || break; done
```
`forecast` must follow `laureano_acquisition` (it appends to the same headline registry and DQ scorecard; its own rows are replaced, so re-running it is idempotent).
Runtime on the VM: descriptive build ≈ 35 s; forecast ≈ 150 s (grid search dominates); figures ≈ 100 s; the rest < 20 s each.

## 4 · In-build assertions
Entity lock, PITCH_KEY uniqueness, anchor, TP-1 count; CM-1 (cumulative endpoints = season panel); DEF-1 (pool and subject share one definition);
ML-2 (every target's lags < t, asserted per row); spray convention (K67 `spray_frame_for`); PF-2 (hand projections at the scenario share reproduce the
level); V1–V7 per figure; PDF section guard and page cap; dashboard CDN assertion.

## 5 · Receipts copied into this package
`data/`: season panel, platoon (career, recent, by year), CR-1 pool, PT-1 seasons + roles, RO-1, direction tables, HV-1, KP-1 ranks, PF-1 scores / bootstrap /
test predictions / experiment log / model artifact / model card, headlines, DQ, verification, HP grades, code review, client reconciliation, visual audit.
`figures/`: F1–F12 PNG.
