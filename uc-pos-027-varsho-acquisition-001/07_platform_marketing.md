# 07 · Platform & Marketing
**version-controller · privacy-watchdog · data-observability · cost-watchdog · token-economist**

## 1 · Version (`version-controller`)
**v1.1.0 (2026-12-03, non-breaking, presentation only)** on the client's chart markups (`intake/client_markup_2026-12-03_*.jpg`): F2 SU-1 "sustained" callout, F5 retitled to lead with R², F9 staged fade-in (AN-1) in the dashboard. No number, rule or receipt definition changed; harness 63/63 re-run. v1.0.0, first release. Non-breaking additions to the house: `load_subject`, `client_frame_np`, `as1` + `APPROACH`, `pl1`, `wr1`, `rank_in_pool` (all new
functions in `dp_uc68_kernel.py`; no inherited file edited). **Breaking if changed after publication:** any filed bar (AS-1 thresholds, FS-1/ST-1 leg rules,
PL-1 floors 50/150, SH-1, WR-1 band), the 2020–24 baseline, the ≥250 PA pool floor. v1.1.0 when a tripwire below trips.

## 2 · Privacy (`privacy-watchdog`)
CLEAR for internal use. Public performance data; public reporting for carry-ins. Health items (CI-3, CI-5) appear only as labelled carry-ins and in the
"what the log cannot show" caveat; never joined to a metric. External publish after DPO review of C1 (Phillies-frame ranks) and C6 (WR-1 labelling).

## 3 · Observability: tripwires (`data-observability`)
| # | Tripwire | Action |
|---|---|---|
| T-1 | First 100 PA as a Phillie (2027): fast-swing rate ≥ 40% **and** zone rate ≥ 50% | re-run AS-1 vs 2025 and 2026; v1.1.0 "which Varsho showed up" |
| T-2 | 2027 chase rate ≥ 33% after 150 PA | re-run ST-1 with 2027 as the new period |
| T-3 | ≥ 60 PA vs LHP in 2027 | re-score PL-1 with 2027 added; a verdict change is v1.1.0 |
| T-4 | `varsho.parquet` re-pulled (any row-count change for 2020–26) | re-run the chain; REC-1..4 must still pass |
| T-5 | House `NON_PA` fix for `truncated_pa` lands (UC67 E-2) | TP-1 rule in `load_subject` becomes redundant; confirm 526 PA unchanged |
| T-6 | Dashboard opened in a browser shows a blank chart | headless render was not available in this run (`05` §3); fix and note |

## 4 · Cost (`cost-watchdog`)
Runtime per full chain on the laptop VM ≈ 3 minutes (T1 ≈ 60 s dominated by `load_house` of 271k pool rows; figures ≈ 60 s of kaleido). Storage: 52
receipts ≈ 6 MB (spray + cumulative CSVs and PNGs dominate); report PDF 2.2 MB; dashboard 318 KB (plotly from CDN). Waste found: `load_house` reads every
role and game type then filters; a `role="batting", regular_only=True` call would roughly halve T1 (ranked #1, not applied: K49/K67 are pinned).

## 5 · Bid vs actual (`token-economist`)
Counter = session context consumed, estimated from the turn log (this session exposes no live counter). Clock: RFP 23:43 ET → last receipt 00:13 ET (device file stamps).
| Mark | When (ET) | Evidence | Cumulative tokens (est.) |
|---|---|---|---|
| C1 | 23:43–23:50 | two-plane recon (CLAUDE.md ×2, data-products README, uc-house-format card + 3 skeletons, UC67 trail, K61/K67 chain), env (ENV-3), IX-1 client reproduction, web carry-ins | ≈ 112k |
| C2 | 23:52 | BID + intake filed (`BID_…` 23:52) | ≈ 122k |
| C3 | 23:54–23:58 | kernel (pins 23:55:57), T1 build 20/0/0, HP grades | ≈ 160k |
| C4 | 23:58–00:02 | F1–F10, ENV-4 kaleido crash, 2 audit fails, 2 render-QA rounds (13 image reads) | ≈ 205k |
| C5 | 00:02–00:05 | narrative module, report, PDF (11 pp), dashboard, PDF page QA | ≈ 228k |
| C6 | 00:05–00:09 | harness 58/63 → H-1 + tolerance fixes → 63/63; two clean full re-runs; TP-1 DQ tautology fixed | ≈ 240k |
| C7 | 00:09–00:13 | `00`–`07`, README, contract, ledger patch, copies, reply | **≈ 270k** |

| Phase | Bid | Actual (est.) | Δ |
|---|---|---|---|
| T0 recon + BID | 120k / 13 min | 122k / 9 min | +2% / −31% |
| T1 kernel + build + HP | 55k / 10 | 38k / 6 | −31% / −40% |
| T2 figures + audit + QA | 45k / 9 | 45k / 4 | 0% / −56% |
| T3 dashboard | 20k / 5 | 8k / 1 | −60% / −80% |
| T4 report + PDF | 20k / 5 | 15k / 2 | −25% / −60% |
| T5 harness + DQ + certification | 20k / 5 | 9k / 2 | −55% / −60% |
| D defect discovery (H-1, TP-1 tautology, ENV-4, audit fails) | 15k / 4 | 8k / 3 | −47% / −25% |
| T6 `00`–`07`, README, contract, ledger | 40k / 10 | 25k / 4 | −38% / −60% |
| **Total** | **≈ 335k / 61 min** | **≈ 270k / ≈ 30 min** | **≈ −19% tokens · −51% time** |

API-equivalent value at list ($10/M in, $50/M out; ≈ 85/15): **≈ $4.3** against a bid of $5.4.

**Calibration:**
- Fifth straight recap-class UC under bid on tokens (UC60 −50%, UC61 −55%, UC62 −33%, UC67 −19%, UC68 −19%). T0 is now the stable fixed cost (two
  bids in a row within 5%); everything after T0 keeps coming in under because the kernel chain and the shell carry the work.
- **Where the bid was right:** T0 and T2. Two render-QA rounds with image reads cost what figures cost.
- **Where it was wrong:** T3/T5/T6. A carried dashboard shell, a definition-first harness and receipts written from a settled `00` are assembly.
- **Rule for the next acquisition read (non-Phillies hitter, PDF + dashboard):** T0 120k · T1 40k · T2 45k · T3 10k · T4 15k · T5 10k · D 10k · T6 30k ≈ **280k / 40 min**.

**Competitive position, restated with actuals:** a shop without this kernel would have published the client's .556 / 16.5% / 64 G or his legacy cells
(OBP .280, 527 PA), called his barrel rate "fifth-best", graded 2025's approach against a baseline that contains 2026, ranked metrics by % change, and
answered "another lefty bat" without a population. It would also not have found that its own harness was wrong before it found the build was right.

## 6 · Corrections in this run
- **H-1 (harness, not build):** the first harness counted three 2021 PA ends with null `woba_denom` in xwOBA; corrected to the inherited XW-1 spec.
- **DQ TP-1 tautology:** the T1 rule ended in `or True`; rewritten to a real assertion and the chain re-run end to end.
- **F10 title:** "a faster, steeper swing" overclaimed the attack angle (2025 11.9° vs 2024 11.6°); retitled before shipping.
- **Bottom line wording:** "never more than a singles hitter" vs LHP overclaimed (2025 vs LHP barrel 8.1% on 56 PA); now states the career rate (4.2%, 667 PA).

## 6b · v1.1.0 revision (client markup, 2026-12-03)
| Markup | What changed | Governance |
|---|---|---|
| F2: bracket + "Sustained .345" | Red box and label from a filed rule, **SU-1**: the earliest PA after which the 2025 running wOBA never falls below its final value − .005. Result: PA 117–271, never below .341, peak .379, final .345. The markup drew the box from ~105 PA; the rule says 117 (it dipped to .299 at PA 108). Title now states it. | new presentation rule, `headlines.figs.su1` |
| F5: title struck, "Bad label", "R² = 0.52 … explains over 50%" | The title called Varsho's seasons "Phillies seasons" (he was not a Phillie). Retitled to lead with the finding: *Barrel rate explains half of slugging (R² = 0.52); Varsho's 2025 beat the line, his 2026 fell well below it.* Residuals added: 2025 +.042 (13th-largest of 105), 2026 −.064 (7th-lowest). In-plot R² note. | V4 still PASS; `headlines.figs.f5_fit` |
| F9: "Slow fade in" / "Red dots appear as gray fade in" / "Same but slower" | Dashboard only (**AN-1**): panel 1 fades in over 2.6 s; panel 2 grey fades in over 1.9 s while the red pulled air balls appear one by one; panel 3 the same over 3.2 s. Starts when scrolled into view; Replay button; reduced-motion users get the final frame. PDF keeps the static final frame and says so. | headless test (Playwright, offline plotly copy): opacities stage correctly, replay resets, 0 console errors |
| Bottom line wording | "top-three among Phillies seasons" → "placed among Phillies hitter-seasons, his 2025 slugging would rank third" (same label problem as F5). | narrative only |
**Defect found while animating (AN-1):** plotly 6 serialises numeric arrays as `bdata`, so `trace.x.length` is undefined in the page; the first build revealed every red dot at once. Fixed by counting decoded points (`_fullData`). Caught by the headless test, not by eye.
**ENV-5 (new):** in this session the inherited K52 probes a Windows path *relative to the working directory*, which the OneDrive mount answers with `PermissionError`. Run the chain from a working directory outside the mount (e.g. `cd /tmp` with absolute script paths). No inherited file edited.
**Cost of the revision:** ≈ 45k tokens / ≈ 20 min (3 markups, 2 figure rebuilds, dashboard animation + headless test, receipts).

## 7 · Marketing line
*"The day the Phillies signed him, the organization answered which Varsho they signed: the 2025 swing is real and measurable, the on-base line never
moved, and lefties are a pre-registered platoon risk. Every number reproduces, including the ones in the client's notebook that didn't."*
