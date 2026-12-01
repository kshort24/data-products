# 03 · Governance

## 0 · Rule-1 search before declaring anything new
Searched: MLB kernels (`dp_uc*_kernel.py`), `Baseball Functions.ipynb`, the repo ledger + pending patches, control-plane `03` files, by name and synonyms.
| Need | Hits | Decision |
|---|---|---|
| Slash line, wOBA by season weights | K56/K57 `nresults_unrounded` (WB-2) | **Inherit** via K67 |
| xwOBA per PA | K54/K53 `xwoba_pa` (XW-1) | **Inherit** |
| Swing / whiff / chase / zone / OOZ contact / HH / barrel panel | K57 `cell_panel`, K60 `season_panel` | **Inherit** |
| Pull-air | K46/K56 `pull_air` | **Inherit** |
| Percentile / rank in a pool | K54 `house_percentile` (KP-1), `hitter_seasons` | **Inherit**; subject inserted by `rank_in_pool` (wrapper, no new math) |
| Two-sample change call | K60 `ch1`, K44 `two_prop_z` | **Found, widened** → AS-1 (adds direction, P/PA Welch t) |
| Runs created | K48 `runs_created` ("runs on watch") | **Inherit** |
| Fastball velocity segment | K57 `velo_segment` (VS-1) | **Inherit** |
| Bat tracking | K40 `bat_tracking` (BT-1) | **Inherit** |
| Spray frame + field outline | K67 `spray_frame_for`, `field_outline` | **Inherit** |
| Cumulative slash by PA | K61 `pa_ledger`, `cum_slash` (CM-2) | **Inherit**; barrel column added in the build (receipt) |
| TP-1 frame rule | K67 `load_house` | **Inherit** (house), re-applied to the opponent file in `load_subject` |
| Client legacy functions | K51 `extract` (IX-1) | **Inherit** |
| Career loader for a non-house subject | K61 `load_career` (house + opponents) | **Found but subject-hard-coded** → `load_subject` (opponents only) |
| wRC+ | dp_uc20 SC-1 (wRAA/wRC), dp_uc31 `wrc_plus_approx` = wOBA/lgwOBA × 100 | **Found, not fit:** SC-1 has no wRC+, UC31's ratio is not the wRC+ form → **WR-1 new** |
| "Swing for the fences", carry-over, platoon risk vs a pool, shielding | 0 hits | **New:** FS-1, ST-1, PL-1, SH-1 |
Tally: 14 inherited, 1 generalized (`load_subject`), 6 new (AS-1 counted new as a widening of ch1).

## 1 · Inheritance (`technical-lineage-builder`)
`dp_uc68_kernel.py` imports `dp_uc67_kernel` (which asserts its own 27-file chain) plus `dp_uc51_kernel`, `dp_uc57_kernel` and `mlb_data`; four pins frozen
in `dp_uc68_pins.json` at 23:55:57 ET (after the BID): dp_uc67_kernel `a9c3a3da45cb5f72`, dp_uc51_kernel `4845bae228615bf2`, dp_uc57_kernel `601e958a9927313c`,
mlb_data `7e670f6f34b3ce3f`. IX-1 records a sha256 per extracted client function (`K51.IX_PIN`). No inherited file was edited.
**Section B (non-breaking):** `load_subject`, `client_frame_np`, `as1`.

## 2 · New KPI specs (`kpi-calculator`; bars written into the BID at 23:52 ET, before code)
### AS-1 approach-shift call (provisional)
Plain: did a rate move between two periods by more than noise? Formula: pooled two-proportion z on the house numerator/denominator
(`APPROACH` registry in the kernel: swing = swings/pitches; chase = chases/OOZ pitches; whiff = whiffs/swings; IZ whiff = z_whiffs/z_swings;
OOZ contact = (OOZ swings − OOZ whiffs)/OOZ swings; zone = in-zone/typed pitches; pull-air = pull air BIP/BIP; barrel, HH = /BIP; BB%, K% = /PA;
OBP = (H+BB+HBP)/(AB+BB+HBP+SF)). P/PA: Welch t on per-PA pitch counts. |z| ≥ 1.96 CHANGED · ≥ 1.0 LEANS · else SAME. Grain: era. Baseline 2020–24.
Edge: empty denominator → n/a. Reported in **points** (level change), never as a % of the base.
### FS-1 "swing for the fences" (provisional)
Legs on AS-1 2025 vs 2020–24: L1 swing up CHANGED · L2 pull-air up ≥ LEANS · L3 barrel up ≥ LEANS · L4 BB% down or K% up ≥ LEANS.
4 STRONG · 3 SUPPORTED · 2 PARTLY · ≤ 1 NOT SUPPORTED. Disclosure: L2, L3 seen; L4 client-seen; L1 unseen. **Result: 4/4 STRONG.**
### ST-1 carry-over (provisional)
Each FS-1 leg on AS-1 2026 vs 2025; HELD unless CHANGED back toward the 2020–24 side. ≥ 3 HELD · 2 MIXED · ≤ 1 REVERTED. **Result: 2/4 MIXED** (swing, BB/K held; pull-air, barrel reverted).
### PL-1 platoon risk (provisional)
Pool: Phillies LHB-seasons 2015–26 with ≥ 50 PA vs LHP (house `pos`, `stand == "L"`). A: Varsho 2020–26 xwOBA vs LHP < pool median. B: his split gap
(xwOBA vs RHP − vs LHP) > median gap of pool seasons with ≥ 50 vs LHP and ≥ 150 vs RHP. Both → PLATOON RISK · one → WATCH · none → NO FLAG.
**Result: A .264 < .287 (n 43), B .043 > .036 (n 41) → PLATOON RISK.**
### SH-1 shielding (provisional)
Share of PA vs LHP, 2025 vs 2020–24, AS-1 rule; lower and ≥ LEANS → shielded. **Result: 20.7% vs 22.5%, z −0.68, SAME → not shielded.**
### WR-1 wRC+, park-unadjusted (provisional)
wRAA = (wOBA − lg wOBA)/wOBA scale × PA; WR-1 = 100 × (wRAA/PA + lg R/PA)/(lg R/PA); constants by season from `wOBA and FIP Constants.csv`; pooled
seasons sum wRAA and league runs season by season. Not FanGraphs wRC+ (no park factor, no non-pitcher base). DQ WARN band ±10 vs the FanGraphs carry-in.
**Result: 2025 122.0 · 2026 75.8 (FG 78) · career 94.9 (FG 95).**

## 3 · Lineage to the published numbers
varsho.parquet → `load_subject` (id lock, K49 weights, TP-1) → `season_panel` / `approach_rates` / `pull_air` / `bat_tracking` / `velo_segment` →
`out/dp_uc68_*.csv` + `headlines.json` → `dp_uc68_narrative` → report / PDF / dashboard. Pool: `phils_2015..2026.parquet` → `load_house` → `hitter_seasons`
+ `pull_air` → `pool_hitter_seasons_250.csv` → `kp1_ranks.csv`. Client cells: opponent parquets → `client_frame_np` → IX-1 legacy functions →
`client_cells_by_year.csv`, `client_approach_2025_vs_other.csv` → `dp_uc68_hp.py` → `hp_grades.csv`.

## 4 · Defects and findings (carried to the DPO)
| ID | Finding | Disposition |
|---|---|---|
| D-1 | Client's quoted .556 / 16.5% / 64 G reproduce nowhere | HP-04/05/01 NOT CONFIRMED; E-2 |
| D-2 | Legacy `nresults`: OBP over PA (REC-2) and PA incl. `truncated_pa` (TP-1) still in the notebook | CR-1, CR-2; E-3 |
| D-3 | Legacy `whiff_rate` inner merge drops zero-whiff cells | CR-5 (governed functions used) |
| D-4 | Legacy `chase_rate` zone rate counts zone-less rows in-zone | CR-6 |
| D-5 | Client annotation format bug (".0.548") | CR-3 |
| F-1 | House 2024 log has no `attack_angle` | E-5 (BT-1 2024 bat speed only) |
| H-1 | Our harness misread XW-1 (counted PA ends with null `woba_denom`) | harness fixed to the spec; build unaffected (`05` §4) |
| ENV-3/4 | pip `TMPDIR` (5th) and kaleido `HOME` (new) on the full `/sessions` volume | E-4 |

## 5 · Privacy and tags (`privacy-watchdog`, `data-tagger`)
Public MLB performance data and public reporting only. No PII beyond a public figure's name and MLBAM id. Health carry-ins (CI-3, CI-5) are public
reports, labelled, never joined to performance and never inferred from it (G12). **CLEAR for internal use**; external publish after DPO review (C1, C6).
Tags: domain `pos` · subject area At-Bat Outcomes, Plate Discipline, Batted Ball, Bat Tracking · sensitivity Internal · product `uc-pos-027`.
