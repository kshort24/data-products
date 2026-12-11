# BID: Trea Turner's 21 errors in 2026: an error ledger, a forensic reconciliation, and the infield-defense context around it

**Status:** FILED 2026-12-11 13:43 ET · **AWARDED by RFP rule (treat as winner)** · delivery and actuals in `07` §5.
**Bidder:** the data product organization (`data-product-owner`, bidding for all seven departments) · **Human DPO:** Kellen Short
**ID reservation:** UC **#71** · contract `uc-def-003` · build `dp_uc71` · folder `uc-def-003-turner-2026-errors-001`
**Collision check (13:42 ET):** the UC70 ledger patch reserves "next: UC #71 / dp_uc71" (pps `uc-pps-043` · pos `uc-pos-030` · cat `uc-cat-003`). The `def` stream is not
listed there; its last id is `uc-def-002` (Layer-1 hold, 2026-07-09), so this is **`uc-def-003`**. No `dp_uc71*` in the MLB root or `out/`; no `uc-def-003` folder;
no `dp_uc71` / `uc-def-003` string in either plane outside the UC70 reservation line.

## The ask
An exploratory infield-defense read built on one fact (**21 errors in 2026**) and three client claims about where those errors live in the data:
1. *"19 of them can be identified within the statcast data by filtering on the des column for a string containing 'error by shortstop Trea Turner'."*
2. One more, *"a throw down to second in Miami toward the end of July during the first inning of a Zack Wheeler start"*, *"is in the statcast data too."*
3. A pickoff throwing error *"in New York on June 26th"* is *"not in the statcast data."*

Plus: take inspiration from the November 2025 notebook's infield-defense functions; **frame and contextualize** the defense; respect the shift (pre-2023, a left-handed
hitter's ball "to shortstop" may have been fielded by a third baseman, and vice versa); MLB data plane; `00`–`07` receipts here; scouting-report voice.

The organization reads the buyer's question as: **what kind of errors were they, were they bad luck or a bad season, what did they cost, and where does 2026 sit
in his own and the Phillies' shortstop history, measured on a frame that the shift has not bent?**

## Layer 1: what the scoping found (`use-case-validator`, `source-system-profiler`, `domain-steward-proxy`)
| Gap | Finding | Resolution |
|---|---|---|
| **G-1 the 19** | T0 probe: the client's exact string (case-insensitive, regular season, Phillies pitching) returns **17** plays, plus 1 spring-training play (2026-03-19 vs TB). | Graded as HP-01 (below). The org will test whether a looser two-condition filter (`error` and `shortstop Trea Turner` anywhere in `des`) explains 19, and say which two rows that admits. |
| **G-2 the Miami play** | Found: 2026-07-27 @MIA, bottom 1, Wheeler, AB 8 pitch 1 (called strike to Hernández). Otto Lopez on 1st, 1 out; on that pitch he disappears from the bases and the batting score goes 0 → 1. No `des` text exists for it: it lives only in the **base-out state**. | Becomes the seed for **GS-1**, a game-state detector. The client remembered "runner advanced"; the data says he **scored**. Reported as a correction, not a contradiction (the run is the advance plus the error). |
| **G-3 the New York pickoff** | No `des`; the house log does carry a mid-PA 1st→2nd runner move in the 2nd inning (AB 16, between pitches 3 and 4) with Turner at SS. | Carry-in (client). The state change is printed as the "footprint" candidate, never counted. |
| **G-4 the arithmetic** | 17 (`des`) + 1 (Miami, game state) + 1 (New York, carry-in) = **19 of 21**. Two errors are unaccounted. | **RC-1** reconciliation table with an explicit "unaccounted" row; GS-1 and SC-1 produce *candidate* lists for the two, labelled candidates and never added to the count. |
| **G-5 "21"** | Not in the data plane. | Carry-in CI-1 (21, most in MLB; Statcast OAA −10, his career low). |
| **G-6 OAA** | No tracking (positioning, reaction, route, sprint speed) in the plane. | The notebook's neighbor method is ported as **XO-1** and named "expected outs (neighbor proxy)", **never OAA**. UC#4 / UC-DEF-001 anti-drift rule. |
| **G-7 the shift** | Pre-2023, shifted alignments move fielders across the bag; `hit_location` names the fielder, not the zone. Turner's Phillies years are 2023–26 (post-ban), so *his* frame is mostly clean; the **comparison pool (2015–22 Phillies shortstops) is not**. | **SH-1** measures the bend (share of SS-credited grounders right of 2B, and SS-zone grounders taken by 3B, by era × batter side). Rates compare on the **post-ban frame** first; pre-ban printed as a sensitivity on Standard alignment only. |
| **G-8 "chances"** | Official chances (PO + A + E) are not in the plane. | **ER-1** denominator = regular-season batted balls credited to the SS (`hit_location == 6`) with the subject at `fielder_6`. Called "SS-credited balls", never "chances". |
| **G-9 sibling UC** | `uc-def-002` (Defensive Lapse Accountability Card) is on hold over OD-2 "error cross-referencing". | EC-1 + GS-1 + RC-1 are offered as an answer to OD-2 (escalation E-3). Not a ruling on `uc-def-002`. |

## Data position (verified at bid time)
| Check | Result |
|---|---|
| House log | `data/phillies/phils_2015..2026.parquet`; 2026 runs 2026-03-01 → 2026-10-01 (anchor), 162 regular-season games, both roles |
| Entity lock | MLBAM **607208** (Turner) at `fielder_6`; 154 of 162 games with him at SS on Phillies-pitching rows |
| Columns | `des`, `events`, `hit_location`, `hc_x/hc_y`, `if_fielding_alignment`, `fielder_3..6`, `on_1b..3b`, `bat_score`, `post_bat_score`, `delta_run_exp`, `estimated_ba_using_speedangle`, `launch_speed/angle`, `hit_distance_sc`: all in the K58 column set |
| Key | `game_pk, at_bat_number, pitch_number`: 0 duplicates in 2026 |
| Environment | ENV-3/5/6/7 at T0: `cd /tmp`, `HOME=/tmp/kh71`, `TMPDIR` session-owned, `requirements-render.txt` installed; ENV-8 (foreground, ≤175 s) |

**Carry-ins (labelled at every use, never computed on):** CI-1 21 errors, most in MLB, Statcast OAA −10, the lowest of his career; Dombrowski says he opens 2027 at SS but
must improve (ClutchPoints, Dec 2026) · CI-2 15 errors through 7/20 (the Dodgers game, his 200th HR, "four miscues", one charged), against 8 in all of 2025
(Inquirer; NBC Philadelphia; MLB.com) · CI-3 his **20th** error came 8/24 at Seattle (NBC Sports) · CI-4 the 6/26 New York pickoff throwing error (client) ·
CI-5 the 7/27 Miami play narrative (client) · CI-6 manager change early in the season; Mattingly interim (Yardbarker; MLB.com).

## Pre-registration (filed 13:43 ET)
**Disclosure (what the organization saw before filing).** A T0 probe printed: the 32 `des` strings in 2026 that contain "Trea Turner" and "error" with game type and role;
the 17 / 1 count above; the full bottom-1st of 2026-07-27 @MIA; a first pass of the GS-1 logic on 2026 (7 mid-PA transitions with a runner moving ≥ 2 bases or
scoring from 1st/2nd, 6 with Turner at SS; the 6/26 2nd-inning 1st→2nd move); a count of 2026 errors by Phillies fielder parsed from `des`; the carry-ins.
**Not computed:** any rate, any pool, any season other than 2026, XO-1, SH-1, CL-1, RV-1, SC-1, and any figure.

**EC-1 error attribution (new).** An error is charged to shortstop *S* on a play when the play's terminal-row `des` matches `(?i)error by shortstop` **and** `fielder_6 == S`
on that row. Regular season, Phillies pitching. Name-parse cross-check: the parsed name must equal S's house name on every row (DQ).
**HP-01 (the client's "19").** CONFIRMED if EC-1 returns 19; otherwise **PARTLY** if a stated filter variant reproduces 19 and the extra rows are errors charged to other fielders;
**NOT CONFIRMED** otherwise.
**HP-02 (Miami "in the data").** CONFIRMED if GS-1 flags 2026-07-27 bottom 1 with Turner at SS. **HP-03 (New York "not in the data").** CONFIRMED if no `des` row
records it; the base-state footprint is printed either way.
**GS-1 game-state detector (new).** For consecutive pitches within one PA (Phillies pitching, regular season), flag a transition when a runner advances ≥ 2 bases, or scores from
1st or 2nd, with no ball in play. Candidates only; GS-1 never charges an error.
**RC-1 reconciliation.** 21 (CI-1) = EC-1 + GS-1-confirmed-by-client + carry-in + **unaccounted**. Unaccounted is printed, with CI-2 / CI-3 used to bound *when* each missing
error happened (before 7/20; after 8/24).
**SC-1 scoring-change candidates (new, descriptive).** Turner-at-SS plays scored as hits on balls credited to SS whose XO-1 out probability is ≥ 0.75, in the window RC-1 leaves open.
**ET-1 taxonomy.** Kind (fielding / throwing / missed catch, from `des`), play type (batted ball: routine grounder, fielder's choice, force / DP pivot, runner-advance error on a hit;
non-batted ball), throw target where stated.
**ER-1 error rate.** EC-1 errors per 100 SS-credited balls. Placed in (a) Turner 2023–26 and (b) Phillies SS-seasons 2015–26 with ≥ 150 SS-credited balls. Primary frame:
post-ban 2023–26; sensitivity: all years. "Worst" claims name the pool and n.
**XO-1 expected outs (inherited by extraction from `November 2025.ipynb`).** `find_similar_hits` verbatim (EV ±2 mph, LA ±1°, distance ±5 ft) on the notebook's population:
regular-season ground balls, Standard alignment, SS zone `−75 ≤ loc_x ≤ 0`; comp pool = the same zone in the house log (both roles, all years) **excluding the subject**;
out events = the notebook's list. Expected outs = Σ neighbor out frequency on balls the subject fielded (`hit_location == 6`). Two deviations from the notebook, both printed:
(i) house log only (the notebook added `nphl` opponent files); (ii) a ball with fewer than **10** neighbors gets no estimate (the notebook divided by zero). Per-error out
frequency classes, pre-registered: **routine ≥ 0.75**, **makeable 0.60–0.75**, **tough < 0.60** (the notebook's own 0.6 and 0.75 cuts).
**SH-1 shift bend.** Share of `hit_location == 6` grounders with `loc_x > 0`, and share of SS-zone grounders credited to 3B, by era (2015–22 vs 2023–26) × batter side.
"The shift bends the pre-ban pool" is **CONFIRMED** if pre-ban LHB rows differ from post-ban LHB rows by ≥ 5 points on either share.
**CL-1 cluster.** The busiest 14-day window of EC-1 + GS-1 errors, tested by Monte Carlo (10,000 seasons, errors re-dealt to SS-credited balls in proportion to volume).
p < .05 → **a real cluster**; otherwise **within chance**.
**RV-1 run cost (descriptive).** Statcast `delta_run_exp` on the error play (an error play's run value as recorded, not the counterfactual out) and runs scored by the
opponent from the error play to the end of the inning (the unearned-run proxy; not official earned/unearned).

A bar changed after publication is a breaking change (`version-controller`).

## Why this shop wins
1. **It reconciles before it analyzes.** The client's "19" is tested, not inherited; the missing two are bounded in time with public carry-ins and hunted with a detector the house did not have.
2. **It reads the base state, not just the text.** The Miami play has no words in the data. GS-1 finds plays like it league-season-wide, which is also the missing piece of `uc-def-002`.
3. **Inherit, don't re-derive.** `dp_uc67_kernel` (K67 → K61 chain: `load_house`, TP-1, PA-L1 `derive_loc`, `field_outline`, `PITCH_KEY`) and the client's own notebook functions, extracted verbatim and sha-pinned (IX-1).
4. **The shift is measured, not assumed away.** The comparison frame is chosen by SH-1's result, not by habit.
5. **It will not call a neighbor proxy OAA.**

## Product types explored
| # | Form | Owns | Bid |
|---|---|---|---|
| P1 | Reader report (md → PDF, scouting-report voice) | bottom line, the ledger, reconciliation, taxonomy, context, cost, caveats | **Build (hero)** |
| P2 | Interactive error map (house shell, plotly via `render.plotly_script_tag()`) | every 2026 error on the field with hover detail, over all SS-credited balls | **Build (light)** |
| P3 | Error ledger CSV (one row per error, 21 rows, with source class) | the reusable object | **Build** |
| P4 | League-wide shortstop error rates | needs a league pull | Not offered (no league log) |

## Scope
**In:** kernel, build, receipts, EDA to file, EC-1/GS-1/RC-1/SC-1/ET-1/ER-1/XO-1/SH-1/CL-1/RV-1, HP-01..03, ~7 figures, PDF, interactive map, harness, `00`–`07`, README,
contract, ledger patch. **Out:** OAA/DRS replication, positioning, arm strength, video tagging, MLB-wide ranks, roster or position-change advice (CI-1 only), the client's notebook (not edited).

## Price
**Basis:** UC70 (361k / 76 min bid) and UC69 actuals (≈ 240k / 36 min). **Down:** no forecast module, one subject-season. **Up:** first built `def` product (no `def` kernel to
inherit), a new detector (GS-1), a neighbor search ported from a notebook, the shift audit.
T0 is sunk at bid time (two-plane recon, notebook read, skill load, env, T0 probe, web carry-ins): ≈ 110k on the turn log.

| Phase | Tokens | Minutes |
|---|---|---|
| T0 intake, recon, env, T0 probe, carry-ins, Layer-1 scoping, BID (**sunk**) | 110k | 11 |
| T1 kernel + build + receipts + HP + EDA | 50k | 12 |
| T2 figures (~7) + brand + V1–V7 audit | 35k | 8 |
| T3 interactive error map | 10k | 3 |
| T4 report + PDF | 18k | 6 |
| T5 harness + DQ + certification | 15k | 5 |
| T6 `00`–`07`, README, contract, ledger patch | 35k | 9 |
| D defect discovery (always priced) | 12k | 4 |
| **BID** | **≈ 285k** | **≈ 58 min** |

**Token credits** at list ($10/M in, $50/M out; ≈ 85% in / 15% out) ≈ **$4.6**, band **$3.7–5.5**. API-equivalent value; Cowork bills subscription usage.
**De-scope options priced:** no interactive map (−10k / −3 min) · no PDF, markdown only (−6k / −2 min) · no harness (not offered).

**Competitive position.** A shop without the house kernel rebuilds the loader, coordinates and field geometry (≈ 60k more). A shop that takes the client's string at face value
reports 19 "identified" errors, two of which are Bohm's and Sosa's if the looser filter is what produced the count, and never finds the base-state footprints. A shop that
compares Turner's error rate with 2017 Freddy Galvis without auditing the shift compares two different jobs.

## Assumptions, exclusions, carry-ins
A-1 regular season only (spring and postseason in their own ledger) · A-2 SS-credited balls stand in for chances · A-3 XO-1 is a neighbor proxy from Phillies games only ·
A-4 earned/unearned status is not in the plane; RV-1 is a proxy. Entity lock by MLBAM 607208. Every superlative names its population and n; ranks are Phillies-frame, never MLB-wide.
Carry-ins labelled at every use and never computed on.
