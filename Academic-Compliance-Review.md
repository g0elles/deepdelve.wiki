# Academic Compliance Audit & Deep Research Literature Review

This document audits **DeepDelve**'s compliance with its primary reference paper, **DelveAgent (arXiv:2606.18648)**, and reviews the 2026 academic literature on deep research agents to identify novel solutions for improving the system.

---

## 1. Compliance Audit: DeepDelve vs. DelveAgent (arXiv:2606.18648)

The paper *"Deep Research in Physical Sciences: A Multi-Agent Framework and Comprehensive Benchmark"* introduces **DelveAgent**. Below is an audit of how DeepDelve aligns with DelveAgent's core architecture.

### A. Tier Structure: 3 Tiers vs. 2 Tiers
*   **DelveAgent:** Enforces a **2-tier hierarchy**: `Planner` -> `Workers` (specialized agents with direct tool access).
*   **DeepDelve:** Utilizes a **3-tier hierarchy**: `Planner` -> `Searcher` -> `Analyzer`.
*   **Compliance Verdict: Compliant in spirit, but functionally sub-optimal.**
    *   *The Alignment:* The 3-tier structure is a pipeline-stage refinement of the "Worker" role. By preventing the Searcher from reading files and the Analyzer from searching the web, DeepDelve forces delegation.
    *   *The Inefficiency:* DelveAgent prioritizes **cost efficiency** (reducing inference costs to 1/3 of strong baselines). DeepDelve's 3-tier layout violates this. Because a single research task must pass sequentially through two LLM boundary crossings (Planner -> Searcher -> Analyzer), it doubles token overhead and increases response latency. If a Searcher makes a mistake, the error propagates to the Analyzer, causing a cascading failure that wastes completion check budgets.

### B. Adaptive Planning Loop
*   **DelveAgent:** Dynamically adjusts sub-tasks based on intermediate results, backtracking when contradictions are found.
*   **DeepDelve:** **Fully Compliant.** The Planner's prompt enforces planning in bounded, named slots (`background`, `comparison`, etc.) and instructs it to observe results and replan (Step 4: "Observe and Replan") if there are gaps or contradictions.

### C. Dual-Granularity Memory
*   **DelveAgent:** Employs shared memory containing coarse-grained processes (plans) and fine-grained facts (Q&A).
*   **DeepDelve:** **Fully Compliant.** The `knowledge_cache.py` module implements this directly, persisting verified facts in the knowledge store (fine-grained) and successful plan checkbox templates in the experience store (coarse-grained).

### D. Hierarchical Reflection / Verification
*   **DelveAgent:** Routes worker outputs through a verification block to check findings against domain-specific rules (e.g. physics constraints).
*   **DeepDelve:** **Structurally Compliant.** The grounding check (`_real_grounding_problem` and `_claim_grounding_problem`) acts as the verification block, though it checks general-purpose web citation constraints (URL-presence and term overlap) rather than physical laws.

---

## 2. Context & Solutions from the 2026 Academic Literature

A review of the 2026 deep research literature reveals two highly relevant papers that address the exact failure modes observed in our live CLI testing (citation fabrication and budget exhaustion).

### Paper A: "Marco DeepResearch: Unlocking Efficient Deep Research Agents via Verification-Centric Design" (arXiv, 2026)
*   **Context:** Proposes that the greatest threat to local, smaller deep research agents (e.g. 8B models) is **error propagation**. If verification only happens at the very end of report synthesis, errors made early in the research chain are hard to correct, and the model wastes its entire retry budget on a flawed foundation.
*   **Novel Solution: Verification-Centric Design.** Marco DeepResearch integrates explicit verification gates at three distinct stages:
    1.  *Data Synthesis:* Controlling difficulty.
    2.  *Trajectory Construction:* Running a dedicated **Verifier Sub-Agent** in parallel with search and research workers.
    3.  *Test-Time Scaling:* The agent acts as its own verifier at each intermediate step.
*   **Application to DeepDelve:**
    *   Currently, DeepDelve only performs the grounding check on `final_report.md` at the final stage. 
    *   *Improvement:* **Step-by-Step Verifier.** Move the verification upstream. When a Specialist Searcher finishes its task, run a lightweight verification check on the *specialist's summary* before it is returned to the Planner. If the Specialist claims a fact but cites an unfetched URL, reject the Specialist's output immediately. This prevents the Planner's context from being poisoned with ungrounded findings.

### Paper B: "DEEPPLANNER: Scaling Planning Capability for Deep Research Agents via Advantage Shaping" (ACL, 2026)
*   **Context:** Addresses planning fatigue in deep research agents. In long runs, agents struggle to maintain structural planning discipline, leading to looping or skipping steps.
*   **Novel Solution: Advantage Shaping.** It optimizes planning actions by shaping target values based on the feedback loop, constraining the agent's action space.
*   **Application to DeepDelve:**
    *   Currently, DeepDelve's Planner uses free-text reasoning to decide whether to replan.
    *   *Improvement:* **Constrained Replanning Tool.** Force the Planner to invoke a structural tool like `replan_action(action: Enum["add_slot", "verify_conflict", "finalize_report"], target_slot: str)` to transition state, rather than relying on unstructured narration.

---

## 3. Structural Recommendations for DeepDelve

Based on the compliance audit and literature review, we recommend two key optimizations to make DeepDelve more optimal:

1.  **Collapse to a 2-Tier Architecture (Optimizing DelveAgent Compliance):**
    *   Merge the Tier 2 (Searcher) and Tier 3 (Analyzer) panels into a single **"Research Worker"** tier.
    *   Equip the Research Workers with the full toolset: `[web_search, fetch_url_to_workspace, read_workspace_file, grep_workspace_file, think_tool]`.
    *   *Why:* This eliminates one entire LLM boundary hop per task, cutting latency in half, reducing context window growth, and preventing multi-tier error cascading while preserving the Planner-Worker separation.
2.  **Upstream Verification (Implementing Marco DeepResearch):**
    *   Perform a URL-presence grounding check on the Specialist output inside `_run_single_task` in `orchestrator.py` before returning the string results to the Planner.
    *   *Why:* Catches citation hallucinations at the source before they poison the Planner's `findings.md` or `final_report.md`.
