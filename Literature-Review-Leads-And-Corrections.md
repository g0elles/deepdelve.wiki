# Literature Review: Leads, Corrections & Open Questions

Part 2 of the [Literature Review](Literature-Review) — terminology-chained leads not yet
verified, downgraded/corrected citations, rejected reads, open questions, and what's
already merged into the main repo's docs.

## 2. Found via terminology-chaining (citation-chaining using confirmed vocabulary), not yet
primary-source-verified — ⚠️ treat as leads, not facts

**Empty as of 2026-07-22.** The three leads found here earlier this round (PING taxonomy, the
urlhealth/CiteAudit paper, VMAO) were all read in primary/full-text form the same day — see §1
(PING, urlhealth) and §3 (VMAO, downgraded after the full read). This section is kept as a
placeholder for the next lead this review turns up via citation-chaining, rather than deleted
outright, since that's the section's actual purpose.

**Moved out previously (2026-07-20, earlier cleanup)**: "Do Agents Need to Plan Step-by-Step?"
(arXiv:2605.08477), PIVOT (arXiv:2605.11225), and "Demystifying Reinforcement Learning in Agentic
Reasoning" (arXiv:2510.11701) — read and verified, now in §1. The Entropy Principle paper
(arXiv:2606.08162) was read and explicitly **rejected** — see §3b.

## 3. Downgraded / corrected from the first pass — do not cite without re-verifying

- **"Coordination as an Architectural Layer for LLM-Based Multi-Agent Systems"** (Nechepurenko &
  Shuvalov, Devnull FZCO, Dubai, arXiv:2605.03310) — I originally presented this as solid evidence
  that coordination failures are architectural, not capability-limited. Read in full: it is
  explicitly a **position paper** that states its own study is "a methodology-validating first
  instantiation... not a general claim about cross-model or cross-domain architectural laws." The
  actual pilot (n=100 Polymarket questions, single LLM `claude-opus-4-6`, web search disabled) had
  **3 of 5 pre-specified predictions confirmed, 2 failed**, and results explicitly did not survive
  Bonferroni correction at their own stated bar. Non-academic source (private company, not an
  institution), preprint, not peer-reviewed. The *conceptual framing* (coordination as a layer
  separate from information/agent layers) is still a reasonable vocabulary, matching how DeepDelve
  is already structured — but it was never evidence, and I should not have presented it as such.

- **"Verified Multi-Agent Orchestration" (VMAO)** (arXiv:2603.11445, 2026-03, preprint, no venue
  stated) — presented from the abstract alone as "potentially the most architecturally relevant" of
  a batch of new leads (its DAG of sub-questions with explicit inter-task DEPENDENCIES, something
  DeepDelve's own `delegate_tasks` doesn't model). **Read in full: the evidence base is much
  thinner than the abstract's headline numbers suggested.** Evaluation is 25 expert-curated queries,
  ONE model family only (Claude Sonnet 4.5/Opus 4.5 for both execution and the LLM judge — the
  paper's own text flags this as a same-family bias risk), no confidence intervals or significance
  testing ("the paper explicitly acknowledges 25 queries is a modest evaluation set... pending
  larger-scale evaluation"), and code "will be released upon publication" — not currently available
  to inspect. Most importantly, the paper's own text undercuts the DAG-dependency mechanism as the
  actual source of its claimed gains: "the majority of replanning actions are retries of incomplete
  sub-questions rather than introduction of entirely new ones, indicating that agent execution
  variance... is a larger contributor to gaps than poor initial decomposition" — i.e., much of the
  +35%/+58% improvement may come from a verify-and-retry loop (a mechanism DeepDelve's own
  completion-check system already has), not specifically from the DAG dependency structure that
  made this lead interesting in the first place. Also costs 8.5x the tokens of a single agent.
  **Downgraded from "candidate architectural direction" to "a named idea worth remembering, not
  evidence to act on"** — the dependency-graph concept itself may still be worth a from-scratch
  DeepDelve-specific evaluation someday, but this paper does not supply the evidence to justify
  building it now, and was correctly NOT added to ROADMAP's Pending after this full read.

### ✅ "Do Agents Need to Plan Step-by-Step? Rethinking Planning Horizon in Data-Centric Tool
Calling" — Otani, Bhutani, Kim, Zhang, Hruschka (Megagon Labs), ACM CAIS '26 (peer-reviewed,
ACM Conference on AI and Agentic Systems 2026)

- **Core finding, verified** (Table 2): comparing Single-step Horizon (SH — plan one tool call,
  observe, replan; matches DeepDelve's Planner's own "ADAPTIVE PLANNING LOOP") against Full-Horizon
  (FH — plan the whole tool-call sequence upfront, replan only on execution failure): SH shows no
  accuracy advantage over FH, and FH sometimes wins by a lot (GPT-4.1-mini: FH beats SH by 15.4
  points on GrailQA; Gemini-3-Flash: 17.2 points on GraphQ), while using 2-3x fewer tokens.
- **Concrete, directly-relevant finding** (Table 5): SH gets stuck in repetitive identical
  tool-call loops far more than FH — 30-45% of instances on some datasets for SH vs. 1.9-5.9% for
  FH. Hypothesized mechanism: FH's lazy replanning regenerates the *entire remaining plan* on
  trigger (tends to revise strategy); SH re-decides one action at a time after failure and more
  often just repeats the same failed local action.
- **Relevance to DeepDelve**: this is the theoretical/empirical shape of the exact failure that
  motivated `CONSECUTIVE_SAME_PROBLEM_ESCALATION_THRESHOLD` (`completion.py:979-1005`, generalized
  2026-07-19) — `missing_artifact` repeated 5x verbatim, `thin_coverage` burning a full retry
  budget, are documented DeepDelve instances of exactly this SH-style repetitive-loop pattern.
  Suggests a sharper fix than the existing 3-strikes cutoff: force a whole-plan regeneration on
  repetition detection (closer to FH's lazy-replan), not just a narrower nudge. Not yet
  implemented, not scoped — a candidate, not a decision.
- **Important domain caveat, stated by the paper itself**: evaluated on well-defined data-centric QA
  (structured KBQA, HotpotQA retrieval) with closed tool sets — not open-ended web research. The
  paper explicitly states *"SH planning may remain advantageous for exploratory or highly dynamic
  tool-calling tasks"* — DeepDelve's actual domain (you don't know what a web search will surface
  ahead of time) is arguably the exploratory/dynamic exception the paper itself flags. Does NOT
  straightforwardly say "switch DeepDelve to full-horizon planning" — the repetitive-loop mechanism
  is worth taking seriously regardless of domain, but the headline accuracy-parity result should
  not be assumed to transfer.

### ✅ "Lost in the Middle: How Language Models Use Long Contexts" — Liu, Lin, Hewitt, Paranjape,
Bevilacqua, Petroni, Liang (Stanford, UC Berkeley, Samaya AI), arXiv:2307.03172, **TACL 2024**

- **Foundational, highly-credible source** (this is well-established literature, not a 2026
  preprint of unknown standing). Verified core finding: a **U-shaped performance curve** — models
  use information well when it's at the very beginning (primacy bias) or end (recency bias) of the
  input context, and perform significantly worse when relevant information sits in the middle —
  confirmed across GPT-3.5-Turbo, Claude-1.3, LongChat-13B, MPT-30B, and replicated widely since.
  Holds even for models explicitly built for long contexts, and even for base (non-instruction-
  tuned) models.
- **Second verified finding, directly relevant to DeepDelve's design philosophy**: "model
  performance saturates long before retriever recall saturates" — using 50 retrieved documents
  instead of 20 only marginally improved accuracy (~1.5% for GPT-3.5-Turbo, ~1% for Claude-1.3).
  More context past a point does not help, and can effectively be wasted budget.
- **Relevance to DeepDelve**: this is a credible mechanism (distinct from anything in the rejected
  Entropy paper) for part of why long-running DeepDelve sessions might lose track of real, correctly
  grounded findings during final synthesis — the "content silently vanishes during synthesis"
  pattern (item 4 of today's audit fixed ONE cause of this: `_build_findings_source_material`'s
  previously-unguarded dispatch size). This paper suggests a SECOND, distinct cause that budget
  guarding alone doesn't fix: even within budget, information sitting in the MIDDLE of a long
  assembled context (e.g., a finding from the 8th of 15 dispatched tasks) is inherently harder for
  the model to use than one at the start or end, independent of whether it was truncated. Not yet
  tested against DeepDelve's own findings-ordering; a real, concrete thing to check if the
  content-loss pattern recurs after today's fix.

### ✅ "PIVOT: Bridging Planning and Execution in LLM Agents via Trajectory Refinement" — Zhang,
Popa, Xu, Song, Dimitriadis (Amazon), arXiv:2605.11225, 2026-05-11 (preprint, not confirmed
peer-reviewed venue — labeled "Preprint" on the paper itself)

- **Verified**: introduces PIVOT (Plan-Inspect-eVOlve-Trajectories), a self-supervised framework
  treating an agent's whole trajectory as an optimizable object. Four stages: PLAN (generate
  candidate trajectories), INSPECT (execute, compute a structured "textual gradient" that localizes
  the earliest causally-responsible failure point via backward discrepancy analysis), EVOLVE
  (rewrite the unsupported suffix from that point forward, preserving the validated prefix), VERIFY
  (final global constraint check). A monotonic acceptance rule ensures each refinement doesn't
  regress.
- **Verified numbers**: on DeepPlanning and GAIA benchmarks, human-in-the-loop feedback gives up to
  ~94% relative improvement in constraint satisfaction; the fully autonomous (no human feedback)
  variant "retains substantial gains." 3-5x more token-efficient than competing refinement methods.
- **Relevance to DeepDelve**: conceptually more sophisticated than DeepDelve's rule-based
  completion-check verdicts — PIVOT's INSPECT module does structured backward error attribution
  (find the earliest real break in a trajectory) rather than DeepDelve's fixed set of hand-written
  check functions. Interesting as a longer-term architectural direction, not something to adapt
  now — would require building a "textual gradient" mechanism DeepDelve doesn't have, a bigger lift
  than anything currently planned. Also directly cites and builds on FLARE and MAST — same
  literature cluster this review has already been chaining through, a good cross-check that the
  citation-chaining approach is finding a real, coherent research community rather than scattered
  unrelated work.
- **Now fully read (10 of 10 main-body pages). Genuinely new, important finding — a THIRD distinct
  mechanism for why real content might get lost during DeepDelve's final synthesis, on top of the
  two already noted (today's dispatch-size fix, and Lost in the Middle's positional effect).**
  §4.3 "Thinking is in the right place": the authors tested whether simply giving models a bigger
  extended-thinking budget (1024→3072 tokens) fixes long-horizon synthesis failures. It doesn't —
  no consistent gain on either benchmark. Trajectory inspection showed why: **100% of thinking
  blocks fire on the model's FIRST turn** (spent on task decomposition/tool selection), while
  **99.2% of final-answer-generation steps produce ZERO thinking tokens** — the model used only
  ~230 thinking tokens on average, well under the 1024 floor, regardless of how high the ceiling
  was raised. The model doesn't naturally allocate reasoning budget to synthesis/verification, no
  matter how much budget is available — it front-loads reasoning onto planning and leaves the hard
  part (synthesizing 20+ tool outputs into one coherent answer under constraints) essentially
  unreasoned. PIVOT's fix is structural: force reasoning at specific points (after tool returns,
  before final answer) rather than hoping the model self-allocates there.
- **Directly relevant to DeepDelve's own repeated "real content silently vanishes during final
  synthesis" pattern** (independently observed 3 times per ROADMAP, one cause fixed today via
  `_build_findings_source_material`'s budget guard). This gives a candidate THIRD root cause
  distinct from truncation (today's fix) and positional attention (Lost in the Middle): even with
  all the real findings correctly delivered to Builder/FindingsWriter, within budget, in a
  favorable position, the model may simply not allocate enough of its own reasoning to actually
  synthesize them correctly — a model-behavior tendency, not a data-delivery problem. Not yet
  tested against DeepDelve's own runs; a real, concrete, testable hypothesis for a future
  investigation, not a confirmed cause.
- **Ablation results (Table 2), verified**: disabling VERIFY (final constraint check) causes the
  largest degradation (−13.3 avg), more than disabling PLAN (−11.4) or EVOLVE (−10.8) or INSPECT
  (−4.2) — the single most valuable component is checking the final output against constraints,
  not better upfront planning. Directly consistent with DeepDelve's own heavy investment in
  grounding/verification checks over planning-quality improvements.
- **Paper's own stated limitations** (verified, not paraphrased): "context degradation can cause
  early instructions to lose salience as intermediate reasoning and tool outputs accumulate" even
  with PIVOT's own re-evaluation and final verification — an independent, different-methodology
  confirmation that context-position effects (Lost in the Middle) are a real, currently-unsolved
  constraint, not something any of these refinement techniques fully escapes. Also: "monotonic
  acceptance criterion cannot guarantee recovery from severely flawed initial trajectories" and
  "repair quality remains bounded by the underlying model reasoning capacity" — consistent with
  the capacity-floor paper (§1): sophisticated refinement amplifies a capable model, it doesn't
  rescue an incapable one.

### ✅ "Demystifying Reinforcement Learning in Agentic Reasoning" — Yu, Yang, Zou, Yan, Wang
(National University of Singapore, UIUC, Princeton), arXiv:2510.11701

- **Directly actionable for DeepDelve's own GRPO training recipe.** Three concrete findings, each
  with a clear DeepDelve application:
  1. **Data**: "Replacing stitched synthetic trajectories with real end-to-end tool-use
     trajectories yields a far stronger SFT initialization; high-diversity, model-aware datasets
     sustain exploration and markedly improve RL performance." Directly validates DeepDelve's own
     existing preference for real extracted session data (`thin_coverage.jsonl`, `writer_role.jsonl`)
     over pure synthetic prompts — and flags the synthetic-prompt-generation fallback (used for
     `thin_coverage` specifically due to low real-example count, per ROADMAP) as a real, named
     limitation worth reconsidering if more real examples become available.
  2. **Algorithm**: conservative clipping and strong KL-divergence penalties over-constrain
     exploration during GRPO training; sustaining higher policy entropy — especially for weaker/
     smaller models — improves training efficiency. A concrete, testable hyperparameter lead for
     `finetune/train_combined_grpo.py`'s next run.
  3. **Reasoning mode**: "A deliberative strategy with fewer tool calls outperforms frequent tool
     calls or verbose self-reasoning" — confirms and properly sources the "Deliberative vs. Reactive
     Mode" distinction found via search earlier in this review (now primary-verified, not just a
     search summary).
- **CORRECTION after reading the actual results table (Table 2) — the "4B beats 32B" headline is
  not a clean sweep, I overstated it.** In the Agentic Reasoning (tool-augmented) setting,
  `DemyAgent-4B` vs. the 14B baseline `rStar2-Agent-14B`: AIME2024 — DemyAgent-4B 72.6 vs. rStar2
  **80.6 (rStar2 wins)**; AIME2025 — 70.0 vs. 69.8 (DemyAgent-4B narrowly ahead); GPQA-Diamond —
  DemyAgent-4B 58.5 vs. rStar2 **60.9 (rStar2 wins)**; LiveCodeBench-v6 — DemyAgent-4B 26.8, no
  rStar2 number reported. So against the actual named 14B competitor, it's a mixed result — 1 clear
  win, 2 losses, 1 uncontested. The "beats 32B" comparison in the paper's own framing is against
  `DeepSeek-R1-Distill-32B`'s numbers in the SEPARATE self-contained-reasoning table (no tools),
  not the agentic table — comparing DemyAgent-4B's tool-augmented score against a 32B model's
  no-tool score is not a like-for-like comparison, and I shouldn't have repeated the "surpasses
  32B" framing without that caveat.
- **The paper's own Limitations section (§9), verified**: *"our experiments are conducted on
  small-sized models (e.g., 4B/7B)... recent work has underscored that RL's extreme hyper-parameter
  sensitivity, especially for larger-sized models... We leave a more comprehensive study of RL with
  larger-sized models in broader agentic settings as an important future work direction."* The
  paper does not claim its recipe is proven to generalize beyond the 4B/7B class it tested — exactly
  DeepDelve's own target class, which is good, but means there's no evidence here about whether the
  same recipe would also help if DeepDelve ever tried a larger base.
- **What still holds, precisely**: the three actionable findings (data, algorithm, reasoning-mode
  levers, above) are the real, useful content — they're about TRAINING METHODOLOGY, not a
  size-comparison claim, and remain valid regardless of the Table 2 nuance. The size-comparison
  headline was eye-catching but is the weakest part of the paper's own evidence; don't lean on it.
- **Provenance**: real multi-university team, code and model (`DemyAgent-4B`) publicly released —
  a stronger credibility signal than a single-author/single-company preprint.

## 3b. Read and rejected — do not cite

- **"Silent Failure in LLM Agent Systems: The Entropy Principle and the Inevitable Disorder of
  Autonomous Agents"** (Dexing Liu, Shanghai Qijing Digital Technology Co., Ltd., arXiv:2606.08162)
  — read in full, does not hold up to scrutiny. Single author, no academic affiliation, no
  co-authors. The "derivation" (§5.1) from 22 "intrinsic properties" to the claimed
  `S(t) = S0·e^(αt)` entropy law is prose assertion dressed as mathematical proof, not an actual
  derivation — borrows thermodynamic vocabulary without thermodynamics' actual statistical-
  mechanical machinery. The empirical "validation" is circular: fits `α` to their own data, then
  presents the resulting curve's implication ("failures become frequent after ~500 rounds") as
  *consistent with* their own prior observation of failures at 3-4 weeks — that's curve-fitting to
  a known answer, not a falsifiable prediction tested against new data. Cites an unusually large
  number of obscure, same-year (2026), hard-to-verify sources ("Token Budgets Catalog," "Greyling's
  taxonomy," "COMPEL Framework," "BAGEN," an "anrogg repo") to build an impression of literature
  consensus that isn't clearly real — the same overclaiming-from-thin-sources failure this review
  corrected in itself earlier, now appearing inside a source. The paper's real payload appears to be
  promoting a proprietary product ("PIG Engine," "ADE protocol suite") with the Entropy Principle as
  marketing justification. **Salvageable only as loose descriptive vocabulary** (silent, gradual
  degradation with no explicit error signal; cross-session drift; sub-threshold errors compounding
  past a detection threshold) — these loosely match DeepDelve's own "endgame collapse" pattern and
  the reason `_run_state.json` tracking exists, but do not cite this paper as validating theory for
  that pattern. If DeepDelve's endgame-collapse phenomenon needs a real theoretical account, this
  is not it — keep looking.

## 4. Open questions for the next session of this review

**Done since last update (round 3, 2026-07-20)**: all three items formerly listed here as open
(ATLAS, the MAST production-telemetry replication, and the coding-agent misalignment study) have
been read in primary form and moved to §1. Two are now resolved outright (items 3 and 4 below,
removed from the open list). ATLAS itself adds a THIRD independent convergence point (alongside the
capacity-floor paper and PIVOT) on "architecture/verification amplifies a capable model, it doesn't
rescue an incapable one" — its own 8pp residual gap on OlympiadBench, attributed by the paper itself
to an "architectural-vs-parametric distinction."

**Done in round 2** (kept for continuity): Lost in the Middle (arXiv:2307.03172), PIVOT
(arXiv:2605.11225), and "Demystifying RL in Agentic Reasoning" (arXiv:2510.11701) — all read and
verified, now in §1.

Still open, in priority order:
1. ~~Endgame-collapse: Lost in the Middle gives a partial mechanism, not a complete account...~~
   **RESOLVED 2026-08-17** (the exact targeted search this item called for, sitting open since
   2026-07-19, finally run — caught during a self-audit of "what literature did we say we'd chase
   down and never did," prompted by the user asking to check for missed planned literature). Found
   and **read in full**: [*LoopGuard: Breaking Self-Reinforcing Attention Loops via Dynamic KV
   Cache Intervention*](https://arxiv.org/abs/2604.10044) (Xu, Wu, Shi, Cui, Liu, Li, Ma, Liu, Zhu,
   Xu — Soochow University / Tongji University / HKUST / Alibaba Group / Zhejiang Normal
   University, arXiv:2604.10044, 2026-04-11, 16 pages, `papers/loopguard_2604.10044.pdf`).
   **Provenance caveat**: no confirmed peer-reviewed venue found in the paper itself — an
   unreviewed preprint, same caveat tier as other arXiv-only sources in this review.
   - **This is a real, mechanism-level answer to the exact phenomenon the open item named**: long-
     context decoding can collapse into "persistent repetition loops" via a two-stage trajectory —
     output diversity stays high early, then drops sharply at a collapse point and stays
     persistently low (their Figure 2a) — driven by a subset of attention heads locking onto a
     narrow suffix of the generation history, which KV cache reuse then stabilizes and
     self-reinforces (their Figure 1a/b). This is a genuinely different, complementary mechanism to
     Lost in the Middle's positional-attention account: LiM explains why MIDDLE content is
     under-used at any single point; LoopGuard explains why a session gets WORSE OVER TIME as it
     runs long, matching the specific "progressively more repetitive as a retry loop lengthens"
     pattern this item was opened to explain.
   - **Directly relevant scale effect, verified (their §3.2, Figure 2b)**: "larger models survive
     longer while smaller models fail earlier and more frequently" — the collapse is MORE
     pronounced in smaller LLMs, "making loops easier to trigger and harder to escape." Tested
     directly on Llama-1B/3B and Qwen-1.7B/4B (their §6) — the same model family and parameter
     range as several of DeepDelve's own disqualified bake-off candidates (`qwen3:4b`,
     `llama3.2:3b`). This gives a candidate mechanism-level explanation for WHY those specific
     small models looped/repeated during real DeepDelve runs, not just an empirical observation
     that they did.
   - **Real, honest limitation that caps how far this generalizes to DeepDelve specifically (their
     own Limitations section)**: LoopGuard's detection targets LEXICAL repetition (the same tail
     span recurring near-verbatim); it explicitly does NOT claim to catch "semantically repetitive
     but lexically varied" degeneration — and DeepDelve's own most damaging repetition pattern
     (task-name churn — `rent_lisbon` → `rent_lisbon_price` → `rent_lisbon_analysis`; PeerReviewer's
     varying hallucinated filenames, `session_status/CURRENT.md` 2026-08-17) is exactly that
     semantically-repetitive-but-lexically-varied shape, not verbatim lexical looping. **The paper's
     own mechanism (attention collapse locking onto a narrow suffix) is a plausible root cause for
     BOTH shapes, but LoopGuard's specific detector and fix (KV-cache pruning) would not catch
     DeepDelve's actual observed variant, and DeepDelve doesn't control inference-server KV cache
     policy anyway (that's Ollama's own layer, not application code)** — so this resolves the
     open literature question (a real, verified mechanism now exists) without supplying an
     adoptable fix; today's own tool-failure-streak-guard fix (this session, `tools/core.py`)
     addresses the semantic-variant shape structurally, at the application layer, independent of
     whatever the serving engine's attention/KV-cache behavior turns out to be underneath it.
2. Verify the AXPO mechanism against DeepDelve's actual `writer_role_response_reward` prompt shapes
   before deciding whether to adapt it for the next combined GRPO round.
3. ~~Consider whether an ATLAS-style domain-specific failure taxonomy...~~ **RESOLVED this round.**
   ATLAS/AdaMAST read in primary form (§1). Verdict: plausible and now more concretely actionable
   than before — the project ships `adamast-import-traces` ("learn from an existing trace folder"),
   a closer match to retrospective induction from DeepDelve's own `_run_state.json` history than the
   live-runtime-hook deployment pattern the rest of the tool emphasizes. Not yet tried against
   DeepDelve's own data; a concrete next step if this direction is pursued, not just a concept match.
4. ~~The coding-agent misalignment study...~~ **RESOLVED this round.** Read in primary form (§1).
   Real, large-scale (16,118 validated episodes), methodologically rigorous naturalistic study.
   Found two direct independent parallels to DeepDelve's own failure catalog (S7 Inaccurate
   Self-Reporting ≈ DeepDelve's "narrate instead of write" bug; S3/C6 Developer Constraint
   Violation/Instruction-Following Failure ≈ DeepDelve's exclusion-enforcement bug class) plus a new
   quantified cross-session persistence effect (0.519 vs. 0.336 probability of repeat misalignment)
   not currently instrumented anywhere in DeepDelve's own run-state tracking.
5. New from this round: check whether DeepDelve's bake-off logs show disqualified small models
   producing shorter/absent `<think>` reasoning traces before failed tool calls (testable against
   the "Demystifying RL" paper's deliberative-vs-reactive finding, using data DeepDelve already
   has — no new reading required, just analysis of existing `research_output/`/session logs).

## 5. What's merged into ROADMAP.md/README.md (done 2026-07-20)

**Merged**: capacity-floor number, both constraint-tax findings (+ the routing-classifier proposal
they motivate, now a scoped ROADMAP "Pending" item), the MAST taxonomy mapping onto DeepDelve's own
failure catalog, ATLAS/AdaMAST, the three-way "architecture amplifies, doesn't rescue, capability"
convergence (capacity-floor + PIVOT + ATLAS), the three-candidate-cause hypothesis for the recurring
"content vanishes during synthesis" pattern (dispatch-size fix already shipped + Lost in the Middle
+ PIVOT's reasoning-allocation finding), the honest comparative-survey conclusion, and 3 concrete
GRPO training-methodology levers from "Demystifying RL." See ROADMAP.md's "Findings from live
testing," "Planned," "Strategic options," and "Stretch" sections, and README.md's References. This
review stays the standalone working document for anything not yet load-bearing enough to merge —
the corrected FLARE/reflection distinction and the AXPO reward-shape mismatch caveat are still only
here, not yet needed in ROADMAP.md until `writer_role_response_reward`'s next training round
actually happens. The open leads sections (§2, currently empty; §4) stay here until resolved.

