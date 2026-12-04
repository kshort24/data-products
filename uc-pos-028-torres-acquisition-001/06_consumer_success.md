# 06 · Consumer Success
**consumer-onboarding-agent · analytics-enabler · query-builder**

## 1 · Product forms
| Form | File | Best for |
|---|---|---|
| Reader report (PDF, 10 pp) | `dp_uc69_torres_acquisition_report.pdf` | the meeting; bottom line first, caveats last |
| Interactive dashboard | `dp_uc69_torres_acquisition_dashboard.html` | exploring: season inspector, region inspector, hover on every pool season |
| Receipts | MLB `out/dp_uc69_*` (58), key copies in `data/` | re-use in a notebook; every number in the report is in one of them |

## 2 · Reading paths
- **Two minutes:** report page 1 (bottom line, five findings) and page 2 ("your questions, answered").
- **The hypothesis:** report §2 (OS-1, F4), §3 (LC-1, F5), §5 (CR-1, F8), §7 (graded).
- **The approach question:** §3 (AS-1 table, F6) then §4 (SD-1, F7); in the dashboard, chapter 4's region inspector.
- **The watch item:** §6 (F9 bat speed and EV90).

## 3 · Persona notes
| Persona | What to take | What not to take |
|---|---|---|
| Front office | An on-base 2B with a below-median slug; a real platoon edge vs LHP in a lineup that tilts left; bat speed down in 2026 | a projection, a contract view, a defensive view (none offered) |
| Hitting department | Selective, not passive: heart swings unchanged, chase down 7 points; the lost value sits in heart-swing damage and borderline strikes taken | that SD-1 grades decision skill (it mixes contact quality) |
| Pro scouting | 2026 vs 2025 has no CHANGED approach call; contact quality (HH, EV90) and bat speed moved | a medical read of the 2026 swing (CI-2 is a carry-in) |
| Lineup construction | vs LHP: .402 OBP, 18.6% BB in Detroit (301 PA); Phillies righties hit .315 xwOBA vs LHP in 2026 | MLB-wide ranks (all ranks are Phillies-frame) |

## 4 · Worked example: SD-1 on any hitter (`query-builder`)
```python
import dp_uc69_kernel as K
d = K.load_subject69()                              # Torres, id-locked, regular season; region and era already attached
# any other hitter: an id-locked regular-season frame (never a name filter), then d["region"] = K.zone_region(d)
d["era"] = d.game_year.astype(str)
print(K.sd1(["era"], d)[["era", "region", "share", "swing_rate", "rv_swing_per100", "rv_take_per100"]])
calls = K.as1(K.approach_rates69(["era"], d).set_index("era").loc["2026"],
              K.approach_rates69(["era"], d).set_index("era").loc["2025"], "heart_swing_rate")
```

## 5 · FAQ
**Why 2022–24 and not every other year?** "Changed the last two years" needs the hitter he was just before; 2018–19 holds a 38-HR season and 2020 is 60
games. The 2018–24 frame is printed: DS-1 is SELECTIVE on both.
**Is a walk rate this high just passivity?** That is what DS-1 tests. Heart-of-the-zone swing rate is 75.0% vs 75.3% (z −0.2); the drop is all outside the zone.
**Why does my notebook show 629 PA for 2025 and an OBP of .357 for 2026?** TP-1 (one `truncated_pa` row counted as a PA) and REC-2 (the legacy OBP
denominator). Governed: 628 PA, .364. Chase and bat speed match yours exactly.
**"Meh" vs lefties: how sure is CR-1?** Leg A (xwOBA vs LHP .370 vs a .332 median, 1,233 PA) is wide; leg B (the split gap) is the narrower one (63rd pct).
The Detroit-only line is stronger on both legs.
**Is 66.7 mph slow?** Slower than most of the roughly ten Phillies regulars with tracking in 2026, and 1.6 mph below his own 2024 (z −5.4). The log does not say why.
**Why no pitch-type splits vs lefties?** In 2025–26 only 4 of 11 vs-LHP pitch-type cells reach 30 PA (median 27); census receipted.

## 6 · Catalog entry
`uc-pos-028` · Gleyber Torres acquisition read · Phillies Offense · v1.0.0 · READY-CONDITIONAL (C1–C7) · internal · owner Kellen Short ·
report + dashboard · new objects OS-1, LC-1, DS-1, SD-1, CR-1, BS-1 (provisional) · refresh on tripwires T-1..T-5 (`07` §3).
