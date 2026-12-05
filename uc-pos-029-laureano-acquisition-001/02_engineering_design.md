# 02 · Engineering Design: `uc-pos-029` (UC #70)

## 1 · `data-architect`: model
| Frame | Grain | Built by | Used for |
|---|---|---|---|
| Subject `d` | pitch, MLBAM 657656, regular season | `K.load_subject70` (K69 loader parameterised; K68 `_decorate`; TP-1; K58 game_seq) | every subject KPI |
| Subject post | pitch, postseason | same, `game_type != R` | postseason ledger only |
| Pool `pos` | pitch, Phillies batting, R, 2015–26 | K67 `load_house` via `load_pool` | KP-1, CR-1, PT-1, RO-1, MF-1, HV-1 pools |
| Forecast corpus | pitch → batter × season × hand | `dp_uc70_forecast.py`: `load_pool` ∪ 36 `load_career_file`, PITCH_KEY de-dupe, sensor columns NULL where absent | PF-1 |
| Target rows | batter × target season × hand | lags t−1..t−3 only, expanding pool means | PF-1 tuning / test |

## 2 · `join-validator`
| Join | Keys | Check | Result |
|---|---|---|---|
| Subject PA rows ↔ pitches (RISP split) | `game_pk`, `at_bat_number` | one terminal row per PA (`drop_duplicates`), left join, null-rows dropped | PASS: 3,047 PA on both sides |
| Pool seasons ↔ EV90 / direction counts | `batter`, `game_year` | many-to-one, left | PASS: POOL-1 one row per season |
| Corpus house ∪ career files | PITCH_KEY | de-dupe keep-first | PASS: ML-4 (561,855 rows; no cross-file duplicates) |
| CR-1 pool by hand | `batter`, `game_year`, `p_throws` | pivot, both hands required for the gap | PASS: 93 / 58 |

## 3 · `eda-agent`
To file only (`eda/dp_uc70/`). Points that shaped design: bat tracking absent before 2023 and partial in 2023 (BT-1 from 2024); 3 BIP without hit
coordinates (DEN-1 drops them); 2026 has 55 PA vs LHP (read for direction only); the PT-1 window holds 26 seasons, 20 of them before 2024 (the coverage
check would be thin, and it was).

## 4 · `metadata-mapper`
New physical columns, all derived: `direction` (DR-1), `men_on`, `risp` (from `on_1b/on_2b/on_3b`), `v95` / `v96` (from `release_speed`), corpus `den`,
`num`, `rnum`, `rxnum` (wOBA numerator/denominator, relative to league wOBA). No new source columns. `age_bat` exists only in opponent files: used for one
caveat line, never as a feature (A-2).

## 5 · `dashboard-specifier`
Chapters: story · 1 season line · 2 lefties · 3 PA vs lefties (+ RO-1) · 4 the 2027 forecast (scenario slider) · 5 spray · 6 velocity and contact · receipts.
Controls: season inspector; **scenario slider** (total PA 150–650, share vs LHP 15–55%) that re-prices each candidate's level + gap into wOBA by hand and
runs, with the τ² + σ²/PA interval, from published outputs only. Tiles: xwOBA vs LHP, PA vs LHP band, 2027 wOBA vs LHP range, runs, middle share.
plotly.js from the pinned CDN (MLB `CLAUDE.md`).
