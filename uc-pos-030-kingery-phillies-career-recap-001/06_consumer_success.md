# 06 · Consumer Success: `uc-pos-030` (UC #72)

## 1 · Forms
| Form | File | For |
|---|---|---|
| Reader report (9 pp) | `dp_uc72_kingery_ode_report.pdf` (+ `.md`) | the argument: career, the six claims graded, the featured reel with slot names |
| Ode dashboard | `dp_uc72_kingery_ode_dashboard.html` (MLB root) | prose + 8 interactive figures + a video slot per moment; the reel player |
| Moments ledger | `data/dp_uc72_ml1_moments_ledger.csv` | the editor's play list: 55 moments, each with play keys, context and a slot |
| Clip slot list | `dp_uc72_clips/README_clip_slots.md` (MLB root; copy `data/dp_uc72_clip_slots.md`) | which file name goes with which play |

## 2 · Reading paths
- **Two minutes:** report page 1 (bottom line, six graded claims).
- **The editor (the client):** dashboard → *The reel* → *Load clips from a folder* → *Play the reel*; empty slots show the play and a Gameday link. Then each chapter
  has its own clips beside the chart that explains them.
- **The broadcaster / content desk:** report §1 (the arrival), §3 (the All-Star half), §4 (Fried), §7 (the epilogue): each has a one-line fact that survives a graphic.
- **The analyst:** §2 and §9, then `03` §2 for every bar and `05` for the harness.

## 3 · The editor's workflow (`analytics-enabler`)
1. Name each cut after its slot (e.g. `hr02_hr2_grand_slam.mp4`) and put it in `dp_uc72_clips/` next to the dashboard. Or keep the cuts anywhere and use the folder picker.
2. To point the page at another folder without moving files, open it as `dp_uc72_kingery_ode_dashboard.html?clips=<relative/folder>/`.
3. The counter in *The reel* shows how many slots are filled. *Featured only* plays the 16 moments the report cites, in date order.
4. Slot names are part of v1.0.0 (renaming one is breaking): new moments get new ids, old names never change.

## 4 · Personas (`consumer-onboarding-agent`)
| Persona | Most useful | Watch out for |
|---|---|---|
| Video editor | the ledger's `count`, `pitch`, `inning` and `des` to find the clip; the reel order | a Gameday link opens the game, not the play |
| Broadcast / content | Fried 6-for-15; the 437-ft homer; 5-for-5 bunting; every 2026 PA vs the Phillies | the All-Star line is Phillies-frame, not MLB-wide |
| Front office | the career shape (one good season), the 2020 results-vs-contact gap | four seasons, one of them 19 PA |
| Analyst | PW-1, CU-1 and D-1 | `cumulative_metric`'s wOBA metric is not safe with bunts until E-2 ships |

## 5 · Query snippet (`query-builder`)
```python
import pandas as pd
ml = pd.read_csv("out/dp_uc72_ml1_moments_ledger.csv")
ml[ml.featured][["moment_id", "game_date", "inning", "count", "why", "clip_slot"]]        # the 16-cut reel, in date order
ml[ml.chapter == "Every home run"].sort_values("dist", ascending=False).head(5)            # longest homers with a slot each
```

## 6 · FAQ
- **Why is Fried "crushed" on 15 PA?** The bar was filed before the number; all three parts were met, and the xwOBA (.468) says the contact earned it. It is still 15 PA.
- **So did he deserve to be an All-Star?** In the Phillies frame he out-hit the club's All-Star on results in half-again fewer PA; the expected line tied. The plane cannot see the NL field.
- **Why is the Reds series only PARTLY?** Every play the client remembered is there (plus a walk-off he didn't mention), but the season line at the end of it was .335, under the filed .350.
- **Where are the videos?** On the client's disk. The product holds slots and the play keys to find them; it never reads, moves or hosts the clips.

## 7 · Catalog entry
**An Ode to Scott Kingery (uc-pos-030, v1.0.0).** Phillies career recap 2018–21 and the 2026 epilogue; six client claims graded; moments ledger with clip slots.
Owner Kellen Short · `pos` · internal · READY-CONDITIONAL.
