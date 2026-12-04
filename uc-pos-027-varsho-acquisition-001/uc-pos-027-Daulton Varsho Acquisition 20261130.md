```yml
# Identity
name: Daulton Varsho Acquisition Read 20261130
id: uc-pos-027-Daulton Varsho Acquisition 20261130
description: >
  Offense-only acquisition read on Daulton Varsho (MLBAM 662139, bats L) on the day the Phillies signed him (CI-1). Season panel 2020-26, cumulative
  wOBA/OPS/barrel, 2025 power in Phillies context, the 2025 approach shift and its 2026 carry-over, platoon fit vs Phillies left-handed hitters,
  hand x pitch group 2025-26, three of the client's four threads. Driven by the client's notebook (intake/client_notebook_2026-11-30.md). PDF + dashboard.

# Classification
value_stream: Phillies Offense
value_stream_code: pos
status: Build Complete — READY-CONDITIONAL, 7 conditions — Ready for DPO Sign-off
priority: Medium
classification: Internal (external publish permissible after DPO review)

# People
personas: front office, hitting department, pro scouting, analysts
owner: Kellen Short

# Relationships
parent_use_case: none (acquisition pattern uc-pos-008 Arraez, UC31; pos spine K67 uc-pos-026) ; human parent client notebook 2026-11-30, all cells
related: uc-pos-026 (K67, TP-1), uc-pos-017 (directional family), uc-pos-022 (VS-1), uc-pos-009 (BT-1 sensor boundary)
supersedes: nothing
sub_use_cases: []
closure: tripwires T-1..T-6 (07_platform_marketing.md §3)

# Metadata
ledger_uc: 68
created: 2026-11-30
last_updated: 2026-12-03 (v1.1.0: client markups on F2/F5/F9)
anchor: data/opponents/varsho.parquet max regular-season game_date 2026-09-19 (house anchor 2026-10-01)
build_artifact: dp_uc68_varsho_acquisition.py
kernel: dp_uc68_kernel.py (imports dp_uc67_kernel sha256 a9c3a3da45cb…)
report: dp_uc68_varsho_acquisition_report.md / .pdf
dashboard: dp_uc68_varsho_acquisition_dashboard.html
verification: dp_uc68_verification.py — 63/63
dq: 20 PASS / 0 WARN / 0 FAIL
governance_trail: Agents for Data Products/data-products/uc-pos-027-varsho-acquisition-001/

# Data References
kpis: [WB-2 slash + wOBA, XW-1 xwOBA, cell_panel approach rates, K46 pull-air, KP-1, K48 runs on watch, VS-1, BT-1, CM-2, AS-1 (NEW), FS-1 (NEW), ST-1 (NEW), PL-1 (NEW), SH-1 (NEW), WR-1 (NEW)]
data_domains: At-Bat Outcomes, Plate Discipline, Batted Ball, Bat Tracking, Pitch Profile
defects_found: [D-1 client 2025 numbers unreproducible, D-2 legacy OBP/PA rules (REC-2, TP-1) in client notebook, D-3 legacy whiff_rate inner merge, D-4 legacy zone rate counts zone-less rows, D-5 annotation format, F-1 house 2024 log lacks attack_angle, H-1 harness XW-1 misread (fixed), ENV-4 kaleido HOME]
```

# Daulton Varsho Acquisition Read: "Two Varshos, one year: what the Phillies signed"

> **Document status:** Build complete. Deliverables: `dp_uc68_varsho_acquisition_report.pdf`, `dp_uc68_varsho_acquisition_dashboard.html`.
> Receipts: `out/dp_uc68_*`. Governance trail (00–07 + BID): control plane `data-products/uc-pos-027-varsho-acquisition-001/`.

## Business Context
### Problem Statement
The Phillies signed Daulton Varsho to a one-year deal (CI-1) one season after his best year at the plate and in the season after his worst. Which hitter
did they sign, and how does he fit a lineup that already tilts left-handed?
### Questions answered
1. What has he been, season by season, on the client's 16 KPIs? (report §1)
2. How loud was 2025 in Phillies terms? (§2)
3. Did he change his approach in 2025, and did it stick in 2026? (§3)
4. Is he a platoon risk against left-handed pitching, relative to Phillies left-handed hitters? (§4)
5. What moved 2025 → 2026 by pitcher hand and pitch group? (§5)
6. What do swing path, 95+ mph velocity and pull-side air add? Is pitch-type grain worth it? (§6)
### Out of scope
Defense (client accepted) · contract or roster advice · projections · medical inference · MLB-wide ranks · WAR / OPS+ / RBI (carry-ins only).

## Acceptance criteria
- Entity locked by MLBAM id; regular season for rates; postseason separate — **met**
- Every superlative names its population and n — **met**
- Every published number reconciles to a receipt — **met** (harness F)
- Carry-ins labelled and never computed on — **met** (harness G)
- Client claims graded, not overwritten; client code reviewed — **met** (HP-01..15, CR-1..9)
- 00–07 receipts and a bid with token and time estimates — **met**
