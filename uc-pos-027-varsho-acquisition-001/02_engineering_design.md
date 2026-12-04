# 02 · Engineering Design

## 1 · Data model (`data-architect`)
Pitch grain throughout; no new tables. Three frames, one kernel.
| Frame | Grain | Built by | Used for |
|---|---|---|---|
| Subject `d` | pitch, regular season, MLBAM 662139 | `K68.load_subject` (varsho.parquet → K49 weights → TP-1 → era/team/velo_seg/game_seq) | every Varsho number |
| Subject postseason | pitch, game_type ∈ F/D/L/W | same loader, `game_types=None` | own ledger only (`postseason_ledger.csv`) |
| Pool `pool` | pitch, Phillies batting, regular season 2015–26 | `K67.load_house` (LP-1 + K58 columns + TP-1) | KP-1 ranks, PL-1 pool, BT-1 boxes, lineup context |
| Client frame | pitch, the client's `nphl[player_name == pn]` | `K68.client_frame_np` | HP reproduction only |
Aggregation grains: `game_year`, `era` (2020-24 / 2025 / 2026), `p_throws`, `pitch_group`, `velo_seg`, `team`, `batter × game_year` (pool).
Eras are labels, not tables; 2020 (60 games) is inside 2020–24, labelled.

## 2 · Joins (`join-validator`)
No cross-source joins at pitch grain. Every merge is level-on-level of grouped outputs on identical keys (season_panel ⨝ pull_air ⨝ typed counts ⨝
P/PA). Assertions: subject PITCH_KEY unique (EN-2), pool one row per batter-season (POOL-1), subject never in the pool (POOL-2), AS-1 OBP numerator /
denominator reproduce WB-2 OBP exactly (kernel assert), cumulative endpoints equal season-panel values (CM-1).

## 3 · EDA (`eda-agent`)
`phillies_dp.eda.to_file` only (MLB `CLAUDE.md`): `eda/dp_uc68/subject_r.md` (11,365 × 140; 8 fully-null deprecated columns), `eda/dp_uc68/pool_pos_r.md`
(271,262 × 94; swing-path detail fields 91.7% null, i.e. pre-2024 rows). Nothing printed to context. Findings carried: 3 doubleheader days ordered by
game_pk fallback (DH-1; cumulative lines can sit one game off on those days, endpoints unaffected); 3 PA ends in 2021 with no `woba_denom` (XW-1 excludes them).

## 4 · Metadata map (`metadata-mapper`)
| Physical | Glossary term | Map |
|---|---|---|
| `estimated_woba_using_speedangle` | xwOBA contact expectation (XW-1) | exact |
| `launch_speed_angle == 6` | Barrel | exact |
| `zone` 1–9 / 11–14 | In zone / out of zone | exact (rows with no pitch_type excluded, AB-1) |
| `bat_speed`, `swing_length`, `attack_angle` | BT-1 swing measurables | exact; coverage printed |
| `release_speed > 94.9` | VS-1 High Velo | exact (null velo → NA) |
| `hc_x`, `hc_y` → `loc_x`, `loc_y` | PA-L1 spray coordinates | exact; LHB convention asserted (pulled grounders +x) |
| `inning_topbot` + teams → `team` | Batting team | derived, used only to label 2026 TOR/HOU |

## 5 · Dashboard spec (`dashboard-specifier`)
House shell (dp_uc62 → dp_uc67): masthead with status chips (status, DQ, harness, FS-1, ST-1, PL-1, data-through), four tiles (2025 SLG rank, 2025 barrel
rank, 2026 chase, vs-LHP xwOBA), a season inspector (default 2025), six tabs: The story · 1 Season line (F1–F4) · 2 2025 in Phillies terms (F5 + rank
table) · 3 Approach (F6, F10, F9 + AS-1 table + threads) · 4 Lefties and the lineup (F7 + split table) · 5 Hand × group (F8 + cell table) · Receipts
(HP grades, code review, carry-ins, caveats). plotly.js from the pinned CDN (`render.plotly_script_tag()`), never inlined; dark-mode re-theme carried.
