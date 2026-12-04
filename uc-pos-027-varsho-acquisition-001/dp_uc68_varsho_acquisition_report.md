# Two Varshos, one year: what the Phillies signed
### Acquisition read · CF/OF · bats L · Daulton Varsho (MLBAM 662139) · 2020–26 regular season · data through 2026-09-19

**Prepared for:** front office, hitting department, pro scouting · **Question:** which Varsho did the Phillies sign? (offense only)

**Approach line:** 2025 swing 54.5% / chase 30.8% / whiff 29.8% · 2026 swing 52.9% / chase 36.5% / whiff 21.9% · 2020–24 swing 49.5% / chase 28.6% / whiff 25.7%

**Governance:** Use Case #68 (`uc-pos-027`) · build `dp_uc68` v1.1.0 · kernel `dp_uc68_kernel.py` imports `dp_uc67_kernel` (sha256-pinned, 27-file chain). New objects AS-1, FS-1, ST-1, PL-1, SH-1, WR-1 are provisional. DQ 20/0/0 · harness 63/63 · see `05_quality_certification.md`.

**Companion:** `dp_uc68_varsho_acquisition_dashboard.html`, the same story in five chapters plus receipts.

> ⚠️ **Read this first: data window, sources, carry-ins.**
>
> - **Entity lock:** MLBAM 662139, never a name filter. Regular season for every rate (11,365 pitches); 327 postseason pitches (2023, 2025) sit in their own ledger.
> - **Source:** `data/opponents/varsho.parquet` (pulled 2026-11-30); five team files carry 27 of his rows, all duplicates. `truncated_pa` (4 rows) is non-terminal (TP-1), so 2026 = 526 PA, matching FanGraphs.
> - **'House' ranks and percentiles** are Phillies hitter-seasons 2015–26 with ≥250 PA (104 seasons, 40 hitters); Varsho is inserted for rank only. **Not MLB-wide.**
> - **'Runs on watch'** = runs that scored during his plate appearances (house `runs_created`), not RBI. **wRC+ is WR-1**, park-unadjusted.
> - **Carry-ins, never computed on:** CI-1 One-year, $12M contract with the Phillies, agreed 2026-11-30; CI-2 Traded Toronto → Houston, 2026-08-03; CI-3 2025: missed the first month after shoulder surgery and ~2 months with a left hamstring strain; 71 G; .238/.284/.548, 20 HR, 271 PA; 15.9% barrel rate; CI-4 FanGraphs 2026: 140 G, 526 PA, wOBA .281, wRC+ 78; career wRC+ 95 (2,913 PA); CI-5 Arthroscopic surgery to remove cysts from the left wrist, 2026-09-30; CI-6 The Phillies lineup 'tilts left-handed' (Harper, Schwarber, Stott, Marsh, Crawford); Gleyber Torres signed the same day.
> - **No medical inference.** The log shows what his swing did, not why.

---

## Bottom line
**He is a .290-OBP bat whose value swings on power. Placed among Phillies hitter-seasons, his 2025 slugging would rank third; his 2026 barrel rate sat at the Phillies median and his slugging in the bottom dozen. Against lefties he has been a singles hitter: 4.2% barrels in 667 career PA.**

1. **The 2025 power was real contact, built on a harder swing.** Barrel rate 15.9% ranks #6 and SLG .548 ranks #3 of 105 Phillies hitter-seasons since 2015 (≥250 PA). He swung more (+5.1 pts, CHANGED), faster (bat speed 73.5 mph vs 71.7 in 2024; fast swings 51% vs 32%) and missed more. FS-1 'swing for the fences': 4/4 legs, STRONG. 271 PA, and xwOBA .327 says results ran .018 ahead of the contact.
2. **2026 was a different hitter, not a tired version of 2025.** Pitchers stopped giving him the zone (46.2% vs 51.5%, CHANGED) and he chased 36.5% (+7.9 pts on his 2020–24 rate, z 5.0), putting those pitches in play: whiff fell to 21.9%, barrels fell to 6.9% (a Phillies-median rate) and SLG to .355 (#92 of 105). ST-1: 2/4 legs held → MIXED: he kept the aggression and lost the damage.
3. **The on-base floor never moved.** OBP sits between .281 and .318 in every season; career .293. 2025 (.284) and 2026 (.281) are both his normal band, not outliers. wRC+ (WR-1, park-unadjusted): 122 in 2025, 76 in 2026, 95 career (FanGraphs carry-in: 78 and 95).
4. **PL-1, pre-registered: PLATOON RISK.** Career xwOBA vs LHP .264 on 667 PA sits at the 30th percentile of 43 Phillies left-handed hitter-seasons vs LHP (median .287). His .252 average vs lefties is singles: barrel 4.2% vs 9.6% vs righties. Left-handed batters took 56.7% of Phillies PA in 2026.
5. **What the one year is a bet on:** that the 2025 swing comes back. The two numbers that would show it first are his own: bat speed / fast-swing rate (BT-1) and the share of pitches thrown in the zone. Nothing here is a projection, and no contract view is offered (CI-1 only).

## 1 · The season line
Seven seasons, the client's 16 KPIs plus xwOBA. 2025 owns every damage column; nothing owns OBP. 2026 by team: TOR .300 wOBA (365 PA), HOU .237 (161 PA; CI-2 trade 2026-08-03).

| Season | Team | PA | G | AVG | OBP | SLG | OPS | HR | RC* | wRC+† | wOBA | xwOBA | K% | BB% | HH% | Barrel% | Max EV | EV90 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2020 | AZ | 115 | 32 | .188 | .287 | .366 | .653 | 3 | 12 | 78 | .287 | .294 | 28.7% | 10.4% | 38.2% | 4.4% | 109.5 | 103.0 |
| 2021 | AZ | 315 | 92 | .246 | .318 | .437 | .755 | 11 | 41 | 106 | .322 | .325 | 21.3% | 9.5% | 39.9% | 7.3% | 110.9 | 104.5 |
| 2022 | AZ | 592 | 149 | .235 | .302 | .443 | .745 | 27 | 79 | 109 | .323 | .303 | 24.5% | 7.8% | 35.6% | 10.2% | 110.3 | 104.1 |
| 2023 | TOR | 581 | 152 | .220 | .285 | .389 | .674 | 20 | 65 | 83 | .293 | .303 | 23.2% | 7.7% | 36.1% | 7.3% | 112.5 | 106.2 |
| 2024 | TOR | 513 | 131 | .214 | .293 | .407 | .700 | 18 | 59 | 96 | .304 | .267 | 26.7% | 9.4% | 34.0% | 6.2% | 110.2 | 103.3 |
| 2025 | TOR | 271 | 67 | .238 | .284 | .548 | .833 | 20 | 56 | 122 | .345 | .327 | 28.4% | 6.3% | 40.3% | 15.9% | 113.9 | 107.0 |
| 2026 | TOR/HOU | 526 | 133 | .221 | .281 | .355 | .637 | 12 | 44 | 76 | .281 | .283 | 20.3% | 7.4% | 36.5% | 6.9% | 110.4 | 103.5 |

*\*RC = runs on watch. †WR-1 (park-unadjusted); FanGraphs carry-in 2026 = 78, career = 95. G = games with a plate appearance in the log (public 2025 = 71, CI-3). Source: `out/dp_uc68_season_panel.csv`.*

**Which cumulative chart?** wOBA and OPS ship as the house recap standard. For this player the better one is **barrel rate**: it separates 2025 from every other season early and stays separated, where hard-hit rate barely moves (2025 40.3%, 50th percentile of Phillies seasons). SLG would tell the same story as OPS with more noise.

![f2_cum_woba](figures/dp_uc68_f2_cum_woba.png)
*Cumulative wOBA by PA; 2025 red, 2026 navy, 2020–24 grey. The red box (SU-1): from PA 117 to 271, 2025's running wOBA never fell below .341 and finished .345. `out/dp_uc68_cumulative_by_pa.csv`.*

![f3_cum_ops](figures/dp_uc68_f3_cum_ops.png)
*Cumulative OPS by PA. Same receipt.*

![f4_cum_barrel](figures/dp_uc68_f4_cum_barrel.png)
*Cumulative barrel rate by PA (from 10 BIP). Same receipt.*

## 2 · 2025 in Phillies terms
Barrel rate explains 52% of the variation in slugging across Phillies hitter-seasons (R² = 0.52, n = 104). Varsho's 2025 sat .042 above that line (13th-largest of 105); his 2026 sat .064 below it (7th-lowest). Placed in the pool (he was not a Phillie): SLG .548 #3 of 105 (98th pct); barrel 15.9% #6 (better than 95%). On the 2020–26 pool the ranks hold: SLG #3, barrel #6 of 59.

**Filling the notebook's blanks:** *A .548 slugging percentage would be the **98th** percentile among Phillies player-seasons with at least 250 plate appearances since 2015.* *His 15.9% barrel rate is better than **95%** of comparable player-seasons.* **2015 or 2020?** 2015: it is the house pool and the ranks do not change on the 2020–26 sensitivity. Above him on SLG: Bryce Harper 2021 (.615), Kyle Schwarber 2025 (.563). On barrels, five Phillies seasons sit above him, four of them Schwarber's.

![f5](figures/dp_uc68_f5_slg_barrel_context.png)
*SLG vs barrel rate, Phillies hitter-seasons 2015–26 ≥250 PA (n = 104); R² = 0.52; 2025 above the line, 2026 below the line. `out/dp_uc68_kp1_ranks.csv`.*

| Metric (rank of 105) | 2025 | pct | 2026 | pct | Pool median |
|---|---|---|---|---|---|
| SLG | .548 (#3) | 98 | .355 (#92) | 12 | .423 |
| Barrel rate | 15.9% (#6) | 95 | 6.9% (#54) | 49 | 6.9% |
| wOBA | .345 (#26) | 75 | .281 (#97) | 7 | .322 |
| xwOBA | .327 (#43) | 59 | .283 (#97) | 7 | .320 |
| Pull-air share | 32.0% (#2) | 99 | 22.5% (#22) | 79 | 18.5% |
| Hard-hit rate | 40.3% (#52) | 50 | 36.5% (#71) | 32 | 40.1% |
| OBP | .284 (#92) | 12 | .281 (#96) | 8 | .318 |
| K% (low = 1) | 28.4% (#92) | 12 | 20.3% (#39) | 63 | 21.7% |
| BB% | 6.3% (#63) | 40 | 7.4% (#47) | 55 | 6.7% |

## 3 · The approach, 2025 and after
AS-1 against 2020–24. Real in 2025: swing +5.1 pts, whiff +4.1 pts, in-zone whiff +5.4 pts, P/PA -0.30, barrels +8.2 pts. Inside noise: chase, OOZ contact, zone rate, OBP. 2026 vs 2025: chase +5.7 pts, zone -5.3 pts, pull-air -9.5 pts, all CHANGED.

**Level change, not % change** (your question). A % change divides each rate by its own base: your 1-point chase move reads as +2% and your 5-point whiff move as +20%, so the chart ranks metrics by how small their base is. Points keep every rate on one scale; P/PA gets its own panel and unit; the AS-1 call tells you which bars are signal. The bars are your approach, kept and coloured.

![f6](figures/dp_uc68_f6_approach_shift.png)
*AS-1 calls, `out/dp_uc68_as1_calls.csv`; eras in `out/dp_uc68_approach_by_era.csv`.*

| Metric | 2020–24 | 2025 | 2026 | 2025 vs 20–24 | 2026 vs 2025 |
|---|---|---|---|---|---|
| Pitches per PA | 3.95 | 3.65 | 3.81 | CHANGED (z -2.5) | LEANS (z +1.1) |
| Swing rate | 49.5% | 54.5% | 52.9% | CHANGED (z +3.0) | SAME (z -0.9) |
| Chase rate | 28.6% | 30.8% | 36.5% | SAME (z +1.0) | CHANGED (z +2.2) |
| Whiff rate | 25.7% | 29.8% | 21.9% | CHANGED (z +2.0) | CHANGED (z -3.5) |
| In-zone whiff rate | 19.1% | 24.4% | 14.6% | CHANGED (z +2.5) | CHANGED (z -4.0) |
| Out-of-zone contact rate | 57.8% | 55.8% | 65.8% | SAME (z -0.5) | CHANGED (z +2.1) |
| Pitches in the zone | 50.6% | 51.5% | 46.2% | SAME (z +0.5) | CHANGED (z -2.7) |
| Pulled air balls (share of BIP) | 27.7% | 32.0% | 22.5% | LEANS (z +1.2) | CHANGED (z -2.4) |
| Barrel rate | 7.7% | 15.9% | 6.9% | CHANGED (z +3.6) | CHANGED (z -3.3) |
| Hard-hit rate | 36.2% | 40.3% | 36.5% | LEANS (z +1.1) | SAME (z -0.9) |
| K% | 24.4% | 28.4% | 20.3% | LEANS (z +1.4) | CHANGED (z -2.6) |
| BB% | 8.6% | 6.3% | 7.4% | LEANS (z -1.3) | SAME (z +0.6) |
| OBP | .297 | .284 | .281 | SAME (z -0.4) | SAME (z -0.1) |

**FS-1 'up there to swing for the fences' → STRONG** (4/4 legs: swing rate up CHANGED, pull-air up LEANS, barrels up CHANGED, BB% down / K% up LEANS). **ST-1 → MIXED** (2/4): the swing rate and the walk/strikeout leg held in 2026; pull-air and barrels went back. What replaced them was expansion: chase +7.9 pts on 2020–24 (z 5.0) with out-of-zone contact 65.8%.

![f10](figures/dp_uc68_f10_swing_path.png)
*BT-1 bat tracking, `out/dp_uc68_bat_tracking.csv`.*

![f9](figures/dp_uc68_f9_pull_air_spray.png)
*Air balls with hit coordinates, `out/dp_uc68_spray.csv`; house field sketch for shape only. In the dashboard this chart animates (2020–24 fades in, then 2025's pulled air balls appear as its grey fades in, then 2026 the same, slower); this is the final frame.*

## 4 · Lefties, and the lineup
PL-1 PLATOON RISK: both legs met (vs-LHP xwOBA below the Phillies-LHB median; split gap .043 above the median .036, the narrower leg). SH-1: not shielded in 2025 (20.7% of PA vs LHP vs 22.5% in 2020–24, SAME); he saw more lefties in 2026 (25.7%, LEANS).

![f7](figures/dp_uc68_f7_platoon_context.png)
*`out/dp_uc68_platoon_by_year.csv`, `out/dp_uc68_pl1_pool_lhb_by_hand.csv`.*

| Split | PA | AVG / OBP / SLG | wOBA | xwOBA | Barrel% | HH% | HR/PA |
|---|---|---|---|---|---|---|---|
| vs LHP, 2020–26 | 667 | .252 / .304 / .367 | .295 | .264 | 4.2% | 27.4% | 1.6% |
| vs RHP, 2020–26 | 2246 | .217 / .290 / .431 | .310 | .307 | 9.6% | 39.6% | 4.5% |
| 2020-24 vs LHP | 476 | SLG .374 | .299 | .259 | 3.5% | 25.1% | |
| 2020-24 vs RHP | 1640 | SLG .427 | .311 | .308 | 9.1% | 39.7% | |
| 2025 vs LHP | 56 | SLG .380 | .308 | .298 | 8.1% | 37.8% | |
| 2025 vs RHP | 215 | SLG .591 | .355 | .335 | 18.0% | 41.0% | |
| 2026 vs LHP | 135 | SLG .341 | .273 | .267 | 5.1% | 31.3% | |
| 2026 vs RHP | 391 | SLG .360 | .283 | .288 | 7.5% | 38.4% | |

**Lineup context (house log):** left-handed batters took 56.7% of Phillies plate appearances in 2026; those lefties hit .322 wOBA / .319 xwOBA against LHP (949 PA). Varsho's career vs LHP (.295 / .264) is below the group he joins.

## 5 · By hand and pitch group
The client's last cells, on governed functions with PA printed. Every 2025 vs-LHP cell except fastballs is under 30 PA.

![f8](figures/dp_uc68_f8_hand_group.png)
*`out/dp_uc68_hand_group_2025_2026.csv` (putaway = the client's own `putaway_rate`, IX-1).*

| Year · hand · group | Share in hand | PA | wOBA | xwOBA | Whiff | Chase | HH% | Barrels/BIP | Putaway |
|---|---|---|---|---|---|---|---|---|---|
| 2025 · LHP · breaking (small) | 35% | 16 | .221 | .192 | 28% | 33% | 18% | 0/11 | 22% |
| 2025 · LHP · fastball | 60% | 36 | .382 | .367 | 29% | 23% | 50% | 3/24 | 25% |
| 2025 · LHP · offspeed (small) | 5% | 4 | .000 | .099 | 38% | 50% | 0% | 0/2 | 29% |
| 2025 · RHP · breaking | 28% | 45 | .295 | .232 | 29% | 30% | 21% | 4/28 | 25% |
| 2025 · RHP · fastball | 56% | 126 | .309 | .332 | 31% | 29% | 46% | 14/80 | 32% |
| 2025 · RHP · offspeed | 16% | 43 | .550 | .448 | 26% | 41% | 45% | 7/31 | 28% |
| 2026 · LHP · breaking | 41% | 54 | .248 | .263 | 23% | 39% | 22% | 1/40 | 15% |
| 2026 · LHP · fastball | 55% | 77 | .296 | .265 | 15% | 35% | 37% | 4/57 | 18% |
| 2026 · LHP · offspeed (small) | 4% | 4 | .182 | .367 | 10% | 31% | 50% | 0/2 | 7% |
| 2026 · RHP · breaking | 27% | 94 | .262 | .246 | 25% | 38% | 26% | 4/62 | 19% |
| 2026 · RHP · fastball | 58% | 221 | .275 | .299 | 21% | 32% | 46% | 14/161 | 21% |
| 2026 · RHP · offspeed | 15% | 72 | .314 | .300 | 27% | 48% | 30% | 3/54 | 19% |

## 6 · The four threads, picked up without inflating
| Thread | What the data says |
|---|---|
| Swing paths (BT-1) | 2025 was his fastest swing: 73.5 mph mean, 79.8 p90, 51% of swings ≥75 mph, attack angle 11.9°. 2026: 71.0 mph, 26%, 8.9°. Built (F10). |
| 95+ mph fastballs (VS-1) | 2020–24: xwOBA .283 vs 95+ (375 PA) against .322 below 95. 2025: .361 vs 95+ (66 PA, hard-hit 57%). 2026: .263 (118 PA). Velocity is where the 2025 swing showed most. Built (table). |
| Directional hitting vs Phillies hitters | Pull-air share of BIP: 2025 32.0%, #2 of 105 Phillies hitter-seasons; every Varsho season from 2022–25 ranks top 7; 2026 22.5% (#22); pool median 18.5%. The tip was right. Built (F9). |
| Pitch-type grain (BL-1) | Not built, on evidence: in 2025–26 only 11 of 39 hand × pitch-type cells reach 30 PA (median 11). It would inflate. Backlog BL-1, census receipted. |

| Fastballs | PA | wOBA | xwOBA | Whiff | Hard-hit |
|---|---|---|---|---|---|
| 2020-24 · 95+ mph | 375 | .277 | .283 | 27.4% | 42.1% |
| 2020-24 · < 95 | 828 | .350 | .322 | 20.7% | 37.4% |
| 2025 · 95+ mph | 66 | .340 | .361 | 33.3% | 56.8% |
| 2025 · < 95 | 96 | .315 | .326 | 29.1% | 41.8% |
| 2026 · 95+ mph | 118 | .243 | .263 | 23.5% | 39.5% |
| 2026 · < 95 | 180 | .305 | .309 | 17.2% | 45.8% |

## 7 · Written down first (BID, 2026-11-30 23:52 ET)
| Rule | Bar (filed before computing) | Result |
|---|---|---|
| AS-1 | two-prop z vs 2020–24; ≥1.96 CHANGED, ≥1.0 LEANS | 2025: 5 CHANGED, 4 LEANS of 13 |
| FS-1 | 4 legs STRONG · 3 SUPPORTED · 2 PARTLY | 4/4 → **STRONG** (3 of 4 legs seen before filing; disclosed) |
| ST-1 | ≥3 legs held → HELD · 2 MIXED · ≤1 REVERTED | 2/4 → **MIXED** |
| PL-1 | vs-LHP xwOBA < LHB median AND gap > median gap | .264 < .287; .043 > .036 → **PLATOON RISK** |
| SH-1 | 2025 LHP share lower, ≥ LEANS | 20.7% vs 22.5%, z -0.68 → **not shielded** |
| WR-1 | |WR-1 − FanGraphs| ≤ 10 else WARN | 2026 75.8 vs 78; career 94.9 vs 95 → PASS |

## 8 · Your notebook, graded
| # | Your claim | Verdict | Governed value |
|---|---|---|---|
| HP-01 | only played in 64 regular season games (2025) | **NOT CONFIRMED** | log 67 games with a PA; client frame 67; CI-3 public 71 G — The direction holds (fewest games of any full season); the number doesn't match any source in the plane or the carry-ins. |
| HP-02 | 2025: reached base at the lowest clip of his career | **NOT CONFIRMED** | 2025 0.284; minimum is 2026 (0.281); 2023 0.285 — 2025 is the second-lowest; 2026 went lower. Written before 2026 counted, it was nearly true (2023 .285 vs 2025 .284). |
| HP-03 | never gotten on base in 30% of his PA in a single season | **NOT CONFIRMED** | 2021 0.318 (315 PA), 2022 0.302 (592 PA); client legacy OBP 2021 0.308, 2022 0.300 — Two seasons clear .300. The legacy OBP divides by PA (REC-2), which drags 2022 to exactly .300 - still not under it. |
| HP-04 | A .556 slugging percentage (2025) | **NOT CONFIRMED** | governed 0.548; client code on today's file 0.548; CI-3 public .548 — Every source in reach says .548. The .556 is not reproducible from the notebook's own code on today's file. |
| HP-05 | 16.5% barrel rate (2025) | **NOT CONFIRMED** | governed 0.1591 (28/176 BIP); client code 0.159; CI-3 15.9% — 15.9%. The 16.5% figure is what makes HP-07's 'fifth-highest' true; see HP-07. |
| HP-06 | struck out more than ever and walked the least he ever has (2025) | **PARTLY** | K% 2025 0.284 (max = 2020); BB% 2025 0.063 (min = 2025, 0.063) — BB% is his low on either basis (house counts IBB, legacy .059 does not). K% is second to the 60-game 2020 (0.287, 115 PA); among full seasons 2025 is the high. |
| HP-07 | third-highest SLG and fifth-highest barrel rate among Phillies seasons >= 250 PA | **PARTLY** | SLG rank 3 of 105 (98th pct); barrel rank 6 of 105 (95th pct) — SLG #3 holds (behind Harper 2021 and Schwarber 2025). Barrel is #6: Schwarber 2023 (16.4%) sits between the client's 16.5% and the governed 15.9%. Fills the notebook blanks: SLG 98th percentile, barrel better than 95%. |
| HP-08 | pretty bad in 2026 in both of those categories | **CONFIRMED** | SLG 0.355 vs median 0.423 (12th pct); barrel 0.0688 vs median 0.0692 (49th pct) — Confirmed by the bar, but only SLG was bad. Barrel was a Phillies-median 6.9%: the power came back to the pack, it didn't vanish. |
| HP-09 | the 2025 approach list (9 sub-claims) | **CONFIRMED** | 9/9 reproduce. fewer pitches per PA: 3.653 vs 3.921 ok / AS-1 CHANGED; on base less: 0.280 vs 0.290 ok / AS-1 SAME; swung more, 55% vs 50%: 0.545 vs 0.501 ok / AS-1 CHANGED; whiff 30% from 25%: 0.298 vs 0.249 ok / AS-1 CHANGED; chased a bit more, 31% vs 30%: 0.308 vs 0.302 ok / AS-1 SAME; whiffed more in the zone: 0.244 vs 0.183 ok / AS-1 CHANGED; OOZ contact 55% from 60%: 0.558 vs 0.598 ok / AS-1 SAME; pull-air over 31%, up from 26.5%: 0.320 vs 0.266 ok / AS-1 LEANS; saw more pitches in the zone: 0.517 vs 0.500 ok / AS-1 SAME — Your arithmetic is right on your frame. Against the governed 2020-24 baseline, chase, OOZ contact, zone rate and OBP are SAME and pull-air LEANS: the real 2025 change is swing rate, whiff (overall and in-zone), P/PA and barrels. |
| HP-10 | career: vs LHP BA and OBP fine, but SLG, barrel, hard-hit and HR all down | **CONFIRMED** | vs LHP 0.252/0.304/0.367, barrel 0.042, HH 0.274, HR/PA 0.016 (667 PA) | vs RHP 0.217/0.290/0.431, 0.096, 0.396, 0.045 (2246 PA) — Exactly right, and it is the whole platoon story: the BA vs LHP is singles. xwOBA vs LHP 0.264 vs 0.307; PL-1 says PLATOON RISK. |
| HP-11 | he was shielded from lefties more? (2025) | **NOT CONFIRMED** | PA vs LHP 2025 0.207 (56/271) vs 2020-24 0.225: z -0.68, SAME — Not shielded: his 2025 lefty share sits inside his 2022-24 range. The shift came in 2026 (0.257, LEANS up), after the trade. |
| HP-12 | 2025: more hard contact vs lefties, the bigger gains vs righties | **CONFIRMED** | HH vs LHP 0.378 vs 0.251 (56 PA); wOBA gain vs RHP +0.044, vs LHP +0.009; SLG vs RHP 0.591 vs 0.427 — Confirmed on the governed baseline (2020-24) as well as the client's. The vs-LHP cell is 56 PA: read the direction, not the decimal. |
| HP-13 | vs LHP 2026: chased more, whiffed less, saw more breaking balls, fastball barrel rate halved | **CONFIRMED** | chase 0.280 -> 0.363; whiff 0.292 -> 0.181; breaking share 0.351 -> 0.408; FB barrel 0.125 (3/24) -> 0.070 (4/57) — All four hold. 'Barrel a couple of breaking balls' does not: 0 of 11 BIP in 2025, 1 of 40 in 2026. Every 2025 vs-LHP cell is under 40 PA. |
| HP-14 | vs RHP 2026: chased more, whiffed less except offspeed; less offspeed, chased it more, couldn't hit it hard | **CONFIRMED** | chase 0.315 -> 0.366; whiff 0.300 -> 0.231; offspeed whiff 0.264 -> 0.269, share 0.165 -> 0.146, chase 0.414 -> 0.479, HH 0.452 -> 0.296; wOBA 0.550 -> 0.314 — Offspeed is the loudest single cell (2025 .550 wOBA on 43 PA, the most likely to regress), but the chase jump is across every group. |
| HP-15 | lefty breaking balls finished better against him in 2026 | **NOT CONFIRMED** | 0.217 (2025, 16 PA) -> 0.153 (2026, 54 PA) — On your own putaway function they finished him less often in 2026. What got better for lefties was results on contact: wOBA vs LHP breaking 0.221 (16 PA) -> 0.248. The 2025 cell is 16 PA. |

## 9 · Your code, reviewed
| # | Where | What it does / fix |
|---|---|---|
| CR-1 | `nresults` / `measure_calcs` OBP divides by PA (REC-2, known house defect) | OBP understated every season (2021 .308 vs .318; 2025 .280 vs .284). Use `nresults_unrounded` (WB-2). |
| CR-2 | Legacy PA rule keeps `truncated_pa` and runner events as PA (TP-1) | 2026 shows 527 PA, 2022 593, 2023 583 vs 526 / 592 / 581 governed and public. |
| CR-3 | SLG annotation: `".{}".format(round(slg, 3))` | Renders '2025 SLG: .0.548'. Format with `f"{slg:.3f}".lstrip('0')`. |
| CR-4 | Level vs % change via `shift(1)` after `sort_values('plate_apps')` | Correct only because 'Other years' has more PA than 2025; the platoon version works by sort luck. Pivot explicitly on the label. |
| CR-5 | Legacy `whiff_rate` inner-merges swings and whiffs | A cell with zero whiffs disappears instead of printing 0%. Matters in the hand × group cells (2026 vs-LHP offspeed has 1 whiff on 10 swings). |
| CR-6 | `chase_rate`'s `in_zone_rate = (pitches - ooz) / pitches` | Rows with no zone (automatic balls/strikes, untracked) count as in-zone. Governed zone rate uses typed pitches only. |
| CR-7 | `df['is_2025'] = …` on a filtered slice of `dv` | SettingWithCopy: add `.copy()` when slicing (`df = dv[dv.game_type == 'R'].copy()`). |
| CR-8 | Context pool = `pos` + the subject's own rows, then `plate_apps > 249` | Varsho's seasons sit inside the population he is ranked against. Fine for a picture; for a rank, rank him against the pool without himself (KP-1 here). |
| CR-9 | Pitch map at the `game_year` grain with mean `plate_x/plate_z` | You flagged it. A mean location per group hides the shape; use zone cells or density by hand × group. |

## Candid caveats
- 2025 is 271 PA. Every 2025 rate carries that denominator; the vs-LHP 2025 cell is 56 PA and its pitch-group cells 4–36 PA.
- Ranks and percentiles are Phillies hitter-seasons (2015–26, ≥250 PA; 104 seasons, Varsho inserted for rank only). They are not MLB-wide: the plane has no league log.
- WR-1 is a park-unadjusted wRC+; FanGraphs' wRC+ (carry-in) adjusts for park and a non-pitcher league base. They land within 3 points of FanGraphs in 2026 (76 vs 78) and match on the career (95).
- The spray chart uses the house CBP field sketch for shape only; Varsho's batted balls were hit in Arizona, Toronto and Houston (and road parks).
- Bat tracking covers 2023 only partly (413 of 1,158 swings); BT-1 rows are tracked swings only. The 2024 Phillies pool has no attack-angle field.
- No medical inference: the log shows a faster swing in 2025 and a slower one in 2026. It does not show why. CI-3 and CI-5 are reported facts only.
- Nothing is forecast. The 'bet' in the bottom line names what to watch, not what will happen.

**Carry-ins (sources):** CI-1 Philadelphia Inquirer; The Athletic via MLB Trade Rumors (2026-11-30) · CI-2 FanGraphs headline 'Astros, Jays Swap Varsho for Arrighetti' · CI-3 RotoWire / CBS Sports · CI-4 FanGraphs player page, read 2026-11-30 · CI-5 Wikipedia; FanGraphs ('Wrist, Out') · CI-6 Philadelphia Inquirer; Crossing Broad (2026-11-30)