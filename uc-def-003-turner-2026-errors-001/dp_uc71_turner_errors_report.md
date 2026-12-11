# Infield Defense Review: Trea Turner's 21 errors (2026)
### Phillies Defense · season review · Citizens Bank Park and road · prepared 2026-12-11 · the error ledger, found and explained

**Prepared for:** infield coach / manager / front office / Kellen, offseason defensive review

**Subject:** Trea Turner, SS, #7 · MLBAM 607208 · 154 of 162 regular-season games at shortstop · 463 balls credited to him at SS

**Governance:** Use Case #71 (`uc-def-003`), first built product in the Phillies Defense stream. Loader, coordinates and field geometry inherited from
`dp_uc67_kernel`; `find_similar_hits` and `defensive_metrics` extracted verbatim from your `November 2025.ipynb` (IX-1, sha-pinned). New, provisional:
EC-1, GS-1, RC-1, SC-1, ET-1, ER-1, XO-1, SH-1, CL-1, RV-1 (specs filed in the BID before computing). XO-1 is a neighbor proxy, **not OAA**.

> **Read this first: data window and sample sizes.**
> • House Statcast log, regular season only, Phillies on defense. 2026 runs to 2026-10-01 (anchor). Spring and postseason are excluded; neither holds a Turner error.
> • "21" is not in the data. It is a carry-in (CI-1), as are 15-through-7/20 (CI-2), the 20th on 8/24 (CI-3) and the New York pickoff (CI-4).
> • "SS-credited balls" means Statcast `hit_location = 6` with Turner at shortstop. It stands in for chances; it is not PO + A + E.
> • Counts from the play text (`des`) are the scorer's call **at the time**. Official totals absorb later scoring changes, in both directions.
> • Small samples are labelled where they appear: 18 located errors, 10 with a neighbor estimate, 13 Phillies shortstop seasons in the comparison pool.

---

## Bottom line

1. **Nineteen of the 21 are on the page.** 17 are named in the play text, **1 lives only in the base state** (Miami, 7/27: the runner
   scored, he did not just advance) and 1 is your New York pickoff. Two are missing: **one on or before 7/20 and one between 7/21 and 8/24**. Your
   "19" is the text filter loosened to `error` plus `shortstop Trea Turner` anywhere, which also picks up an Alec Bohm error and an Edmundo Sosa error.
2. **They were ordinary plays.** 9 of the 10 errors with a neighbor estimate were balls that are outs at least 75% of the time,
   and 14 of 17 batted-ball errors carried a 1 − xBA of .75 or more. His error rate on routine balls was
   **4.7 per 100**, the worst of his four Phillies seasons (2.3 in 2025). 7 of the 19 were throws,
   including 2 on double-play pivots.
3. **By rate, 2026 was not his worst season. The total was raised by volume.** 17 text-named errors on 463 balls is
   **3.7 per 100**, 6th of 13 Phillies shortstop seasons since 2015. At the official 21 it is 4.5,
   level with his own 2023 (4.7) and 2024 (4.6) and below Gregorius in 2021 (5.9).
   He played 154 games at short.
4. **Range also slipped, beyond the errors.** On every shortstop-zone grounder hit while he played short, the left side converted
   **-18 outs against neighbor expectation** (493 balls), the worst of his four seasons. Statcast's own
   number points the same way: OAA −10, his career low (CI-1).
5. **July was not a separate slump.** 6 of the 18 located errors came in July, including 5 in 14 days (7/16–7/29). Spread at random across
   his season, a 5-error fortnight happens about **34% of the time** (p = 0.34). The streak is consistent with a season of
   unreliable hands. It was costly: 6 errors were followed by runs, **18 in all**, including
   6 after the 07-06 pivot throw at Kansas City.

## 1 · The ledger: finding all 21
![F1](figures/dp_uc71_f1_ledger_timeline.png)

| Source | Errors | How it is found |
|---|---|---|
| Named in the play text (EC-1) | **17** | `des` names "error by shortstop" on the play's last row and Turner is the `fielder_6` on that row |
| Base state only (GS-1) | **1** | Miami 7/27, bottom 1: a runner leaves first and a run scores on a pitch with no ball in play |
| Carry-in | **1** | New York 6/26 pickoff (client) |
| **Unaccounted** | **2** | one on or before 7/20 (15 official vs 14 found), one 7/21–8/24 (5 official vs 4 found) |
| Official (CI-1) | 21 | |

**Your three claims, graded.**

- **HP-01, "19 can be found by filtering for 'error by shortstop Trea Turner'": PARTLY.** The exact string returns 17
  (case does not matter). Nineteen comes back if the filter is `error` and `shortstop Trea Turner` anywhere in the text; the two extra rows are not
  his errors: *2026-09-25: Chandler Simpson reaches on a throwing error by third baseman Edmundo Sosa. Chandler Simpson out at 2nd, second baseman Bryson Stott to shortstop Trea Turner. | 2026-05-20: Blake Dunn reaches on a missed catch error by first baseman Alec Bohm, assist to shortstop Trea Turner. Nathaniel Lowe to 3rd.*
- **HP-02, the Miami play "is in the statcast data too": CONFIRMED, with one correction.** No text records it. GS-1 finds it on
  2026-07-27 AB 8, pitch 1 (called strike with Wheeler, Zack pitching):
  the runner on first is gone after the pitch and **a run scores** (moves 1->H). You remembered the runner advancing; he came home.
- **HP-03, the New York pickoff "is not in the statcast data": CONFIRMED for the text.** The base state carries a footprint: in the 2nd inning
  (AB 16, between pitches 3 and 4) a runner moves
  from first to second with no ball in play. That is consistent with a pickoff throw getting away, or with a steal. It is printed, not counted.

**Hunting the missing two.** GS-1 is rare: the whole team allowed only 9, 6,
6 and 7 such "big" mid-at-bat moves in 2023–26. Five 2026 ones with Turner at short are
not explained, all before 7/20, which is where the first missing error must sit. Each needs video, because a catcher's or second baseman's
error leaves the same footprint.

| Date | Game | Inn | Pitcher | Pitch | Runner moves | Runs |
|---|---|---|---|---|---|---|
| 06-25 | PHI @ WSH | 3 | Sánchez, Cristopher | called strike | 1->3 | 0 |
| 06-29 | PIT @ PHI | 5 | Nola, Aaron | called strike | 1->3 | 0 |
| 04-15 | CHC @ PHI | 3 | Luzardo, Jesús | ball | 1->3;2->H | 1 |
| 04-11 | AZ @ PHI | 7 | Alvarado, José | ball | 1->3 | 0 |
| 05-12 | PHI @ BOS | 8 | Alvarado, José | called strike | 1->3 | 0 |

The second missing error (7/21–8/24) leaves no base-state footprint, so it was probably on a ball in play: a hit later changed to an error, or a
play whose text credits someone else. SC-1 lists hits on balls hit to him that are outs most of the time (out probability, neighbors in brackets):

| Date | Play | Out prob. | Window |
|---|---|---|---|
| 07-20 | Andy Pages single | 0.97 (40) | on/before 7/20 |
| 06-09 | Jesús Sánchez single | 0.93 (46) | on/before 7/20 |
| 06-14 | William Contreras single | 0.91 (34) | on/before 7/20 |
| 08-24 | Julio Rodríguez single | 0.92 (62) | 7/21-8/24 |
| 08-19 | Javier Sanoja single | 0.89 (47) | 7/21-8/24 |

Andy Pages's 7/20 single (.975) came the night of the "four miscues" against the Dodgers (CI-2). Julio Rodríguez's 8/24 single (.92) came the night of the 20th error (CI-3). Both are candidates. Neither is called an error here.

## 2 · What kind of errors
![F2](figures/dp_uc71_f2_field_map.png)

- **By kind:** 11 fielding, 7 throwing (5 on batted balls, the Miami relay, the New York pickoff), 1 missed catch (3/30, covering second on a force).
- **By play:** 10 let the batter reach, 4 came on fielder's-choice plays (a lead runner advancing), 2 were throws on the turn
  of a double play, 1 was a throw after a clean single (9/10, Peña), 1 a relay with no ball in play (Miami).
- **Where:** 9 of the 11 fielding errors sit in one pocket, 20–55 ft toward third from the second-base line and 95–130 ft from
  home: the heart of the position, where the routine grounder goes. The others are a ball deep behind second (7/16) and one on the second-base
  line (6/22). The two pivot errors plot where the first and second basemen fielded the ball, not where Turner threw it.
- **Who hit them:** 10 right-handed, 8 left-handed batters. **When:** 5 in the first inning; 10 at home, 8 away.

## 3 · Routine or hard?
![F5](figures/dp_uc71_f5_routine_errors.png)

Your notebook's question, "what share of balls like this become outs?", answered for each error. The neighbor method compares each ground ball
with balls hit at a similar exit velocity (±2 mph), launch angle (±1°) and distance (±5 ft) in Phillies games, Standard alignment.

- 9 of 10 estimated errors were **routine** (≥ .75), 1 makeable, none tough. The seven outside the method's population
  (non-Standard alignment, outside the zone, or too few neighbors) read the same way on 1 − xBA (median 0.82 across all 17).
- **His routine-ball error rate was the highest of his four seasons:** 8/212 in 2023, 6/173 in 2024,
  5/216 in 2025, **9/193 in 2026**.
- 75% of the balls he fielded in 2026 were routine by this measure. The errors were the plays that should have been outs, which is what an error is,
  but they were also the plays a shortstop gets most often.

## 4 · Was 2026 his worst?
![F3](figures/dp_uc71_f3_error_rate_pool.png)

| Season | Games at SS | SS-credited balls | Errors in the text | Per 100 |
|---|---|---|---|---|
| 2023 | 153 | 491 | 23 | 4.7 |
| 2024 | 118 | 371 | 17 | 4.6 |
| 2025 | 139 | 448 | 8 | 1.8 |
| **2026** | **154** | **463** | **17** (21 official) | **3.7** (4.5 at 21) |

At the official 21 he would rank **5th of 13** Phillies shortstop seasons with ≥ 150 SS-credited balls (2015–26). Restricting to
Standard-alignment balls (the shift check, §6) leaves 2026 6th of 11 at 3.8 per 100.
The text count is not the official count in other seasons either: 2025's 8 matches the reported 8 (CI-2); 2024 reads 17 in the text against a reported
13 (one source; scoring changes would explain it). Read the season ranks as text-scored and the gaps between them as approximate.

## 5 · The range around the errors
![F4](figures/dp_uc71_f4_expected_outs.png)

| Season | XO-1 fielded | outs / expected | per 100 | XO-2 zone grounders | outs / expected | XO-2 |
|---|---|---|---|---|---|---|
| 2023 | 288 | 259 / 231 | +9.6 | 553 | 453 / 445 | **+8** |
| 2024 | 239 | 208 / 191 | +7.3 | 496 | 393 / 402 | **-9** |
| 2025 | 289 | 256 / 232 | +8.2 | 548 | 455 / 445 | **+10** |
| 2026 | 256 | 218 / 208 | +3.9 | 493 | 381 / 399 | **-18** |

- **XO-1 is your notebook's method** (cell 113): the balls he fielded, compared with all shortstop-zone grounders hit to anyone. It only sees balls
  he reached, so it is positive every year by construction. Read it one season against another: **2026 is the lowest of the four.**
- **XO-2 adds the balls he did not reach** (every Standard-alignment grounder in the zone while he was at short, converted by anyone). This is the
  "balls that get past the infielder" problem your notebook raised. 2026 is **-18**, the worst of the four, after +10 in 2025.
  XO-2 was added after the BID was filed and is labelled descriptive.
- Neither is OAA. Neither knows where he started, how fast he moved, or how fast the runner was. CI-1's −10 OAA comes from tracking this
  plane does not have; the two agree in direction.
- **Reproducing your notebook:** your cell 113 printed 2023 300.7 expected / 331 outs, 2024 222.7 / 242, 2025 269.5 / 302. This build gets
  231 / 259, 191 / 208, 232 / 256. The sign and the order match. The levels do not, for three
  named reasons: regular season only (the cell has no `game_type` filter), no estimate below 10 neighbors (the cell divides by zero), and the
  house log only (the cell also used the opponent files).

## 6 · The shift, and why the comparison is post-ban first
![F6](figures/dp_uc71_f6_shift_bend.png)

`hit_location` names the fielder, not the spot. Before 2023, a shifted shortstop fielded left-handed hitters' grounders on the right side of
second, and a third baseman stood at short.

- Grounders credited to the shortstop that landed right of second, **left-handed batters: 28.4% before the ban,
  20.8% after** (7.6 points: the bar was 5, so **SH-1 CONFIRMED**). Right-handed batters: 0.9%
  and 1.0%, no change.
- Shortstop-zone grounders taken by the third baseman barely moved for lefties (30.7% → 32.0%).
- Non-Standard infields did not go away: 41.6% of left-handed hitters' grounders since 2023 still came with one.
- **What this means for the comparison:** pre-2023 shortstops (Galvis, Segura, Gregorius) were credited with a different set of balls against
  lefties. Turner's four seasons are all post-ban, so comparing him with himself is like with like. Comparing him with the older pool needs the
  Standard-only cut, shown in §4, which does not change the reading.

## 7 · The July streak
![F7](figures/dp_uc71_f7_cluster.png)

July was his worst month (6 errors in 68 balls). The busiest two weeks were 7/16–7/29: 5 errors in 37 balls
(07-16, 07-18, 07-20, 07-26, 07-27). If his 18 located errors are dealt at random across his 463 SS-credited balls, the busiest
fortnight typically holds 4 errors, and holds 5 or more **34%** of the time. That does not prove July was normal; it
says the season-long rate is enough to produce a July like this one. CI-2's "15 through 7/20" includes one error this ledger cannot place, which would
make the July cluster slightly busier.

## 8 · What they cost
![F8](figures/dp_uc71_f8_run_cost.png)

- 6 of 18 located errors were followed by runs in the same inning, **18 runs** in total (most:
  6 at Kansas City on 07-06). This is the runs scored from the error to the end of the inning,
  an unearned-run proxy rather than the official split.
- Statcast's run value on the error plays themselves sums to **+6.2 runs**: the swing from the base-out state before the play to
  the one after, not the gap between the error and the out it should have been.
- The two pivot throws (6/29, 7/06) cost 8 runs between them: the most expensive type of error on the list.

## 9 · Your notebook, reviewed
| # | Cell | Finding | Effect | Fix used here |
|---|---|---|---|---|
| CR-1 | 109 / 113 | `combo` starts with `opps_ss[opps_ss.fielder_6 == pos[pos.player_name != pn].batter.unique()[0]]`: the first batter id that is *not* Turner, so the comparison pool takes one arbitrary player's shortstop rows | the Phillies-pitching half of the pool is one player | pool = every zone grounder with someone other than Turner at short |
| CR-2 | 109 / 113 | no `game_type` filter | spring and postseason in both the pool and his balls | regular season only |
| CR-3 | 109 / 113 | out frequency divides by the neighbor count with no floor | division by zero and 1-neighbor estimates | no estimate below 10 neighbors |
| CR-4 | 109 / 113 | `df['out_frequency'].iloc[i] = …` on a slice; the column starts as `''` | works in pandas 2.2, breaks under copy-on-write; object dtype | built as a list, assigned once |
| CR-5 | 113 | expected outs only on balls he fielded (`hit_location == 6`) | biased upward; the markdown above it says so | XO-2 adds every zone grounder |
| CR-6 | 90 | `defensive_metrics` default `out_events` includes `strikeout` and omits `fielders_choice_out`, `sac_bunt` | wrong outs for infield use | the cell-109 list passed explicitly |
| CR-7 | data | before 2026 the house log repeats `des` on every pitch of an at-bat; 2026 stores it on the last pitch only | a `des` filter counts one error once per pitch in 2015–25 (Gregorius 2021 read 54) | EC-1 reads the last pitch only (DQ EC-2) |

## Defensive takeaways

1. **Treat 2026 as a hands-and-throws season, not a range collapse.** The errors cluster on routine grounders in one pocket; the range slip (XO-2)
   is real but smaller than the error total suggests.
2. **The pivot is the costliest play.** Two throwing errors on the turn led to 8 runs; that footwork is the first thing to drill.
3. **Do not read July as a separate problem.** The rate was poor all year; July is what that rate produces some of the time.
4. **Judge 2027 on routine-ball conversion,** which is the measure that moved most (2.3 → 4.7 per 100 routine balls), not on the error count, which moves with innings played.
5. **Close the ledger on video:** five base-state candidates before 7/20 and two hits in the 7/21–8/24 window.

## Candid data-window and freshness caveats

- **No tracking.** No positioning, first step, route, arm strength or runner speed. XO-1 and XO-2 are neighbor proxies from Phillies games only (both
  sides of the ball, 2015–26) and must not be quoted as OAA.
- **Errors are text, as scored at the time.** EC-1 reads the play text; it misses errors on plays with no text (Miami), off the pitch (New York) and
  any later scoring change. The two unaccounted errors are bounded in time by two news reports (CI-2, CI-3), not by the data.
- **Chances are approximated.** SS-credited balls leave out pivots, covers, relays and pickoffs, where 5 of his 19 located errors
  happened; the per-100 rates use the 17 text errors over balls he fielded, so treat them as an index, not a fielding percentage.
- **Small numbers.** 18 located errors; 10 with neighbor estimates; 13 comparison seasons (4 of them his). Season ranks move with one or two errors.
- **Ranks are Phillies-frame** (Phillies shortstops 2015–26), never MLB-wide. CI-1's "most in MLB" is a carry-in.
- **Not offered:** roster or position advice (CI-1 reports Dombrowski's plan; it is reported, not evaluated), medical or effort inferences.
- **Artifacts:** ledger `out/dp_uc71_error_ledger.csv`; reconciliation `out/dp_uc71_rc1_reconciliation.csv`; candidates `out/dp_uc71_gs1_candidates.csv`,
  `out/dp_uc71_sc1_candidates.csv`; interactive map `dp_uc71_turner_errors_map.html`; trail `Agents for Data Products/data-products/uc-def-003-turner-2026-errors-001/`.

## Appendix · The 19 located errors
EV = exit velocity (mph). 1 − xBA and the neighbor out probability are the two difficulty reads; runs = opponent runs from the error to the end of the inning.

| # | Date | Game | Inn | Kind | Play | Bat | EV | 1 − xBA | Out prob. | Runs | Found by |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 03-30 | vs WSH | 3 | missed catch | fielder's choice | L | 61 | 0.82 |  | 2 | text |
| 2 | 04-07 | @ SF | 5 | fielding | fielder's choice | R | 98 | 0.86 | 0.81 | 2 | text |
| 3 | 04-13 | vs CHC | 5 | fielding | batter reaches (grounder / liner) | R | 87 | 0.85 | 0.87 | 0 | text |
| 4 | 04-24 | @ ATL | 8 | throwing | batter reaches (grounder / liner) | L | 98 | 0.76 | 0.84 | 0 | text |
| 5 | 05-04 | @ MIA | 7 | fielding | batter reaches (grounder / liner) | R | 100 | 0.79 | 0.86 | 0 | text |
| 6 | 05-25 | @ SD | 1 | fielding | fielder's choice | R | 77 | 0.94 | 0.88 | 0 | text |
| 7 | 06-17 | vs MIA | 6 | fielding | batter reaches (grounder / liner) | L | 87 | 0.76 | 0.82 | 4 | text |
| 8 | 06-22 | @ WSH | 1 | fielding | batter reaches (grounder / liner) | L | 72 | 0.94 |  | 0 | text |
| 9 | 06-26 | @ NYM |  | throwing (carry-in) | non-batted ball |  |  |  |  |  | carry-in |
| 10 | 06-29 | vs PIT | 5 | throwing | force / DP pivot | L | 95 | 0.76 |  | 2 | text |
| 11 | 07-06 | @ KC | 1 | throwing | force / DP pivot | L | 84 | 0.93 |  | 6 | text |
| 12 | 07-16 | vs NYM | 6 | fielding | batter reaches (grounder / liner) | L | 77 | 0.94 |  | 0 | text |
| 13 | 07-18 | vs NYM | 2 | fielding | batter reaches (grounder / liner) | L | 106 | 0.57 | 0.71 | 0 | text |
| 14 | 07-20 | vs LAD | 1 | fielding | batter reaches (grounder / liner) | R | 94 | 0.78 | 0.86 | 0 | text |
| 15 | 07-26 | vs NYY | 4 | fielding | batter reaches (grounder / liner) | R | 103 | 0.84 | 0.78 | 0 | text |
| 16 | 07-27 | @ MIA | 1 | throwing (game state) | non-batted ball | R |  |  |  | 2 | base state |
| 17 | 08-22 | vs STL | 7 | throwing | fielder's choice | R | 42 | 0.83 |  | 0 | text |
| 18 | 08-24 | @ SEA | 4 | fielding | batter reaches (grounder / liner) | R | 90 | 0.55 | 0.75 | 0 | text |
| 19 | 09-10 | vs HOU | 8 | throwing | runner-advance error on a hit | R | 90 | 0.67 |  | 0 | text |
