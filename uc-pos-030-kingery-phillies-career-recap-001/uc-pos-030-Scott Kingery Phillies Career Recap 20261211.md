```yml
# Identity
name: Scott Kingery Phillies Career Recap 20261211
id: uc-pos-030-Scott Kingery Phillies Career Recap 20261211
description: An Ode to Scott Kingery. A governed Phillies career recap (2018-21) and the 2026 epilogue that grades six client memories (Fried, the 2019 first
  half and All-Star case, silly outfield assists, 2018 bunts, the April 2018 Reds series, the lone 2026 hit) against bars filed first, and delivers a moments
  ledger with clip slots so the client's video cuts play inside the dashboard.

# Classification
value_stream: Phillies Offense
value_stream_code: pos
status: Delivered v1.0.0 — READY-CONDITIONAL (C1–C7), pending DPO ratification
priority: Medium

# People
personas: Video Editor, Broadcast / Content, Front Office, Analyst
owner: Kellen Short

# Relationships
parent_use_case: none (inherits the K67 career-retrospective kernel from uc-pos-026)
sub_use_cases: []

# Metadata
created: 2026-12-11
last_updated: 2026-12-12
build_artifact: dp_uc72_* (MLB root); consumables dp_uc72_kingery_ode_report.pdf, dp_uc72_kingery_ode_dashboard.html; clip slots dp_uc72_clips/
governance_trail: Agents for Data Products/data-products/uc-pos-030-kingery-phillies-career-recap-001/

# Data References
kpis: FR-1 (NEW), AS-0/AS-1 (NEW), OA-1 (NEW), BU-1 (NEW), PO-1 (NEW), ML-1 (NEW), PW-1 (NEW), CU-1 (NEW; house-weight metric), GW-1 (inherited, K67), KP-1 (inherited)
data_domains: Play Outcomes, Batted Ball Profile, Fielding Assignments, Play Text
```

# An Ode to Scott Kingery
> **Document status:** deliverables `dp_uc72_kingery_ode_report.pdf` and `dp_uc72_kingery_ode_dashboard.html` · trail in the control plane folder above · receipts `out/dp_uc72_*`.

## Business Context
### Problem Statement
Scott Kingery's Phillies career is remembered in moments: the grand slam in his first two weeks, a half-season in 2019 that looked like an All-Star's, some odd
plays. I want a recap that checks those memories against the data and gives me the plays to cut into a tribute video, in one report.

### Business Questions — Answered
1. *Did he crush Max Fried?* Yes: 6-for-15, 2 HR, .493 wOBA, #3 of 15 Phillies (HP-01 CONFIRMED).
2. *Was the first half of 2019 All-Star-worthy?* Awesome, yes (.369, 10th of 106 Phillies first halves); All-Star, PARTLY, in the Phillies frame.
3. *Silly outfield assists? Bunts in 2018?* Both CONFIRMED: 2 of 3 assists were doubled-off runners; 5-for-5 on 2018 bunts in play.
4. *Did he start hot against the Reds?* All three plays happened, plus a walk-off sac fly; his line at the end of the series (.335) missed the filed "hot" bar.
5. *Was his only 2026 hit against the Phillies?* Yes; all four of his 2026 PA were against them.
6. *Where are the plays?* 55 moments in `out/dp_uc72_ml1_moments_ledger.csv`, each with a clip slot.

### Success Criteria
Every claim graded against a bar filed before computation; every number reconciles to a receipt; the report is a PDF; the dashboard plays the client's clips in place.
