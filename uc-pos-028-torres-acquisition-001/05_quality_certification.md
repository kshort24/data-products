# 05 · Quality & Certification

## 1 · DQ scorecard (`out/dp_uc69_dq_scorecard.csv`): **24 PASS / 0 WARN / 0 FAIL**
| Family | Rules | Note |
|---|---|---|
| Lineage | LIN-1 | 32 files pinned |
| Entity / frame | EN-1, EN-2, EN-3, GT-1, TP-1, AN-1 | client frame = subject file (20,260 rows) |
| Carry-in reconciliation | REC-1 (420 PA, .727 OPS exact), REC-2 (BB% 13.6 vs 13.5), REC-3 (chase 18.9 vs 18.9), REC-4 (2018–24 BB% 9.1 vs 9.1) | REC-2..4 are WARN-class bands; all inside |
| Definitions | CM-1, DEF-1 | cumulative endpoints; subject and pool on one definition |
| CDE completeness | CDE-1..CDE-7 | geometry 99.64% located; run value 99.70%; pool geometry 99.87% |
| Pools | POOL-1, POOL-2, POOL-3, SD-1 | 104 seasons, subject excluded, CR-1 n = 93 / 58 |

## 2 · Independent harness (`dp_uc69_verification.py` → `out/dp_uc69_verification.csv`): **71 / 71 PASS**
Written from the BID and §2 specs, importing no build kernel. Re-reads `gleyber.parquet` and the twelve `phils_*.parquet` files; re-implements PA / AB /
OBP / SLG / wOBA / xwOBA / chase, the zone geometry (from the K8 register constants, not the code), both pools and every rule.
| Family | Checks | What it proves |
|---|---|---|
| A lineage | 5 | pins match; kernel imports by module |
| B frame | 23 | id lock, TP-1 population (7 / 6), nine season lines and xwOBA, CI-2's 420 PA / .727 |
| C context | 8 | pool n = 104; Detroit OBP / SLG / chase rank and percentile; CR-1 pool n, median, career xwOBA vs LHP, verdict |
| D story | 4 | located share, heart swing counts, SD-1 waste take value, 2026 bat speed |
| E rules | 7 | AS-1 chase and BB z, DS-1, OS-1, LC-1, BS-1 Welch, HP grades |
| F strings | 21 | 14 recomputed values in the report, 4 in the dashboard, no medical inference, no MLB-wide superlative, CDN plotly |
| G carry-ins | 3 | CI-1..CI-6 labelled, $12M only as a carry-in, LC-1 uses the governed value not CI-3 |

## 3 · Visual standard (`out/dp_uc69_visual_audit.csv`)
V1–V7 machine audit (`phillies_dp.recap_viz.audit`): **9 / 9 charts PASS**, F1 table N-A (recorded). Two render-QA rounds with image reads:
round 1 found the legend sitting on the two-line subtitles (all charts), F6 bar labels colliding with the 2025/2026 markers, F7's title clipped, F4's
2025 label under the Detroit diamond and an overclaiming F4 title ("every Phillies season"). All fixed (calls moved into F6's axis labels; top margin raised;
titles computed from receipts). **PDF:** 10 pages, read as a contact sheet and page 1 at full size. **Dashboard:** headless Chromium (Playwright, plotly 3.0.1
from the pip wheel in a test copy only): all 10 plots render in their tabs, the region inspector fills 4 rows and switches period, **0 console errors**.
Palette: house red `#E81828` = 2025 (and the Detroit diamond), navy `#002D72` = 2026, grey = context; navy paired with a diamond symbol where it matters.

## 4 · Catches (with "could intake have caught it?")
| # | Catch | Intake? |
|---|---|---|
| H-1 | The harness compared the heart swing rate to the 6-decimal headline at 1e-9 and failed (0.7497805 vs 0.749781); the counts were identical (854/1139, 1558/2069). Harness now checks counts on the CSV receipt. | No: a harness-precision defect |
| D-6 | HP-05's first run said the PA gaps did not equal the TP-1 rows: the TP-1 count included a 2024 postseason row. | Yes, if the source profile had split TP-1 by game type at T0 (it does now: `01` §3) |
| B-1 | The BID called the client's `mu_bat_speed` a trap. On this file it equals BT-1 exactly. | Yes: a one-line check at T0 would have shown it. Recorded, not rewritten (`07` §6) |
| Q-1 | F4's draft title said Detroit was "in the on-base corner of every Phillies season since 2015". It is #12 on OBP. | No: caught at render QA |

## 5 · Certification (`certification-agent`): **READY-CONDITIONAL**
| Artifact | Present | Consistent |
|---|---|---|
| Use case + BID with pre-registration | ✓ | bars unchanged after filing |
| Source profile, carry-ins, glossary | ✓ `01` | REC-1..4 PASS |
| Model, joins, EDA, metadata, dashboard spec | ✓ `02` | DEF-1 PASS |
| Rule-1 search, lineage, specs, privacy | ✓ `03` | pins asserted |
| Build manifest, environment, run order | ✓ `04` | clean chain |
| DQ, harness, visual audit | ✓ this file | 24/0/0 · 71/71 · 9/9 |
| Consumer docs | ✓ `06` | |
| Version, observability, cost, bid vs actual | ✓ `07` | |
Conditions C1–C7 in `00` §8.
