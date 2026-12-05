# BID: Ramón Laureano acquisition read: "What do 350 plate appearances of Laureano buy?" (offense only, with a governed 2027 forecast), PDF + interactive dashboard

**Status:** FILED 2026-12-04 16:17 ET (file stamp 16:17:45; first draft of this header said 16:24, corrected in 07 §6) · **AWARDED by RFP rule (treat as winner)** · delivery and actuals in `07` §5.
**Bidder:** the data product organization (`data-product-owner`, bidding for all seven departments; `machine-learning-engineer` engaged for the first time on a `pos` acquisition read) · **Human DPO:** Kellen Short
**ID reservation:** UC **#70** · contract `uc-pos-029` · build `dp_uc70` · folder `uc-pos-029-laureano-acquisition-001`
**Collision check (16:14 ET):** the UC69 ledger patch (uc-pos-028, 2026-12-04) reserves "next: UC #70 / dp_uc70 · pos `uc-pos-029`". No `dp_uc70*` in the MLB root or `out/`; no `uc-pos-029` folder; no `dp_uc70` / `uc-pos-029` / `UC #70` string in either plane outside that reservation.

## The ask
Between Torres (UC69) and Varsho (UC68) in depth, with one new instruction: **scope the predictive use case hidden in the scratch before building anything else**, because "my forecasting function lacks the maturity of the rest of the agentic org."

What the scratch asks, in the client's order (verbatim fragments in italics):
1. *"Traditionally hits lefties well."* A claim, with no population.
2. *"How many at-bats should he expect against LHPs in 2026 for the Phils?"* with three role framings: *Bohm / J.T. type*, *Casty*, or *75% of the at-bats those more regular righties get while [a] slight bump over guys like Edmundo, D. Hill, Bader*. Then a decision: *"sign him for 350 or so PA and say he could push 35% of those against LHP"*, i.e. *125 PA vs LHP + 225 vs RHP* ("bad back of the envelope math").
3. *"Based solely off his historical performance, give me an idea of what kind of hitter I can reasonably expect him to be"* in that 125 / 225 split.
4. *"Also expect him to hit with runners on base X% of the time and RISP X% of the time? At least when considering run creation?"*
5. Spray: *"I am thinking he does not hit the ball to the middle of the field very much."*
6. Velocity: *"doesn't seem like a huge wOBA nor OPS decline on high velo and he is still above average"* at 95; *"slide that up to 96 mph and feels more substantial. Still might be pretty good relative to others?"*
7. *"He can hit the ball pretty hard."* Clean up the EV box plot.
8. Standing RFP: MLB data plane, receipts `00`–`07` here, scouting-report voice, PDF, dashboard if it makes sense, bid with tokens and time, treat as won.

The organization reads the buyer's question as: **the Phillies signed a right-handed corner bat for a platoon-shaped role (CI-1, CI-4); how much of it will he get, against whom, and what will it be worth?** Items 2–4 are a forecast. Items 1, 5, 6, 7 are claims to grade.

## Layer 1 focus: the predictive use case, validated and scoped (`use-case-validator` + `machine-learning-engineer` brief)

### Gaps found in the scratch (all non-blocking; resolved here)
| Gap | Finding | Resolution |
|---|---|---|
| **G-1 season label** | The scratch says "2026". Laureano's 2026 is in the log (SD, through 2026-05-30); he signed for **2027** (CI-1: "a 2027 flier"). | Forecast season = **2027**. Every forecast object is labelled 2027. |
| **G-2 three different "playing time" questions** | (a) how many PA will he get, (b) what share vs LHP, (c) the client's chosen 350 / 125 / 225. | (a) is a roster decision, not a data question: **350 PA is taken as the client's scenario input, never forecast.** (b) is forecast (PT-1). (c) is graded against PT-1 (HP-02). |
| **G-3 "at-bats" vs PA** | The scratch uses at-bats and PA interchangeably. | Everything is PA. Said once in the report. |
| **G-4 "based solely off his historical performance"** | A pure own-history projection is exactly the unregressed method the house should beat. | His history is the only *input*; how much to trust it (regression) is learned from a backtest corpus of other hitters. Both printed (B1 vs the selected model). |
| **G-5 comp-set mixing (scratch cell 3)** | The LHP-share scatter puts Phillies-only rows (`pos`) beside his full career (`nphl`). | Kept for PT-1 (Phillies usage is the thing being forecast); the frame difference is a code-review row. |
| **G-6 RISP as a skill** | "Hit with RISP X%" can mean exposure (how often) or performance (how well). | Exposure is forecast (RO-1). Performance with RISP is **not** given its own projection; the projected line applies, and his own RISP split is tested for whether it is distinguishable from noise (descriptive). |
| **G-7 health** | 2026 ended with right-hip labrum surgery (CI-2). | **No medical inference and no availability forecast.** The forecast is conditional on the client's 350 PA. A without-2026 sensitivity is printed beside, never the call, and says nothing about cause. |
| **G-8 run environment** | 2027 league constants do not exist. | 2026 constants (house `wOBA and FIP Constants.csv`) stand in; labelled assumption A-1. |
| **G-9 schedule** | A lockout is under way (CI-5). | Assumes a full 2027 schedule; out of scope. |

### The modeling brief (DPO → `machine-learning-engineer`; the skill refuses a brief without a success criterion)
**PF-1 performance forecast by pitcher hand (the hero model).**
- **Target:** 2027 wOBA vs LHP and vs RHP (regular season). Reported also as an expected OBP / SLG line via the same machinery (secondary, lighter tuning).
- **Problem type:** regression, temporal (season t from seasons t−1..t−3).
- **Inputs (feature schema):** per hitter-season-hand, wOBA numerator and denominator, xwOBA numerator; season PA by hand; league wOBA by season (house constants) to express every rate relative to its run environment (wOBA / lg wOBA), then back to the target year's scale. No age term (no birthdate in the plane; A-2, flagged).
- **Corpus:** hitter-season-by-hand rows from the house log `pos` 2015–26 (all Phillies hitters) unioned with the 37 single-batter career files in `data/opponents/` (PITCH_KEY de-dupe per batter), regular season only. **Laureano is excluded from every training and test row** (leakage guard, DQ ML-1).
- **Split (time-aware, no leakage):** tune on target seasons 2017–2023; **test on 2024–2026, untouched until the selection is fixed**. Inputs for a target season use only earlier seasons.
- **Candidates:** B0 last season's split (naive) · B1 three-year weighted split, unregressed (the scratch's "solely historical" method) · B2 everyone at the pool mean · M1 Marcel by hand (5/4/3 weights, each hand regressed to its own pool mean, constant k_h tuned) · M2 Marcel overall + platoon gap regressed separately (k_o, k_g tuned; the standard sabermetric treatment) · M2x M2 with an xwOBA blend in the overall rate (α tuned) · M3 ridge regression on the same summary features (the "learned" candidate). Grid search only; compute is a laptop.
- **Metric:** PA-weighted RMSE of target-season wOBA, rows with ≥ 30 target PA vs that hand. **Primary cell: right-handed batters vs LHP** (the client's question). Secondary: all hands.
- **Success criterion (filed here, before any model is fit):** the selected model's **test** RMSE in the primary cell must be **lower than B0, B1 and B2**, and **≥ 5% lower than B0**. Its 80% prediction interval must cover **70–90%** of test rows in the primary cell. Pass both → forecast published as **GOVERNED FORECAST**. Fail either → published as **SCENARIO ONLY** (ranges, no point line), and the miss is the finding.
- **Selection rule:** lowest tuning-set primary RMSE among M1/M2/M2x/M3; ties (within 0.5%) go to the simpler model. Test set read once.
- **Interval:** residual variance modelled as τ² + σ²/PA on tuning residuals; 80% PI = ±1.2816 sd at the client's PA (125 vs LHP, 225 vs RHP).
- **Flags the ML engineer must check and report:** overfitting (tune vs test gap), leakage (Laureano in corpus; future seasons in inputs), calibration (PI coverage), survivorship (the corpus is hitters who stayed in the league or on the Phillies), no age term.

**PT-1 share of PA vs LHP (supporting forecast).** Target: a right-handed hitter's share of his Phillies PA against LHP, conditional on total PA. Corpus: Phillies RHB seasons 2015–26 (house log). Forecast at the client's 350 PA: median and 80% band of RHB seasons with 250–450 PA; role scenarios beside it computed exactly as the scratch frames them (75% of the regular righties' LHP PA; the bench RHB outfielders' LHP PA). Check: band built on 2015–23 must cover 70–90% of 2024–26 seasons in the same PA window. HP-02 grades the client's 35.7% (125 / 350) against the band.

**RO-1 base-state exposure.** Share of PA with a runner on, and with RISP, for Phillies RHB seasons with 250–450 PA (median, 80% band) beside his own career rates → expected PA with men on / RISP in 350 PA. **RV-1 run value:** projected wRAA = (proj wOBA − lg wOBA) / wOBA scale × PA by hand (2026 constants, A-1), summed; beside it, the same PA filled by the Phillies' bench right-handed outfielders' pooled 2021–26 line by hand (the scratch's "Edmundo / D. Hill / Bader" alternative). Runs are expectations, not a guarantee; the PI is carried through.

## Data position (verified at bid time)
| Check | Result |
|---|---|
| Subject file | `data/opponents/laureano.parquet` (client pull, 2026-12-01 22:35), 12,454 pitches, 2018-08-03 → 2026-05-30 |
| Entity lock | MLBAM **657656**, bats R; one batter id in the file |
| Game types | R 12,275 · postseason 179 (2018 F, 2019 F, 2020 D/F, 2024 F), own ledger, never in a rate |
| Teams in the log | OAK/ATH 2018–23 · CLE 2023–24 · ATL 2024 · BAL 2025 · SD 2025–26 |
| `truncated_pa` (TP-1) | 2 rows (2023, 2025); TP-1 frame rule applied |
| Bat tracking | `bat_speed` on 18% / 50% / 46% / 47% of pitches 2023–26 (read BT-1 from 2024) |
| Pool | house log `pos` 2015–26 (K67 `load_house`) |
| Environment | ENV-3 (`/sessions` full: pip off it) and ENV-6/7 (fresh `HOME=/tmp/kh70`, `TMPDIR` session-owned) applied at T0; ENV-5 (`cd /tmp`) |

**Carry-ins (labelled at every use, never computed on):** CI-1 one-year deal with the Phillies agreed 2026-12-01, reportedly $10M, pending a physical; "a 2027 flier" (Inquirer; Fox 29; NBC Sports Philadelphia) · CI-2 2026 ended in early June with right-hip labrum surgery; 53 games, .203/.286/.374 (SI / MLB.com / MLBTR) · CI-3 2025: .855 OPS, 24 HR in 132 games with BAL and SD (CBS) · CI-4 likely platoon duty in right field with Brandon Marsh (L); two corner platoons possible with Crawford, Marsh, Laureano, Derek Hill (MLB.com; Yardbarker) · CI-5 lockout looming / rosters frozen (Inquirer) · CI-6 Varsho (L, CF) and Torres (R, 2B) signed the same 24 hours (UC68, UC69).

## Pre-registration (filed 16:17 ET)
**Disclosure (what the organization saw before filing).** A T0 probe printed the governed season line by year (PA, AVG, OBP, SLG, wOBA, xwOBA, HR, hard-hit, barrel, EV90) and the subject file's profile (game types, teams, TP-1, bat-tracking coverage). Carry-ins CI-1..CI-6 contain the 2025 OPS and the 2026 slash line. **Not computed:** any split by pitcher hand, any pool rank, the backtest corpus, any model, spray direction, velocity cuts, base states, bat-speed values.

**CR-1 "traditionally hits lefties well" (inherited from K69 unchanged).** Career 2018–26 pooled xwOBA vs LHP above the median of Phillies RHB-seasons (≥ 50 PA vs LHP) and split gap above the pool median gap → **CRUSHES**; one → **PARTIAL**; none → **NO**. Sensitivity: 2024–26 only. HP-01 CONFIRMED if CRUSHES, PARTLY if PARTIAL.

**MF-1 middle of the field (new).** Straightaway share of classifiable balls in play (house DR-1 wedge, ±4.7 slope; DEN-1 denominator), career 2018–26, placed in Phillies hitter-seasons 2015–26 (≥ 250 PA; RHB and LHB, the wedge is hand-aware). Percentile (share of pool seasons that go up the middle *more*) ≥ 75 → **CONFIRMED**, ≥ 50 → **PARTLY**, else **NOT CONFIRMED**. HP-04 rides on MF-1.

**HV-1 high velocity (new; VS-1 cut inherited at 94.9, the client's 96 cut printed beside as VS-96, 95.9).** Leg A: his career xwOBA on fastballs ≥ 95 at or above the median of Phillies hitters (batter-pooled 2015–26, ≥ 50 PA ending on a ≥ 95 fastball). Leg B: his drop (≥ 95 minus < 95 xwOBA) no worse than the pool median drop. Both → **HOLDS UP** · one → **PARTLY** · none → **VULNERABLE**. HP-05 (the client's 95 claim) rides on HV-1; the 96 read is descriptive.

**HH-1 "hits the ball pretty hard" (new).** Career EV90 and hard-hit rate each at or above the 75th percentile of Phillies hitter-seasons (≥ 250 PA), his 2018–26 pooled line inserted. Both → **CONFIRMED**, one → **PARTLY**, none → **NOT CONFIRMED**. HP-06.

**PF-1 / PT-1 / RO-1 / RV-1** as briefed above. **HP-02** (35% vs LHP): CONFIRMED if 125 / 350 sits inside PT-1's 80% band, LOW / HIGH otherwise. **HP-03** ("what kind of hitter"): no bar; the deliverable is the PF-1 line, graded only by the PF-1 success criterion.

**Inherited, descriptive:** WR-1 wRC+ (park-unadjusted) · BT-1 / BS-1 bat speed (2026 vs 2024) · KP-1 ranks · CM-2 cumulative wOBA and OPS by PA (the DPO's Nov 2026 hitter standard).

A bar changed after publication is a breaking change (`version-controller`).

## Why this shop wins
1. **It refuses to forecast the roster.** 350 PA is the client's call; the shop forecasts what it can measure (share vs LHP, quality by hand, base states, runs) and says which is which.
2. **The forecast is tested before it is believed.** A backtest on 2024–26 with a success bar filed in this document, naive baselines that include the client's own method, and an interval whose coverage is checked. A shop that prints "career .xxx vs LHP, so expect .xxx in 125 PA" is publishing B1 and never learns it lost.
3. **Inherit, don't re-derive.** `dp_uc69_kernel` (K69 → K68 → K67 chain: season panel, AS-1, CR-1, KP-1, WR-1, VS-1, BT-1, DR-1 wedge, field outline, IX-1). The new work is five small rules and one modeling module.
4. **The client's frame has traps on this player:** postseason rows in the first two cells and every velocity cell, a Phillies-only vs full-career comparison in the share scatter, and a 2026 season label on a 2027 contract.

## Product types explored
| # | Form | Owns | Bid |
|---|---|---|---|
| P1 | Reader report (md → PDF, scouting-report voice) | bottom line, chapters, the 2027 forecast card, graded claims, code review, caveats | **Build (hero)** |
| P2 | Interactive dashboard (house shell, plotly via `render.plotly_script_tag()`) | **a PA scenario slider** (total PA, share vs LHP) that re-prices the PF-1 line and RV-1 runs from published model outputs (no model in the browser), season inspector, spray by year | **Build** |
| P3 | Model card (`machine-learning-engineer` output contract, JSON + md) | the backtest, the selection, flags | **Build** (new for the org) |
| P4 | Pitch-type grain vs LHP | small cells | Census only |

## Scope
**In:** kernel, build, receipts, EDA to file, forecast module + model card, HP grades, PF-1/PT-1/RO-1/RV-1 + CR-1/MF-1/HV-1/HH-1 + inherited WR-1/BT-1/BS-1/KP-1/CM-2, ~11 figures, PDF, dashboard, harness, `00`–`07`, README, contract, ledger patch. **Out:** defense and arm (CI: "arm as strong as" a QB), contract value (CI-1 only), availability / health forecasting, age curves (A-2), lineup-slot optimisation, MLB-wide ranks (no league log), the client's notebook (not edited).

## Price
**Basis:** UC69 actuals (≈ 240k / 36 min against a 286k / 51 min bid). **Up:** a forecasting module with a corpus build, seven candidates, a tuning grid, a test read and calibration (first ML engagement on `pos`; the org has no house projection kernel to inherit); a spray chart (UC68 had one, UC69 did not); four scenario objects; a scenario slider in the dashboard. **Down:** no approach-shift chapter (DS-1/SD-1 not needed), shorter career (2018–26, ~3.3k PA).
T0 is sunk at bid time (two-plane recon, UC69 package and code read, ML + scouting skills, env with ENV-3/6/7, T0 probe, web carry-ins): ≈ 125k on the turn log.

| Phase | Tokens | Minutes |
|---|---|---|
| T0 intake, recon, env, T0 probe, carry-ins, Layer-1 predictive scoping, BID (**sunk**) | 125k | 14 |
| T1 kernel + descriptive build + receipts + HP | 45k | 10 |
| T1F forecast: corpus, backtest, tuning, selection, test read, calibration, model card | 55k | 15 |
| T2 figures (~11) + brand + V1–V7 audit + render QA | 45k | 10 |
| T3 dashboard (incl. scenario slider) | 15k | 4 |
| T4 report + PDF | 16k | 5 |
| T5 harness + DQ + certification | 15k | 5 |
| T6 `00`–`07`, README, contract, ledger patch | 30k | 8 |
| D defect discovery (always priced) | 15k | 5 |
| **BID** | **≈ 361k** | **≈ 76 min** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85% in / 15% out) ≈ **$5.8**, band **$4.7–7.4**. API-equivalent value; Cowork bills subscription usage.
**De-scope options priced:** report only, no dashboard (−15k / −4 min) · descriptive read without PF-1 (−55k / −15 min; not recommended: it is the ask) · no harness (not offered).

**Competitive position.** A shop without the house kernel rebuilds wOBA weights, the PA / OBP rules, the hitter pool, the wedge and the field outline (≈ 150k more). A shop without a forecasting discipline answers "125 PA vs LHP: what can I expect?" with his career split and no interval, inherits the client's 2026 label, and calls the 350 PA a projection. A shop that over-reaches builds a gradient-boosted model on a few hundred rows and cannot say whether it beat last year's number.

## Assumptions, exclusions, carry-ins
A-1 2026 league constants stand in for 2027 · A-2 no aging term (flagged in the model card) · A-3 350 PA total is a scenario input · A-4 full 2027 schedule. Regular season for every rate; postseason in its own ledger. Entity lock by MLBAM 657656. Every superlative names its population and n; ranks are Phillies-frame, never MLB-wide. Carry-ins labelled at every use and never computed on.
