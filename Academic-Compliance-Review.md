# Academic Compliance Audit & Deep Research Literature Review

This document audits DeepDelve's compliance with its primary reference paper, DelveAgent
(arXiv:2606.18648), and reviews the 2026 academic literature on deep research agents to look for
ways to improve the system.

## Compliance audit: DeepDelve versus DelveAgent

The paper *Deep Research in Physical Sciences: A Multi Agent Framework and Comprehensive
Benchmark* introduces DelveAgent. Here's an audit of how DeepDelve lines up against DelveAgent's
core architecture.

**Tier structure: three tiers versus two.** DelveAgent enforces a two tier hierarchy, Planner then
Workers, where the Workers are specialized agents with direct tool access. DeepDelve instead uses
three tiers: Planner, then Searcher, then Analyzer. The verdict here is compliant in spirit but
functionally suboptimal. The three tier structure is really a pipeline stage refinement of the
Worker role, and by preventing the Searcher from reading files and the Analyzer from searching the
web, DeepDelve forces delegation between them. But DelveAgent's whole point is cost efficiency (it
gets inference costs down to a third of strong baselines), and DeepDelve's three tier layout works
against that. A single research task now has to pass sequentially through two LLM boundary
crossings, Planner to Searcher to Analyzer, which doubles token overhead and increases response
latency. And if a Searcher makes a mistake, that error propagates to the Analyzer, causing a
cascading failure that burns through completion check budgets.

**Adaptive planning loop.** DelveAgent dynamically adjusts its subtasks based on intermediate
results, backtracking when it finds contradictions. DeepDelve is fully compliant here. The
Planner's prompt enforces planning in bounded, named slots (`background`, `comparison`, and so on)
and explicitly instructs it to observe results and replan if it finds gaps or contradictions,
that's step 4 in its instructions, "Observe and Replan."

**Dual granularity memory.** DelveAgent uses shared memory that holds coarse grained processes
(plans) alongside fine grained facts (Q&A). DeepDelve is fully compliant here too. The
`knowledge_cache.py` module implements this directly: verified facts persist in the knowledge
store as the fine grained side, and successful plan checkbox templates persist in the experience
store as the coarse grained side.

**Hierarchical reflection and verification.** DelveAgent routes worker outputs through a
verification block that checks findings against domain specific rules, like physics constraints.
DeepDelve is structurally compliant. The grounding check (`_real_grounding_problem` and
`_claim_grounding_problem`) acts as that verification block, though it checks general purpose web
citation constraints, URL presence and term overlap, rather than physical laws.

## Context and solutions from the 2026 academic literature

A review of the 2026 deep research literature turned up two papers that speak directly to failure
modes we've actually seen in live CLI testing: citation fabrication and budget exhaustion.

**Paper A, "Marco DeepResearch: Unlocking Efficient Deep Research Agents via Verification Centric
Design"** argues that the biggest threat to local, smaller deep research agents (say, 8B models) is
error propagation. If verification only happens at the very end of report synthesis, errors made
early in the research chain are hard to correct, and the model ends up spending its entire retry
budget trying to fix a flawed foundation. Its solution is a verification centric design that builds
explicit verification gates into three stages: controlling difficulty during data synthesis,
running a dedicated Verifier Sub Agent in parallel with search and research workers during
trajectory construction, and having the agent act as its own verifier at each intermediate step
during test time scaling. For DeepDelve, this points at a real gap: right now we only run the
grounding check on `final_report.md` at the very end. A step by step verifier would move that
upstream. When a Specialist Searcher finishes a task, we could run a lightweight verification check
on the specialist's summary before it ever reaches the Planner, and reject the output immediately
if the Specialist claims a fact but cites a URL it never actually fetched. That would stop the
Planner's context from getting poisoned with ungrounded findings in the first place.

**Paper B, "DEEPPLANNER: Scaling Planning Capability for Deep Research Agents via Advantage
Shaping"** looks at planning fatigue: over long runs, agents struggle to keep their structural
planning discipline, which leads to looping or skipping steps. Its solution, advantage shaping,
optimizes planning actions by shaping target values against the feedback loop, which constrains
the agent's action space. DeepDelve's Planner currently uses free text reasoning to decide whether
to replan, which is exactly the kind of unstructured narration this paper argues against. A
constrained replanning tool, something like `replan_action(action: Enum["add_slot",
"verify_conflict", "finalize_report"], target_slot: str)`, would force the Planner to invoke a
structural tool to transition state instead.

## Structural recommendations for DeepDelve

Based on the audit and the literature review, two changes would make DeepDelve more aligned with
what the research actually recommends.

The first is collapsing to a two tier architecture, to match DelveAgent more closely. Merge the
Searcher and Analyzer tiers into a single Research Worker tier, and equip those workers with the
full toolset (`web_search`, `fetch_url_to_workspace`, `read_workspace_file`,
`grep_workspace_file`, `think_tool`). This eliminates one entire LLM boundary hop per task, which
cuts latency roughly in half, slows context window growth, and prevents multi tier error
cascading, all while preserving the Planner/Worker separation that made the original design work.

The second is upstream verification, implementing what Marco DeepResearch recommends. Run a URL
presence grounding check on the Specialist's output inside `_run_single_task` in `orchestrator.py`
before that string ever gets returned to the Planner. This catches citation hallucinations at the
source, before they can poison `findings.md` or `final_report.md`.
