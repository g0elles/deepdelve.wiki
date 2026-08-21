# Literature Review: Leads, Corrections & Open Questions

Part 2 of the [Literature Review](Literature-Review), terminology chained leads not yet verified,
downgraded or corrected citations, rejected reads, open questions, and what's already merged into
the main repo's docs.

## Leads found via terminology chaining, not yet primary source verified

Treat these as leads, not facts. As of 2026-07-22 this section is empty, the three leads found here
earlier (the PING taxonomy, the urlhealth/CiteAudit paper, VMAO) were all read in primary or full
text form the same day and moved into the Verified Papers or the downgraded sections. This section
is kept as a placeholder for the next lead this review turns up via citation chaining, rather than
deleted outright, since that's its actual purpose.

## Downgraded or corrected from the first pass, do not cite without re verifying

**"Coordination as an Architectural Layer for LLM Based Multi Agent Systems"** (Nechepurenko and
Shuvalov, Devnull FZCO, Dubai, arXiv:2605.03310). This was originally presented as solid evidence
that coordination failures are architectural, not capability limited. Read in full, it's explicitly
a position paper that states its own study is "a methodology-validating first instantiation... not
a general claim about cross-model or cross-domain architectural laws." The actual pilot, 100
Polymarket questions, a single LLM with web search disabled, had 3 of 5 pre specified predictions
confirmed and 2 failed, and results explicitly didn't survive Bonferroni correction at their own
stated bar. It's a non academic source, a private company, not an institution, a preprint, not
peer reviewed. The conceptual framing itself, coordination as a layer separate from information and
agent layers, is still a reasonable vocabulary matching how DeepDelve is already structured, but it
was never evidence, and shouldn't have been presented as such.

**"Verified Multi Agent Orchestration" (VMAO)** (arXiv:2603.11445, a 2026-03 preprint with no venue
stated). This was originally presented from the abstract alone as potentially the most
architecturally relevant of a batch of new leads, for its DAG of sub questions with explicit
inter task dependencies, something DeepDelve's own `delegate_tasks` doesn't model. Read in full,
the evidence base is much thinner than the abstract's headline numbers suggested. The evaluation is
25 expert curated queries, one model family only for both execution and the LLM judge, which the
paper's own text flags as a same family bias risk, no confidence intervals or significance testing,
and code that "will be released upon publication," not currently available to inspect. Most
importantly, the paper's own text undercuts the DAG dependency mechanism as the actual source of
its claimed gains: "the majority of replanning actions are retries of incomplete sub-questions
rather than introduction of entirely new ones, indicating that agent execution variance... is a
larger contributor to gaps than poor initial decomposition," meaning much of the improvement may
come from a verify and retry loop, a mechanism DeepDelve's own completion check system already has,
not specifically from the DAG dependency structure that made this lead interesting in the first
place. It also costs 8.5 times the tokens of a single agent. This got downgraded from "candidate
architectural direction" to "a named idea worth remembering, not evidence to act on." The
dependency graph concept itself may still be worth a from scratch DeepDelve specific evaluation
someday, but this paper doesn't supply the evidence to justify building it now.

### "Do Agents Need to Plan Step by Step? Rethinking Planning Horizon in Data Centric Tool Calling"

Otani, Bhutani, Kim, Zhang, Hruschka (Megagon Labs), ACM CAIS '26, peer reviewed.

The core finding, verified from the paper's own Table 2: comparing single step horizon planning
(plan one tool call, observe, replan, which matches DeepDelve's own Planner's adaptive loop)
against full horizon planning (plan the whole tool call sequence upfront, replan only on execution
failure), single step shows no accuracy advantage over full horizon, and full horizon sometimes
wins by a lot, while using 2 to 3 times fewer tokens. A concrete, directly relevant finding from
Table 5: single step gets stuck in repetitive identical tool call loops far more than full horizon,
30 to 45 percent of instances on some datasets versus 1.9 to 5.9 percent. The hypothesized
mechanism: full horizon's lazy replanning regenerates the entire remaining plan on trigger, tending
to revise strategy, while single step re decides one action at a time after failure and more often
just repeats the same failed local action.

This is the theoretical and empirical shape of the exact failure that motivated DeepDelve's own
consecutive same problem escalation threshold: `missing_artifact` repeated verbatim, `thin_coverage`
burning a full retry budget, are documented DeepDelve instances of exactly this single step style
repetitive loop pattern. It suggests a sharper fix than the existing three strikes cutoff, forcing a
whole plan regeneration on repetition detection, closer to full horizon's lazy replan, rather than
just a narrower nudge, not yet implemented, not scoped, a candidate, not a decision. One important
domain caveat, stated by the paper itself: it was evaluated on well defined data centric QA with
closed tool sets, not open ended web research, and it explicitly states single step planning may
remain advantageous for exploratory or highly dynamic tool calling tasks, which is arguably
DeepDelve's actual domain. This does not straightforwardly say "switch DeepDelve to full horizon
planning," the repetitive loop mechanism is worth taking seriously regardless of domain, but the
headline accuracy parity result shouldn't be assumed to transfer.

### "Lost in the Middle: How Language Models Use Long Contexts"

Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang (Stanford, UC Berkeley, Samaya AI),
arXiv:2307.03172, TACL 2024. This is a foundational, highly credible source, well established
literature, not a 2026 preprint of unknown standing. The verified core finding: a U shaped
performance curve, models use information well when it's at the very beginning or end of the input
context, and perform significantly worse when relevant information sits in the middle, confirmed
across multiple models and replicated widely since, holding even for models explicitly built for
long contexts and even for base, non instruction tuned models. A second verified finding, directly
relevant to DeepDelve's design philosophy: model performance saturates long before retriever recall
saturates, using far more retrieved documents only marginally improved accuracy. More context past
a point doesn't help, and can effectively be wasted budget.

This is a credible mechanism for part of why long running DeepDelve sessions might lose track of
real, correctly grounded findings during final synthesis, the "content silently vanishes during
synthesis" pattern this project has hit repeatedly. It suggests a second, distinct cause that
budget guarding alone doesn't fix: even within budget, information sitting in the middle of a long
assembled context is inherently harder for the model to use than one at the start or end,
independent of whether it was truncated. Not yet tested against DeepDelve's own findings ordering
at the time this was written, a real, concrete thing to check if the content loss pattern recurs.

### "PIVOT: Bridging Planning and Execution in LLM Agents via Trajectory Refinement"

Zhang, Popa, Xu, Song, Dimitriadis (Amazon), arXiv:2605.11225, a preprint, not confirmed peer
reviewed. It introduces PIVOT (Plan, Inspect, eVOlve, Trajectories), a self supervised framework
treating an agent's whole trajectory as an optimizable object, in four stages: plan candidate
trajectories, inspect execution and compute a structured "textual gradient" localizing the earliest
causally responsible failure point, evolve by rewriting the unsupported suffix from that point
forward while preserving the validated prefix, and verify with a final global constraint check.
Verified numbers: on two benchmarks, human in the loop feedback gives up to roughly 94 percent
relative improvement in constraint satisfaction, and the fully autonomous variant retains
substantial gains, at 3 to 5 times better token efficiency than competing refinement methods.

Conceptually this is more sophisticated than DeepDelve's rule based completion check verdicts,
PIVOT's inspect module does structured backward error attribution rather than a fixed set of hand
written check functions. Interesting as a longer term architectural direction, not something to
adapt now, since it would require building a "textual gradient" mechanism DeepDelve doesn't have.
It also directly cites and builds on FLARE and MAST, the same literature cluster this review has
already been chaining through, a good cross check that the citation chaining approach is finding a
real, coherent research community rather than scattered unrelated work.

Read in full, this turned up a genuinely new, important finding, a third distinct mechanism for
why real content might get lost during DeepDelve's final synthesis, on top of the two already
noted. Section 4.3, "Thinking is in the right place," tested whether simply giving models a bigger
extended thinking budget fixes long horizon synthesis failures. It doesn't, no consistent gain on
either benchmark. Trajectory inspection showed why: all of the thinking blocks fire on the model's
first turn, spent on task decomposition and tool selection, while the vast majority of
final answer generation steps produce zero thinking tokens, the model used only a couple hundred
thinking tokens on average, well under even the smaller budget floor, regardless of how high the
ceiling was raised. The model doesn't naturally allocate reasoning budget to synthesis or
verification no matter how much budget is available, it front loads reasoning onto planning and
leaves the hard part, synthesizing many tool outputs into one coherent answer under constraints,
essentially unreasoned. PIVOT's fix is structural: force reasoning at specific points, after tool
returns, before the final answer, rather than hoping the model self allocates there.

This is directly relevant to DeepDelve's own repeated "real content silently vanishes during final
synthesis" pattern, independently observed multiple times in this project. It gives a candidate
third root cause distinct from truncation and positional attention: even with all the real findings
correctly delivered to Builder or FindingsWriter, within budget, in a favorable position, the model
may simply not allocate enough of its own reasoning to actually synthesize them correctly, a model
behavior tendency, not a data delivery problem. Not yet tested against DeepDelve's own runs at the
time, a real, concrete, testable hypothesis, not a confirmed cause.

The ablation results, from the paper's Table 2, are also worth noting: disabling the final verify
step causes the largest degradation, more than disabling plan, evolve, or inspect, the single most
valuable component is checking the final output against constraints, not better upfront planning,
directly consistent with DeepDelve's own heavy investment in grounding and verification checks over
planning quality improvements. The paper's own stated limitations are worth quoting directly too:
"context degradation can cause early instructions to lose salience as intermediate reasoning and
tool outputs accumulate" even with PIVOT's own re evaluation and final verification, an independent,
different methodology confirmation that context position effects are a real, currently unsolved
constraint that none of these refinement techniques fully escapes. Also: "monotonic acceptance
criterion cannot guarantee recovery from severely flawed initial trajectories" and "repair quality
remains bounded by the underlying model reasoning capacity," consistent with the capacity floor
paper elsewhere in this review, sophisticated refinement amplifies a capable model, it doesn't
rescue an incapable one.

### "Demystifying Reinforcement Learning in Agentic Reasoning"

Yu, Yang, Zou, Yan, Wang (National University of Singapore, UIUC, Princeton), arXiv:2510.11701.
This is directly actionable for DeepDelve's own GRPO training recipe, with three concrete findings,
each with a clear application. On data: replacing stitched synthetic trajectories with real end to
end tool use trajectories yields a far stronger SFT initialization, and high diversity, model aware
datasets sustain exploration and markedly improve RL performance, directly validating DeepDelve's
own existing preference for real extracted session data over pure synthetic prompts, and flagging
the synthetic prompt generation fallback used for one reward dimension specifically as a real, named
limitation worth reconsidering if more real examples become available. On algorithm: conservative
clipping and strong KL divergence penalties over constrain exploration during GRPO training, and
sustaining higher policy entropy, especially for weaker or smaller models, improves training
efficiency, a concrete, testable hyperparameter lead for the training script's next run. On
reasoning mode: a deliberative strategy with fewer tool calls outperforms frequent tool calls or
verbose self reasoning, confirming and properly sourcing a distinction found via search earlier in
this review.

One correction after reading the actual results table: the "4B beats 32B" headline isn't a clean
sweep, and it got overstated initially. In the agentic reasoning, tool augmented setting, a 4B
model against a named 14B baseline came out mixed, one clear win, two losses, one uncontested
comparison. The actual "beats 32B" comparison in the paper's own framing is against a different
model's numbers in a separate, self contained reasoning table with no tools, not the agentic table,
so comparing the 4B model's tool augmented score against a 32B model's no tool score isn't a like
for like comparison, and that framing shouldn't have been repeated without the caveat. The paper's
own limitations section states plainly that its experiments are conducted on small sized models,
4B and 7B, and leaves a more comprehensive study of RL with larger sized models as future work, so
it doesn't claim its recipe is proven to generalize beyond the class it tested, which happens to be
exactly DeepDelve's own target class, good, but it means there's no evidence here about whether the
same recipe would help at a larger base. What still holds precisely: the three actionable findings
about training methodology are the real, useful content, and remain valid regardless of the table
nuance, the size comparison headline was eye catching but is the weakest part of the paper's own
evidence, not something to lean on. Provenance is solid though, a real multi university team with
code and the model itself publicly released, a stronger credibility signal than a single author or
single company preprint.

## Read and rejected, do not cite

**"Silent Failure in LLM Agent Systems: The Entropy Principle and the Inevitable Disorder of
Autonomous Agents"** (Dexing Liu, Shanghai Qijing Digital Technology Co., Ltd., arXiv:2606.08162).
Read in full, this doesn't hold up to scrutiny. It's a single author paper with no academic
affiliation and no co authors. The "derivation" from 22 "intrinsic properties" to a claimed
exponential entropy law is prose assertion dressed as mathematical proof, not an actual derivation,
borrowing thermodynamic vocabulary without thermodynamics' actual statistical mechanical machinery.
The empirical "validation" is circular too, fitting a parameter to their own data, then presenting
the resulting curve's implication as consistent with their own prior observation, which is curve
fitting to a known answer, not a falsifiable prediction tested against new data. It cites an
unusually large number of obscure, same year, hard to verify sources to build an impression of
literature consensus that isn't clearly real, the same overclaiming from thin sources failure this
review corrected in itself earlier, now appearing inside a source it was reading. The paper's real
payload appears to be promoting a proprietary product with the Entropy Principle as marketing
justification. It's salvageable only as loose descriptive vocabulary, silent, gradual degradation
with no explicit error signal, cross session drift, sub threshold errors compounding past a
detection threshold, these loosely match DeepDelve's own "endgame collapse" pattern, but don't cite
this paper as validating theory for that pattern. If DeepDelve's endgame collapse phenomenon needs
a real theoretical account, this isn't it.

## Open questions

Several items that used to sit here as open have since been resolved. One worth recording in
detail: the endgame collapse question, which Lost in the Middle only partially answered, finally
got a real, mechanism level answer on 2026-08-17, the exact targeted search this item had called
for since 2026-07-19, caught during a self audit of "what literature did we say we'd chase down and
never did," prompted by the user asking to check for missed planned literature. The paper found and
read in full: *LoopGuard: Breaking Self Reinforcing Attention Loops via Dynamic KV Cache
Intervention* (Xu, Wu, Shi, Cui, Liu, Li, Ma, Liu, Zhu, Xu, several Chinese universities and
Alibaba Group, arXiv:2604.10044). No confirmed peer reviewed venue was found for this one either,
an unreviewed preprint, same caveat tier as other arXiv only sources in this review.

This gives a real, mechanism level answer to the exact phenomenon the open item named: long context
decoding can collapse into persistent repetition loops via a two stage trajectory, output diversity
stays high early, then drops sharply at a collapse point and stays persistently low, driven by a
subset of attention heads locking onto a narrow suffix of the generation history, which KV cache
reuse then stabilizes and self reinforces. This is a genuinely different, complementary mechanism
to Lost in the Middle's positional attention account: Lost in the Middle explains why middle
content is underused at any single point, LoopGuard explains why a session gets worse over time as
it runs long, matching the specific "progressively more repetitive as a retry loop lengthens"
pattern this item was opened to explain. A directly relevant scale effect, verified from the
paper's own section 3.2: larger models survive longer while smaller models fail earlier and more
frequently, the collapse is more pronounced in smaller LLMs, making loops easier to trigger and
harder to escape, tested directly on model families and parameter ranges overlapping several of
DeepDelve's own disqualified bake off candidates. This gives a candidate mechanism level explanation
for why those specific small models looped or repeated during real DeepDelve runs, not just an
empirical observation that they did.

There's a real, honest limitation that caps how far this generalizes to DeepDelve specifically
though, from the paper's own limitations section: LoopGuard's detection targets lexical repetition,
the same tail span recurring near verbatim, and it explicitly doesn't claim to catch "semantically
repetitive but lexically varied" degeneration. DeepDelve's own most damaging repetition pattern,
task name churn where the same underlying angle gets renamed slightly differently each retry, is
exactly that semantically repetitive but lexically varied shape, not verbatim lexical looping. The
paper's own mechanism, attention collapse locking onto a narrow suffix, is a plausible root cause
for both shapes, but LoopGuard's specific detector and fix, KV cache pruning, wouldn't catch
DeepDelve's actual observed variant, and DeepDelve doesn't control inference server KV cache policy
anyway, that's Ollama's own layer, not application code. So this resolved the open literature
question, a real, verified mechanism now exists, without supplying an adoptable fix directly, a
separate tool failure streak guard fix addresses the semantic variant shape structurally, at the
application layer, independent of whatever the serving engine's attention or KV cache behavior
turns out to be underneath it.

A few smaller open items from earlier rounds also got resolved along the way. Whether an ATLAS
style domain specific failure taxonomy is worth building got a plausible, and now more concretely
actionable, answer than before: the project ships a way to learn from an existing trace folder, a
closer match to retrospective induction from DeepDelve's own run state history than the live
runtime hook deployment pattern the rest of the tool emphasizes, not yet tried against DeepDelve's
own data at the time, but a concrete next step if this direction is pursued. A separately flagged
coding agent misalignment study also got read in primary form, a real, large scale, methodologically
rigorous naturalistic study across over 16,000 validated episodes, finding two direct independent
parallels to DeepDelve's own failure catalog (inaccurate self reporting matching "narrate instead of
write," and developer constraint violation matching the exclusion enforcement bug class) plus a new
quantified cross session persistence effect not currently instrumented anywhere in DeepDelve's own
run state tracking.

Still genuinely open at the time of writing: verifying the AXPO mechanism against DeepDelve's actual
writer role reward prompt shapes before deciding whether to adapt it for the next combined GRPO
round, and checking whether DeepDelve's bake off logs show disqualified small models producing
shorter or absent reasoning traces before failed tool calls, testable against the "Demystifying RL"
paper's deliberative versus reactive finding using data DeepDelve already has, no new reading
required, just analysis of existing logs.

## What's merged into the main repo's docs

As of 2026-07-20, several conclusions from this review have already been merged into the main
repo's own working docs: the capacity floor number, both constraint tax findings and the routing
classifier proposal they motivate, the MAST taxonomy mapping onto DeepDelve's own failure catalog,
ATLAS/AdaMAST, the three way "architecture amplifies, doesn't rescue, capability" convergence
across the capacity floor paper, PIVOT, and ATLAS, the three candidate cause hypothesis for the
recurring "content vanishes during synthesis" pattern, the honest comparative survey conclusion,
and three concrete GRPO training methodology levers from "Demystifying RL." See the
[References](References) page and ROADMAP.md's own sections for where these live now. This review
stays the standalone working document for anything not yet load bearing enough to merge, the
corrected FLARE and reflection distinction and the AXPO reward shape mismatch caveat are still only
here, not yet needed elsewhere until the relevant training round actually happens. The open leads
sections stay here until resolved.
