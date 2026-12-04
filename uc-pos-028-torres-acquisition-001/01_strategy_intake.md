# 01 · Strategy & Intake: `uc-pos-028`

## 1 · Ledger and ID reservation
**UC #69 / dp_uc69 · pos `uc-pos-028`**, reserved by the UC68 ledger patch ("Next available: UC #69 / dp_uc69 … pos `uc-pos-028`", 2026-12-01).
Collision check 00:51 ET: no `dp_uc69*` in the MLB root or `out/`, no `uc-pos-028` folder (`uc-pps-028-…` is the pitching stream), no `dp_uc69` / `UC #69`
string in either plane outside the reservation. Folder: `data-products/uc-pos-028-torres-acquisition-001/`.

## 2 · Use-case validation (`use-case-validator`): gap report
**Go.** No blocking gap. The client called the use case weakly fleshed out; the gaps are what that means, each resolved by a filed default.
| # | Gap | Class | Resolution |
|---|---|---|---|
| G-1 | No stated audience or decision | non-blocking | Same buyer as UC68 (front office / hitting / pro scouting) on the day of the signing (CI-1); offense only |
| G-2 | "The last two years" has no comparison period | non-blocking | Baseline 2022–24 (three seasons before Detroit), 2018–24 sensitivity; BID §Eras |
| G-3 | "High OBP", "limited SLG", "limited chase", "crush" have no bar | non-blocking | OS-1 / LC-1 / CR-1 filed in the BID before ranks were computed |
| G-4 | "Swing decisions" has no definition | non-blocking | SD-1 on the house K59 zone geometry + Statcast run value; descriptive |
| G-5 | Bat speed and velocity are asides ("feeling around in the dark") | non-blocking | BT-1 / BS-1 and VS-1, inherited measures; no verdict beyond BS-1's trend call |
| G-6 | The notebook selects `hr_rate` and `pull_air_rate` that the shown merges do not produce | non-blocking | Reported as CR-6; governed panel carries both |

## 3 · Source profiling (`source-system-profiler`)
| Source | Rows | Fitness |
|---|---|---|
| `data/opponents/gleyber.parquet` (client pull 2026-11-30 23:03) | 20,260 pitches; R 19,270; postseason 990 | FIT. One batter id (650402), no PITCH_KEY duplicates, 2018-04-22 → 2026-09-22 |
| 60 other `data/opponents/*.parquet` carrying his id | 1,442 rows | All duplicates of the subject file (client frame = 20,260 = subject; DQ EN-3) |
| House log `data/phillies/phils_2015..2026.parquet` via K67 `load_house` | 271,262 batting rows, R | FIT. Pool for KP-1 (104 seasons ≥250 PA, 40 hitters) and CR-1 (93 RHB-seasons ≥50 PA vs LHP) |
| `wOBA and FIP Constants.csv` | by season | FIT (WB-2, WR-1) |
| CDE completeness (subject, R) | | launch_speed 99.7% of BIP · pitch_type 99.64% · zone 100% of typed · geometry located 99.64% · delta_run_exp 99.70% |
| Bat tracking | tracked share of swings: 2023 42% · 2024 93% · 2025 98% · 2026 99% | 2023 shown, never compared; BS-1 reference = 2024 |
| `truncated_pa` | 7 rows (6 regular season: 2021 1, 2022 3, 2024 1, 2025 1; 1 in the 2024 postseason) | TP-1 frame rule (non-terminal) |
EDA to file: `MLB/eda/dp_uc69/subject_r.md`, `pool_pos_r.md` (house rule: never printed to context).

## 4 · Domain context and carry-ins (`domain-steward-proxy`)
| CI | Fact | Source | Use |
|---|---|---|---|
| CI-1 | One year, $12M with the Phillies, 2026-11-30 | Philadelphia Inquirer; ESPN via ClutchPoints | context only |
| CI-2 | 2026: .727 OPS in 420 PA with Detroit; "limited by injuries" | Philadelphia Inquirer | REC-1 reconciliation (420 PA / .727 reproduced exactly) |
| CI-3 | 2026: 18.9% chase, 13.5% walk rate | Philadelphia Inquirer | REC-2/3 bands (house 18.9% / 13.6%) |
| CI-4 | 9.1% walk rate with the Yankees 2018–24 | NBC Sports Philadelphia | REC-4 band (house 9.1%) |
| CI-5 | Lineup described as left-handed-heavy; Varsho (L) signed the same day | Metro Philadelphia via Digg; UC68 | framing of Q5 (the house log measures it: 56.7%) |
| CI-6 | Bohm to Kansas City; Torres projected at 2B, Stott at 3B | Flashscore; Tixel | framing only (defense out of scope) |
**No conflicts.** Every reconcilable carry-in matched the governed number inside its band (DQ REC-1..4 PASS).

## 5 · Glossary (`business-glossary-agent`)
New, provisional (full specs in `03` §2): **OS-1** on-base profile · **LC-1** limited chase · **DS-1** discipline shift, selective or passive · **SD-1**
swing decisions by zone region · **CR-1** crushes lefties (RHB mirror of PL-1) · **BS-1** bat-speed trend.
Terms used, inherited: *heart / edge-in / edge-out / waste* (K59 `zone_region`: one ball width either side of the rulebook edge) · *Detroit line* = 2025–26
pooled · *house percentile* = share of the pool strictly worse (KP-1) · *chase* = swings / typed pitches with `zone` > 9.
