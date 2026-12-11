# 06 · Consumer Success: `uc-def-003` (UC #71)

## 1 · Forms
| Form | File | For |
|---|---|---|
| Reader report (12 pp) | `dp_uc71_turner_errors_report.pdf` (+ `.md`) | the argument: ledger, kinds, difficulty, context, shift, streak, cost, notebook review |
| Interactive map | `dp_uc71_turner_errors_map.html` | every error on the field with the play on hover; the ledger table |
| Error ledger | `data/dp_uc71_error_ledger.csv` | the reusable object: one row per located error, with source class |
| Candidates | `data/dp_uc71_gs1_candidates.csv`, `data/dp_uc71_sc1_candidates.csv` | the video list for the two missing errors |

## 2 · Reading paths
- **Two minutes:** report page 1 (bottom line) → F1.
- **The coach:** §2 (where and what kind) → §3 (routine or hard) → §8 (cost) → takeaways; the map for the plays.
- **The front office:** §4 (was it his worst?) → §5 (range) → §6 (why the frame) → caveats.
- **The client:** §1 (your three claims) → §9 (your notebook) → `03` §2.

## 3 · Personas (`consumer-onboarding-agent`)
| Persona | Most useful | Watch out for |
|---|---|---|
| Infield coach | routine-ball error rate, the pocket on F2, the two pivot throws | the map shows where the ball was, not where he stood |
| Manager | runs after errors (18), the July read | runs after are a proxy, not earned/unearned |
| Front office | rate vs total, XO-2 trend, CI-1 | XO is not OAA; ranks are Phillies-only |
| Analyst (the client) | EC-2, HP-01, CR-1..CR-7, the candidate lists | text counts are as scored at the time |

## 4 · `query-builder`: pull the ledger and re-cut it
```python
import pandas as pd
led = pd.read_csv("out/dp_uc71_error_ledger.csv")
located = led[led.source_class != "CI-4 carry-in (client)"]
located.groupby(["kind", "play_type"]).size()                          # ET-1
located.groupby(pd.to_datetime(located.game_date).dt.month).size()    # by month (rates: out/dp_uc71_cl1_by_month.csv)
located[located.of_class == "routine"][["game_date", "opp", "des"]]   # the routine ones
# any shortstop, any season (EC-1 with the EC-2 terminal-row rule):
import dp_uc71_kernel as K
ph = K.load_house(); d = K.defense_frame(ph, years=[2024])
K.ec1(d).groupby("parsed_name").size()
```

## 5 · FAQ (`analytics-enabler`)
**Why not just count `events == 'field_error'`?** That is only "batter reaches on an error". Errors on fielder's choices, force plays, hits and runner plays
are other events with the error in the text (7 of his 17 text errors).
**Why are the expected outs positive every year if his defense was bad?** XO-1 (your notebook's method) only counts balls he reached; balls that got
through never enter it. XO-2 includes them and turns negative.
**Is −18 "18 outs below average"?** It is 18 fewer outs than comparable balls in Phillies games yielded, on balls hit into his zone, converted by
anyone. Not OAA; same direction as OAA.
**Could the two missing errors be the GS-1 candidates?** One of them could be (the first missing error is before 7/20, where all five candidates sit).
The second is in 7/21–8/24, where there are no GS-1 candidates, so it was probably on a ball in play.
**Does the shift matter for Turner?** Little for his own seasons (all post-ban). It matters for comparing him with 2015–22 shortstops; the Standard-only cut gives the same answer.
**Is July a slump?** Worst month, yes; a statistically separate event, no (p = .34).

## 6 · Catalog entry
`uc-def-003` · Trea Turner 2026 errors: ledger, reconciliation, context · Phillies Defense · v1.0.0 · READY-CONDITIONAL · internal ·
owner Kellen Short · consumables: PDF, interactive map, ledger CSV · refresh: none (season closed); re-run if official scoring changes are pulled.
