# 07 · Platform & Marketing: `uc-pos-030` (UC #72)

## 1 · Version (`version-controller`)
v1.0.0, new product. Breaking-change list in `03` §5 (bars, floors, AS-0 dates, OA-1 class rule, **slot names**). Next version trigger: E-2 ships (CU-1 can return to the
house metric; non-breaking for this product because the endpoints already reconcile), or the client asks for new moments (new ids, v1.1.0).

## 2 · Privacy (`privacy-watchdog`)
CLEAR, internal. Public player-performance data; no health inference; clips are the client's and outside the product (`00` C7).

## 3 · Tripwires (`data-observability`)
| Tripwire | Check | Action |
|---|---|---|
| T-1 anchor | house log max date vs 2026-10-01 | a refresh past the anchor fails K67's assert by design: re-pin and re-run |
| T-2 lineage | `dp_uc72_pins.json` vs K67 / `cumulative_metric.py` | if E-2 edits `cumulative_metric.py`, `assert_lineage` fails: re-pin, re-run, confirm CU-1 unchanged |
| T-3 IBB | `intent_walk` rows 2018–25 | if a refresh adds them, REC-1b moves to 0 gap and OBP rises ≤ .002: re-run harness A |
| T-4 `des` storage | share of rows with `des` per season | EC-2 already reads the terminal row; re-run harness D/I |
| T-5 slots | `dp_uc72_clips/` names vs ML-1 | a renamed clip simply shows as an empty slot; the README is the contract |

## 4 · Cost (`cost-watchdog`)
Laptop-scale: one house load (6.5 s), no searches or simulations. The heaviest step is kaleido PNG export (≈ 2 s a figure). Nothing to optimise.

## 5 · Bid vs actual (`token-economist`)
Counter = session context consumed, estimated from the turn log (this session exposes no live counter). Clock: RFP 23:34 ET → last receipt ≈ 00:06 ET (device file stamps).

| Mark | When (ET) | Evidence | Cumulative tokens (est.) |
|---|---|---|---|
| C1 | 23:34–23:41 | two-plane recon (both `CLAUDE.md`, data-products README, UC71 README/BID/00/05/07, UC67 kernel/build/figs/dashboard/report/PDF/harness), scouting skill, ENV, T0 probe, 4 web carry-ins + B-Ref fetch, BID | ≈ 115k |
| C2 | 23:41–23:51 | kernel (pins 23:45:55), build; ENV-5, D-1, JSON NA, D-2; 7 runs | ≈ 150k |
| C3 | 23:51–23:55 | F1–F8, RQ-3 fix, contact sheet + re-check (2 image reads) | ≈ 165k |
| C4 | 23:55–23:59 | slots namespaced, narrative (D-3), report, PDF (2 page checks), dashboard, node check, headless render with a test clip | ≈ 200k |
| C5 | 00:00–00:01 | harness 57/57 first run; rebuild stamps; selftest 11/11; subtitle wrap (D-4) | ≈ 210k |
| C6 | 00:01–00:06 | copies, `00`–`07`, README, contract, ledger patch, reply | **≈ 235k** |

| Phase | Bid | Actual (est.) | Δ |
|---|---|---|---|
| T0 recon + scoping + BID | 120k / 10 min | 115k / 7 | −4% / −30% |
| T1 kernel + build + receipts + HP + EDA + ML-1 | 45k / 10 | 35k / 10 | −22% / 0% |
| T2 figures + audit + QA | 35k / 8 | 15k / 4 | −57% / −50% |
| T3 Ode dashboard with video slots | 22k / 6 | 15k / 2 | −32% / −67% |
| T4 report + PDF | 20k / 5 | 20k / 3 | 0% / −40% |
| T5 harness + DQ + certification | 15k / 4 | 10k / 2 | −33% / −50% |
| D defect discovery (D-1..D-4, ENV-5, IB-1) | 12k / 4 | inside T1–T5 | n/a |
| T6 `00`–`07`, README, contract, ledger | 35k / 8 | 25k / 5 | −29% / −38% |
| **Total** | **≈ 305k / 55 min** | **≈ 235k / 32 min** | **≈ −23% tokens · −42% time** |

**Token credits** at list ($10/M in, $50/M out): at the bid's 85 / 15 mix ≈ **$3.8**; this session wrote more code than it read (≈ 75 / 25), which puts it nearer **$4.7**.
The bid's band was $3.9–5.9; the mix-adjusted figure is inside it, the bid-mix figure just under it.
**What the bid got wrong:** it priced the dashboard's clip layer as new work (22k); the house shell carried over, and the clip layer was ≈ 90 lines of JS. It priced figures
at UC67's rate, but F1 came from the house cumulative chart and three of the rest reused the field sketch. T1 cost what was bid in time because D-1 and D-2 were found there.
**Rule for the next `pos` career recap:** price T2 at ≈ 15k when K67/K72 are inheritable; keep T1 at ≈ 35–45k (claims grading is where defects surface); price a video layer
at ≈ 10k once K72's dashboard is the template.

**Competitive read, after the fact.** The bid said a shop answering the All-Star question from a slash line would miss the playing-time gap: the gap (218 vs 337 PA) is now
on the page. It said a shop without the moments ledger leaves the client hunting for clips: the ledger is 55 rows with play keys. It did not predict D-1, which any shop
that trusted the house cumulative chart would have published as a .274 rookie year.

## 6 · Corrections (recorded, not rewritten)
- **B-1 BID G-3:** the BID priced AB-1 against "309 games with a PA" plus defensive games; the build adds pinch-run games, and the total (324) matches CI-1 exactly.
- **B-2 BID claim, moments:** "every bunt hit" became "every bunt in play" (7 moments: 5 hits in 2018, plus one in 2019 and one in 2020).
- **X-1:** the walk-off sac fly (4/11/2018) is not in the client's prompt or the BID; it came from GW-1 and is labelled as found, not claimed.
- **X-2:** HP-02 was filed as one claim with two bars and is graded as HP-02a / HP-02b so neither verdict hides the other.

## 7 · Marketing line
*"Six memories, graded; one All-Star half; five bunts, five hits; and fifty-five clip slots waiting for the cut."*
