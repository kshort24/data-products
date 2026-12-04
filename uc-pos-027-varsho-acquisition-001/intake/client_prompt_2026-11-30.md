# Client prompt (verbatim), 2026-11-30

## Turn 1 (23:43 ET) — attachment + RFP, one message
**Attachment:** `client_notebook_2026-11-30.md` (this folder): the client's markdown + notebook cells, "Daulton Varsho". Season KPI table
(16 KPIs incl. wRC+ "if possible?"), cumulative wOBA and OPS "unless something like SLG or HH % is better?", a SLG-vs-barrel context scatter
against Phillies player-seasons (≥250 PA), a 2025-vs-other-years approach comparison (level change vs % change, "Claude usually visualizes this
with the dots that are connected by lines… I have a different approach?"), a spray chart, platoon splits (career, 2025 vs career, 2025 vs 2026
by pitch group), and four threads "that could be interesting to pick up without inflating" (swing paths, pitch_type grain, 95+ mph fastballs,
directional hitting vs other Phillies hitters). Defense is mentioned and explicitly out of scope.

**Message:** Do a thorough review of the pasted markdown and code embedded within the markdown file. The Phillies signed Daulton Varsho today to
a one-year deal and I am proposing a fairly fleshed out use case for the agentic data product organization to work against. It does not include
his defense even though I have made a comment about it. That is accepted. Focus on amplifying the work that I have done while blending in
analysis and the governance rigor of the agentic org where appropriate.

Work inside the C:\Users\Kellen\OneDrive\Documents\Python Scripts\MLB repository. This is the data plane. The Agents for Data Products repository
this prompt connects to holds the agentic data product organization which provides the structure and engine to drive development of the data
product against the use case I will provide. Output should be well-governed and documented including receipts following the standards of this
repository, but it should also follow the scouting-report skill for inspiration and other similar outputs produced in the MLB repository. Coding
standards and guidelines of the data plane are important for maintaining fidelity. I expect the receipts to be written in a subfolder of the
data-products directory that is below the mounted repository for this prompt. It should follow the 00_ to 07_ format of the other receipts in
that directory. Include an estimate of token usage and time spent on the task. Frame this estimate as a bid for the work to be won by this
specific agentic data product organization were it to compete for the business against other agentic data product organizations. However, for
the sake of the exercise, consider the bid a winner for the RFP and proceed with the work.
