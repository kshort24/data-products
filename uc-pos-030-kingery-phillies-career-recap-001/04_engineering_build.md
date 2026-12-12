# 04 · Engineering Build: `uc-pos-030` (UC #72)

## 1 · Manifest (MLB data plane root)
| File | Lines | Role |
|---|---|---|
| `dp_uc72_kernel.py` | 240 | pins (K67 + its chain, `cumulative_metric`), Section B generalizations, FR/AS/OA/BU/PO/ML/CU helpers |
| `dp_uc72_kingery_recap.py` | 446 | T1 build: every receipt, headlines, DQ, ML-1, clip README, EDA to file |
| `dp_uc72_build_figs.py` | 262 | T2 F1–F8, V1–V7 audit |
| `dp_uc72_narrative.py` | 155 | one narrative source (report + dashboard); numbers read from receipts |
| `dp_uc72_build_report.py` | 123 | T4 reader report (markdown) |
| `dp_uc72_build_pdf.py` | 42 | markdown → PDF (weasyprint), carried from UC67; page cap 16 |
| `dp_uc72_build_dashboard.py` | 272 | T3 Ode dashboard (house shell + clip layer) |
| `dp_uc72_verification.py` | 175 | T5 independent harness |
| `dp_uc72_pins.json` | — | frozen 2026-12-11 23:45:55 ET (after the BID) |
Consumables: `dp_uc72_kingery_ode_report.md` / `.pdf` (9 pp), `dp_uc72_kingery_ode_dashboard.html`. Receipts: `out/dp_uc72_*` (54 incl. QA sheets).
Clip folder: `dp_uc72_clips/README_clip_slots.md`. EDA: `eda/dp_uc72/`. Contract: `uc-pos-030-Scott Kingery Phillies Career Recap 20261211.md`. Ledger patch at the MLB root.

## 2 · Environment
ENV-3/5/6/7/9 as in UC71, with session home `/tmp/kh72`: requirements copied to `/tmp/kh72/req.txt` then installed (pandas 2.2.3, plotly 6.0.1, kaleido 0.2.1,
weasyprint 70.0, pyarrow 24.0.0). **ENV-5 recurred (E-5):** importing the K-chain with the MLB root as cwd fails in K52's relative Windows-path probe; run from `/tmp`.
ENV-8 foreground ≤ 175 s. Render QA of the dashboard in the cloud workspace with headless Chromium on a staged copy (plotly CDN blocked there, as expected).

## 3 · Run order
```
cd /tmp && export HOME=/tmp/kh72 TMPDIR=/tmp/kh72/tmp     # on the laptop: cd to the MLB root
for s in kingery_recap build_figs build_report build_pdf build_dashboard verification; do python "<MLB>/dp_uc72_$s.py" || break; done
```
Build ≈ 25 s (house load 6.5 s); figures ≈ 20 s; report + PDF + dashboard + harness ≈ 9 s.

## 4 · In-build assertions
Lineage pins (28 files) · EN-2 key unique · ENT-2 name share · PW-1 atom rebuild per season (< 5e-4) · CU-1 endpoints (1e-9) · EN-3/EN-4 unique ids · OA-1 one row per PA × fielder ·
GW-1 one per win · ML-1 unique slots · V1–V7 on every figure · PDF section guard + page cap · dashboard: CDN pin, a slot for every moment.

## 5 · Receipts copied into this package
`data/`: headlines, DQ, verification, visual audit, HP grades, moments ledger, clip slot list, season panel, REC-1, appearances, FR-1 (pool + PA), AS-1 (pool + Realmuto),
monthly 2019, OA-1 (Kingery + context), BU-1 (seasons, attempts, 2018 Phillies), RS-1 PA, April 2018 daily, PO-1 (+ pitching cameo), GW-1 (log + pool), EP-1, HR spray,
D-1, CU-1 curve, figure specs, pins. `figures/`: F1–F8 PNG. Full set in MLB `out/dp_uc72_*`.
