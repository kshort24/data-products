# 07 · Platform & Marketing: `uc-def-003` (UC #71)

## 1 · Version (`version-controller`)
v1.0.0, new product, first built `def` product. Breaking-change list in `03` §5. Next version trigger: video confirms (or rules out) a candidate, or an
official scoring-change feed is added (the ledger gains a source class; v1.1.0, non-breaking).

## 2 · Privacy (`privacy-watchdog`)
CLEAR, internal. Public player-performance data. Client recollections labelled as such. Nothing about health, effort or motive is inferred.

## 3 · Tripwires (`data-observability`)
| Tripwire | Check | Action |
|---|---|---|
| T-1 `des` storage | share of rows with `des` per season file | if a refresh changes 2026 to every-pitch (or back), EC-1 still reads the terminal row; re-run the harness E family |
| T-2 anchor | house log max date vs 2026-10-01 | a refresh past the anchor fails K67's assert by design: re-pin and re-run |
| T-3 notebook drift | sha of `November 2025.ipynb` and the two IX-1 segments | any edit to the notebook fails `assert_lineage`; re-extract and re-pin (the client may edit his notebook freely) |
| T-4 schema | `if_fielding_alignment`, `hit_location`, `hc_x/hc_y` present | missing → XO/SH-1 stop with a column error |
| T-5 official total | CI-1 (21) | if the season total changes after a late scoring change, RC-1 changes; re-run |

## 4 · Cost (`cost-watchdog`)
Laptop-scale. The one hot loop is the XO-1 neighbor search (≈ 2,600 balls × a pandas filter over ≈ 30k searcher rows, ≈ 8 s). If XO is extended to
every Phillies shortstop season (E-4), vectorise it as the harness does (numpy masks) before scaling; do not add a model for it.

## 5 · Bid vs actual (`token-economist`)
Counter = session context consumed, estimated from the turn log (this session exposes no live counter). Clock: RFP 13:36 ET → last receipt 14:06 ET (device file stamps).

| Mark | When (ET) | Evidence | Cumulative tokens (est.) |
|---|---|---|---|
| C1 | 13:36–13:43 | two-plane recon (both `CLAUDE.md`, data-products README, UC70 README / BID / 00 / 07 headers, `uc-def-002` README, UC-DEF-001 plan, UC#4 header, ledger tail), notebook cells 70/90/93/109–117, K67 / K51 / K58 reads, scouting skill, ENV-3/6/7, T0 probe (EC-1 strings, Miami inning, GS-1 first pass), web carry-ins, BID | ≈ 110k |
| C2 | 13:43–13:51 | kernel (pins 13:47:10), build; D-1 (EC-2), D-2, D-3; 4 runs | ≈ 140k |
| C3 | 13:51–13:56 | F1–F8, D-4, render QA (7 image reads) | ≈ 165k |
| C4 | 13:56–14:00 | narrative, report, PDF (11 → 12 pp after D-5), map; PDF QA (3 image reads), D-6 | ≈ 190k |
| C5 | 14:00–14:01 | harness 42/43 → H-1 → 43/43; DQ 8/7/0 | ≈ 200k |
| C6 | 14:01–14:06 | copies, `00`–`07`, README, contract, ledger patch, reply | **≈ 235k** |

| Phase | Bid | Actual (est.) | Δ |
|---|---|---|---|
| T0 recon + scoping + BID | 110k / 11 min | 110k / 7 | 0% / −36% |
| T1 kernel + build + receipts + HP + EDA | 50k / 12 | 30k / 8 | −40% / −33% |
| T2 figures + audit + QA | 35k / 8 | 25k / 5 | −29% / −38% |
| T3 interactive map | 10k / 3 | 5k / 1 | −50% / −67% |
| T4 report + PDF | 18k / 6 | 20k / 3 | +11% / −50% |
| T5 harness + DQ + certification | 15k / 5 | 10k / 1 | −33% / −80% |
| D defect discovery (D-1..D-6, H-1, B-1) | 12k / 4 | inside T1–T5 | n/a |
| T6 `00`–`07`, README, contract, ledger | 35k / 9 | 35k / 5 | 0% / −44% |
| **Total** | **≈ 285k / 58 min** | **≈ 235k / 30 min** | **≈ −18% tokens · −48% time** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85 / 15) ≈ **$3.8** against a $4.6 bid (band $3.7–5.5: inside, at the low end).
**What the bid got wrong:** the first `def` product was priced as if every object needed a new pattern; in practice K67 carried the loader and
geometry, K51's extractor carried the notebook functions, and UC70's figure and PDF shells carried over with a sed. T4 ran slightly over because the
report had to explain a reconciliation and two proxies honestly. T6 cost what was bid in tokens (eleven new objects to document) but half the time. **Rule for the next `def` UC:** price
T1 at ≈ 30k when K71 is inheritable, and T6 at ≈ 3k per new object.

**Competitive read, after the fact.** The bid's claim that a shop taking the client's string at face value would publish two other players' errors held
(HP-01). The claim that a shop without the base-state read would miss the Miami play held. The shift audit changed nothing in the answer (Standard-only
gave the same rank) but is what lets the answer be defended.

## 6 · Corrections (recorded, not rewritten)
- **B-1 BID G-1:** the BID said the client's string also returns "1 spring-training play (2026-03-19 vs TB)". It returns none; the T0 probe's spring
  row was Turner batting. The BID text is left as filed; the correction lives here and in `01` §2 and DQ.
- **B-2 BID G-2:** "the data says he scored" was written at bid time from the T0 probe and confirmed by the build (harness C).
- **X-1 XO-2** was not in the pre-registration. It is labelled "added after filing, descriptive" in the report, `00`, `03` and the glossary.
- **H-1** harness tolerance on SH-1 widened from 0.10 to 0.15 points after the first run: the build's delta is computed from 4-decimal shares (7.65 → 7.6 or 7.7 by rounding).

## 7 · Marketing line
*"Twenty-one errors, nineteen found, two on a video list: the shortstop's season read play by play, measured against himself on a frame the shift could not bend."*
