# BID: Gleyber Torres acquisition read: "Who will Gleyber the hitter be?" (offense only), PDF + interactive dashboard

**Status:** FILED 2026-12-04 00:52 ET · **AWARDED by RFP rule (treat as winner)** · delivery and actuals in `07` §5.
**Bidder:** the data product organization (`data-product-owner`, bidding for all seven departments) · **Human DPO:** Kellen Short
**ID reservation:** UC **#69** · contract `uc-pos-028` · build `dp_uc69` · folder `uc-pos-028-torres-acquisition-001`
**Collision check (00:51 ET):** the UC68 ledger patch (uc-pos-027, 2026-12-01) reserves "next: UC #69 / dp_uc69 · pos `uc-pos-028`". No `dp_uc69*` in the MLB
root or `out/`; no `uc-pos-028` folder (`uc-pps-028` is a different stream); no `dp_uc69` / `UC #69` string in either plane outside that reservation.

## The ask
The client calls it "weakly fleshed out". Three openings and a working hypothesis:
- *Openings:* how he hits left-handed pitching; how his approach changed the last two years; his swing decisions. Asides in the code: bat speed, velocity.
- *Hypothesis (client, before any governed number):* **"High OBP but limited SLG. Limited chase. Does he crush lefties? Meh."**
- *Code:* three cells on `nphl[nphl.player_name == 'Torres, Gleyber']` (season × stand, career × pitcher hand, vs LHP × season) on legacy functions.
- *Standing:* MLB data plane; receipts `00`–`07` here; scouting-report voice; PDF; dashboard "if it makes sense"; other additions at the org's discretion.

The organization reads the buyer's question as the Varsho question one signing later: **the Phillies signed him on 2026-11-30 (CI-1); what kind of
hitter arrives?** The client's one-line hypothesis is graded, not assumed.

### Client questions → chapters
| Q | Question | Primary evidence |
|---|---|---|
| Q1 | Who has he been, season by season? | season panel 2018–26 (id-locked, regular season) + WR-1; cumulative OBP and SLG by PA |
| Q2 | "High OBP but limited SLG" | **OS-1** on the DET years (2025–26 pooled) in Phillies hitter-seasons 2015–26 (≥ 250 PA), per-year ranks beside |
| Q3 | "Limited chase", and "how his approach changed the last two years" | **LC-1**; **AS-1** 2025, 2026, 2025–26 vs 2022–24; **DS-1** selective or passive |
| Q4 | "Something about his swing decisions" | **SD-1** swing / take by zone region (house K59 geometry) with batter-side run value per 100 pitches |
| Q5 | "Does he crush lefties? Meh." | **CR-1** vs Phillies right-handed hitter-seasons vs LHP, by season, by era |
| Q6 | "How has his bat speed been? How does he handle velo?" | **BT-1** 2024–26 (+ **BS-1** Welch call 2026 vs 2024), EV90 / hard-hit context, **VS-1** fastballs ≥ 95 mph |

## Data position (verified at bid time)
| Check | Result |
|---|---|
| Subject file | `data/opponents/gleyber.parquet`, written 2026-11-30 23:03 (client pull), 20,260 pitches, 2018-04-22 → 2026-09-22 |
| Entity lock | MLBAM **650402**, bats R; one batter id in the file; the name is used only to reproduce the client frame |
| Opponent-file exposure | 61 parquets carry his id (60 team/pitcher files, 1,442 rows; all expected to de-dupe into `gleyber.parquet` on PITCH_KEY: checked at T1, DQ EN-3) |
| Game types | R 19,270 · postseason 2018–25 (D/L/W/F) 990, own ledger, never in a rate |
| Teams in the log | NYY 2018–24 · DET 2025–26 |
| Anchor | last regular-season game 2026-09-22 (house anchor 2026-10-01 not exceeded) |
| `truncated_pa` (TP-1) | 7 rows (2021 1 · 2022 3 · 2024 2 · 2025 1); TP-1 frame rule applied (K67), so governed PA exclude them; the client's legacy frame counts them |
| Bat tracking | `bat_speed` on 19.8% / 42.4% / 39.8% / 41.6% of pitches 2023–26 (2023 partial; read BT-1 from 2024) |
| Pool | house log `pos` 2015–26 (K67 `load_house`), as UC68 |
| Environment | ENV-3 again (pip `TMPDIR`); **ENV-6 (new)**: `/tmp/khome` from the UC68 session is owned by another uid, so `HOME=/tmp/kh69` this session; ENV-5 (`cd` outside the mount) applied |

**Carry-ins (labelled at every use, never computed on):**
CI-1 one year, $12M with the Phillies, 2026-11-30 (Inquirer; ESPN via ClutchPoints) · CI-2 2026 with Detroit: ".727 OPS in 420 plate appearances", "limited
by injuries" (Inquirer) · CI-3 2026: 18.9% chase rate and 13.5% walk rate (Inquirer) · CI-4 9.1% walk rate with the Yankees 2018–24, a skill "developed
considerably over the past two seasons with the Detroit Tigers" (NBC Sports Philadelphia) · CI-5 Phillies lineup described as left-handed-heavy (Metro
Philadelphia via Digg); Varsho (L) signed the same day (UC68) · CI-6 Alec Bohm signed with Kansas City; Torres projected at second base, Stott at third
(Flashscore, Tixel). **No medical inference:** CI-2 "limited by injuries" is a reported fact; the log shows results, not causes.

## Pre-registration (filed 00:52 ET)
**Disclosure (what the organization saw before filing).** A T0 probe printed the governed season line by year (PA, BA, OBP, SLG, wOBA, xwOBA, hard-hit,
barrel, EV p90, HR), games, team, bat-speed coverage. Public carry-ins CI-1..CI-6 (CI-3 and CI-4 contain chase and walk numbers). **Not computed:**
any pool rank or percentile, chase / swing / whiff / zone / BB% / K% from the log, any zone-region cell, any platoon cell, bat speed values, VS-1, WR-1.
Legs that rest on seen numbers are labelled *seen*; legs that rest on a carry-in are *carry-in-seen*.

**Eras.** `2018-21` (early NYY) · `2022-24` (**baseline**: the three seasons before Detroit, 1,909 PA) · `2025` · `2026` · `DET` = 2025–26 pooled
(the client's "last two years"). Why not "all other years": the early seasons include the 2019 38-HR season and the 2020 60-game season, and a
"what changed" baseline should be the hitter he was just before the change. **Sensitivity:** 2018–24 (the whole Yankee career, the frame CI-4 uses), printed beside.

**AS-1 (inherited, UC68).** Each approach rate, period vs baseline, pooled two-proportion z on house numerator / denominator; |z| ≥ 1.96 CHANGED ·
1.0 ≤ |z| < 1.96 LEANS · else SAME; P/PA by Welch t on the same thresholds. Level change in points, never % change.

**OS-1 on-base profile ("High OBP but limited SLG"; new).** DET line (2025–26 pooled) inserted into Phillies hitter-seasons 2015–26 with ≥ 250 PA (KP-1;
his seasons are not in the pool). Leg A: OBP percentile ≥ 75. Leg B: SLG percentile ≤ 50. Both → **CONFIRMED** · one → **PARTLY** · none → **NOT
CONFIRMED**. Per-season ranks printed beside, never the call. *Values seen (OBP .358 / .364, SLG .387 / .363); pool positions unseen.*

**LC-1 limited chase (new).** DET-era governed chase rate (swings at typed pitches with `zone` > 9 / typed pitches with `zone` > 9, the house rule)
placed in the same pool, lower is better. House percentile (share of pool seasons that chase more) ≥ 75 → **CONFIRMED** · ≥ 50 → **PARTLY** · else
**NOT CONFIRMED**. *Carry-in-seen (CI-3: 18.9% in 2026); governed value and pool unseen.*

**DS-1 discipline shift: selective or passive? (new).** DET vs 2022–24 on AS-1 calls. Gate L0: chase rate down, ≥ LEANS; if not met → **NO SHIFT**.
Then L1 heart swing rate (K59 `zone_region` = heart) *not* CHANGED down · L2 BB% up, ≥ LEANS (*carry-in-seen*, CI-3/CI-4) · L3 K% *not* CHANGED up.
3 legs → **SELECTIVE** (sharper eye, same aggression on strikes) · 2 → **MOSTLY SELECTIVE** · ≤ 1 → **PASSIVE**. 2025 and 2026 called separately beside.

**SD-1 swing decisions by zone region (new, descriptive).** K59 `zone_region` on per-pitch geometry (heart / edge_in / edge_out / waste; one ball width
either side of the rulebook edge). Per era × region: pitch share, swing rate, whiff rate, and **decision run value per 100 pitches** = 100 × Σ
`delta_run_exp` / pitches in the region, split swing vs take, batter's side (+ is good for Torres). No verdict; out-of-zone (edge_out + waste) swing rate
and heart swing rate placed in the Phillies pool where the house log carries the geometry.

**CR-1 does he crush lefties? (new; right-handed mirror of PL-1).** Pool: Phillies right-handed hitter-seasons 2015–26 with ≥ 50 PA vs LHP. Leg A: Torres
2018–26 pooled xwOBA vs LHP above the pool median. Leg B: his split gap (xwOBA vs LHP − vs RHP) above the pool median gap (pool seasons with ≥ 50 PA vs
LHP and ≥ 150 vs RHP). Both → **CRUSHES** · one → **PARTIAL ("meh")** · none → **NO**. DET-only line printed as a sensitivity, never the call. wOBA beside.

**BS-1 bat speed trend (new, uses AS-1's Welch arm).** Mean bat speed per tracked swing, 2026 vs 2024 (first full-coverage year), Welch t on the AS-1
thresholds; 2025 vs 2024 beside. Plus the KP-1 percentile of each year's mean among Phillies hitter-seasons with ≥ 250 PA that year. Descriptive; no cause.

**Inherited, descriptive:** WR-1 wRC+ (park-unadjusted, not FanGraphs) · VS-1 fastballs ≥ 95 mph (K57 cut 94.9) by era · K56 pull-air · KP-1 ranks.

A bar changed after publication is a breaking change (`version-controller`).

## Claims graded (HP rows; bars set here)
| HP | Claim (client) | Bar | Status |
|---|---|---|---|
| HP-01 | "High OBP" | OS-1 leg A met on the DET line | values seen, rank unseen |
| HP-02 | "but limited SLG" | OS-1 leg B met on the DET line | values seen, rank unseen |
| HP-03 | "Limited chase" | LC-1 = CONFIRMED | carry-in-seen |
| HP-04 | "Does he crush lefties? Meh." | CR-1 = PARTIAL or NO (the client's "meh") | unseen |
| HP-05 | the three notebook cells | reproduced with the client's own legacy functions (IX-1) on the client frame; every gap to the governed number explained | n/a |

## Why this shop wins
1. **Inherit, don't re-derive.** `dp_uc68_kernel` (K68: load_subject, AS-1, PL-1, WR-1, KP-1 insert, IX-1 client frame) over the 27-file K67 chain, plus K59's
   zone geometry (`zone_region`, K8 edge band) for swing decisions. The new work is five small rules, not a new stack.
2. **The client's frame has three known traps on this player:** seven `truncated_pa` rows (TP-1) the legacy `nresults` counts as PA; its OBP denominator
   (REC-2); and `mu_bat_speed` averaged over every pitch row that carries a value, which mixes in non-competitive and bunt swings with no floor. A shop
   without the house kernel prints those.
3. **"Selective or passive" is a real question for a walk-rate jump.** BB% can rise because a hitter stopped chasing or because he stopped swinging at
   strikes. DS-1 separates them with the heart region, filed before it is computed.
4. **"Crush lefties" gets a population.** CR-1 places him among Phillies right-handed hitters vs LHP, decided before it is computed, with the DET-only sensitivity.

## Product types explored
| # | Form | Owns | Bid |
|---|---|---|---|
| P1 | Reader report (md → PDF, scouting-report voice) | bottom line, chapters, graded hypothesis, code review, caveats | **Build (hero)** |
| P2 | Interactive dashboard (hand-built page, plotly via `render.plotly_script_tag()`, UC68 shell) | season inspector, cumulative lines, context scatters, zone-region decisions, platoon | **Build** |
| P3 | One-glance notecard | the five-line answer | Not bid (offered in the reply) |
| P4 | Pitch-type grain vs LHP | small cells: carried to backlog with a census if cells < 30 PA | Census only |

## Scope
**In:** kernel, build, receipts, EDA to file, HP grades, OS-1/LC-1/DS-1/SD-1/CR-1/BS-1 + inherited AS-1/WR-1/VS-1/KP-1, 9 figures, PDF, dashboard,
harness, `00`–`07`, README, contract, ledger patch. **Out:** defense (second base fit), contract or market value (CI-1 only), projections (nothing is
forecast), medical inference, MLB-wide ranks (no league log in the plane), the client's notebook (not edited).

## Price
**Basis:** UC68 actuals (≈ 270k / 30 min) and its rule for the next acquisition read with PDF + dashboard (≈ 280k / 40 min).
**Up:** a second kernel family (K59 geometry, new pins), two new pools (RHB vs LHP; zone-region rates), nine seasons instead of seven, 61 files to de-dupe
in the client frame. **Down:** four HP rows instead of fifteen, no client charts to rebuild, no spray chart, the dashboard shell and narrative pattern carry.
T0 is sunk at bid time (two-plane recon, UC68 package and code read, skill, env, T0 probe, web carry-ins): ≈ 115k on the turn log.

| Phase | Tokens | Minutes |
|---|---|---|
| T0 intake, recon, env (ENV-3/5/6), T0 probe, carry-ins, BID (**sunk**) | 115k | 12 |
| T1 kernel + build + receipts + HP | 45k | 8 |
| T2 figures (9) + brand + V1–V7 audit + render QA | 45k | 8 |
| T3 dashboard | 12k | 3 |
| T4 report + PDF | 15k | 4 |
| T5 harness + DQ + certification | 12k | 4 |
| T6 `00`–`07`, README, contract, ledger patch | 30k | 8 |
| D defect discovery (always priced) | 12k | 4 |
| **BID** | **≈ 286k** | **≈ 51 min** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85% in / 15% out) ≈ **$4.6**, band **$3.8–6.0**. API-equivalent value; Cowork bills subscription usage.
**De-scope options priced:** report only, no dashboard (−12k / −3 min) · drop SD-1 zone regions (−15k / −5 min) · no harness (not offered).

**Competitive position.** A kernel-less shop rebuilds wOBA weights by season, the PA / AB / OBP rules, the hitter pool, zone geometry and the platoon pool
(≈ 150k more) and inherits the client frame's 7 extra PA, its OBP denominator and a bat-speed mean over unfiltered rows. It answers "limited chase" with
CI-3's 18.9% and no population, and it reads a walk-rate jump as better discipline without asking whether he stopped swinging at strikes.

## Assumptions, exclusions, carry-ins
Regular season for every rate; postseason in its own ledger. Entity lock by MLBAM 650402. Every superlative names its population and n; ranks are
Phillies-frame, never MLB-wide. Carry-ins labelled at every use and never computed on.
