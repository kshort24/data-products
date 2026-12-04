# 04 · Engineering Build

## 1 · Manifest (MLB data plane root; code lives in the data plane per the RFP)
| File | Lines | Role |
|---|---|---|
| `dp_uc69_kernel.py` | 238 | Section A imports (K68, K59), Section B generalizations, Section C new rules |
| `dp_uc69_torres_acquisition.py` | 353 | T1 build: every receipt, headlines, DQ scorecard |
| `dp_uc69_hp.py` | 96 | HP-01..HP-04 grades, HP-05 reconciliation, CR rows |
| `dp_uc69_build_figs.py` | 334 | F1–F10, V1–V7 audit, PNG + JSON |
| `dp_uc69_narrative.py` | 164 | the one narrative module (report and dashboard both import it) |
| `dp_uc69_build_report.py` | 147 | reader report (markdown) |
| `dp_uc69_build_pdf.py` | 42 | markdown → HTML → PDF (weasyprint), carried from UC68 |
| `dp_uc69_build_dashboard.py` | 208 | interactive page (UC68 shell, region inspector) |
| `dp_uc69_verification.py` | 222 | independent harness, families A–G |
| `dp_uc69_pins.json` | — | frozen 00:56:23 ET |
| **Total** | **1,804** | 9 scripts |
Deliverables at the MLB root: `dp_uc69_torres_acquisition_report.md` / `.pdf` (10 pp), `dp_uc69_torres_acquisition_dashboard.html` (288 KB),
`uc-pos-028-Gleyber Torres Acquisition 20261130.md` (contract), `uc_ledger_AI_PATCH_uc-pos-028-torres-acquisition.md`. Copies here.

## 2 · Environment
plotly 6.0.1 · pandas 2.2.3 · pyarrow 24.0.0 · numpy 2.2.5 · kaleido 0.2.1 · weasyprint 70.0 (pins honoured, `requirements-render.txt` at T0).
- **ENV-3 (6th recurrence):** `/sessions` full; pip with `TMPDIR` off it.
- **ENV-5:** run from `/tmp`, absolute script paths.
- **ENV-6 (new):** `/tmp/khome` (UC68's ENV-4 home) exists but is owned by another uid; pip fails with `Permission denied`. Use a fresh session-owned
  home: `HOME=/tmp/kh69`.
- **ENV-7 (new):** kaleido's Chromium aborts with `OnNoMemory` in `FieldTrialList` (shared memory) and "Less than 64MB of free space in temporary
  directory" unless `TMPDIR` points at a session-owned directory. `TMPDIR=/tmp/kh69/tmp` fixes it; `--single-process` also worked; neither needs a code change.
- After the install the VM root disk sits at 94%; nothing else written outside the mounts.

## 3 · Run order
```
cd /tmp   # ENV-5
export HOME=/tmp/kh69 TMPDIR=/tmp/kh69/tmp   # ENV-6, ENV-7
M="C:\Users\Kellen\OneDrive\Documents\Python Scripts\MLB"   # on the laptop; on the VM, the mounted path
for s in torres_acquisition hp build_figs build_report build_pdf build_dashboard verification build_report build_pdf build_dashboard; do
  python "$M/dp_uc69_$s.py" || break
done
```
Clean end-to-end run (receipt timing): build 22 s · hp 2 s · figures 6 s · report 2 s · PDF 3 s · dashboard 2 s · harness 3 s · re-render 7 s. A dev wrapper
that cached the two loaders was used while iterating (scratch only, `/tmp/w69/dev.py`); the governed receipts come from the plain chain above.

## 4 · Build-time assertions
Entity lock (one batter id), anchor, no PITCH_KEY fan-out (kernel); AS-1 OBP numerator/denominator reproduce WB-2 OBP (K68); DEF-1 subject vs pool
definitions; CM-1 cumulative endpoints = season panel (9 seasons); V1–V7 per chart (fails abort the build); PDF section guard (every `##` heading renders)
and page cap 16; dashboard asserts plotly loads from the pinned CDN and is never inlined.
Fixed during T1 before any receipt shipped: D-4 merge collision, D-5 `r.median`, D-6 TP-1 game types (`03` §4).

## 5 · Receipts (`out/dp_uc69_*`, 58 files, 4.4 MB)
Season / era / Detroit panels, cumulative by PA, pool hitter-seasons, KP-1 ranks, approach by era / year / Detroit, AS-1 calls, SD-1 regions, platoon by
year / era / Detroit / career, CR-1 pool, PA share vs LHP, lineup side 2026, bat tracking, pool bat speed, contact by year, VS-1, pitch-type census, postseason
ledger, client cells 1–3, client reconciliation, code review, HP grades, DQ scorecard, verification, visual audit, figure specs, headlines, F1–F10 PNG + JSON.
Key copies in `data/` (26), figures in `figures/` (10).

## 6 · Reuse
Carried, not rewritten: K68 kernel (by import), UC68 figure helpers (`base`, `ship`), UC68 narrative / report / PDF / dashboard shells, UC68 harness
structure (families A–G, `line()`), dp_uc62 dashboard CSS (verbatim, read from source). New code is the six rules, the region inspector and the content.
