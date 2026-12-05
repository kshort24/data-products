# 06 · Consumer Success: `uc-pos-029` (UC #70)

## 1 · Forms
| Form | File | For |
|---|---|---|
| Reader report (PDF, 11 pp) | `dp_uc70_laureano_acquisition_report.pdf` (md beside it) | the story on paper, scouting-report voice |
| Interactive dashboard | `dp_uc70_laureano_acquisition_dashboard.html` | season inspector, **PA scenario slider**, chapters, receipts |
| Model card | `data/dp_uc70_pf1_model_card.json` (+ `pf1_model.json`) | the forecasting function: what was tried, what passed, what didn't |

## 2 · Reading paths
- **5 minutes (front office):** report page 1 (bottom line, the 2027 card, the answers table) → dashboard tile row.
- **Lineup construction:** report §3 (PT-1 table, RO-1) → dashboard ch3 → slider in ch4 at your own PA / share.
- **Hitting department:** report §2, §5, §6 (split shape, spray damage, 95 vs 96, barrels).
- **Analytics / the forecasting function:** report §4 → `03` §2 PF-1 detail → `data/dp_uc70_pf1_*` → `00` §6–7 (E-2).

## 3 · Personas (`consumer-onboarding-agent`)
| Persona | What matters | How to read it |
|---|---|---|
| Front office | is he worth the role, is 125 vs LHP right | +2 to +5 runs above average over 350 PA, a few over the bench line; 125 is inside the band. It is a range: do not quote .338 alone. |
| Manager / lineup | when to play him | he is not a lefty specialist: righties are not a problem (66th pct). Expect ~160 PA with men on and ~90 with RISP at 350 PA. |
| Hitting coach | the swing profile | pull-and-oppo, rarely middle, best contact up the middle; velocity fine to 95, a fall at 96+; barrels > raw EV. |
| Analyst | the forecast | regressed models tie league-average on 42 test rows; his unregressed history loses. Use the slider for scenarios, not for precision. |

## 4 · `query-builder`: re-price a scenario in Python (same arithmetic as the slider)
```python
import json
H = json.load(open("out/dp_uc70_headlines.json")); SL = H["slider"]
pa, share = 400, 0.33                                     # your scenario
pl, pr = round(pa * share), pa - round(pa * share)
for m, c in SL["cands"].items():
    L = (c["o"] + c["g"] * (1 - share)) * SL["lg"]; R = (c["o"] - c["g"] * share) * SL["lg"]
    runs = (L - SL["lg"]) / SL["scale"] * pl + (R - SL["lg"]) / SL["scale"] * pr
    print(m, round(L, 3), round(R, 3), round(runs, 1))
```
`SL["lg"]` and `SL["scale"]` are 2026 constants (A-1). The interval half-width at n PA is `1.2816 * (SL["tau2"] + SL["sig2"] / n) ** 0.5`.

## 5 · FAQ (`analytics-enabler`)
**Why is there no single 2027 number?** The forecast was held to a bar filed before fitting. The selected model did not beat "league-average vs lefties" on
the 2024–26 test, so the filed fallback applies: a range across four reasonable models plus an interval.

**Then why trust the range?** Because the four regressed candidates agree within about ±.006 wOBA, and all of them tied the league-average baseline on
test while clearly beating the two naive methods. The range is "what a careful regression says"; the interval is how much 125 PA can move it.

**Why not just use his career split?** That is B1. On 42 right-handed-batter-vs-LHP test seasons it was 7 points of RMSE worse than league-average.

**Does the hip surgery change the forecast?** The forecast does not model health. The without-2026 sensitivity (.350–.354 vs LHP) shows how much his
2026 line weighs on it; why 2026 went as it did is not something the log can answer.

**Why does "hits the ball pretty hard" fail?** HH-1 asked for top-quarter EV90 and hard-hit rate; he is mid-pool on both. His barrel rate is top fifth:
he hits the ball at the right angle more than he hits it unusually hard.

**Your code (the scratch):** filter `game_type == 'R'` at load (CR-1, CR-2: your `pos` frame carries spring training and exhibition rows); build the spray
frame with `build_bip` (CR-7: `loc_x` / `loc_y` don't exist in the parquet); compute the "67 player-seasons" in the f-string (it is 59 + his 9 here); carry
the share (35.7%), not the count, into the scenario; label the season 2027.

## 6 · Catalog entry
`uc-pos-029` · Ramón Laureano acquisition read (offense) · 2026-12-04 · READY-CONDITIONAL · PF-1 SCENARIO ONLY · tags: acquisition, platoon, forecast, spray, velocity.
