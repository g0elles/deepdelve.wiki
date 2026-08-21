# Academic Compliance Audit & Deep Research Literature Review

Audits DeepDelve against its primary reference paper, DelveAgent (arXiv:2606.18648), and reviews
2026 literature for improvement ideas.

## Compliance audit against DelveAgent

**Tier structure.** DelveAgent uses two tiers (Planner then Workers), DeepDelve uses three
(Planner, Searcher, Analyzer). Compliant in spirit, but functionally suboptimal: the extra hop
doubles token overhead and lets a Searcher's mistake cascade into the Analyzer, working against
DelveAgent's whole cost efficiency point.

**Adaptive planning loop, dual granularity memory, hierarchical reflection**: fully or structurally
compliant on all three. The Planner replans on gaps or contradictions as designed, `knowledge_cache.py`
implements the coarse/fine grained memory split, and the grounding check acts as the verification
block, just checking web citations instead of physics constraints.

## Two relevant papers

**"Marco DeepResearch"** argues the biggest threat to small research agents is error propagation,
since verification only at the end means early errors are hard to correct. DeepDelve only grounds
`final_report.md` today; a step by step verifier checking each Specialist's summary before it
reaches the Planner would catch fabrication at the source.

**"DEEPPLANNER"** addresses planning fatigue with a constrained replanning tool instead of free
text reasoning. DeepDelve's Planner currently free texts its replan decisions, exactly what this
paper argues against; a structured `replan_action` tool would fix that.

## Recommendations

Collapse Searcher and Analyzer into one Research Worker tier with the full toolset, cutting one LLM
hop per task. And add upstream verification: grounding check each Specialist's output before it
reaches the Planner, not just the final report.
