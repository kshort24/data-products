# 01 · Strategy & Intake: `uc-def-003` (UC #71)

## 1 · ID reservation and collision check (13:42 ET)
- UC70 ledger patch: "Next available: UC #71 / dp_uc71 (pps `uc-pps-043` · pos `uc-pos-030` · cat `uc-cat-003`)". The `def` stream is not listed there.
- `def` history: `UC-DEF-001` (Derek Hill web gem, delivery plan in the MLB root, blocked on B1) and `uc-def-002` (Defensive Lapse Accountability Card,
  Layer-1 hold, 2026-07-09, control plane). Next `def` id: **`uc-def-003`**.
- Searched both planes for `dp_uc71`, `uc-def-003`, `UC #71`: only the UC70 reservation line. No `dp_uc71*` file in the MLB root or `out/` before 13:47.
- Reserved: **UC #71 · `uc-def-003` · `dp_uc71` · folder `uc-def-003-turner-2026-errors-001`**. Next after this: UC #72 (`def` next `uc-def-004`).

## 2 · `use-case-validator`: gap report
Verdict **GO**, 0 blocking, 9 non-blocking (G-1..G-9; full table in the BID §Layer 1). The three that shaped the product:
- **G-1 / G-4 the arithmetic.** The client's string returns 17; 17 + Miami + New York = 19 of 21. The product had to be a reconciliation first.
- **G-6 OAA.** The client asked for "insight" and pointed at functions that compute expected outs. The plane has no tracking, so every range object is a
  neighbor proxy, and the def-stream anti-drift rule (UC#4, UC-DEF-001) applies: never call it OAA.
- **G-7 the shift.** The pool must be audited, not assumed comparable.
**Correction to G-1 (recorded in `07` §6):** the BID said the string also returns "1 spring-training play (2026-03-19 vs TB)". The build finds 0: the T0
probe's spring row was Turner *batting* ("Trea Turner reaches on a fielding error by third baseman Raynel Delgado"), caught by a broader search.

## 3 · `source-system-profiler`
| Item | Finding |
|---|---|
| House log | `data/phillies/phils_2015..2026.parquet`, K58 column set via K67 `load_house` (TP-1 applied); 2026: 2026-03-01 → 2026-10-01 |
| 2026 regular season | 162 games, all with both roles; Turner at SS (Phillies pitching) in **154** |
| Key | `game_pk, at_bat_number, pitch_number`: 0 duplicates |
| `des` storage (**EC-2, new**) | 2015–25: repeated on **every pitch** of the at-bat (100% populated). 2026: last pitch only (25.6% of rows). A `des` filter without a terminal-row rule counts one error once per pitch (Gregorius 2021 read 54 in the first build run). |
| Hit coordinates | `hc_x`/`hc_y` on all 17 batted-ball errors; PA-L1 convention asserted (RHB grounders to 3B/SS, median `loc_x` < 0) |
| `if_fielding_alignment` | Standard / Strategic / Infield shift across 2015–26; non-Standard on 41.6% of LHB grounders even post-ban |
| `fielder_2` | not in the K58 column set; GS-1 cannot name the catcher on a candidate (noted) |
| Error fields | none: Statcast has no error flag beyond `events = field_error` (batter reaches); errors on FCs, force plays, hits and runner plays live only in `des` |

## 4 · `domain-steward-proxy`: carry-ins (labelled, never computed on)
| ID | Carry-in | Source |
|---|---|---|
| CI-1 | 21 errors in 2026, most in MLB; Statcast OAA −10, the lowest of his career; Dombrowski: he opens 2027 at SS but must improve | ClutchPoints (Dec 2026) |
| CI-2 | 15 errors through 7/20 (the Dodgers game: 200th HR, "four miscues", one charged); 8 errors in all of 2025 | Inquirer 7/20; NBC Philadelphia; MLB.com 7/21; Last Word on Sports |
| CI-3 | his 20th error came Monday 8/24 at Seattle | NBC Sports (Rotoworld) 8/25 |
| CI-4 | throwing error on a pickoff play, New York, 6/26 | client |
| CI-5 | Miami, late July, 1st inning, Wheeler start: throw down to second dropped between Realmuto and Stott; Turner's throw to third gets away | client |
| CI-6 | early-season manager change; Mattingly interim by July | Yardbarker; MLB.com |
| CI-7 | 2024: "13 defensive errors" (one source; the text count reads 17) | ClutchPoints |

## 5 · `business-glossary-agent` (provisional terms, first use)
| Term | Definition |
|---|---|
| **Text-named error (EC-1)** | A play whose last-pitch `des` says "… error by shortstop *X*" with *X* at `fielder_6` on that row. One row per error named. |
| **Base-state error candidate (GS-1)** | A mid-at-bat transition with no ball in play in which a runner advances ≥ 2 bases or scores from 1st/2nd. A candidate, never an error. |
| **Reconciliation (RC-1)** | Official total = text-named + client-confirmed base-state + carry-in + unaccounted, with unaccounted bounded by dated carry-ins. |
| **Scoring-change candidate (SC-1)** | A hit on a ball credited to the subject at SS whose XO-1 out probability ≥ .75. Descriptive. |
| **SS-credited ball** | Regular-season batted ball with `hit_location = 6` while the subject is `fielder_6`. Not a chance. |
| **Error rate (ER-1)** | Text-named errors per 100 SS-credited balls. |
| **Neighbor out probability (XO-1)** | Share of comparable balls (EV ±2, LA ±1, distance ±5 ft; SS-zone grounders, Standard alignment, Phillies games, subject excluded) that became outs (notebook out list). Classes: routine ≥ .75, makeable .60–.75, tough < .60. **Not OAA.** |
| **Zone conversion (XO-2)** | Outs minus Σ neighbor out probability over every SS-zone Standard grounder while the subject played SS, converted by anyone. Post-filing, descriptive. |
| **Shift bend (SH-1)** | Era × batter-side change in where SS-credited grounders land and who takes SS-zone grounders. |
| **Busiest fortnight (CL-1)** | Most located errors in any 14-day window, against 10,000 random re-deals over SS-credited balls. |
| **Runs after (RV-1)** | Opponent runs from the error pitch to the end of the half-inning. Unearned-run proxy. |
