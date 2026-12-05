# 05 · Quality & Certification: `uc-pos-029` (UC #70)

## 1 · DQ scorecard (`data-quality-engineer`): **28 PASS / 3 WARN / 0 FAIL**
| Rule | Status | Detail |
|---|---|---|
| LIN-1 | PASS | 34 files pinned (K69 and its K68 / K59 chains) |
| EN-1 · EN-2 · EN-3 | PASS | batter 657656 only; no PITCH_KEY duplicates; client frame = subject file (12,454 rows) |
| GT-1 · TP-1 · AN-1 | PASS | regular season only (179 postseason pitches ledgered); 2 truncated_pa rows non-terminal; last game 2026-05-30 |
| POOL-0 · POOL-1 · POOL-3 | PASS | never a Phillie; 104 hitter-seasons ≥ 250 PA; CR-1 pool 93 (gap pool 58) |
| REC-1 · REC-2 · REC-3 | PASS | 2026 .203/.286/.374 = CI-2; 2025 OPS .8547 vs .855; 2025 HR 24 |
| CM-1 · DEF-1 | PASS | cumulative endpoints = season panel; one definition for pool and subject |
| CDE-1..6 | PASS | hit coordinates 99.8% of BIP; EV 99.3%; pitch type 99.6%; velocity on every fastball; base states sane; bat-tracking coverage reported |
| ML-1 · ML-2 · ML-3 · ML-4 · ML-5 · ML-6 | PASS | subject excluded; lags < t; test read once; corpus de-duped; coverage 73.8%; overfit +16.9% (< 25%) |
| PF-2 | PASS | projection identity at the scenario share |
| **PT-1** | **WARN** | band built on 2015–23 covered 3 of 6 seasons in 2024–26 (bar 70–90%) |
| **PF-1** | **WARN** | gate outcome: SCENARIO ONLY (selected M3 did not beat B2 on test) — the filed fallback applied |
| **ML-7** | **WARN** | k_o and k_g finished at the top of their grids; not widened after the test read |

## 2 · Independent harness (`dp_uc70_verification.py`): **65 / 65**
Definition-first, no build kernel imported for computation. Families: **A** lineage (4) · **B** frame + all nine season lines re-derived from the parquet
(14) · **C** pools re-built from `data/phillies/` with its own Phillies-batting rule: 104 hitter-seasons, PT-1 band, RO-1 medians, CR-1 pool n and median (4) ·
**D** story numbers: career xwOBA by hand, the DR-1 wedge re-implemented (21.1%), velocity, RISP share, share vs LHP, EV90, 2026 line (9) · **E** verdicts
re-derived (5) · **F** forecast re-scored from saved predictions: 7 test RMSEs, selection rule, split integrity, subject exclusion, coverage, gate
status, slider arithmetic, RV-1 range, model-card status (15) · **G** published strings in report and dashboard (11) · **H** no medical inference, CI-2
beside every "hip", 350 PA labelled as input (3). First run 64/65: H-1 (regex false positive) fixed in the harness, not the product.

## 3 · Visual audit (V1–V7, `phillies_dp.recap_viz.audit`): **11 / 11 charts PASS**, F1 table N-A
Render QA: two contact-sheet rounds of the 12 PNGs (round 1: D-4, eight layout fixes), one PDF contact sheet of all 11 pages (caught D-5 stale
figures), a second PDF sheet after the foreground re-run (clean). Dashboard: script block passes `node --check`; plotly from the pinned CDN; 401 KB.

## 4 · Catches that changed the product
1. **The gate itself.** The filed bar turned a confident-looking .338 / .317 point projection into a range, and gave the client a verdict on his own method (B1 lost).
2. **CR-1 leg B** turned "hits lefties well" from a platoon claim into "hits, period" (vs RHP 66th pct as well).
3. **CR-2 / IX-1**: the scratch's share scatter included spring-training and exhibition PA.
4. **MF-1 damage split**: the middle of the field is where his best contact goes, which the scratch's spray chart could not show.

## 5 · `certification-agent`: **READY-CONDITIONAL (C1–C8)**
Lineage ✓ · DQ ✓ (WARNs disclosed) · glossary (provisional) ✓ · model sign-off: PF-1 published only under its fallback ✓ · acceptance criteria (`00` §4) ✓ ·
privacy CLEAR internal ✓. Conditions in `00` §8.
