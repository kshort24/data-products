```yml
# Identity
name: Gleyber Torres Acquisition Read 20261130
id: uc-pos-028-Gleyber Torres Acquisition 20261130
description: >
  Offense-only acquisition read on Gleyber Torres (MLBAM 650402, bats R) after the Phillies signed him (CI-1). Season panel 2018-26, cumulative OBP/SLG,
  the client's hypothesis graded (OS-1 high OBP / limited SLG, LC-1 limited chase, CR-1 crush lefties), the Detroit approach change (AS-1, DS-1 selective
  or passive), swing decisions by zone region (SD-1), bat speed (BT-1, BS-1) and velocity (VS-1). Driven by the client's prompt and notebook cells
  (intake/client_prompt_2026-12-04.md). PDF + dashboard.

# Classification
value_stream: Phillies Offense
value_stream_code: pos
status: Build Complete — READY-CONDITIONAL, 7 conditions — Ready for DPO Sign-off
priority: Medium
classification: Internal (external publish permissible after DPO review)

# People
personas: front office, hitting department, pro scouting, lineup construction
owner: Kellen Short

# Relationships
parent_use_case: none (acquisition pattern and kernel uc-pos-027 Varsho, K68) ; human parent client prompt 2026-12-04, all three cells
related: uc-pos-027 (K68, AS-1, PL-1, WR-1, signed the same day), uc-cat-002 (K59 zone geometry), uc-pos-022 (VS-1), uc-pos-009 (BT-1 sensor boundary)
supersedes: nothing
sub_use_cases: []
closure: tripwires T-1..T-5 (07_platform_marketing.md §3)

# Metadata
ledger_uc: 69
created: 2026-12-04
last_updated: 2026-12-04
anchor: data/opponents/gleyber.parquet max regular-season game_date 2026-09-22 (house anchor 2026-10-01)
build_artifact: dp_uc69_torres_acquisition.py
kernel: dp_uc69_kernel.py (imports dp_uc68_kernel 23fc059f5be74655…, dp_uc59_kernel 936c82239dadfbbf…)
report: dp_uc69_torres_acquisition_report.md / .pdf
dashboard: dp_uc69_torres_acquisition_dashboard.html
verification: dp_uc69_verification.py — 71/71
dq: 24 PASS / 0 WARN / 0 FAIL
governance_trail: Agents for Data Products/data-products/uc-pos-028-torres-acquisition-001/

# Data References
kpis: [WB-2 slash + wOBA, XW-1 xwOBA, cell_panel approach rates, K56 pull-air, KP-1, K48 runs on watch, VS-1, BT-1, CM-2, AS-1, WR-1, K59 zone regions, OS-1 (NEW), LC-1 (NEW), DS-1 (NEW), SD-1 (NEW), CR-1 (NEW), BS-1 (NEW)]
data_domains: At-Bat Outcomes, Plate Discipline, Strike Zone, Batted Ball, Bat Tracking, Pitch Profile
defects_found: [D-1 legacy TP-1 PA count, D-2 legacy OBP denominator (REC-2), D-3 notebook selects unproduced columns, D-4 merge collision, D-5 r.median, D-6 TP-1 game types, H-1 harness precision (fixed), B-1 bid claim on mu_bat_speed (corrected), ENV-6 stale /tmp/khome, ENV-7 kaleido TMPDIR]
```

# Gleyber Torres Acquisition Read: "The eye, not the bat"

> **Document status:** Build complete. Deliverables: `dp_uc69_torres_acquisition_report.pdf`, `dp_uc69_torres_acquisition_dashboard.html`.
> Receipts: `out/dp_uc69_*`. Governance trail (00–07 + BID): control plane `data-products/uc-pos-028-torres-acquisition-001/`.

## Business Context
### Problem Statement
The Phillies signed Gleyber Torres to a one-year deal (CI-1) the same day as Daulton Varsho. The client's working read: "High OBP but limited SLG.
Limited chase. Does he crush lefties? Meh." Is that the hitter the Phillies are getting, and what changed in his two Detroit seasons?
### Business Questions — Answered
1. Who will Gleyber the hitter be? **An on-base 2B with a below-median slug and one of the lowest chase rates in the Phillies frame.**
2. High OBP but limited SLG? **CONFIRMED (OS-1): OBP 89th pct, SLG 18th pct.**
3. Limited chase? **CONFIRMED (LC-1): 17.8%, #2 of 105.**
4. How did his approach change the last two years? **Selective, not passive (DS-1): chase −7 pts, BB% +4.6, heart swings unchanged.**
5. Swing decisions? **Best on waste pitches; gives back value on borderline strikes and heart-swing damage (SD-1).**
6. Does he crush lefties? **Yes (CR-1 CRUSHES): 83rd pct career, 90th Detroit. The "meh" is not confirmed.**
7. Bat speed and velocity? **Bat speed down 1.6 mph in 2026 (BS-1 CHANGED); 95+ fine through 2025, soft in 2026 on 91 PA.**
### Actions
Front office: read OS-1 and CR-1 together for lineup fit (CI-5). Hitting department: watch bat speed and EV90 early in 2027 (T-2). No contract, roster or defensive view is offered.

## Data Specification (summary)
Grain: pitch (Statcast), entity MLBAM 650402, regular season 2018–26 (19,270 pitches; postseason 990 in its own ledger). Pools: Phillies hitter-seasons
2015–26 ≥250 PA (104); Phillies RHB-seasons vs LHP ≥50 PA (93). New objects provisional (OS-1, LC-1, DS-1, SD-1, CR-1, BS-1). Known gaps: no league log
(ranks are Phillies-frame), WR-1 park-unadjusted with no FanGraphs reference, bat-speed pool ≈ 10 regulars a year.
