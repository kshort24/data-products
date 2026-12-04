# 05 · Quality & Certification

## 1 · DQ scorecard (`out/dp_uc68_dq_scorecard.csv`): **20 PASS / 0 WARN / 0 FAIL**
LIN-1 pins · EN-1 entity · EN-2 duplicates · GT-1 regular season · TP-1 (4 rows non-terminal) · AN-1 anchor · REC-1 2025 line = CI-3 (271 PA .238/.284/.548) ·
REC-2 2026 line = CI-4 (526 PA .221/.281/.355) · REC-3 2026 wOBA .2807 = FG .281 · REC-4 2025 barrel 15.91% = 15.9% · WR1-1 2026 75.8 vs FG 78 (±10) ·
WR1-2 career 94.9 vs 95 · CM-1 cumulative endpoints · CDE-1..5 completeness · POOL-1 one row per batter-season · POOL-2 subject not in the pool.

## 2 · Independent harness (`dp_uc68_verification.py` → `out/dp_uc68_verification.csv`): **63 / 63 PASS**
Written from the BID specs; imports no build kernel for computation; re-reads `varsho.parquet` and `phils_2015..2026.parquet` and re-implements
PA / AB / OBP / SLG / wOBA / xwOBA / barrel / swing / chase / zone with its own event lists.
| Family | Checks | What it proves |
|---|---|---|
| A lineage | 5 | the four pins match the files; kernel imports K67 by module |
| B frame | 20 | one id, no duplicates, 4 TP-1 rows; every season's PA/slash/wOBA/barrel and xwOBA recomputed; public 2025/2026 lines |
| C context | 10 | pool n = 104; 2025 SLG #3 and barrel #6; 2026 SLG rank; the two notebook blanks (98th, 95%); PL-1 pool n, median, verdict |
| D story | 3 | swing 2025, chase 2026, zone 2026 against the headlines |
| E rules | 6 | AS-1 z (swing, barrel, 2026 chase), FS-1 verdict, WR-1 2025 and 2026 |
| F strings | 16 | 14 recomputed values present in the report; no unlabelled health line; no MLB-wide superlative |
| G carry-ins | 3 | 71 G never computed; CI-1..CI-6 labelled; $12M only on labelled lines |

## 3 · Visual standard (`out/dp_uc68_visual_audit.csv`)
F2–F10: V1–V7 PASS (or N-A where a standard does not apply). F1 is a table: V1–V7 N-A, recorded. Two charts failed the audit at first draw and were fixed
before shipping: F6 (V5, P/PA drawn as two single-bar traces → one two-bar trace) and F7/F8 (V6, shared second y-axis untitled). Render QA: 13 image reads
over two rounds (F1 title clipped → top margin; F6 P/PA labels collided with category labels → inside labels; F10 title overclaimed "steeper" → retitled,
since 2025's attack angle is 0.3° above 2024's).
**Palette:** house red `#E81828` = 2025, navy `#002D72` = 2026, grey = context; navy's lightness-band weakness (UC62) compensated by symbol (diamond) and labels.
**Dashboard:** script block syntax-checked with `node --check`; no headless browser in the VM, so the interactive render was not screenshot-tested (C-note in `07` §3).

**v1.1.0:** F2 and F5 rebuilt and re-audited (V1–V7 PASS); F9 static unchanged; dashboard animation tested headless (Playwright, plotly 3.0.1 inlined in a test copy only): stage opacities 0 → 0.49 → 1 (panel 1), red dots 59% → 100% while grey fades (panel 2), panel 3 slower; replay resets; 0 console errors. Harness 63/63 after the rebuild.

## 4 · Catches (with "could intake have caught it?")
| # | Catch | Caught by | Intake? |
|---|---|---|---|
| 1 | Client .556 / 16.5% / 64 G reproduce from no source | T0 IX-1 reproduction | Yes, and it did: priced into the BID |
| 2 | 2025 barrel is #6, not #5; the client's #5 follows from his 16.5% | KP-1 + harness C | No: needs the pool |
| 3 | HP-02/03: 2025 is not the OBP low (2026 is) and two seasons clear .300 | season panel | Yes |
| 4 | H-1: the harness, not the build, mishandled 3 PA ends with null `woba_denom` (2021 xwOBA .329 vs .325) | harness B vs build | No: a harness defect, fixed to the XW-1 spec |
| 5 | DQ rule TP-1 was written as a tautology (`… or True`) at T1 | our own 04 review | n/a: rewritten as a real assertion (sum = 4 and no `truncated_pa` left), full re-run |
| 6 | Kaleido crash on the full `/sessions` volume (ENV-4) | T2 | Yes, now: add to MLB `CLAUDE.md` |
| 7 | v1.1.0: plotly 6 `bdata` arrays broke the per-point reveal (all red dots at once) | headless animation test | No: runtime-only |

## 5 · Certification (`certification-agent`): **READY-CONDITIONAL**
Artifacts present and consistent: BID with pre-registration · 00–07 · README · contract · ledger patch · receipts · DQ 20/0/0 · harness 63/63 · visual audit ·
privacy CLEAR internal · version v1.0.0. Conditions C1–C7 (`00` §8). Not READY outright because six objects are on first use (C3) and FS-1 was mostly
seen before filing (C5).
