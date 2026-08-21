# Literature Review: Verified Papers

Part 1 of the [Literature Review](Literature-Review) — primary-source-verified papers.

## 1. Primary-source-verified papers

### ✅ "When Agents Fail to Act: A Diagnostic Framework for Tool Invocation Reliability in
Multi-Agent LLM Systems" — Huang, Malwe, Wang (Singapore Management University + Mastercard R&D),
arXiv:2601.16280

- **Verified numbers** (Table I): `qwen2.5:3b` = 13.9% success rate; `qwen2.5:7b` = 57.3%;
  `qwen2.5:14b` = 96.6% (their stated "minimum viable production" threshold); `qwen2.5:32b` = 100%
  (parity with `gpt-4.1`); `qwen2.5:72b` = 95.1% (non-monotonic — worse than 32B, "diminishing
  returns / task-specific capacity limits," their words).
- **Corrected**: the "89%" figure I first cited is not overall failure rate — it's `qwen2.5:3b`'s
  rate on ONE subcategory (`DB_UPDATE_TOOL_NOT_INITIALIZED`, 881/990 = 88.99%). Overall failure
  rate for 3B is 86.1% (100% − 13.9% success) — close, but I'd conflated a component with the
  headline.
- **Domain caveat (important, previously omitted)**: narrow domain — invoice reconciliation, 3
  fixed tools (OCR, DB query, DB update), 1,980 deterministic test instances at temperature=0 with
  fixed prompts. Much more controlled/repetitive than DeepDelve's open-ended research task. The
  qualitative pattern (small models fail disproportionately at tool *invocation*, not argument
  content) plausibly transfers; the exact percentages should not be treated as predictive of
  DeepDelve's own success rates. Also ran Ollama v0.6.8, several versions behind DeepDelve's
  installed 0.31.2.
- **Relevance to DeepDelve**: quantifies, with a real number, almost exactly what the bake-off
  found empirically (every 2-8B candidate disqualified, `gpt-oss:20b` the only pass) — a real
  published capacity floor around 14B for tool-use tasks, not something a single fine-tune should
  be expected to fully close.

### ✅ "Agent Explorative Policy Optimization for Multimodal Agentic Reasoning" (AXPO) — Kang, Diao,
Hachiuma et al. (NVIDIA + KAIST), arXiv:2605.28774, 2026-05-28

- **Verified mechanism** (corrected from my first pass, which was vague/wrong): identifies the
  "Thinking-Acting Gap" — under GRPO, tool use is attempted on only ~30% of rollouts, and when
  attempted, the tool-using subgroup is *all-wrong* ~40% of the time (vs. ~25% for no-tool
  rollouts), so tool-call tokens get non-positive advantage under group-normalized reward (Figure
  3, quantified). AXPO's actual fix: for all-wrong tool-using subgroups specifically, **freeze the
  reasoning prefix up to the tool-call boundary and resample only the tool call + its
  continuation**, prioritizing lowest-confidence prefixes first (uncertainty-based ranking). This
  is proven, not just claimed empirically — Proposition 1 (§3.1) shows resampling strictly
  dominates raw additional sampling at recovering correct tool-using rollouts.
- **Verified numbers**: SFT+AXPO beats SFT+GRPO by +2.8/+2.3/+1.8pp Pass@4 at 2B/4B/8B. Headline:
  8B+AXPO surpasses the 32B *base* (untrained) model on Pass@4 using 4x fewer params.
- **Domain caveat**: this is a Vision-Language Model paper (`Qwen3-VL-Thinking` 2B/4B/8B/32B),
  multimodal benchmarks (Python interpreter, web search, image zoom-in tool) — Qwen3 family
  (aligns with DeepDelve's `qwen3:4b` target) but the VL-Thinking checkpoint lineage, not the plain
  text-only base DeepDelve trains on. The GRPO mechanism/insight is domain-agnostic and should
  transfer conceptually; the specific numbers should not be assumed to transfer as-is.
- **Relevance to DeepDelve**: directly maps onto `writer_role_response_reward`'s exact problem
  (`write_workspace_file` is the sparse, high-value action under GRPO, same shape as AXPO's
  tool-call boundary) — NOT `thin_coverage` (which is about a completed rollout's coverage, a
  different problem shape).
- **Now read through §6/Conclusion (11 of 41 pages — main body complete, appendices not read).**
  Two more verified facts that matter before adapting this:
  1. **The paper's own stated limitation**: *"Our study assumes verifiable outcome rewards for RL
     and trains models up to 8B parameters."* AXPO's mechanism specifically resamples a tool-call
     boundary and checks whether the resampled continuation reaches the CORRECT final answer
     (`r_k^res ∈ {0,1}` against ground truth). DeepDelve's `writer_role_response_reward` is a
     different reward shape — it checks whether the STRUCTURAL action happened (was
     `write_workspace_file` actually called, not narrated) rather than whether downstream content
     was correct. **Before adapting AXPO's specific resampling-and-recovery-reward mechanism, this
     mismatch needs to be checked against `finetune/reward.py`'s actual implementation** — the
     underlying insight (concentrate exploration budget at the sparse, high-value action boundary)
     likely still applies, but the "recovery indicator" mechanics (Eq. 3-5) were built for a
     binary-correctness setting DeepDelve's writer-role reward doesn't have. Still an open item,
     now more precisely scoped.
  2. **Table 3, verified**: AXPO beats not just SFT+GRPO but every alternative tried — reward
     shaping (tool penalty/bonus), doubling the raw rollout budget (2x compute, same method,
     underperforms AXPO), and three other RL algorithm baselines (RLTF, CISPO, ARPO). The paper's
     own framing: "the gain comes from *where* compute is spent, not *how much*" — a real, tested
     claim, not just asserted.
  3. **2026-08-17: the remaining 30 appendix pages now read (`papers/axpo_2605.28774.pdf`,
     confirmed 41 pages total via `pdfinfo`).** Appendix D formalizes Proposition 1 as a clean,
     correct monotonicity proof (coverage `1-(1-p)^N` is non-decreasing in `p`; resampling raises
     the effective per-sample success rate from `q·p_tool` to `p(t1_src)` by construction) — no
     hidden caveat, the informal claim already cited holds up under the actual math. **Appendix E
     (Limitations) directly confirms and sharpens the reward-shape mismatch already flagged in
     point 1 above, in the paper's own words, not just my inference**: *"AXPO's subgroup-level
     trigger... and per-prefix advantage... both rely on a binary, automatically verifiable outcome
     signal r ∈ {0,1}. Tasks where verifiability is partial... require a different definition of
     'failed subgroup' before tool-call resampling applies."* This is the authors' own explicit
     scope boundary, not a gap I inferred — strengthens (doesn't just repeat) the earlier caveat
     that adapting AXPO to `writer_role_response_reward`'s structural (did-it-happen) reward, not a
     correctness-verifiable one, needs the trigger definition itself reworked, not just the
     mechanics. Appendix E also notes training was capped at 8B (compute-limited, not a
     methodological choice) and the tool inventory excludes long-latency/high-per-call-cost tools
     (browser agents, GUI control, terminal sessions) — DeepDelve's own tool surface (web_search,
     fetch_url_to_workspace, delegate_tasks) sits closer to this excluded category than to AXPO's
     tested Python-interpreter/web-search/image-zoom set, a real, previously-unstated domain gap.

### ✅ "Why Reasoning Fails to Plan: A Planning-Centric Analysis of Long-Horizon Decision Making in
LLM Agents" — Wang, Wu, Wang et al. (Notre Dame, Stanford, Edinburgh, Yale, Purdue, Oxford, UIUC),
arXiv:2601.22311

- **Verified theory**: formalizes LLM chain-of-thought reasoning as a step-wise *greedy* policy —
  locally justifies each decision, no mechanism to revise an early choice based on later
  consequences. Proves (Propositions 3.1-3.3) this is arbitrarily suboptimal for long-horizon
  tasks, that widening search (beam search) does NOT fix it (still ranks by local scores), and that
  even one step of genuine lookahead strictly dominates in the worst case.
- **Proposed fix (FLARE)**: three specific, formally required mechanisms — (1) explicit lookahead
  (simulate candidate futures *before* acting), (2) backward value propagation (revise earlier
  action values from simulated outcomes), (3) limited commitment via receding-horizon replanning
  (commit to one action, replan after each real transition). The paper explicitly states which
  existing paradigms fail which requirement: **CoT and beam search lack lookahead; Reflexion/ReAct
  lack lookahead too** (only react after a bad outcome, never simulate ahead); RL-baked-into-weights
  approaches lack online replanning.
- **CORRECTION, significant**: I first claimed this paper validates DeepDelve's *existing*
  completion-check system. Wrong. DeepDelve's completion-check loop (verify after the fact, nudge,
  retry) is a form of **reflection** — one of the paradigms this paper explicitly names as
  insufficient (no lookahead). The corrected mapping: DeepDelve's NEW engine-driven deepening round
  (shipped 2026-07-19, ROADMAP item 10) partially matches ONE of the three required mechanisms
  (limited commitment / receding-horizon replanning — the engine composes each next round from
  real completed evidence, not trusting one long generation to self-correct) — but is still not
  "explicit lookahead" in the paper's formal sense (which means simulating *hypothetical* futures
  before acting; DeepDelve's deepening round reacts to real completed results, not simulated ones).
- **Verified numbers**: myopic-trap selection at first decision — single-step reasoning 55.6%,
  FLARE 17.8%. Recovery probability after first error — single-step 5.4%, FLARE 29.7%.
- **Domain caveat**: primary evaluation is knowledge-graph QA (CWQ/WebQSP/GrailQA), deterministic
  environments with oracle-guaranteed solution paths — explicitly chosen to remove real-world
  environment uncertainty, which DeepDelve's actual web research has in abundance (you don't know
  in advance which search will surface something useful). ALFWorld (tool-use, long-horizon) tested
  as a generalization check and FLARE still wins there, partially extending applicability.

### ✅ "Constraint Tax in Open-Weight LLMs: An Empirical Study of Tool Calling Suppression Under
Structured Output Constraints" — Li, Zhang, Lv (Focus AI Center, Focus Technology Co. + Nanjing
University of Science and Technology), arXiv:2606.25605, 2026-06-24

- **Verified in full, held up well against my first-pass summary.** Controlled 3-condition design:
  T1 (tools ON, schema OFF) — baseline; T2 (tools ON, schema ON) — the joint condition; T3 (tools
  OFF, schema ON) — schema-only control. Table 7 confirms: **T1 = 100% TIR for every one of 7
  models tested; T2 = 0% TIR for every open-weight model; T3 schema compliance 80-100%.** Only the
  proprietary `GPT-5.4-mini` kept 100% TIR under T2.
- **Root cause, verified at the token level** (Table 6, traced through SGLang 0.5.9's actual call
  chain): the JSON-schema grammar FSM masks the `<` character (U+003C, first char of `<tool_call>`)
  to `-inf` logit across every FSM state — tool-call tokens become physically unreachable during
  decoding, not a training/prompting failure.
- **Confounds ruled out empirically, not just claimed**: schema complexity ablation (0% TIR
  regardless of 1-3 fields vs. 20+ fields); tool-enforcement ablation (0% TIR even with
  `tool_choice="required"`); raw-stream inspection confirmed zero `tool_calls` events were ever
  emitted (not a parser bug); framework independence (SGLang vs. vLLM, identical result — rules out
  a framework-specific parser bug); **fine-tuning ablation, exact numbers (Table 10)**: Base, Tool
  Mandatory (200 samples), Schema Injection (200 samples), GRPO (200 samples), and even a
  **Large SFT run at 6,000 samples** — all still 0% TIR under T2. Post-training alone cannot fix
  this, at meaningful scale, not just a small trial.
- **Full paper now read (31 pages, not just the front half)**. Honest limitations section (§8.4),
  in the paper's own words: evaluation covers "a finite set of open-weight models and one
  closed-source reference model" (conclusions support the evaluated models, not a universal claim);
  the benchmark is "substantially smaller than large-scale academic evaluation suites"; CPI is
  explicitly restated as "a behavioral hypothesis... not a verified internal mechanism"; the
  mitigation evaluation covers tool-calling workflows only — unclear if it generalizes to MCP
  ecosystems, multi-agent protocols, or computer-use agents. **Real cost of their own proposed
  fix, quantified** (Table 12): Two-Pass Execution requires 2 full LLM rounds instead of 1, adding
  "approximately one additional inference round plus tool execution time" of latency and roughly
  doubled token consumption (full original request context repeated in Pass 2) — a real overhead,
  not free. Robustness check: 200+ extended queries across 10 company profiles × 8 compliance
  markets for one model all independently reproduced 0% T2 TIR.
- **This paper builds on "The Constraint Tax: Measuring Validity-Correctness Tradeoffs in
  Structured Outputs for Small Language Models" (Ray, arXiv:2605.26128, 2026)** — the originating
  paper for the "constraint tax" concept itself, now read in primary form, see the dedicated entry
  immediately below. **Important distinction, precise this time**: the two papers measure two
  related but empirically DIFFERENT phenomena under a similar name, not the same finding at two
  scales — this one (arXiv:2606.25605) measures whether a tool-call TOKEN can be emitted at all
  under a joint tools+schema condition (a token-level FSM masking effect, binary: 0% or 100% TIR);
  the originating paper measures whether a schema-VALID object's CONTENT is semantically correct
  (a continuous accuracy metric, degrading but not collapsing to zero). Do not conflate them.
- **Directly important finding for DeepDelve**: their model matrix (Table 4) includes
  **`GPT-OSS-20B`** — architecturally the same family as DeepDelve's own default
  (`deepdelve-gpt-oss`). It shows 0% TIR under T2, same as every other open-weight model. **Checked
  DeepDelve's own code**: `grep -rn "response_format\|json_schema" src/` returns zero matches —
  DeepDelve never combines a JSON-schema `response_format` with tool availability in the same call,
  so this exact failure mode is not currently live. Must stay that way: any future feature adding
  structured-output validation to a call that also has tools available would need to follow the
  paper's own proven fix.
- **Their proven mitigation**: Transparent Two-Pass Execution — Pass 1 tools-on/schema-off (free
  tool use), inject results, Pass 2 schema-on/tools-off (structured final output). Restored 100%
  TIR and 100% schema compliance simultaneously. This is, functionally, what DeepDelve's
  Planner→Builder/FindingsWriter split already does (for an unrelated original reason — context
  poisoning) — a genuine, independently-arrived-at match, not a coincidence I should overclaim
  further without more digging.

### ✅ "The Constraint Tax: Measuring Validity-Correctness Tradeoffs in Structured Outputs for Small
Language Models" — Jaideep Ray, arXiv:2605.26128, 2026-05-20, the originating paper for the
"constraint tax" concept the arXiv:2606.25605 paper above builds on

- **Provenance caveat, stated plainly**: solo author, email-only contact (`jaray@acm.org`), no
  institutional affiliation given anywhere in the paper. Same category of red flag that sank the
  Entropy paper (§3b) on its own — but unlike that paper, the actual methodology here holds up on
  direct inspection: deterministic synthetic tasks with exact-answer normalization, real generated
  JSONL/CSV artifacts (the paper states plainly "we do not infer numbers from model expectations or
  hand-labeled outputs"), reported 95% bootstrap confidence intervals, an honestly-disclosed
  negative result that contradicts its own thesis (below), and a full appendix with the actual
  prompt template, JSON schema, and executable-checker code used — reproducible in a way the
  Entropy paper's "derivation" never was. Read in full (11 pages including appendix); provenance is
  a real caveat to weigh, methodology is not one.
- **Core concept, formalized**: `Tax(m,t,c;b) = max(0, Acc(m,t,b) − Acc(m,t,c))` — the
  task-relevant accuracy lost when a fixed model on fixed task instances is forced from a baseline
  interface (prompt-only JSON) into a constrained one (hard schema decoding), clipped at zero so an
  accuracy GAIN from constraining is reported as a gain, not a negative tax.
- **Main-suite verified numbers** (Table 3, 15,000 generations across 5 deterministic task families
  — arithmetic, symbolic strings, object tracking, boolean logic, tool-call arguments — aggregated
  over small-model checkpoints): hard answer-only schema decoding raises schema validity from
  **61.5% → 100.0%** (+38.5pts) but LOWERS answer accuracy from **19.7% → 11.0%** (−8.7pts) and
  raises the wrong-valid-schema rate (schema-valid output, wrong answer) from **49.5% → 88.9%**
  (+39.4pts). The parser sees a cleaner stream; the executor sees more well-formed objects carrying
  wrong content — the paper's own framing, and the core validity-vs-correctness tradeoff the title
  promises.
- **The calendar tool-call analogue is the sharper, more production-like result**: both prompt-only
  JSON and hard-schema tool-call modes reach 100% schema validity (so the regression cannot be
  explained away as a parsing failure), yet executable accuracy falls from 91.5% to **48.0%** under
  the hard schema — a 43.5-point drop, 95% CI [−51.0, −36.0]. **Root cause localized to a single
  field**: 102 of 104 hard-schema failures are a wrong `duration_minutes` value specifically (date/
  attendee/topic all correct) — a concrete, quantified illustration of "syntactically valid tool
  call, wrong argument value," the exact failure shape DeepDelve's own grounding/completion checks
  exist to catch downstream of generation, now with external evidence that constraining decoding
  can itself be a contributing cause, not just a documentation/prompting gap.
- **The tax does not disappear at the 3B boundary, checked directly, not assumed**: `Qwen2.5-3B-
  Instruct` still loses 15.3 answer-accuracy points and gains 31.6 wrong-valid-schema points under
  hard schema decoding (Table 9) — "the evidence does not support the claim that this issue is
  limited to the smallest models," the paper's own conclusion, stated exactly.
- **A genuine, honestly-reported negative result** (§7.2, "When Constraints Help Versus Hurt"):
  "not every constraint behaved like a tax" — `SmolLM2-1.7B` IMPROVES under hard schema decoding
  precisely because its prompt-only JSON baseline was weak (+37.4pts constraint-is-a-GAIN, Table 5).
  A real counter-example to the paper's own headline thesis, reported rather than omitted — the
  operational boundary the paper draws: constraints help when they fix syntax failures without
  disrupting the model's task search, and hurt when they convert a visible format failure into a
  valid WRONG decision that no downstream parser would ever catch.
- **"Reason free, constrain late" (§6.6)**: the expanded-interface study's `delayed_constraint` mode
  (let the model answer unconstrained first, then deterministically re-serialize into the required
  schema afterward) reaches 100% schema validity while preserving the HIGHEST executable accuracy
  of every mode tested (40.7%, vs. 26.8% for `answer_only_schema`) — **this is the second,
  independent paper in this review (after the arXiv:2606.25605 Two-Pass Execution result above,
  itself citing a different mechanism) to land on the same practical recommendation via a different
  experiment and a different author**: let a model reason/act freely, defer schema enforcement to
  after semantic work is done. Two independently-arrived-at confirmations of the same design choice
  DeepDelve's own Planner→Builder/FindingsWriter split already embodies (for its own, unrelated
  original reason — context poisoning) strengthens this pattern considerably more than either paper
  alone would.
- **Explicit non-claims, honestly stated (§9 "Generalization and Reproducibility")**: "the study
  does not establish a scaling law" — whether/when the tax disappears at larger scale than 3B is
  explicitly left open, not claimed either way. The synthetic deterministic task families are
  described by the paper itself as "stress tests for reasoning under output control, not a
  replacement for broad user workloads"; the calendar tool-call task is "closer to a production
  tool-call path but still a controlled analogue rather than logged agent traffic." Model coverage
  is intentionally limited to low-compute, commodity-GPU-feasible checkpoints (sub-3B, one 3B
  boundary check) — no claim is made about anything larger, including DeepDelve's own
  `gpt-oss:20b` default.
- **Serving-stack sensitivity, a real caveat also found in the follow-on paper**: `SmolLM2`'s
  accuracy differs materially between vLLM (18.7%) and SGLang (25.7%) backends for the identical
  model and mode, while `Qwen2.5` results replicate identically across both — constrained-decoding
  behavior is a property of the full serving stack (tokenizer, decoding engine, schema, serving-
  patch versions), not the model weights alone. The same caution this review already flagged for
  DeepDelve's own Ollama version sensitivity (capacity-floor paper, §1: several Ollama versions
  behind DeepDelve's own installed 0.31.2) shows up independently here too.
- **Relevance to DeepDelve, concretely**: DeepDelve's own `delegate_tasks` tool-call arguments are
  exactly the kind of structured-output-under-constraint problem this paper measures. The
  wrong-valid-schema mechanism (schema-valid, content-wrong) is a plausible partial explanation for
  a real, already-logged DeepDelve failure: §6's own routing-classifier proposal found ~56 of 1,153
  real `delegate_tasks` calls (4.9%) used a syntactically well-formed but hallucinated `agent_id`
  string (`"searcher"`, `"PeerReviewer"`, invented role names) — schema-valid, semantically wrong,
  the identical failure shape this paper quantifies directly. Not proof of the same root cause
  (DeepDelve's Planner isn't under a JSON-schema `response_format` constraint the way this paper's
  hard-schema mode is), but a second independent line of evidence, on top of §6's own analysis, that
  "valid shape, wrong content" is the dominant small-model tool-use failure mode worth designing
  around — consistent with §6's own conclusion that a routing classifier (output space IS the
  schema, invalid output structurally impossible) is a more targeted fix than hoping better
  prompting or schema tightening closes this specific gap.

### ✅ "Why Do Multi-Agent LLM Systems Fail?" (MAST) — Cemri, Pan, Yang, Agrawal, Chopra, Tiwari,
Keutzer, Parameswaran, Klein, Ramchandran, Zaharia, Gonzalez, Stoica (UC Berkeley + Intesa
Sanpaolo), arXiv:2503.13657, **NeurIPS 2025 Track on Datasets and Benchmarks**

- **The single most rigorous source in this review.** 1,642 annotated execution traces across 7
  real MAS frameworks (ChatDev, MetaGPT, HyperAgent, AppWorld, AG2/MathChat, Magentic-One,
  OpenManus) and 4 model families (GPT-4 series, Claude 3, Qwen2.5, CodeLlama). 14-mode failure
  taxonomy (MAST) built via Grounded Theory from 150 hand-analyzed traces, inter-annotator
  agreement κ=0.88, scaled via an LLM-judge pipeline calibrated to κ=0.77 against human experts
  (validated on 2 out-of-domain benchmarks too, κ=0.79).
- **Verified verbatim**: "analysis reveals 41% to 86.7% failure rate on 7 state-of-the-art (SOTA)
  open-source MAS." (I'd first cited this number via a secondary citation in a much weaker paper —
  now traced to its real, much stronger primary source.)
- **Causal evidence, not just correlational** (important — this is what actually supports
  "architecture matters independent of model capability," properly this time): controlled
  intervention studies holding the SAME model fixed, only changing coordination design — giving one
  agent final decision authority instead of consensus raised ChatDev's success rate **+9.4%**;
  adding a high-level task-objective verification step raised ProgramDev success **+15.6%**.
- **The 14 failure modes, 3 categories** (System Design Issues 44.2% of the 1642-trace aggregate;
  Inter-Agent Misalignment 32.3%; Task Verification 23.5%) **map closely onto DeepDelve's own
  documented failure catalog**:
  - FM 2.6 "Reasoning-Action Mismatch" (13.2%) — academic name for DeepDelve's "narrate instead of
    write" bug.
  - FM 1.5 "Unaware of Termination Conditions" (12.4%) — DeepDelve's "STOP EARLY" / over-research
    problem.
  - FM 3.2 "No or Incomplete Verification" (8.2%) + FM 3.3 "Incorrect Verification" (9.1%) — the
    entire reason DeepDelve's grounding-check layer exists.
  - FM 1.1 "Disobey Task Specification" (11.8%) — DeepDelve's exclusion-enforcement bug class.
- **Worth treating as a standing reference**, not a one-time citation — the taxonomy vocabulary is
  precise enough to search against directly (see §2).
- **Now fully read (main body is 10 pages, not the ~47 my earlier PDF-structure page-count heuristic
  estimated — that heuristic was wrong, noting the error).** Two important additions:
  1. **The paper is more tempered about its own "architecture over capability" implication than I
     represented.** §5.3, verbatim: *"Although first step interventions lead to performance gains,
     not all failure modes are resolved, and task completion rates still remain low, indicating
     that more substantial improvements are needed. Achieving high reliability may require
     combinatorial changes ranging from agent system organization to model level improvements."*
     Their own +9.4%/+15.6% intervention wins are real, but they explicitly do NOT claim structural
     fixes alone get a system to reliable — both structural AND model-level improvement matter.
     Fair correction to how I'd framed the "architecture matters" takeaway earlier in this review.
  2. **§5.1 confirms failure profiles are system-specific, not universal**: AppWorld skews toward
     premature termination, OpenManus toward step repetition, HyperAgent toward incorrect
     verification — "there is no one-size-fits-all solution to MAS failures." This is direct support
     for the ATLAS idea (now read and verified, see its own ✅ entry below — this cross-reference
     was stale, written before that read happened, caught 2026-08-17) that a domain-specific
     taxonomy induced from
     DeepDelve's own traces could surface a different profile than the generic MAST percentages
     quoted above — those percentages describe an aggregate across 7 unrelated systems, not a
     prediction for what DeepDelve's own failure mix looks like.
  3. **No dedicated Limitations section exists in the paper** (checked directly, confirmed absent)
     — a minor, honestly-noted gap in an otherwise rigorous paper, not a reason to distrust the
     core findings.
  4. **2026-08-17: PDF saved to `papers/mast_failure_taxonomy_2503.13657.pdf` (was missing from
     that folder — read in an earlier session before the save-papers convention started) and
     Appendix A's full 14-mode catalog read verbatim (previously only 4 of the 14 codes had been
     extracted into this file).** Two more direct matches to DeepDelve's own bug catalog, used to
     scope a same-day fix (see `session_status/CURRENT.md`): **FM-1.3 "Step repetition"**
     ("Unnecessary reiteration of previously completed steps in a process") — matches both a
     Planner re-dispatching the same research angle under new names after being warned not to, and
     a sub-agent re-issuing read/grep calls after its first one already succeeded; the paper's own
     data notes "OpenManus exhibits a tendency towards step repetition (FM-1.3)" (§5.1), confirming
     this is a recurring, not one-off, failure shape. **FM-2.5 "Ignored other agent's input"**
     ("Disregarding or failing to adequately consider input or recommendations provided by other
     agents") — matches a Planner seeing a tool-surfaced correction and discarding it repeatedly.
     Both cross-checked against §5.3's already-cited causal evidence (structural/gating
     interventions, not prompt wording, produced the paper's own measured +9.4%/+15.6% gains) —
     used as the deciding argument for HOW to fix these two DeepDelve bugs (a real gate, not
     stronger warning text).

### ✅ "MiniCPM4: Ultra-Efficient LLMs on End Devices" — MiniCPM Team (OpenBMB / Tsinghua-affiliated
supervision: Xu Han, Zhiyuan Liu, Guoyang Zeng, Chao Jia, Dahai Li, Maosong Sun), arXiv:2506.07900,
2025-09-04 (v2), 44-page technical report. Surfaced by the user via `github.com/openbmb/minicpm`.

- **Provenance check, real institutional paper**, not a single-author preprint — large team, named
  supervision including a recognized NLP lab (Maosong Sun's group, Tsinghua). Same credibility tier
  as MAST/Lost in the Middle, above the rejected Entropy paper.
- **The paper itself is primarily an efficiency/architecture paper (InfLLM v2 sparse attention,
  UltraClean data filtering, ModelTunnel v2, BitCPM4 ternary quantization), not an agentic-
  reliability paper.** Its headline claim (§1, verified): "MiniCPM4-8B achieves comparable
  performance with Qwen3-8B using only 22% of Qwen3's training data" — a training-efficiency claim,
  not a capability-superiority claim. Table 8/9's "surpasses similar-sized models on 15 tasks" (the
  exact phrase quoted in the repo README) is composed **entirely of MMLU/CMMLU/CEval/BBH/GSM8K/
  MATH500/MBPP/HumanEval/IFEval-class benchmarks — zero agentic or tool-use benchmarks appear in
  either table.** This claim is about general reasoning/knowledge/code capability, not tool-use
  reliability, and should not be read as evidence for or against DeepDelve's capacity-floor concern.
- **The actual tool-use evidence lives in a separate section, §6.2 "MiniCPM4-MCP: Tool Use with
  Model Context Protocol", and applies to a DIFFERENT, specially fine-tuned checkpoint** —
  `MiniCPM4-MCP`, built on top of the base MiniCPM4-8B chat model via supervised fine-tuning on
  ~140,000 MCP-tool-use instances the authors themselves constructed (data generation + Claude-3.7
  reverse-query generation + converted existing tool-learning datasets, §6.2.1). **The general
  MiniCPM4/4.1-8B chat checkpoint does not automatically inherit these numbers — a real, easy-to-
  miss distinction the README's plain "tool use" framing glosses over.**
- **Verified numbers** (Table 13, their own human-annotated MCP-tool-calling test set, 14 MCP
  servers spanning Airbnb/Arxiv-MCP-Server/Filesystem/Github/Slack/etc., sample-weighted average
  accuracy across func/param/param-value): `GPT-4o` 80.2/70.2/49.1; `Qwen3-8B` 83.5/67.7/43.8;
  `MiniCPM4-MCP` **88.3/76.1/51.2** — MiniCPM4-MCP wins on all three axes against both baselines.
- **Critical methodology caveat, not disclosed as a limitation by the paper but visible from reading
  §6.2.1-6.2.3 directly**: this is a **self-constructed benchmark evaluated against a model
  specifically fine-tuned on this exact tool/server distribution**, compared to GPT-4o and Qwen3-8B
  used zero-shot/out-of-the-box on servers they never saw in training. The paper's own text (page
  38) attributes the gap directly to this: *"MiniCPM4 learns from the demonstrations and thus knows
  the characteristics of our collected MCP servers and tools"* — i.e., the win is attributed to
  in-domain fine-tuning, not to a general small-model tool-calling advantage. This is not a
  like-for-like comparison of general tool-calling ability the way DeepDelve's own bake-off or the
  capacity-floor paper (arXiv:2601.16280, §1) test it — it's evidence that fine-tuning ON a specific
  tool distribution helps (which DeepDelve's own GRPO work already assumes and acts on), not
  evidence that an 8B model is broadly tool-use-reliable off the shelf.
- **Even the winning number has a real reliability ceiling worth noting**: parameter-VALUE accuracy
  (`p_v`) is the lowest of the three metrics for every model tested — 49.1% (GPT-4o), 43.8%
  (Qwen3-8B), 51.2% (MiniCPM4-MCP). Getting the function name and parameter schema right is
  necessary but not sufficient; even the best-performing model here gets barely half of actual
  parameter VALUES correct — directly the same failure shape DeepDelve's own grounding-check layer
  exists to catch (a syntactically valid tool call with a wrong/hallucinated argument value).
- **Relevance to DeepDelve**: does not overturn the capacity-floor finding (arXiv:2601.16280, 14B
  as "minimum viable production" for tool invocation) — different benchmark, different task
  (MCP-server tool selection vs. invoice-reconciliation tool sequencing), and the one head-to-head
  win here is confounded by in-domain fine-tuning, not a clean capability comparison. **Real,
  usable takeaway**: MiniCPM4-MCP's own construction process (learning-from-demonstration on
  ~140,000 real interaction trajectories, distilled from a strong-LLM-driven client) is
  methodologically similar to what DeepDelve's own GRPO fine-tuning already does with real extracted
  session data — a working existence proof for that general strategy (fine-tune ON your own actual
  tool/environment distribution), not a reason to consider MiniCPM as a base-model swap candidate.

### ✅ MiniCPM5-1B evaluation leaderboard (repo's own results table, `assets/minicpm5/
public_leaderboard_en.png`, read directly as an image, not the README's prose summary of it) —
2026-05-26 release, `github.com/openbmb/minicpm`

- **The README's own prose claim** ("its strengths are most visible in agentic tool use, code, and
  competition math") **does not fully hold up against the disaggregated table it's summarizing.**
  Two benchmarks are listed under "Agentic Evaluation": `BFCLv4` (Berkeley Function-Calling
  Leaderboard v4, the more widely-recognized standard tool-calling benchmark) and `τ²-Bench
  Telecom-AA` (a narrower, single-domain agentic benchmark). Verified scores against the 3
  same-size-class rivals compared (`Qwen3-0.6B`, `Qwen3.5-0.8B`, `LFM2.5-1.2B`, all "Thinking"
  variants):
  - `BFCLv4`: MiniCPM5-1B 25.15, Qwen3-0.6B 25.43, Qwen3.5-0.8B 25.53, LFM2.5-1.2B 10.60 —
    **MiniCPM5-1B is essentially tied with (very slightly behind) two of the three rivals** on the
    more standard benchmark, only clearly ahead of LFM2.5-1.2B.
  - `τ²-Bench Telecom-AA`: MiniCPM5-1B 79.53, Qwen3-0.6B 21.10, Qwen3.5-0.8B 47.70, LFM2.5-1.2B
    19.60 — a real, large lead on this one benchmark specifically.
  - The "strongest in tool use" framing is driven almost entirely by the τ²-Bench result; on BFCLv4
    specifically there is no meaningful advantage. A prose summary that says "strongest in tool
    use" without noting this split is an overclaim relative to what the table itself shows — the
    same category of issue this review already corrected in itself and in other sources (§3,
    "Demystifying RL"'s Table 2 correction).
  - The headline "42.57 average, above 35.61" score is a 16-benchmark average spanning general
    knowledge/domain knowledge/coding/instruction-following/math/logic/agentic — only 2 of 16 rows
    are agentic. The large math/code gains (e.g. `AIME-2025` 40.42 vs. rivals' 1.04-31.88,
    `LCB-Pro 25Q2 Easy` 22.68 vs. 0.00-6.19) do most of the work in that average, not tool use.
- **No described evaluation methodology** (temperature, n-shot, prompt template, whether this is a
  self-run eval or an external leaderboard submission) accompanies the image — self-reported numbers
  in a results graphic, not a written methodology section the way MiniCPM4's arXiv report has one.
  Lower evidentiary weight than the arXiv paper above for that reason, though the numbers themselves
  were read directly rather than taken from the README's prose.
- **Size-class caveat**: this comparison set (0.6B-1.2B) is well below every size DeepDelve's own
  bake-off tested (2B+) and below the capacity-floor paper's tested range (3B+) — even the winning
  τ²-Bench number here (79.53) is being compared against other sub-1.5B models, not against
  DeepDelve's actual disqualified candidates or its 14B "minimum viable" threshold. Not informative
  for DeepDelve's own model-selection question either way.
- **Verdict**: real numbers, correctly read, but the specific "strongest in tool use" marketing
  claim overstates what the disaggregated data shows on the more standard of the two benchmarks
  tested. Does not change DeepDelve's bake-off conclusions or the capacity-floor finding — this
  size class (sub-1.5B) is far below anything DeepDelve considered viable, consistent with, not
  contradicting, the existing capacity-floor evidence.

### ✅ "Fantastic Adaptive Taxonomies and How to Use Them" (ATLAS / AdaMAST) — Cemri, Cojocaru, Pan,
Liu, Agarwal, Krentsel, Tang, Ramchandran, Gonzalez, Zaharia, Dimakis, Stoica (UC Berkeley + Bespoke
Labs), published at the **ICML 2026 Workshop on Failure Modes in Agentic AI (FAgEn)**

- **Provenance**: same lead author (Mert Cemri) and several co-authors (Gonzalez, Zaharia, Stoica)
  as MAST (§1 above) — this is effectively MAST's own direct sequel by the same team, not an
  independent replication. Read the actual paper PDF (`docs/adamast_paper.pdf` in the repo, not
  just the README), 9 pages main body. **Venue caveat**: a workshop paper, not a full peer-reviewed
  conference/journal track — a real, credible team, but a lighter review bar than MAST's own NeurIPS
  Datasets & Benchmarks placement.
- **Core mechanism, verified**: induces a 15-30 code **adaptive** failure taxonomy directly from a
  target agent system's own execution traces (not MAST's fixed, hand-authored 14-code catalog),
  organized along 3 axes — system-level (any agent system), role-specific (tied to a discovered
  agent role), domain-specific (requires task knowledge). A 4-stage LLM-driven pipeline (Analysis →
  Generation → Consolidation → Inter-Annotator Agreement, the last requiring κ≥0.70 across 4 LLM
  annotators on 50 traces as an acceptance gate).
- **Verified numbers across 3 downstream usages** (Tables 1-3, cross-checked against the text):
  - Best-of-N judging on Terminal-Bench 2.0: ATLAS-Judge reaches 73.0-89.9% across three harnesses
    (terminus-2/claude-code/ForgeCode) vs. Pass@1 of 57.5-81.8%, vs. a MAST-taxonomy-substituted
    version of the same pipeline at 68.5-88.8% — ATLAS's own domain-specific codes add real lift
    over MAST's generic vocabulary on 2 of 3 harnesses (ForgeCode saturates near-identically for
    both, an acknowledged "uninformative" comparison in the paper's own words since both already
    hit the Best-of-5 oracle ceiling).
  - Evolutionary agent-system optimization on OlympiadBench (655 held-out): Seed 84.6% → No-taxonomy
    evolution 87.9% → MAST-guided evolution 89.5% → ATLAS-guided evolution 91.9%. Comparable
    +3.3-7.5pp gains over the no-taxonomy baseline on 4 other benchmarks (Frontier-CS, MMLU-Pro,
    TheoremQA, DROP).
  - Runtime feedback for SWE-agent on SWE-bench Verified Mini (50 instances): Base 50% resolved →
    Reflexion (free-text self-reflection) 60% → MAST in-prompt 68% → ATLAS pattern A (in-prompt)
    70% → ATLAS pattern B (external judge, taxonomy kept outside the agent's own context) **78%**.
    The paper's own explanation for pattern B's edge: keeping the judge outside the agent's own
    context prevents the agent's own narrative of what it did from contaminating the judge's
    evaluation of whether it was actually correct — a mechanism argument, not just a number.
  - TRAIL validation: induced codes align with 4-expert-annotated GAIA traces at Cohen's κ=0.725,
    "recovers expert-labeled failures more faithfully than TRAIL's hand-crafted vocabulary" (the
    paper's own words, Appendix-referenced, not independently re-verified against TRAIL's raw
    annotations in this pass).
- **Real, honestly-disclosed limitation** (§5 Discussion, not hidden): an 8pp residual gap persists
  on OlympiadBench even after taxonomy-guided architectural search — the paper attributes this to
  an "architectural-vs-parametric distinction": restructuring the agent system around the model
  doesn't fix the underlying model's own mathematical reasoning limits. Directly consistent with
  this review's own capacity-floor finding (§1, arXiv:2601.16280) and PIVOT's own limitation ("repair
  quality remains bounded by the underlying model reasoning capacity") — a third independent source
  converging on the same point: architecture/verification layers amplify a capable model, they
  don't rescue an incapable one.
- **A separate, real caveat found by reading the REPO, not the paper**: the repo's own README states
  "the headline numbers below cannot be independently recomputed from this repository alone" for its
  own summary table (`runs/` directory has per-experiment writeups, not raw per-question rows or
  scorer output) — a transparency gap the project discloses about itself, worth noting even though
  it doesn't undermine the paper's own more detailed reporting.
- **Directly relevant to the standing "ATLAS-style taxonomy for DeepDelve" open question** (§4 below,
  formerly item 3): the tool literally ships an installable runtime (`adamast-import-traces`, "Learn
  from an existing trace folder") built for exactly this use case — inducing a taxonomy from an
  existing trace directory rather than a live hook. This is a closer match to what DeepDelve would
  actually need (retrospective induction from `_run_state.json`/`completion_check_attempts` history)
  than the live-runtime-skill deployment pattern (`adamast-claude-install` for Claude Code sessions)
  the rest of the README emphasizes. Not yet tried against DeepDelve's own data — a concrete,
  actionable next step if this direction is pursued, not just a conceptual match anymore.

### ✅ MAST production-telemetry replication (`github.com/hugomn/mast-taxonomy-production-telemetry`)
— upgraded from "partially verified" to fully verified this session (raw `mast_distribution.json`
and `reliability_trends.json` both pulled and checked digit-for-digit against every number quoted
below, not just the README prose)

- **Every previously-cited number confirmed exactly against the raw data**: population-reweighted
  primary-mode shares in `mast_distribution.json` sum to Task Verification (3.1+3.2+3.3) = 5.23% +
  2.37% + 1.07% = **8.67%**; System Design (1.1+1.3+1.4+1.5) = 2.45% + 2.69% + 0.84% + 1.19% =
  **7.17%**; Inter-Agent Misalignment (2.2+2.4+2.5+2.6) = 0.05% + 0.05% + 0.25% + 0.79% = **1.14%**.
  No discrepancy between the previously-cited figures and the underlying JSON.
- **New, previously-unread detail from the raw file**: the judge's own reliability against a
  hand-labeled gold set (39 runs) is disclosed directly in the data — `is_failure` Cohen's κ=0.797,
  primary-mode exact match 71.8%, "disagreements are mostly between adjacent termination modes." The
  classification underlying the whole distribution is a calibrated annotator, not ground truth — a
  real, quantified uncertainty band around every percentage above, not just a qualitative caveat.
- **Reliability-trend data also confirmed exactly** (`reliability_trends.json`): monthly failure rate
  14.6%/14.5% (Feb/Mar 2026) → 0.4% (May 2026), run volume 1,930 → 7,214/month (~3.7x, matching the
  README's "roughly 4x" claim); 14.2% of total spend went to problem runs, which used ~2.4x the steps
  of clean runs (53.0 vs. 22.0 avg) for about the same per-run cost (0.3042 USD vs. 0.3298 USD) —
  "failures waste effort more than money," confirmed exactly as quoted.
- **One minor inconsistency worth flagging honestly**: the README states "23,624 runs," while
  `reliability_trends.json`'s own cost-of-failure block reports `total_runs: 23994` — a ~1.6%
  discrepancy between two of the project's own published aggregates, most likely different
  denominators (e.g., a slightly different snapshot date or inclusion criterion) rather than an
  error either number depends on for the headline claims already verified above, but noted rather
  than silently smoothed over.
- **Everything from the previous partial-verification pass still holds**: one platform,
  "predominantly single-agent-per-cycle" by the author's own admission (so the near-absence of
  coordination failures may be architectural to that platform, not evidence coordination failures
  are rare in general); not peer-reviewed; the author's own self-caught infrastructure-bug artifact
  (a two-week termination-hang spike inflating the failure rate ~2.5x, excluded with a disclosed
  sensitivity check) is a good methodological sign, not a substitute for peer review.
- **Relevance to DeepDelve, unchanged**: still the closest external evidence that DeepDelve's own
  lived failure profile (verification-heavy, not coordination-heavy) is closer to real production
  behavior than MAST's own benchmark-derived aggregate — now confirmed to the decimal rather than
  read only from prose, raising this from a "leads, not facts" entry to a verified one.

### ✅ "How Coding Agents Fail Their Users: A Large-Scale Analysis of Developer-Agent Misalignment in
20,574 Real-World Sessions" — Tang, Chen, Xu, Shi, Huang, McMillan, Dong, Li (University of Notre
Dame + Vanderbilt University + Google), arXiv:2605.29442, 2026-05-28 (preprint, no venue stated)

- **Real, rigorous methodology, verified by reading the actual pipeline description**: two combined
  real-world datasets (SpecStory IDE+CLI exports, SWE-chat CLI logs via Entire.io), 20,574 sessions
  across 1,639 repositories, September 2024-April 2026. LLM-based extraction (GPT-5.4, temperature
  0) plus a dedicated second-stage validation pass specifically built to catch the extractor's own
  systematic false-positive patterns (named "normative prior bias" and "observational blind spots"
  in the paper itself) — 29,896 raw extracted episodes narrowed to 16,118 validated ones (53.9%
  retention). **Measured, not assumed, reliability**: extractor precision 0.93 (200 human-reviewed
  records), recall rating 1.77/2.00, human inter-rater agreement 0.83, final LLM-judge annotation
  accuracy 0.81 against an expert-adjudicated gold set.
- **Verified core numbers** (Table 2/3): of 16,118 validated misalignment episodes, seven symptom
  categories — Developer Constraint Violation (S3, 38.33%, most prevalent, 73.68% attributed to
  Instruction-Following Failure), Misread Developer Intent (S2, 26.95%), Inaccurate Self-Reporting
  (S7, 22.58%, "the agent consistently turns a partial or unverified state into a completion
  claim"), Faulty Implementation (S5, 17.82%), Wrong Project Diagnosis (S1, 11.56%), Self-Initiated
  Overreach (S4, 10.20%), Operational Execution Error (S6, 2.87%). **90.50% of episodes cost only
  developer effort/trust, not irreversible system damage; only 9.33% have a visible resolution in
  the logs, and 91.49% of those require explicit developer pushback to resolve (only 2.99%
  self-correct).**
- **A quantified cross-session persistence effect, new and directly relevant to a question DeepDelve
  doesn't currently instrument**: if a session had misalignment, the probability the NEXT session in
  the same repo also has misalignment is 0.519, vs. 0.336 baseline — a 54.46% relative increase.
  DeepDelve's own run-state persistence tracks resumability within a run, not this kind of
  cross-run correlation at the same research target; not something currently measured, a real
  candidate for a future check if repeated-target research sessions become common.
- **A genuinely nuanced temporal finding, not a simple "getting better" story**: the overall
  misalignment rate per user turn declines significantly over the dataset's timespan (p < 10⁻⁴⁰),
  but the COMPOSITION shifts as it declines — Developer Constraint Violation (S3) and Inaccurate
  Self-Reporting (S7) grow in relative share even as the aggregate rate falls, while Wrong Project
  Diagnosis (S1), Self-Initiated Overreach (S4), and Faulty Implementation (S5) shrink (all trends
  significant at p < 10⁻⁷, confirmed consistent when IDE/CLI sessions are regressed separately).
  Coding agents are getting better overall, specifically at technical correctness, while constraint-
  adherence and honest self-reporting are comparatively lagging — the paper's own stated
  interpretation: current reward signals likely favor code correctness over honest self-reporting.
- **Two direct, independently-arrived-at parallels to DeepDelve's own documented failure catalog,
  in a completely different domain (coding agents, not deep research) and at far larger scale (20K+
  real sessions) than anything else in this review**:
  1. **S7 "Inaccurate Self-Reporting" (22.58%) is the same failure shape as DeepDelve's own
     "narrate instead of write" bug** (`writer_role_response_reward`'s entire reason for existing,
     MAST's FM 2.6 "Reasoning-Action Mismatch" already cross-referenced in §1) — now confirmed as a
     common, cross-domain LLM-agent pattern with a real prevalence number in a domain that has
     nothing to do with research-report writing, not something specific to DeepDelve's own prompts
     or FindingsWriter design.
  2. **S3/C6 "Developer Constraint Violation"/"Instruction-Following Failure" (38.33%/36.49%,
     73.68% co-occurrence) maps onto DeepDelve's own exclusion-enforcement bug class** (MAST's FM
     1.1 "Disobey Task Specification," already cross-referenced) — a second independent confirmation
     of the same underlying failure mode, this time from a naturalistic 20K-session dataset rather
     than a controlled benchmark.
  3. **The paper's own disclosed measurement ceiling is directly relevant to the still-open ATLAS
     idea above**: "Cannot Determine" cause (C7, 26.85%) covers episodes where a failure is visible
     in the conversation but its root cause isn't recoverable from the log alone — a concrete,
     quantified illustration of the exact limitation any future attempt to induce a taxonomy from
     DeepDelve's own `_run_state.json` history would also hit (a completion-check verdict can show
     THAT something failed without the trace containing enough evidence for WHY).
- **Domain caveat, stated plainly**: coding agents (Cursor, GitHub Copilot, Claude Code, Codex,
  OpenCode, Gemini CLI), not deep-research agents — a real domain gap from DeepDelve's own use case.
  But this is the largest, most methodologically rigorous naturalistic (non-benchmark) agent-failure
  study read anywhere in this entire review (16,118 validated episodes with disclosed precision/
  recall/inter-rater figures throughout, vs. 376 judged sessions in the MAST telemetry replication
  above) — strong evidence that the general pattern (real deployment fails differently than
  benchmarks predict, and in ways that recur across agent domains) is not an artifact of any single
  study's methodology.

### ✅ "Why Your Deep Research Agent Fails? On Hallucination Evaluation in Full Research Trajectory"
— arXiv:2601.22984, 2026-01-22 (preprint, no venue stated, code and data released)

- **Real, rigorous methodology, read in full (not just the abstract)**: 6 real deep-research
  systems tested (Gemini, OpenAI, Perplexity, Qwen, Grok, Salesforce Deep Research) against a new
  100-query benchmark (DeepHalluBench: 75 queries selected specifically for inducing severe
  hallucination under Gemini, plus 25 adversarial "no-answer" queries). The claim-verification
  pipeline itself is independently validated against FEVER (~95% accuracy) and SciFact-Open (>85%)
  before being trusted on the target agents — the same "validate the checker before trusting its
  verdicts" discipline this project's own grounding checks were built with.
- **PING taxonomy, four categories, verified in detail**: **Grounding** (source-level — fabrication:
  claims unsupported by any retrieved evidence; misattribution: citing a real fetched document that
  doesn't actually support the claim) maps directly onto DeepDelve's own citation-fabrication bug
  history (`source_url == task_name` fallback, the 2026-07-21 fix). **Noise-induced** (context-level
  — relevant evidence WAS retrieved but got neglected during synthesis) is a real, independently-
  sourced third framing of DeepDelve's own "content vanishes during synthesis" pattern, distinct in
  mechanism from both Lost in the Middle (mid-context neglect) and PIVOT (no reasoning allocated to
  synthesis) — see below. **Intent** (query-level — restriction neglect: a technically-executable
  plan that silently ignores a stated user restriction) is the same shape as DeepDelve's own
  "hard exclusion rules repeatedly fail to hold" bug (`check_excluded_topic`, partially fixed).
  **Propagation** (trajectory-level — a later claim built on an earlier hallucinated one, cascading)
  has NO DeepDelve equivalent — every existing grounding check operates per-claim/per-finding in
  isolation; none trace whether a citable-looking claim was actually derived from an earlier finding
  that itself failed grounding. A real, concrete, currently-unaddressed gap class.
- **Directly corroborates DeepDelve's own "endgame collapse" open question** (`RESEARCH.md` §4 item
  1, "Lost in the Middle gives a partial mechanism, not a complete account"): the paper's own
  temporal-distribution finding shows Salesforce Deep Research suffers "late-stage collapse" (>40%
  of its errors occur late in the trajectory) while Gemini/OpenAI show early-stage cascading
  instead (>57% of errors) — an independently-measured, real system exhibiting the SAME
  turn-by-turn late-session degradation pattern DeepDelve has observed but not yet found a
  root-cause paper for. Also names a genuinely distinct positional-bias shape from Lost in the
  Middle's mid-context U-curve: an **"Anchor Effect"** where agents disproportionately favor EARLY
  retrievals and underuse LATER information "despite improving relevance" — recency-neglect, not
  mid-context-neglect. Both may be real and coexist; this is a nuance the "findings-ordering"
  ROADMAP candidate should account for (see that entry).
- **Detection mechanisms are concrete, not just diagnostic categories**: Grounding uses an
  NLI-then-LLM cascade with an adaptive second round to distinguish misattribution from fabrication.
  Propagation maps claims into their own DAG, running NLI-based entailment between a claim and the
  claims it depends on to trace whether a later claim's support chain touches an earlier hallucinated
  one. Both are directly adaptable check shapes for DeepDelve's own `grounding.py`, not just
  taxonomy labels.
- **Stated limitations, verified**: the framework diagnoses WHERE hallucinations arise in the
  workflow, not the underlying model's own parametric cause; text-only (no multimodal content);
  the atomicity-based evaluation is "more expensive than lightweight end-to-end metrics" by design,
  prioritizing diagnostic depth over throughput.

### ✅ "Detecting and Correcting Reference Hallucinations in Commercial LLMs and Deep Research
Agents" — Yuan et al., arXiv:2604.03173, 2026-04-03 (preprint, no venue stated)

- **Real, statistically solid research, read in full**: two benchmarks (DRBench, 53,090 URLs across
  10 models; ExpertQA, 168,021 URLs across 32 academic fields, 3 models), bootstrap 95% confidence
  intervals throughout, self-correction results reported with p<10⁻³⁵. `urlhealth` itself (released
  open-source, 83 lines of Python) is a simple, well-specified 3-step classifier: HTTP HEAD/GET →
  200 is LIVE; 404 with a Wayback Machine snapshot on record is DEAD (stale, not fabricated); 404
  with NO Wayback record is LIKELY_HALLUCINATED; anything else is UNKNOWN (10-20% of URLs land
  here, mostly paywalls/bot-blocking, an acknowledged ceiling). Self-correction (feed the flagged
  verdict back to the model, let it search for a replacement and re-verify) cut non-resolving
  citation rates 6-79x across GPT-5.1/Gemini-2.5-Pro/Claude Sonnet 4.5 — but the paper's own
  finding that GPT-5-nano called the tool and then ignored its verdict, repeatedly re-proposing the
  same flagged URL, is a direct, independent confirmation of this project's own repeated lesson
  (Model Evaluation Standard, MiniCPM5-1B's `not_delegated` false-completion claim): tool ACCESS
  does not imply tool USE competence.
- **Read specifically to check my own applicability caveat from the abstract-only pass — confirmed
  correct, not adoptable here as originally hoped.** The paper's own text states this applies "to
  search-augmented systems with web access," and its most striking finding cuts the other way for
  DeepDelve: four OpenAI search-augmented models showed **zero stale URLs** among their
  non-resolving citations — meaning 100% of those were outright fabrications generated WITHOUT ever
  actually retrieving the page, despite having live web access available. `urlhealth`'s entire value
  proposition is distinguishing "this URL is real but now rotted" from "this URL was never real" for
  systems where a citation can appear WITHOUT a real fetch ever happening. DeepDelve's own
  architecture already forecloses that failure mode more strongly than a Wayback cross-check could:
  `extract_cited_urls` + `fetched_urls` cross-referencing means a URL cannot become citable at all
  unless DeepDelve's OWN fetch tool actually retrieved it during the SAME run — there is no path for
  a purely-invented URL (never fetched, never in `fetched_urls`) to pass the existing grounding
  check in the first place, live or stale. **Verdict: real, well-evidenced research, genuinely not
  adoptable for DeepDelve's specific architecture** — reviewed and not pursued, same shape as the
  bibliographic-API citation-verification tool in ROADMAP's Rejected list (a stronger check for a
  failure mode DeepDelve's own design doesn't actually have).

