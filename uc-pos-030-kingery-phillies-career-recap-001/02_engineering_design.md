# 02 · Engineering Design: `uc-pos-030` (UC #72)

## 1 · Model (`data-architect`)
| Object | Grain | Source | Key |
|---|---|---|---|
| subject frame `d` | pitch | house log, batting role, R, 2018–21, `batter == 664068` | `game_pk, at_bat_number, pitch_number` |
| epilogue `d26` | pitch | house log, pitching role, R, 2026, `batter == 664068` | same |
| `bat_all` / `phif` | pitch | Phillies batting rows (pools) / Phillies pitching rows 2018–21 (fielders, assists) | same |
| season panel, pools | batter × season (× half) | K67 → K61/K60 `season_panel`, K54 `hitter_seasons` | `batter, game_year[, half]` |
| FR-1 | batter | `bat_all` × `pitcher == 608331`, pooled by PW-1 | `batter` |
| OA-1 | PA × fielder | `phif` terminal rows | `game_pk, at_bat_number, fielder` |
| ML-1 | moment | terminal rows of `d`, `phif`, `d26`, joined by play key | `moment_id` (unique), play key |

## 2 · Joins (`join-validator`)
- OA-1 → terminal coordinates on `game_pk, at_bat_number`: one row per assist (asserted max 1 per PA × fielder).
- ML-1 moments → terminal rows: every moment matches a real play with the same date (harness I).
- GW-1 one deciding PA per win: 927 for 927 (DQ GW-1; harness H re-derives from raw).
- AS-1 comparison: Kingery / Realmuto / Harper on the same two windows from one frame; no fan-out (one row per window × batter).

## 3 · EDA (`eda-agent`)
`eda/dp_uc72/kingery_reg_2018_21.md` via `phillies_dp.eda.to_file` (4,480 × 94; bat-tracking columns 100% null, as expected for 2018–21).

## 4 · Metadata map (`metadata-mapper`)
| Column | Term | Mapping |
|---|---|---|
| `batter`, `pitcher` | Player id (MLBAM) | exact |
| `fielder_3..9` | Phillies fielder by position (pitching rows) | exact |
| `des` | Play text (terminal row, EC-2) | exact |
| `description` | Pitch result (BU-1 attempt classes) | exact |
| `woba_value`, `woba_denom` | Statcast wOBA atoms | exact; **not** used for house wOBA (D-1) |
| `hc_x`, `hc_y` → `loc_x`, `loc_y` | Batted-ball location (PA-L1) | derived, inherited |
| `player_name` (2026 pitching rows) | Phillies pitcher name | contextual (role-dependent) |

## 5 · Dashboard spec (`dashboard-specifier`)
Ten chapter tabs over one reading column (house shell from `dp_uc62` via `dp_uc67`): The story · The arrival · The career · First half 2019 · Max Fried · The glove and the legs ·
Home runs and deciding runs · Epilogue 2026 · The reel · Receipts. Masthead chips carry every HP verdict; four tiles; a season inspector.
**Clip layer (new):** each featured moment renders a 16:9 `<video>` slot whose source is `dp_uc72_clips/<slot>` (or `?clips=<folder>/`). A missing file falls back to
the play text, the slot name and a Gameday link. *Load clips from a folder* maps picked files to slots by exact file name (object URLs; nothing uploaded).
*Play the reel* plays every filled slot in date order (featured only by default). Chapter filter on the reel. Plotly from the pinned CDN only.
