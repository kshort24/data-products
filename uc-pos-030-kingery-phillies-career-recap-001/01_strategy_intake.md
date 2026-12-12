# 01 · Strategy & Intake: `uc-pos-030` (UC #72)

## 1 · ID reservation and collision check (23:40 ET)
- UC71 ledger patch: "Next available: UC #72 / dp_uc72 (pps `uc-pps-043` · pos `uc-pos-030` · cat `uc-cat-003` · def `uc-def-004`)".
- Searched both planes for `dp_uc72`, `uc-pos-030`: only the UC70/UC71 reservation lines. No `dp_uc72*` file in the MLB root or `out/` before 23:45.
- Reserved: **UC #72 · `uc-pos-030` · `dp_uc72` · folder `uc-pos-030-kingery-phillies-career-recap-001`**. Next after this: UC #73 (`pos` next `uc-pos-031`).

## 2 · `use-case-validator`: gap report
Verdict **GO**, 0 blocking, 8 non-blocking (G-1..G-8; full table in the BID §Layer 1). The three that shaped the product:
- **G-5 "All-Star".** No league log: the case is made in the Phillies frame (house first halves; Realmuto, the club's lone 2019 All-Star; the 6/30 roster-reveal cut) and labelled so.
- **G-8 video.** No `play_id` in the house schema; the moments ledger keys plays by `game_pk` + `at_bat_number` and gives each a clip-slot name.
- **G-2 the frame.** 2026 rows are Phillies-*pitching* rows (he was a Cub); the epilogue is never pooled with the career.

## 3 · `source-system-profiler`
| Item | Finding |
|---|---|
| House log | `data/phillies/phils_2015..2026.parquet`, K58 column set via K67 `load_house` (TP-1 applied); anchor 2026-10-01 |
| Subject frame | 4,480 regular-season pitches, batting role, 2018–21; 309 games with a PA; 0 duplicate keys; no non-regular rows |
| Appearances | 147 / 126 / 36 / 15 = 324 (PA + fielding + pinch-run games), matching CI-1; 2022's single game (0 PA) is outside the frame |
| 2026 | 15 rows, 4 PA, 2 games (4/13 at CBP, 4/21 at Wrigley), all Phillies-pitching rows |
| Tracking | `launch_speed`/`hit_distance_sc` on batted balls; his 2018 pitching appearance (8 batters) has no pitch tracking |
| `des` | every pitch 2015–25 (EC-2): all `des` reads use the terminal pitch |
| `woba_denom` | null on 9 of his 2018 PAs (5 are the bunt singles): the root of D-1 |
| IBB | 0 `intent_walk` rows 2018–25 in the whole house log (IB-1) |
| EDA | `eda/dp_uc72/kingery_reg_2018_21.md` (to file, per the MLB `CLAUDE.md`) |

## 4 · `business-glossary-agent`: new terms (scoped to this product)
| Term | Definition |
|---|---|
| FR-1 head-to-head | Regular-season PA with `pitcher == ` the named pitcher (id by name-parse); house wOBA pooled across seasons by PW-1 |
| PW-1 pooled wOBA | Σ season numerators / Σ season denominators, numerators rebuilt from `season_panel` atoms and asserted to reproduce each season's wOBA (< 5e-4) |
| AS-0 / AS-1 | First half = games before that season's ASG date (CI-5; 2020 excluded). AS-1 = rank in Phillies first halves ≥150 PA + comparison with the club's All-Star on two cuts |
| OA-1 outfield assist | Terminal-row `des` naming "(left|center|right) fielder X to <fielder>"; credit by the id at that position's `fielder_7/8/9`. Class: double-off (batter retired on a caught liner/fly) or throw-out |
| BU-1 bunt attempt | A pitch described as foul_bunt / missed_bunt / bunt_foul_tip, or a ball in play the play text calls a bunt |
| PO-1 positions | Games at each position from `fielder_3..9` on Phillies-pitching rows; appearance only |
| CU-1 | Season-to-date house wOBA by PA via `cumulative_frame` with a house-weight metric; endpoints = `season_panel` |
| ML-1 moments ledger | One row per moment: play keys, context, play text, `why`, clip slot `dp_uc72_clips/<id>_<slug>.mp4`, Gameday link; `featured` flags the plays the report cites |
| GW-1 deciding run | Inherited (uc-pos-026): in a Phillies win, the PA in which the Phillies passed the opponent's final score |

## 5 · `domain-steward-proxy`: carry-ins and quirks
Carry-ins CI-1..CI-9 are listed in the report §9 with sources. Quirks surfaced: automatic IBB absent (IB-1); Statcast nulls `woba_denom` on bunts (D-1);
2026 `player_name` on Phillies-pitching rows is the Phillies pitcher (used to name Alvarado, checked in harness G); the 2018-08-16 pitching cameo is untracked.
