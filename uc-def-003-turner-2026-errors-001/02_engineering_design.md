# 02 · Engineering Design: `uc-def-003` (UC #71)

## 1 · `data-architect`: model
| Object | Grain | Source | Notes |
|---|---|---|---|
| Defense frame | pitch (`game_pk, at_bat_number, pitch_number`) | house log, `phillies_role = pitching`, `game_type = R`, 2015–26 | PA-L1 `loc_x/loc_y` added |
| Error ledger | one row per error (19 located + carry-in) | EC-1 rows ∪ the GS-1 Miami row ∪ CI-4 | the reusable object (P3) |
| GS-1 transitions | pitch-pair within a PA | self-join pitch k → k+1 | candidates only |
| SS-season panel | season × `fielder_6` | defense frame | ER-1, pool ≥ 150 SS-credited balls |
| XO population | ball | SS-zone ground balls, Standard alignment, both roles, 2015–26 | subject excluded from the searcher |
| Shift panel | era × batter side | ground balls, both roles | SH-1 |
No external joins. Names come from the house batting rows (modal `player_name` per id), used for display only.

## 2 · `join-validator`
- **GS-1 self-join** (shift −1 within `game_pk, at_bat_number`): one successor per pitch by construction; last pitches have no successor and are
  excluded (their runner moves belong to the batted ball). Balls in play (`type = X`) excluded. Asserted: no fan-out (row count = pitches with a successor).
- **Ledger ← XO-1 merge** on the house key: left join, 19 → 19 rows; 10 matched (the XO population), 9 unmatched by design (non-Standard, outside
  the zone, < 10 neighbors, or no ball in play).
- **ER-1 errors ← balls** on `game_year, fielder_6`: left join from balls; seasons with balls and no errors get 0.

## 3 · `eda-agent`
EDA went to file (`phillies_dp.eda.to_file`, MLB `CLAUDE.md` rule): `eda/dp_uc71/error_ledger.md`, `xo1_subject_zone_balls.md`, `er1_ss_seasons.md`.
Findings that changed the design: (1) EC-2, the `des` storage change, found when the first all-years run gave Gregorius 2021 54 errors;
(2) 7 of 17 batted-ball errors fall outside the notebook's XO population, so 1 − xBA (UC-DEF-001's xFP) is carried beside it for every batted ball;
(3) every 2026 error with a launch angle is a ground ball (17/17).

## 4 · `metadata-mapper`
| Physical | Business term | Match |
|---|---|---|
| `des` (last pitch) | text-named error (EC-1) | exact, with EC-2 rule |
| `fielder_6` | shortstop on the play | exact |
| `hit_location` | fielder credited with the ball (not the zone) | exact; SH-1 documents the difference |
| `hc_x`, `hc_y` → `loc_x`, `loc_y` | where the ball was fielded or stopped | PA-L1 (K61) |
| `on_1b..3b`, `bat_score`, `post_bat_score` | base-out state; runs | exact |
| `estimated_ba_using_speedangle` | 1 − xBA = xFP (UC-DEF-001) | exact |
| `delta_run_exp` | Statcast run value of the play | exact; not the error-vs-out counterfactual |
| `if_fielding_alignment` | infield alignment | exact |
Unmapped by design: official error, chance, OAA, earned/unearned (not in the plane).

## 5 · `dashboard-specifier`
One page, house shell (`dp_uc71_turner_errors_map.html`): header; a five-tile strip (17 text · 1 base state · 1 carry-in · 2 unaccounted · 9/10 routine);
the field map (all SS-credited balls in grey, errors by kind; hover = date, opponent, inning, play text, EV, 1 − xBA, out probability, runs after;
legend toggles layers); the 19-row ledger. Plotly from the CDN pin via `render.plotly_script_tag()`; no inline plotly. No filters beyond the legend:
the object is small and the PDF carries the argument.
