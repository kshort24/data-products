# 01 · Strategy & Intake: `uc-pos-027`

## 1 · Ledger and ID reservation
Repo ledger tail (`uc_ledger_AI.md`) stops at UC51; the UC67 patch (`uc_ledger_AI_PATCH_uc-pos-026-bohm-career-retrospective.md`) reserves
**UC #68 / dp_uc68 · pos `uc-pos-027`** and wins (house rule). Collision check 23:49 ET: no `dp_uc68*` in the MLB root or `out/`, no `uc-pos-027` folder,
no `dp_uc68` / `UC #68` string in either plane; `uc-wx-001` (Georgia weather) claimed no UC number. Folder: `uc-pos-027-varsho-acquisition-001`
(the uc-pos-008 Arraez slug pattern).

## 2 · Use-case validation (gap report)
**Go.** No blocking gap.
| # | Gap | Class | Resolution |
|---|---|---|---|
| U-1 | "64 games", ".556", "16.5%" quoted without a source | non-blocking | graded as HP-01/04/05 after IX-1 reproduction |
| U-2 | Comparison population "since 2020 (? should I do 2015?)" | non-blocking | 2015 (house pool); 2020–26 sensitivity printed |
| U-3 | "Other years" baseline includes 2026 | non-blocking | governed baseline 2020–24 (AS-1); client frame kept for grading |
| U-4 | wRC+ "if possible" with no park factors in the plane | non-blocking | WR-1 park-unadjusted + FanGraphs carry-in, labelled |
| U-5 | "% change vs level change" left open | non-blocking | decided with a reason (`00` §6) |
| U-6 | Four threads with no scope | non-blocking | three built small, one declined on a cell census (BL-1) |
| U-7 | Defense mentioned | non-blocking | out of scope by the client's own acceptance |

## 3 · Source profiling (`source-system-profiler`)
| Source | Profile |
|---|---|
| `data/opponents/varsho.parquet` (pulled 2026-11-30 22:27) | 11,692 pitches · one batter id 662139 · bats L · 2020–26 · R 11,365 · postseason 327 (2023 F 19; 2025 D 52 / L 115 / W 141) · last regular game 2026-09-19 · no PITCH_KEY duplicates |
| Other opponent files carrying "Varsho, Daulton" | 5 team files, 27 rows, all duplicates of the subject file → client frame = 11,692 (`client_frame_np`) |
| Teams in the log | ARI 2020–22 · TOR 2023–26 · HOU 2026 (622 pitches, 161 PA) |
| `truncated_pa` | 4 rows (2022: 1, 2023: 2, 2026: 1) → TP-1 non-terminal |
| CDE completeness | launch_speed 99.6% of BIP · pitch_type 99.67% · zone 100% of typed pitches · hit coordinates 99.9% of BIP |
| Bat tracking | bat_speed on 17.8% / 44.4% / 50.9% / 50.2% of pitches 2023–26 (all swings tracked ≥ 93% from 2024) |
| Pool: house `pos` 2015–26 (K67 `load_house`) | 271,262 regular-season batting pitches; 104 hitter-seasons ≥250 PA (40 hitters); 2024 log has no `attack_angle` (F-1) |
EDA to file only: `MLB/eda/dp_uc68/subject_r.md`, `MLB/eda/dp_uc68/pool_pos_r.md`.

## 4 · Domain context and carry-ins (`domain-steward-proxy`)
| CI | Fact (never computed on) | Source |
|---|---|---|
| CI-1 | One-year, $12M with the Phillies, 2026-11-30 | Philadelphia Inquirer; The Athletic via MLB Trade Rumors |
| CI-2 | Traded TOR → HOU, 2026-08-03 | FanGraphs headline |
| CI-3 | 2025: first month lost to shoulder-surgery recovery, ~2 months to a left hamstring strain; 71 G; .238/.284/.548, 20 HR, 271 PA; 15.9% barrel | RotoWire / CBS |
| CI-4 | FanGraphs 2026: 140 G, 526 PA, wOBA .281, wRC+ 78; career wRC+ 95 | FanGraphs |
| CI-5 | Arthroscopic surgery to remove cysts, left wrist, 2026-09-30 | Wikipedia; FanGraphs |
| CI-6 | Phillies lineup "tilts left-handed"; Gleyber Torres signed the same day | Inquirer; Crossing Broad |
**Conflicts resolved:** CI-3's 71 G vs 67 games with a PA in the log (defensive / no-PA appearances; G is a carry-in, never computed). CI-4's 140 G vs 133
with a PA (same). The governed 2025 and 2026 lines equal CI-3 / CI-4 to the third decimal (DQ REC-1..REC-4).

## 5 · Glossary (`business-glossary-agent`)
Inherited, not redefined: Plate appearance (K57 `pa_rows` + TP-1), AB, BA/OBP/SLG/OPS, wOBA (WB-2), xwOBA (XW-1), barrel (D6), hard-hit (D2),
swing/whiff/chase/zone (cell_panel), pull-air (K46/K56), runs on watch (K48), KP-1 percentile, VS-1, BT-1, PA-L1 / DR-1 spray.
New, provisional (specs in `03` §2): **AS-1** approach-shift call · **FS-1** swing for the fences · **ST-1** carry-over · **PL-1** platoon risk ·
**SH-1** shielding · **WR-1** wRC+ (park-unadjusted).
