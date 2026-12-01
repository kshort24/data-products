# BID: Daulton Varsho acquisition read: "Which Varsho did the Phillies sign?" (offense only), PDF + interactive dashboard

**Status:** FILED 2026-11-30 23:52 ET · **AWARDED by RFP rule (treat as winner)** · delivery and actuals in `07` §5.
**Bidder:** the data product organization (`data-product-owner`, bidding for all seven departments) · **Human DPO:** Kellen Short
**ID reservation:** UC **#68** · contract `uc-pos-027` · build `dp_uc68` · folder `uc-pos-027-varsho-acquisition-001`
**Collision check (23:49 ET):** the UC67 ledger patch (uc-pos-026, 2026-11-22) reserves "next: UC #68 / dp_uc68 · pos `uc-pos-027`". No `dp_uc68*`
in the MLB root or `out/`; no `uc-pos-027` folder; no `dp_uc68` / `UC #68` string in either plane. `uc-wx-001` (Georgia weather plane) claimed no UC number.
Repo ledger tail is stale (last row UC51); UC52–UC67 patches are pending paste.

## The ask
1. **A governed read of the hitter the Phillies signed today** (one year; offense only; defense accepted as out of scope).
2. **Amplify the client's notebook, don't replace it.** Season KPI table (16 KPIs, wRC+ "if possible"), cumulative wOBA and OPS ("unless SLG or
   HH% is better?"), the SLG-vs-barrel context chart with the two `{}` percentile blanks filled, the 2025 approach shift (and the level-vs-%-change
   question), the spray chart, platoon splits (career, 2025 vs career, 2025 vs 2026 by pitch group).
3. **Pick up the four threads "without inflating":** swing paths, pitch-type grain, 95+ mph fastballs, directional hitting vs Phillies hitters.
4. Standing instructions: MLB data plane; receipts `00`–`07` here; scouting-report skill for voice; bid treated as won.

### Client questions → chapters
| Q | Question | Primary evidence |
|---|---|---|
| Q1 | What has he been, season by season? | KPI season panel 2020–26 (id-locked, regular season) + **WR-1** wRC+; cumulative wOBA / OPS / barrel by PA |
| Q2 | How loud was 2025, in Phillies terms? | **KP-1** ranks in the client's population (Phillies hitter-seasons 2015–26, ≥ 250 PA), 2020–26 sensitivity |
| Q3 | Did he change his approach in 2025, and did it stick in 2026? | **AS-1** per-metric calls, **FS-1** "swung for the fences", **ST-1** carry-over |
| Q4 | Is he another lefty the lineup has to hide? | **PL-1** vs Phillies LHB-seasons vs LHP, **SH-1** shielding, platoon by year |
| Q5 | What moved 2025 → 2026 by pitcher hand × pitch group? | hand × group panel (client cells, governed), HP-13/HP-14/HP-15 |
| Q6 | The four threads | VS-1 95+ fastballs, BT-1 bat tracking 2024–26, pull-air (K56) vs Phillies hitter-seasons; pitch-type grain **not bid** (below) |

## Data position (verified at bid time)
| Check | Result |
|---|---|
| Subject file | `data/opponents/varsho.parquet`, written 2026-11-30 22:27 (client pull), 11,692 pitches, 2020–26 |
| Entity lock | MLBAM **662139**, bats L; one batter id in the file; name used only to reproduce the client frame |
| Opponent-file exposure | 6 parquets carry his name (5 team files, 27 rows) → all de-dupe into `varsho.parquet` on PITCH_KEY (client frame = 11,692) |
| Game types | R 11,365 · postseason 2023 F 19, 2025 D/L/W 308 (own ledger, never in a rate) |
| Teams in the log | ARI 2020–22 · TOR 2023–26 · HOU 2026 (622 pitches) |
| Anchor | last regular-season game in the file 2026-09-19 (house anchor 2026-10-01 not exceeded) |
| `truncated_pa` (TP-1) | 4 rows; TP-1 frame rule applied (UC67), so governed 2026 PA = 526 = FanGraphs; the client's legacy frame says 527 |
| Bat tracking | `bat_speed` on 425 / 913 / 651 / 1,007 rows in 2023–26 (2023 partial) |
| Pool | house log `pos` 2015–26 (K49 / K67 `load_house`) |

**Carry-ins (labelled at every use, never computed on):**
CI-1 one-year, $12M with the Phillies, 2026-11-30 (Inquirer; The Athletic via MLBTR) · CI-2 traded TOR → HOU 2026-08-03 (FanGraphs headline) ·
CI-3 2025: missed the first month after shoulder surgery and about two months with a left hamstring strain; 71 G; .238/.284/.548, 20 HR, 271 PA;
15.9% barrel rate (RotoWire) · CI-4 FanGraphs 2026: 140 G, 526 PA, wOBA .281, wRC+ 78; career wRC+ 95 · CI-5 2026-09-30 arthroscopic surgery to
remove cysts from the left wrist (Wikipedia; FanGraphs "Wrist, Out") · CI-6 lineup context: the Phillies lineup "tilts left-handed"
(Inquirer, 2026-11-30); Gleyber Torres signed the same day (Crossing Broad).
**No medical inference:** the log shows results; it does not show an injury (CI-3, CI-5 are reported facts only).

## Pre-registration (filed 23:52 ET)
**Disclosure (what the organization saw before filing).** A T0 probe printed the governed season line by year (PA, BA, OBP, SLG, wOBA, xwOBA,
hard-hit, barrel, EV p90), pull-air by year (K56), and the client's own legacy cells reproduced on the client frame. Public carry-ins above.
**Not computed:** swing / chase / whiff / zone / BB% / K% by era, P/PA, any platoon or pitch-group cell, any pool rank, VS-1, BT-1, WR-1.
Signatures on seen numbers are labelled *seen*; claims the client wrote after seeing his numbers are *client-seen*.

**AS-1 approach-shift call (unseen; generalizes K60 `ch1`).** For each approach metric, 2025 vs the **2020–24 baseline** (regular season): pooled
two-proportion z on the house numerator / denominator. |z| ≥ 1.96 CHANGED · 1.0 ≤ |z| < 1.96 LEANS · else SAME. P/PA: Welch t on per-PA pitch counts,
same thresholds. Why 2020–24 and not "all other years": 2026 happened after 2025, so a baseline that contains it cannot tell "changed in 2025" from
"changed back in 2026". The client frame (2025 vs 2020–24 + 2026) is reproduced for grading only. Level change in points, not % change (see §Why).

**FS-1 "up there to swing for the fences" (client interpretation).** Legs on AS-1 calls: L1 swing rate up, CHANGED (*unseen*) · L2 pull-air share up,
≥ LEANS (*seen*) · L3 barrel rate up, ≥ LEANS (*seen*) · L4 BB% down or K% up, ≥ LEANS (*client-seen*). 4 legs STRONG · 3 SUPPORTED · 2 PARTLY ·
≤ 1 NOT SUPPORTED. Only L1 is unseen; the verdict is disclosed as 3-of-4 pre-seen.

**ST-1 "did 2025 carry into 2026?".** For each FS-1 leg metric, 2026 vs 2025 by the AS-1 rule: a leg is HELD unless it is CHANGED back toward the
2020–24 side. ≥ 3 HELD → "the approach held, the damage didn't" · 2 → MIXED · ≤ 1 → REVERTED. L3 (barrel) is *seen* to have fallen.

**PL-1 platoon risk (unseen).** Pool: Phillies LHB hitter-seasons 2015–26 (house `pos`, regular season) with ≥ 50 PA vs LHP. Leg A: Varsho's
2020–26 pooled xwOBA vs LHP below the pool median. Leg B: his pooled split gap (xwOBA vs RHP − vs LHP) above the pool median gap (pool seasons with
≥ 50 PA vs LHP and ≥ 150 vs RHP). Both → PLATOON RISK · one → WATCH · none → NO FLAG. wOBA printed beside, never the call.

**SH-1 shielding (unseen).** Share of his PA against LHP, 2025 vs 2020–24, AS-1 rule. Lower and ≥ LEANS → "shielded".

**KP-1 context ranks (seen for SLG and barrel only).** Varsho's seasons inserted into Phillies hitter-seasons 2015–26 with ≥ 250 PA (the client's
`> 249`). Rank = 1 + pool seasons strictly better (his own seasons are not in the pool); percentile = share strictly worse. Sensitivity: 2020–26 pool.

**WR-1 wRC+ (park-unadjusted, new, provisional).** wRAA = (wOBA − lg wOBA) / wOBA scale × PA; wRC+ = 100 × (wRAA/PA + lg R/PA) / (lg R/PA), house wOBA
(WB-2) and `wOBA and FIP Constants.csv` by season. No park factor, no non-pitcher league base: it is not FanGraphs wRC+ and is never labelled as
such. FanGraphs carry-in (CI-4) printed beside; |WR-1 − FG| > 10 in 2026 is a DQ WARN, not a fix.

**Descriptive, no verdict:** VS-1 fastballs ≥ 95 mph (K57 `velo_segment`, cut 94.9) by era · BT-1 bat tracking 2024–26 (2023 coverage printed) ·
pull-air percentile among Phillies hitter-seasons ≥ 250 PA.

A bar changed after publication is a breaking change (`version-controller`).

## Claims graded (HP rows; bars set here, before any grade is computed)
| HP | Claim (client notebook) | Bar | Status |
|---|---|---|---|
| HP-01 | "only played in 64 regular season games" (2025) | log games with a PA = 64, or carry-in G = 64 | seen (67 / 71) |
| HP-02 | 2025: "reached base at the lowest clip of his career" | 2025 governed OBP is the minimum of 2020–26 | seen |
| HP-03 | "never gotten on base [in] 30% of his PA in a single season" | every season's governed OBP < .300 | seen |
| HP-04 | "A .556 slugging percentage" | governed 2025 SLG = .556 ± .001 | seen |
| HP-05 | "16.5% barrel rate" | governed 2025 barrel rate = 16.5% ± 0.1 | seen |
| HP-06 | "struck out more than ever … walked the least he ever has" (2025) | 2025 K% max and BB% min of 2020–26 (governed) | client-seen |
| HP-07 | "third-highest slugging … fifth-highest barrel rate" (Phillies seasons ≥ 250 PA) | KP-1 rank 3 (SLG) and 5 (barrel), 2015–26 pool | client-seen |
| HP-08 | "pretty bad in 2026 in both of those categories" | 2026 SLG and barrel both below the pool median | seen |
| HP-09 | approach list, 9 sub-claims (P/PA, OBP, swing 55 vs 50, whiff 30 vs 25, chase 31 vs 30, IZ whiff, OOZ contact 55 vs 60, pull-air 31 vs 26.5, zone rate) | client frame: direction matches **and** quoted levels within ±1 pt; then the AS-1 call on the governed baseline | client-seen |
| HP-10 | career platoon: vs LHP "BA and OBP [fine] but not as solid contact (SLG, barrel, hard-hit, homers down)" | vs LHP BA and OBP within .015 of vs RHP, and SLG, barrel, hard-hit, HR/PA all lower vs LHP | client-seen |
| HP-11 | "he was shielded from lefties more?" (2025) | = SH-1 "shielded" | unseen |
| HP-12 | 2025: "more hard contact against lefties … more significant gains … against righties" | HH% vs LHP up 2025 vs other years **and** the wOBA gain vs RHP > the gain vs LHP | client-seen |
| HP-13 | vs LHP 2026 vs 2025: chased more, whiffed less; more breaking balls; fastball barrel rate halved | all four legs (FB barrel 2026 ≤ 0.6 × 2025) | client-seen |
| HP-14 | vs RHP 2026 vs 2025: chased more, whiffed less except offspeed; less offspeed, chased it more, couldn't hit it hard | five legs | client-seen |
| HP-15 | "lefty breaking balls finished better against him in 2026" | client `putaway_rate` (IX-1) vs LHP breaking 2026 > 2025 | client-seen |

## Why this shop wins
1. **Inherit, don't re-derive.** `dp_uc67_kernel` (27 pins through K61 → K60 → K58 → K57 → K54/K40, K48, K62, K37) gives WB-2 wOBA, XW-1, the
   `cell_panel` approach panel, K46 pull-air, KP-1 + house hitter-seasons, K48 runs on watch, the field outline and **TP-1**. K57 gives VS-1;
   K40 gives BT-1; K51 IX-1 extracts the client's own legacy functions pinned, so his cells are reproduced, not imitated.
2. **We already caught the source traps.** The client's quoted 2025 line (.556 SLG, 16.5% barrel, 64 G) matches neither his own code on today's
   file (.548, 15.9%, 67 G) nor the public line (.548, 15.9%, 71 G); his legacy OBP divides by PA (REC-2) and his legacy PA count includes
   `truncated_pa` (TP-1). A shop without the house kernel publishes one of those three versions without knowing it.
3. **Level change, not % change.** The client asked. A rate's % change divides by its own base, so a 1-point chase move (≈ 3%) and a 5-point whiff
   move (≈ 20%) look 7× apart for a 5× difference, and pitches-per-PA sits on another scale entirely. We chart points, colour by the AS-1 call, and
   keep P/PA in its own row with its own unit.
4. **The fit question is pre-registered.** "Another lefty bat" becomes PL-1 against Phillies left-handed hitter-seasons, decided before it is computed.

## Product types explored
| # | Form | The part of the story it owns | Bid |
|---|---|---|---|
| P1 | Reader report (md → PDF, scouting-report voice) | bottom line, chapters, graded notebook, caveats | **Build (hero)** |
| P2 | Interactive dashboard (hand-built page, plotly via `render.plotly_script_tag()`) | season inspector, cumulative lines, context scatter, approach, platoon, hand × group, spray | **Build** |
| P3 | Notecard / Artifact | one-glance card | Not bid (not requested; offered in the reply) |
| P4 | Pitch-type grain | "without inflating": cells fall under 30 PA per hand × type per season | **Not bid**, backlog BL-1 with the cell census as evidence |

## Scope
**In:** kernel, build, receipts, EDA to file, HP grades, AS-1/FS-1/ST-1/PL-1/SH-1/KP-1/WR-1, VS-1/BT-1/pull-air context, 9 figures, PDF, dashboard,
harness, `00`–`07`, README, contract, ledger patch.
**Out:** defense (accepted), contract or market-value advice (CI-1 only), WAR / OPS+ / RBI (carry-ins only), projections (no ML: nothing is forecast),
medical inference, MLB-wide ranks (no league log in the plane), the client's notebook (not edited).

## Price
**Basis:** UC67 actuals (≈ 250k / 29 min) and its rule for the next hitter recap with PDF + dashboard (≈ 255k / 40 min).
**Up** for a non-Phillies subject (new loader + TP-1 on a second source), 15 HP rows with IX-1 reproduction, three pools (≥ 250 PA, LHB vs LHP, 2020–26
sensitivity), seven new/generalized objects. **Down** for no parent UC to score and no new game table (UC67's GW-1 cost).
T0 is sunk at bid time (two-plane recon, house-format card, three skills, K61/K67 chain probe, IX-1 reproduction, web carry-ins): ≈ 120k on the turn log.

| Phase | Tokens | Minutes |
|---|---|---|
| T0 intake, recon, house format, carry-ins, env (ENV-3 again), client-frame reproduction, BID (**sunk**) | 120k | 13 |
| T1 kernel + build + receipts + HP | 55k | 10 |
| T2 figures (9) + brand + render QA | 45k | 9 |
| T3 dashboard | 20k | 5 |
| T4 report + PDF | 20k | 5 |
| T5 harness + DQ + certification | 20k | 5 |
| T6 `00`–`07`, README, contract, ledger patch | 40k | 10 |
| D defect discovery (always priced) | 15k | 4 |
| **BID** | **≈ 335k** | **≈ 61 min** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85% in / 15% out) ≈ **$5.4**, band **$4.5–7.0**. Read as API-equivalent value; Cowork bills subscription usage.
**De-scope options priced:** report only, no dashboard (−20k / −5 min) · drop the three threads (−15k / −4 min) · no harness (not offered: it is what makes the numbers ours).

**Competitive position.** A kernel-less shop re-derives wOBA weights by season, the PA / AB / OBP rules, the hitter pool, the platoon pool and the
field geometry (≈ 150k more), and inherits three traps: the client's quoted .556 / 16.5% / 64 G, his PA-denominated OBP (which would "confirm"
HP-03 for 2022: .300), and a 527-PA 2026. It would answer "% change or level change" with a preference, not a reason, and it would call Varsho a
platoon risk (or not) without a population.

## Assumptions, exclusions, carry-ins
- Regular season for every rate; postseason 2023 and 2025 in their own ledger with denominators.
- Entity lock by MLBAM id (662139), never by name.
- Every superlative names its population and n; ranks are Phillies-frame, never MLB-wide.
- Carry-ins labelled at every use and never computed on.
