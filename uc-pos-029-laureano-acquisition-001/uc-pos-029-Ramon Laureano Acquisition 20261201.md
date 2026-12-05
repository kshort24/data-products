```yml
# Identity
name: Ramon Laureano Acquisition Read 20261201
id: uc-pos-029-Ramon Laureano Acquisition 20261201
description: >
  Offense-only acquisition read on Ramón Laureano (MLBAM 657656, bats R) after the Phillies signed him for 2027 (CI-1), with the org's first governed
  forecast on a pos read. Season panel 2018-26, cumulative wOBA/OPS, the scratch's claims graded (CR-1 lefties, MF-1 middle of the field, HV-1 velocity,
  HH-1 hard contact), playing-time share vs LHP (PT-1), base-state exposure (RO-1), the 2027 performance forecast by hand (PF-1, pre-registered, gated:
  SCENARIO ONLY) and its run value (RV-1). Driven by the client's prompt and scratch (intake/client_prompt_2026-12-04.md). PDF + dashboard + model card.

# Classification
value_stream: Phillies Offense
value_stream_code: pos
status: Build Complete — READY-CONDITIONAL, 8 conditions — Ready for DPO Sign-off
priority: Medium
classification: Internal (external publish permissible after DPO review of C1, C4, C7)

# People
personas: front office, hitting department, pro scouting, lineup construction, analytics (forecasting function)
owner: Kellen Short

# Relationships
parent_use_case: none (acquisition pattern and kernel uc-pos-028 Torres, K69) ; human parent client prompt 2026-12-04 and scratch
related: uc-pos-028 (K69, CR-1), uc-pos-027 (K68, WR-1), uc-pos-017 (DR-1 wedge), uc-pos-022 (VS-1), uc-pos-009 (BT-1), Hoskins 2023 counterfactual (shares the corpus constraint, E-2)
supersedes: nothing
sub_use_cases: [PF-2 re-registered forecast (proposed, E-2)]
closure: tripwires T-1..T-5 (07_platform_marketing.md §3); PF-1 backtest closure after the 2027 season (T-2)

# Metadata
ledger_uc: 70
created: 2026-12-04
last_updated: 2026-12-04
anchor: data/opponents/laureano.parquet max regular-season game_date 2026-05-30 (house anchor 2026-10-01)
forecast_season: 2027
build_artifact: dp_uc70_laureano_acquisition.py ; dp_uc70_forecast.py
kernel: dp_uc70_kernel.py (imports dp_uc69_kernel b4417f2918686184…)
model: out/dp_uc70_pf1_model.json ; model card out/dp_uc70_pf1_model_card.json (status fail -> SCENARIO ONLY)
report: dp_uc70_laureano_acquisition_report.md / .pdf
dashboard: dp_uc70_laureano_acquisition_dashboard.html
verification: dp_uc70_verification.py — 65/65
dq: 28 PASS / 3 WARN / 0 FAIL
governance_trail: Agents for Data Products/data-products/uc-pos-029-laureano-acquisition-001/

# Data References
kpis: [WB-2 slash + wOBA, XW-1 xwOBA, KP-1, K54 hitter_seasons, CM-2, WR-1, BT-1, BS-1, VS-1, DR-1 / PA-L1, CR-1, MF-1 (NEW), HV-1 (NEW), HH-1 (NEW), PT-1 (NEW), RO-1 (NEW), RV-1 (NEW), PF-1 (NEW, forecast)]
data_domains: At-Bat Outcomes, Batted Ball, Spray, Pitch Velocity, Base State, Bat Tracking, Forecast
defects_found: [D-1 corpus column intersection, D-2 projection path, D-3 figure title, D-4 render QA (8 fixes), D-5 stale figures (ENV-8), H-1 harness regex, B-1 BID timestamp, B-2 file count, CR-1..CR-9 client code]
```

# Ramón Laureano Acquisition Read: "Lefties, yes; platoon bat, no"

> **Document status:** Build complete. Deliverables: `dp_uc70_laureano_acquisition_report.pdf`, `dp_uc70_laureano_acquisition_dashboard.html`, PF-1 model card.
> Receipts: `out/dp_uc70_*`. Governance trail (00–07 + BID): control plane `data-products/uc-pos-029-laureano-acquisition-001/`.

## Business Context
### Problem Statement
The Phillies signed right-handed outfielder Ramón Laureano for 2027 (CI-1), likely to platoon in a corner (CI-4). The client's scratch asks how many PA he
should get against lefties, what hitter fills 125 PA vs LHP and 225 vs RHP, how often he bats with men on, and checks four profile claims.
### Business Questions — Answered
1. Traditionally hits lefties well? **PARTLY (CR-1 PARTIAL): 66th pct vs LHP, but an ordinary split; vs RHP also 66th pct.**
2. How many PA vs LHP? **PT-1 band at 350 PA: 82–150 (median 104); "75% of a regular" = 119; the client's 125 is CONFIRMED.**
3. What hitter in 125 / 225? **SCENARIO ONLY (PF-1 gate failed): .338–.349 wOBA vs LHP, .317–.328 vs RHP; +2 to +5 runs above average.**
4. Men on / RISP? **About 45% / 26% of PA (≈ 158 / 92 of 350); his RISP split is noise.**
5. Middle of the field? **CONFIRMED (MF-1, 77th pct); his best contact goes there.**
6. 95 / 96 mph? **HOLDS UP at 95 (HV-1); a real fall at 96.**
7. Hits it pretty hard? **NOT CONFIRMED (HH-1): mid-pool EV90 / hard-hit; barrel rate 83rd pct.**
### Actions
Front office / lineup: 125 PA vs LHP is a sound plan; he does not need protection from righties. Analytics: re-register the forecast as PF-2 after the
league batter-season pull (E-2). No contract, roster, health or defensive view is offered.

## Data Specification (summary)
Grain: pitch (Statcast), entity MLBAM 657656, regular season 2018–26 (12,275 pitches; postseason 179 in its own ledger). Pools: Phillies hitter-seasons
2015–26 ≥250 PA (104); RHB-seasons vs LHP ≥50 PA (93); RHB seasons 250–450 PA (26). Forecast corpus: house + 36 career files (190 hitters, 1,035 season × hand rows).
Known gaps: no league log (ranks Phillies-frame; corpus thin), no age term, 2026 constants for 2027, availability not modelled.
