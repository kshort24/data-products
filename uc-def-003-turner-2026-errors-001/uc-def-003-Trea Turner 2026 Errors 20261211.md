```yml
# Identity
name: Trea Turner 2026 Errors 20261211
id: uc-def-003-Trea Turner 2026 Errors 20261211
description: An exploratory infield-defense read of Trea Turner's 21 errors in 2026. Reconciles the official count to the Statcast play text and base
  state, classifies and prices each error, and places the season against his own and the Phillies' shortstop history on a shift-audited frame, using
  the November 2025 notebook's neighbor method (extracted, reproduced and reviewed).

# Classification
value_stream: Phillies Defense
value_stream_code: def
status: Delivered v1.0.0 — READY-CONDITIONAL (C1–C7), pending DPO ratification
priority: Medium

# People
personas: Infield Coach, Manager, Front Office, Analyst
owner: Kellen Short

# Relationships
parent_use_case: none (first built def product; siblings UC-DEF-001, uc-def-002 at Layer 1)
sub_use_cases: []

# Metadata
created: 2026-12-11
last_updated: 2026-12-11
build_artifact: dp_uc71_* (MLB root); consumables dp_uc71_turner_errors_report.pdf, dp_uc71_turner_errors_map.html
governance_trail: Agents for Data Products/data-products/uc-def-003-turner-2026-errors-001/

# Data References
kpis: EC-1 (NEW), GS-1 (NEW), RC-1 (NEW), SC-1 (NEW), ET-1 (NEW), ER-1 (NEW), XO-1 (NEW; notebook method), XO-2 (NEW, descriptive), SH-1 (NEW), CL-1 (NEW), RV-1 (NEW)
data_domains: Play Outcomes, Batted Ball Profile, Base-Out State, Fielding Alignment
```

# Trea Turner's 21 errors (2026)
> **Document status:** deliverable `dp_uc71_turner_errors_report.pdf` · trail in the control plane folder above · receipts `out/dp_uc71_*`.

## Business Context
### Problem Statement
Turner made 21 errors in 2026, the most in baseball, a year after a career-best defensive season. I want to know what kind of errors they were, whether
the data can find all of them, and whether this was a bad season or a broken one, without comparing him to shortstops who played a different job under the shift.

### Business Questions — Answered
1. *Where are the 21 in the data?* 17 in the play text, 1 in the base state only (Miami 7/27, the runner scored), 1 carry-in (New York 6/26); 2 unaccounted (≤ 7/20; 7/21–8/24), with a video list.
2. *Does `error by shortstop Trea Turner` find 19?* It finds 17. A looser filter finds 19, two of which are Bohm's and Sosa's errors.
3. *What kind?* 11 fielding, 7 throwing, 1 missed catch; mostly routine grounders in one pocket; 2 double-play pivot throws (8 runs after).
4. *Was it his worst?* Not by rate: 3.7 per 100 SS-credited balls (4.5 at 21), level with 2023–24; 6th of 13 Phillies SS seasons.
5. *Range?* −18 outs vs neighbor expectation in his zone, worst of four seasons (proxy; OAA −10 per Statcast).
6. *The shift?* Bends the pre-2023 pool for lefties (7.7 pts); his seasons are all post-ban.
7. *July?* 5 in 14 days is within chance (p = .34).

### Actions
Coach: routine-ball funnel and pivot footwork. Manager: none implied by the data. Front office: judge 2027 on routine-ball conversion, not the count. Analyst: close the ledger on video.

## Data Specification (summary)
Grain: play (error ledger) and ball (XO). Entity key: MLBAM 607208 at `fielder_6`. Source: house Statcast log 2015–26, regular season, Phillies on defense.
New KPIs above (provisional). Known gaps: no tracking, no official error/chance fields, `des` stored per pitch before 2026 (EC-2), two errors unaccounted.
