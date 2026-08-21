# Literature Review: Architecture Synthesis

Part 3 of the [Literature Review](Literature-Review) — the routing-layer proposal, the
comparative survey against other deep research agent projects, RAG reconsideration, the
novelty assessment, and citation-fabrication solutions.

## 6. Synthesis: architectural proposal — a non-generative routing layer for `delegate_tasks`

**Status: IMPLEMENTED and live-verified, 2026-07-20 (same day).** Full implementation detail in
ROADMAP.md's "Completed" section. Everything below is the original research/planning writeup, kept for
the reasoning trail — the "Not yet done" section at the end is now stale (superseded by ROADMAP.md).
Real held-out results (0.82 accuracy, per-class precision 0.44-0.89) and a real extraction-script
bug found and fixed (an initial version silently missed 100% of DocumentAnalyzer/DataAnalyzer
examples by filtering to the Planner's own turn only) confirmed the prerequisite analysis below
held up under actual implementation, with one real correction: the "1,153 pairs" count from the ad
hoc pass is now reproduced by a committed script at 1,096 valid + 57 hallucinated — close enough
to be the same finding, not a discrepancy worth chasing further.

### The reasoning chain that led here

This emerged directly from the review, not as a standalone idea bolted on afterward:

1. §1's capacity-floor and constraint-tax papers, plus DeepDelve's own bake-off, converge on the
   same conclusion: small/mid LLMs fail disproportionately at **structured serialization**
   specifically (nested JSON, array-vs-string encoding), not at semantic understanding. The
   constraint-tax paper's fine-tuning ablation is the sharpest evidence: even a 6,000-sample SFT
   run could not fix it, because the failure happens at the token-decoding layer, downstream of
   anything fine-tuning touches.
2. This means "use a more specialized LLM" (ToolACE-8B, Hammer, xLAM — all already researched and
   rejected per ROADMAP's bake-off log) doesn't escape the problem. Every one of those is still a
   decoder-only autoregressive transformer — same generative architecture, different training data.
   Specialization changes *what* the model tends to generate, not *how* — it can't provide a
   structural guarantee, only a statistical improvement.
3. DeepDelve's own `delegate_tasks` decision decomposes into sub-problems with genuinely different
   shapes: semantic decomposition (needs language understanding — no way around an LLM),
   **routing** (`agent_id`, a classification problem over a *fixed, tiny* label set — 4 real
   specialist types), structured serialization (the JSON scaffold), and stopping criteria (already
   solved non-generatively — `RunState.coverage()` is a deterministic function, not a model
   judgment call, and has been since the `thin_coverage` check was built).
4. The proposal: pull routing (and by extension the JSON scaffold construction) out of the LLM's
   own free-generation entirely, into a small classifier whose output space **is** the schema —
   invalid output becomes structurally impossible, not just statistically discouraged. This is the
   same category of fix as everything else already shipped in this codebase (completion checks,
   escalation guards, deterministic coverage measurement) — applied one layer earlier, at the
   model-choice boundary instead of the post-hoc-check boundary.

### Prerequisite check — DONE, 2026-07-20

Real, existing DeepDelve data was checked directly (not assumed) before treating this as viable:

- **1,153 real `(instructions, agent_id)` pairs** extracted from 95 of 101 session logs
  (`~/.deepdelve/sessions/session_*.json`, `function_call` events where `name == "delegate_tasks"`),
  1,037 unique instruction strings.
- Class distribution across the 4 real specialist roles: `DocumentAnalyzer` 450, `WebSearcher` 436,
  `DataAnalyzer` 145, `AcademicSearcher` 65 — imbalanced but workable.
- **~56 pairs (4.9%) are the model inventing agent_ids that were never real** — `"searcher"`
  (lowercase, 47×), `"PeerReviewer"` (7×, a role the Planner isn't allowed to delegate to per
  `PLANNER_INSTRUCTIONS`' Delegation Routing), and one-off hallucinations (`"IndustrySearcher"`,
  `"BookSearcher"`, `"BusinessNewsSearcher"`). Concrete, real evidence of exactly the failure class
  a fixed-label classifier cannot reproduce by construction — it can only ever emit a class it was
  trained on.
- **Verdict: data prerequisite satisfied, no collection phase needed to start.**

Distillation (the alternative "non-generative" — well, non-fine-tuning-treadmill — option
considered alongside this, using `gpt-oss:20b`'s own successful trajectories) was checked too and
found NOT ready: of 83 logged runs across every model ever tried, only ~28 look like clean
(non-quarantined) completions by a rough heuristic, not filtered to `gpt-oss:20b` specifically —
thin for distillation, would need a dedicated data-collection pass first. Not pursued further for
now; the classifier idea's prerequisite is already met, so it's the one worth planning in detail.

### Algorithm choice — verified against the actual data volume, not assumed

Checked directly rather than defaulting to the first technique that surfaces in search (SetFit):

- **SetFit** (contrastive sentence-transformer fine-tuning + linear head) is specifically designed
  for **8-16 labeled examples per class** — its own documentation and the HuggingFace writeup
  confirm this is where its pair-expansion trick (28 positive + 64 negative pairs from just 8
  examples) earns its keep. DeepDelve's real data (65-450 per class) is well past that regime.
  Using SetFit here would be solving a data-scarcity problem DeepDelve doesn't have.
- **Recommended: frozen sentence-embedding model + linear classifier (logistic regression,
  `class_weight="balanced"` for the `AcademicSearcher` minority).** At ~1,100 examples across 4
  classes, this is squarely in the regime where frozen embeddings + a linear probe already perform
  comparably to full encoder fine-tuning, per the general text-classification literature checked
  this session — full fine-tuning adds real overfitting risk and a heavier maintenance surface for
  no accuracy benefit at this data volume.
- **Explicitly ruled out**: full end-to-end fine-tuning of a transformer encoder (DistilBERT-class)
  — unnecessary machinery for a 4-class problem at this data volume, and the literature is
  consistent that the two approaches converge well before ~1,000+ examples/class-count-4.
- **Fallback, only if evaluation shows a specific weak spot**: SetFit applied narrowly to the
  `AcademicSearcher` minority class specifically, if the simple linear approach underperforms there
  — not a first move, and not the whole-classifier answer.

### The sketch

1. **Data prep**: the 1,153 pairs, filtered to the 4 real classes (drop the ~56 hallucinated-label
   pairs — they're noise, not valid training signal), dedup near-identical instruction text, held-out
   test split.
2. **Model**: sentence-embedding model (frozen) → `LogisticRegression(class_weight="balanced")`.
3. **Integration point**: sits *before* `delegate_tasks`'s own validation in `orchestrator.py`. The
   Planner still writes free-text `instructions` (what it's good at); the classifier's prediction
   becomes the authoritative `agent_id`, either fully replacing the Planner-supplied value or
   hard-overriding it when the Planner's own value looks wrong/hallucinated.
4. **Validation**: held-out per-class precision/recall (not just aggregate accuracy, given the
   imbalance), plus a specific regression check against the real hallucinated-label cases already
   in hand (they should never route anywhere valid, or should route to whatever the classifier
   infers from the instructions text alone, ignoring the bad label entirely).
5. **Maintenance model — the actual answer to "reliability without a fine-tuning treadmill"**:
   retraining is CPU-only, seconds, cheap enough to re-run periodically as more real
   `delegate_tasks` data accumulates — a fundamentally different maintenance shape than the
   multi-hour GPU GRPO retrains the combined-fine-tuning path requires for every new objective.

### Not yet done

Not scoped into a ROADMAP entry, no implementation started, no architecture-level integration
design against `orchestrator.py`'s actual `delegate_tasks` validation chain (the placeholder/
cross-task-dependency/filename checks it already runs) has been done. Next step when this moves
from planning to execution: decide exactly how the classifier's prediction interacts with the
Planner's own `agent_id` value (silent override vs. rejection-with-nudge vs. advisory-only), and
pick a specific sentence-embedding model.

## 7. Comparative survey: DeepDelve vs. other real deep research agent projects (2026-07-20)

**Why this exists**: a prior session, the user deliberately tested whether an unverified "we're the
most complex/sophisticated" framing would be accepted uncritically. It was declined at the time for
lack of evidence. This section is the follow-up: actual primary-source reading (repo READMEs,
architecture docs, and the associated technical paper where one exists) of every project already
credited in README.md's References section, compared honestly against what DeepDelve's own code
currently does (`src/engine/orchestrator.py`, `src/engine/completion.py`, `src/utils/grounding.py`,
re-checked directly this session, not from memory, given how much changed this week).

**DeepDelve's own actual shape, stated plainly for the comparison below**: a typed multi-agent
system (Planner, WebSearcher, AcademicSearcher, DocumentAnalyzer, DataAnalyzer, Builder,
FindingsWriter, PeerReviewer) coordinated by a Python orchestrator, not a single fine-tuned model.
Verification is a large, deterministic, non-LLM-generative check pipeline (`COMPLETION_CHECKS`/
`GROUNDING_CHECKS` in `completion.py`) run after every dispatch — currently ten distinct grounding
checks (URL-boundary matching, content-level source/claim overlap, non-URL-citation detection,
regulation-ID matching, stub-fetch rejection, uncited-claims detection, NLI entailment, atomic-claim
segmentation, cross-source contradiction, topical-relevance cross-encoder) plus escalation guards,
quota ring-fencing, and (as of this week) an engine-driven iterative deepening round. It runs on
small/mid local models via Ollama (`gpt-oss:20b` default), explicitly because that's the constraint
being designed around, not despite.

### Alibaba-NLP/DeepResearch (Tongyi DeepResearch) — arXiv:2510.24701, "Tongyi DeepResearch Technical
Report", Tongyi Lab / Alibaba, 2025-10

- **Fundamentally different architecture class**: a single fine-tuned 30.5B-parameter MoE model
  (3.3B active per token, `Tongyi-DeepResearch-30B-A3B`) doing everything itself via ReAct
  (single-agent, tool-augmented reasoning loop) or an "IterResearch"-based Heavy mode (test-time
  scaling: parallel exploration + synthesis). **Not a multi-agent system in DeepDelve's sense at
  all** — there is no Planner delegating typed work to specialist sub-agents with independent
  context; one model does search, reasoning, and synthesis in one continuous trajectory.
  Capability comes from a large, purpose-built agentic-RL training pipeline (continual
  pre-training on agentic data + on-policy GRPO with token-level policy gradients), not from
  architectural task decomposition.
- **Scale**: 30.5B total parameters is well above every model DeepDelve's own bake-off tested or
  disqualified, and above the capacity-floor paper's (§1) "minimum viable" 14B threshold — Tongyi
  DeepResearch is solving small-model unreliability by not using a small model, a different lever
  than anything in DeepDelve's own design space (which specifically targets locally-runnable
  models on consumer hardware).
- **No published fabrication/grounding-verification layer comparable to DeepDelve's**: the README
  and linked paper describe benchmark performance (Humanity's Last Exam, BrowseComp, WebWalkerQA,
  FRAMES, SimpleQA) but no dedicated post-hoc citation/claim verification mechanism — verification,
  to the extent it exists, is implicit in the RL reward signal during training, not a runtime check
  layer a deployed instance runs on its own output. This is a real, structural difference from
  DeepDelve's `grounding.py`, which is entirely a deployment-time safeguard independent of how the
  underlying model was trained.
- **A genuinely larger surrounding research program than DeepDelve**: the README lists 18
  associated papers (WebWalker, WebDancer, WebSailor, WebShaper, WebResearcher, ReSum, WebWeaver,
  AgentFold, and others) — real, verifiable arXiv links, a large multi-year institutional research
  effort. On sheer research-program scale and model capability, Tongyi DeepResearch is not
  comparable to DeepDelve; it's a different category of project (a frontier-lab agentic-model
  training effort vs. a single-developer orchestration-and-verification system for local models).
- **Where DeepDelve is more specific/defensive**: DeepDelve's ten-layer grounding-check pipeline
  (per-claim URL/content/entailment/contradiction verification, stub-fetch rejection, quarantine
  and salvage paths) is a level of adversarial-fabrication defense not described anywhere in Tongyi
  DeepResearch's public material — plausibly because a 30B model trained end-to-end on agentic data
  fabricates less in the first place, and because Tongyi DeepResearch's benchmarks measure
  answer-correctness against ground truth rather than citation-level provenance the way DeepDelve's
  own checks do. Not something this review can rank as "better," since the two systems are
  optimizing for different failure modes at different scales.

### dzhng/deep-research ("Open Deep Research")

- **Explicitly, by the author's own stated design goal, minimal**: "<500 LoC so it is easy to
  understand and build on top of." Single-file-scale TypeScript/Node implementation. Confirmed by
  reading the actual README: breadth/depth-parameterized recursive search (generate SERP queries →
  process results into "learnings"/"directions" → recurse if depth > 0 → compile a markdown report)
  with no completion-check layer, no grounding/citation verification pass, no multi-agent role
  separation, no quarantine or retry-escalation logic of any kind.
- **Confirms the ROADMAP attribution already in README.md** (line 248): the schema-forced
  FOLLOW-UP DIRECTIONS idea and the "learnings-conditioned query generation with geometric
  narrowing" iterative-deepening loop are real, present in the actual code as described — this is
  the direct architectural ancestor of DeepDelve's own engine-driven deepening round shipped this
  week (ROADMAP item 10), and the attribution holds up under a primary read, not just a remembered
  summary.
- **Where DeepDelve is unambiguously more sophisticated**: this is not a close call. dzhng's project
  has no verification layer at all (a citation just needs to be a URL that was fetched during the
  run; there's no check that the URL's content actually supports the specific claim next to it),
  no multi-agent specialization, no persisted run-state/resumability, no completion-check verdict
  system. It is intentionally a minimal reference implementation, not a competing claim to
  reliability engineering — the author's own stated goal is comprehensibility, not production
  robustness. A fair comparison credits it for being the probable origin of a real idea DeepDelve
  uses, not for depth it never claimed to have.

### CYC2002tommy/Deep-Research-Agent ("Deep Science Writer")

- **Different category of artifact than expected going in**: not a standalone orchestrator/engine
  like DeepDelve, but a **prompt-driven Agent Skill** (`SKILL.md`-based) designed to run on top of
  an existing agent runner (the "Hermes/ECC framework" or Claude Code), orchestrating a fixed
  7-phase pipeline via natural-language phase instructions and a large stack of external MCP
  servers (Scopus, Exa, OpenAlex, Semantic Scholar, NotebookLM, Playwright). There is no equivalent
  to DeepDelve's own Python completion-check state machine — the "strict compliance"/phase-gating
  behavior is enforced by prompt instruction ("hard-coded to strictly follow every step in order"),
  not by deterministic code the way `COMPLETION_CHECKS` gates DeepDelve's Builder/FindingsWriter
  dispatch.
- **Its anti-hallucination mechanism, read directly**: "Phase 4.5" pings every generated DOI via a
  live HTTP request to confirm it resolves (structural existence check only — confirms a citation
  isn't fabricated as a dead identifier, does not confirm the cited paper's content actually
  supports the specific claim attributed to it). This is a strictly narrower check than any single
  one of DeepDelve's ten grounding-check layers, let alone all of them combined — DeepDelve's
  content-level/NLI-entailment/cross-source-contradiction checks all operate on a different,
  harder problem (does the cited source's actual content support this specific claim) that a
  DOI-resolves-or-doesn't check cannot catch at all.
- **Confirms the README.md attribution (line 246)** ("full-text reading is mandatory" and
  content-level claim-grounding ideas) — real, present in the actual pipeline description ("FULL-TEXT
  verification of final claims is absolutely mandatory," Phase 2's deep extraction from downloaded
  PDFs rather than abstracts alone).
- **Real, non-architectural limitations worth noting plainly**: single-author personal tool
  (explicit tribute to the author's own academic advisor in the README), hard-coded Windows path
  (`D:\Tommy`), heavy dependency on paid/authenticated external services (Elsevier Scopus API key,
  a university network connection recommended specifically to bypass publisher paywalls) that
  DeepDelve does not require for its own web-research path. Not evidence of lower engineering
  quality, but a materially different deployment target (a personal academic-writing workflow behind
  a specific author's own infrastructure, not a general-purpose locally-runnable agent).
- **Where DeepDelve is more sophisticated**: the verification depth question is not close — DOI
  HTTP-resolution is one narrow check DeepDelve's own pipeline also effectively subsumes (the
  stub-fetch-rejection layer catches soft-404s, a strictly harder version of "does this identifier
  resolve"), while none of DeepDelve's content-level/entailment/contradiction/topical-relevance
  checks have a counterpart here. Where CYC2002tommy's project is more sophisticated: end-to-end
  output polish DeepDelve doesn't attempt at all (`.docx` generation with APA 7th formatting,
  Obsidian/NotebookLM knowledge-base ingestion, automated Matplotlib/Mermaid chart generation) — a
  genuinely different, real capability gap in DeepDelve's own favor to acknowledge honestly rather
  than paper over.

### SkyworkAI/DeepResearchAgent

- **Not a deep-research pipeline at all, on direct inspection** — despite the repository name, the
  README describes a general-purpose **self-evolution protocol and runtime** (RSPL: Resource
  Substrate Protocol Layer, treating prompts/agents/tools/environments/memory as versioned
  protocol-registered resources; SEPL: Self Evolution Protocol Layer, a propose/assess/commit/
  rollback loop for agent self-improvement via optimizers like reflection or RL-style methods).
  Deep research is one example application built on top of this generic substrate, not the
  project's actual subject matter. No grounding/citation-verification mechanism of any kind is
  described in the README — verification, to the extent it exists, would be whatever the optimizer
  layer produces, not a dedicated fact-checking pass.
- **Confirms the existing README.md note** ("reviewed, not adopted, see ROADMAP 'Evaluated and
  rejected'") — the actual architecture (a generic, config-composed agent/tool/environment/memory/
  optimizer stack with explicit versioning and rollback) is a plausible, real infrastructure
  pattern, but solves a different problem (safe self-modification of agent components over time)
  than DeepDelve's actual reliability problem (small models fabricating/mis-citing during a single
  research run). Not a fair architecture-vs-architecture comparison — different scope entirely.

### nashsu/llm_wiki

- **A personal-knowledge-base desktop application** (Rust + cross-platform), of which "Deep
  Research" is one feature among ~19 listed, not the project's primary purpose. Read directly:
  the Deep Research feature synthesizes retrieved findings into a wiki page with cross-references
  to the user's existing knowledge base, gated by an async human-in-the-loop review system
  ("Predefined action types: Create Page, Deep Research, Skip — constrained to prevent LLM
  hallucination of arbitrary actions"). This is a much lighter-weight hallucination guard than
  DeepDelve's grounding pipeline — it constrains the ACTION SPACE (the model can only pick from a
  fixed menu of next steps) rather than verifying the CONTENT of a generated claim against its
  cited source.
- **Confirms the existing README.md attribution** (line 247): the `findings.md`→`final_report.md`
  two-pass pattern and structured run-state idea are real and present in the project's own
  three-layer architecture (Raw Sources → Wiki → Schema) and its "Two-Step Chain-of-Thought Ingest"
  process — a genuine architectural ancestor, confirmed by reading the actual feature description
  rather than assuming the attribution was accurate.
- **Where DeepDelve is more sophisticated for the specific research-verification problem**:
  llm_wiki's deep research feature is one capability inside a much broader knowledge-management
  product (graph traversal, Louvain community detection, vector search, multi-format document
  ingestion) — it does not appear to have anything resembling DeepDelve's ten-check grounding
  pipeline, retry-escalation guards, or quarantine/salvage logic specifically for research-report
  fabrication. Where llm_wiki is more sophisticated: it's a complete, shipped, cross-platform
  desktop product with a knowledge graph, browser extension, and MCP server — a far larger surface
  of shipped, working, user-facing functionality than DeepDelve's CLI/TUI research tool, achieved by
  one developer building on top of Karpathy's original llm_wiki design pattern rather than starting
  from scratch.

### Honest synthesis — does DeepDelve have the most sophisticated verification architecture of this
comparison set?

**For the specific, narrow question of "post-hoc citation/claim grounding verification depth on a
small/local model," the answer that survives primary reading is: yes, among the projects actually
compared here.** None of the five projects read this session (Tongyi DeepResearch, dzhng/
deep-research, CYC2002tommy's Deep Science Writer, SkyworkAI/DeepResearchAgent, nashsu/llm_wiki)
describe a verification pipeline with DeepDelve's combination of: URL-boundary matching, stub-fetch
rejection, non-URL-citation detection, NLI entailment, atomic-claim segmentation, cross-source
contradiction detection, and topical-relevance cross-encoding, all specifically built to catch a
**small, locally-run model's** fabrication patterns rather than relying on a larger/better-trained
model's lower baseline fabrication rate.

**This claim needs three honest qualifications, not a clean "we win":**

1. **Different projects are solving different problems, not all competing on the same axis.**
   Tongyi DeepResearch solves reliability by using a much larger, purpose-trained model — a
   legitimate, different, and at real deployment scale probably more effective lever than
   DeepDelve's verification-layer approach, just not one available to DeepDelve's own stated
   constraint (locally-runnable on consumer hardware). SkyworkAI's project solves a different
   problem (safe agent self-modification) entirely. Comparing "verification depth" is only a fair
   axis among the projects that are actually trying to solve the same problem DeepDelve is
   (fabrication-resistant research synthesis from a fallible model) — dzhng, CYC2002tommy, and
   nashsu qualify; Tongyi and SkyworkAI are answering a different question by design, not losing
   at DeepDelve's question.
2. **"Most sophisticated" is not the same as "most validated."** Every one of DeepDelve's ten
   grounding checks is real code, exercised by `test_structural_checks.py`'s synthetic fixtures, but
   per this project's own Section D audit (2026-07-19 QA-lead session, tracked in
   `session_status/CURRENT.md`), most of those checks have never been verified against a REAL
   captured fabrication case from an actual run — only 2 of the ~14+ checks currently have real-data
   test coverage. Depth of mechanism is not the same claim as proven real-world catch rate; this
   review should not conflate the two.
3. **This survey covers 5 projects, not an exhaustive market scan.** It's the set README.md already
   credited plus the ones the user could name — there are certainly other deep-research agent
   projects (open-source and closed) not read here. "Most sophisticated among the projects actually
   compared" is the honest, bounded claim; "most sophisticated, period" would be the same
   unverified-overclaim pattern this review has already corrected in itself multiple times (§1's
   "Demystifying RL" Table 2 correction, §3's rejected Entropy paper) and should not be repeated
   here just because the answer happens to be favorable this time.

**Bottom line for the user's original test question**: the honest answer, now backed by actual
reading rather than assertion, is "DeepDelve's verification layer is more elaborate than any of the
5 comparable projects checked this session, but that's a narrower and more qualified claim than
'most sophisticated deep research agent' — it's specifically true for post-hoc grounding
verification depth among projects solving the same reliability problem on similarly-constrained
models, not a claim about overall capability, benchmark performance, or shipped product surface,
where several of these projects (Tongyi DeepResearch's scale, llm_wiki's shipped product breadth)
are ahead of DeepDelve by a wide margin."

## 8. RAG (Retrieval-Augmented Generation) reconsideration — 2026-07-20 (later same day)

User has prior experience with RAG performing badly on a different (unnamed, not this project's)
prior project, but believes DeepDelve's current infrastructure may address whatever caused that
failure. Asked to research RAG implementations and academic consensus before any design work,
same rigor as this review's other sections (primary sources, verified claims, no README-only
skimming). Three papers read directly (not just search-result summaries):

### ✅ "A Systematic Taxonomy of Failure Modes in Retrieval-Augmented Generation Systems" — Anupama
Garani, Independent Researcher, published at *Proceedings of the 6th Workshop on Trustworthy NLP
(TrustNLP 2026)*, ACL, July 2026 (`aclanthology.org/2026.trustnlp-main.27`)

- **Provenance check**: solo author, "Independent Researcher" affiliation — same category of
  caveat this review already applies to solo/non-institutional papers (the rejected Entropy paper,
  the original Constraint Tax paper). **Difference here: this one went through actual ACL peer
  review** (a workshop, not a top-tier main conference, but real peer review nonetheless) — a
  materially stronger provenance signal than an unreviewed preprint, even from a solo author.
- **Methodology**: structured literature review of 48 sources (Jan 2025-Feb 2026, ACL Anthology/
  IEEE Xplore/Semantic Scholar/arXiv), extracted into 33 failure modes across 7 pipeline stages
  (ingestion, representation, retrieval, generation, evaluation, deployment, agentic
  orchestration), each graded Strong/Moderate/Limited evidence. Single-rater grading (the paper's
  own stated limitation) with conservative downgrading rules to bias against overclaiming.
- **Headline finding directly relevant to any RAG decision**: of 33 failure modes, 12 (36%) have
  NO peer-reviewed empirical evidence at all — and **all 8 agentic-orchestration failure modes
  (F26-F33) are among them**. The paper's own framing: "the most complex and failure-prone
  architectures receive the least scientific scrutiny." Since DeepDelve is already a multi-agent
  orchestrated system, any RAG addition to it is "Agentic RAG" by construction (confirmed by the
  second paper below) — meaning it would land squarely in the LEAST-validated part of the
  literature, not the well-studied classic-RAG failure space (chunking/embedding/retrieval, F1-F19).
- **"Cascade blindness" — the paper's core diagnostic concept**: RAG failures are rarely isolated;
  upstream defects (e.g. a chunking error, F7) create a quality ceiling no downstream fix can
  resolve, and symptoms often present at a LATER stage than their actual root cause (worked
  example: a hallucination symptom at generation-stage, F13, root-caused all the way back to a
  layout-parsing failure at ingestion, F3, that silently broke a dosing table's row structure).
  **Directly actionable for diagnosing the user's own prior RAG failure**: if it "just produced bad
  answers" without an obvious crash, the actual defect was very likely upstream of where the
  symptom appeared (chunking/embedding), not in the generation step itself — worth checking
  against whatever specifics the user recalls, rather than assuming the failure was in the
  generation/prompting layer.
- **Two failure modes are near-exact matches for bugs DeepDelve has already found and fixed on its
  own, independently, without RAG in the picture**:
  - **F30, Recursive Hallucination Cascades** (agentic, Limited evidence — no peer-reviewed study
    exists): "hallucinated intermediate results trigger subsequent queries based on fabrications,
    creating cascading chains of increasingly fabricated information." This is structurally the
    same shape as DeepDelve's own already-fixed "narrated-but-never-written report" /
    phantom-document bug class (quarantine-before-nudge, verification warnings — see ROADMAP.md
    "Done"). DeepDelve's own real incident history is itself rare empirical evidence in a category
    the literature admits has none.
  - **F31, Unbounded Cost/Latency Spirals** (agentic, Limited evidence): "agentic workflows lack
    guardrails on execution depth, allowing cascading costs through recursive tool calls." This is
    the EXACT shape of what happened live, today, in both MiniCPM4-MCP and MiniCPM5-1B's tests
    (loops burning through `web_search`/`fetch_url_to_workspace` quota, forced aborts — see
    ROADMAP.md's "Pending" entries for both). DeepDelve's quota system (`tools/core.py`) is already
    a structural guardrail against exactly this named-but-unstudied failure mode — a real, working
    mitigation for a problem the RAG literature itself hasn't empirically validated a fix for yet.
  - **F26/F27, Planning Failures / Tool Selection and Execution Errors** (both Limited evidence):
    directly the same problem space as the routing classifier work shipped earlier this session
    (§6) — DeepDelve's own 1,153 real `(instructions, agent_id)` pairs and trained classifier are,
    again, rare real empirical data in an area this taxonomy explicitly flags as under-studied.
- **F9, Multi-Hop Reasoning Gaps** (Strong evidence): "queries requiring connections across
  multiple documents are not served by single-step retrieval" — HopRAG shows up to 76.78% higher
  answer accuracy, 15-30pp EM gains over non-planning baselines on 2Wiki/HotpotQA. Relevant
  because DeepDelve's own Planner→Searcher→Analyzer chain already performs a structurally similar
  function (multi-step traversal across sources) without vector retrieval — worth noting as a
  reason a full Graph-RAG-style multi-hop retrieval layer may be less additive for DeepDelve
  specifically than for a single-shot RAG system that has no existing multi-step mechanism at all.
- **F12, Position-of-Gold Bias** (Strong evidence): LLMs disproportionately attend to retrieved
  content by context POSITION, not relevance (U-shaped attention, ignoring middle-placed content);
  position-aware reordering shows up to 65% fewer queries needed and 34% accuracy gains on 400-fact
  contexts. **This is the same "Lost in the Middle" phenomenon already cited in this project's own
  README.md/ROADMAP.md** from the earlier SOTA literature review (§5's merge) — direct
  reinforcement from an independent source, not a new finding, but confirms it's a real, broadly
  replicated effect relevant to any long-context RAG design DeepDelve might build.
- **2026-08-17: read cover-to-cover (12 pages, `papers/rag_failure_taxonomy_trustnlp2026.pdf`)** —
  previously cited via specific sections/tables without an explicit completeness confirmation. The
  paper's own §6.6 Limitations, now folded in: single-rater evidence grading (already noted above)
  with NO formal inter-rater agreement established; and, more load-bearing than that, its own
  explicit caveat that **"claims regarding the relative frequency, severity, or production
  prevalence of specific failure modes rest on secondary interpretation... rather than direct
  measurement. The taxonomy is therefore most usefully read as a structured map of the failure
  space, not as a quantitative ranking of failure prevalence."** The 12/33-unvalidated headline
  number above is a real, useful signal about WHERE the evidence gaps are, not a claim about how
  often each failure mode actually occurs in production — worth keeping that distinction precise
  when citing this paper elsewhere.

### ✅ "Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG" — Singh, Ehtesham, Kumar,
Talaei Khoei, Vasilakos (Cleveland State / Kent State / Northeastern / University of Agder),
arXiv:2501.09136, 2026-04-01 (v4)

- **Provenance check**: 5 authors, 4 different institutions — real multi-institutional academic
  work, same credibility tier as MAST/Lost in the Middle in this review's existing corpus.
- **RAG paradigm taxonomy** (Naive → Advanced → Modular → Graph → Agentic), each with distinct
  strengths/limitations (Table 1 verified directly):
  - Naive RAG: keyword-based (TF-IDF/BM25), simple, fails on semantic nuance, suited only to
    fact-based queries.
  - Advanced RAG: dense retrieval (DPR) + neural re-ranking + multi-hop retrieval — higher
    precision, more computational overhead.
  - Modular RAG: hybrid sparse+dense retrieval, tool/API integration, composable pipelines.
  - Graph RAG: knowledge-graph-based, strong for relational/multi-hop reasoning, but data-dependent
    (needs high-quality graph data) and harder to integrate.
  - **Agentic RAG**: autonomous agents managing retrieval strategy, iterative refinement, workflow
    orchestration. Benefits: adaptive to real-time changes, scalable for multi-domain tasks, high
    accuracy. Costs: coordination complexity, computational overhead, scalability limits under high
    query volume.
- **Directly relevant classification for DeepDelve**: since DeepDelve is already a multi-agent
  orchestrated system (Planner/Searcher/Analyzer/Builder/PeerReviewer), any RAG layer added to it
  is "Agentic RAG" by this paper's own taxonomy — not Naive/Advanced/Modular RAG, which are the
  simpler, better-understood categories. This reinforces the taxonomy paper's finding above: the
  category DeepDelve would actually be building in is the field's least-validated one.

### ✅ "Small Language Models for Agentic Systems: A Survey of Architectures, Capabilities, and
Deployment Trade-offs" — Sharma (Northeastern), Mehta (USC), arXiv:2510.03847

- **Provenance check**: 2 authors, 2 institutions — real academic affiliations, but **this reads as
  an arXiv-only technical/systems survey, not confirmed published at a peer-reviewed venue** (no
  venue name found, unlike the taxonomy paper above) — a genuine evidentiary gap, flagged honestly
  rather than assumed.
- **Central, load-bearing finding, directly relevant to today's MiniCPM4-MCP/MiniCPM5-1B testing**:
  the paper's own framing is that "the primary bottleneck is frequently orchestration and I/O,
  rather than the long-range world knowledge or vast generalist capabilities" — and the single
  biggest lever it identifies for small-model tool-use reliability is NOT model size and NOT RAG,
  it's **grammar/schema-constrained decoding** (JSON Schema or CFG-constrained generation via
  serving engines like vLLM/SGLang with Outlines/XGrammar). Quantified in the paper's own
  reproducibility table (Table II, their own representative ablation): baseline unconstrained LLM
  gets `valid@1`=91.2%/`ExecRate`=89.4%; an 8B SLM WITH schema-constrained decoding + INT8
  quantization gets `valid@1`=98.7%/`ExecRate`=97.9% (BETTER than the larger unconstrained
  baseline); the SAME 8B SLM WITHOUT the schema constraint drops to 94.3%/90.8% — a large gap
  attributable specifically to the constraint, not to model size or knowledge.
- **This independently reinforces, with real numbers, a candidate DeepDelve already has open and
  unstarted** — ROADMAP.md's "Forced `tool_choice` on vLLM" Planned entry (found while
  investigating Ollama's failure to enforce schema constraints, `enum: ["Moscow","London"]` did not
  stop a real call from returning `"Rome"`). This paper's evidence suggests that candidate fix
  addresses the actual mechanism most directly implicated in the tool-use unreliability observed
  across this whole session's live testing (including today's MiniCPM4-MCP/MiniCPM5-1B looping/
  quota-exhaustion incidents) — more directly than adding RAG would, since RAG targets knowledge
  gaps, not schema/execution reliability.
- **The paper's own recommended reference architecture** ("SLM-default, LLM-fallback"): front-door
  router + structured decoding on every hop + validators (schema/tool-arg checks) + escalate to a
  larger model ONLY on low-confidence or repeated-violation cases + telemetry feeding periodic
  adapter refresh. This is a more specific, load-bearing design than DeepDelve's current
  `settings.specialist_model` tiering (which the project's own bake-off already found gave a
  negative real result: 4.2x slower, dropped the query's main topic — see the "Strategic options"
  entry in ROADMAP.md) — the missing piece in DeepDelve's version appears to be the "structured
  decoding on every hop + validators" layer, not the routing/escalation idea itself, which
  DeepDelve already has.
- **Section XI, "When do LLMs still win?"**: explicitly names "knowledge-heavy Question Answering
  (QA) tasks that cannot be effectively addressed by Retrieval-Augmented Generation (RAG)" as one
  of the few remaining LLM advantages — implying the field's own consensus treats RAG as A
  mitigation for SLM knowledge gaps, not a complete equalizer. **Directly bears on the "RAG gets a
  1B model to +30B-equivalent performance" claim relayed earlier this session**: the literature's
  own framing is more modest and conditional (RAG helps close SOME knowledge gap for
  schema/API-constrained tasks specifically) than that claim's magnitude — worth treating the
  claim as plausible-in-direction but unverified-in-degree, consistent with how this review already
  flagged it live.
- **2026-08-17: read cover-to-cover (9 pages, `papers/slm_agentic_survey_2510.03847.pdf`)** —
  previously cited via Table II and Section XI without an explicit completeness confirmation. The
  paper's own §XVI Limitations, now folded in, directly tempers the headline Table II numbers cited
  above (98.7%/97.9% for schema-constrained + INT8 vs. 91.2%/89.4% baseline): *"Benchmark/API
  drift; results may not transfer,"* *"Overfitting to narrow traces,"* and *"Heavy validator
  dependence can hide reasoning [failures]."* The magnitude of the constrained-decoding win is
  real and directly measured (not a search-summary claim), but the paper itself warns against
  assuming that specific gap generalizes past its own benchmark distribution — relevant caution
  before treating "add schema-constrained decoding" as a guaranteed fix rather than a
  well-evidenced candidate worth testing on DeepDelve's own tasks.

### Synthesis: what this means for planning DeepDelve's RAG feature

1. **RAG is not the most directly load-bearing fix for what actually broke in today's live testing.**
   Both MiniCPM candidates' real failures (looping/quota exhaustion, argument-completeness gaps)
   match F26/F27/F31 — tool-selection and execution-guardrail failures — which the SLM survey
   attributes primarily to the ABSENCE of schema-constrained decoding, not to a knowledge gap RAG
   would close. The already-open "Forced tool_choice on vLLM" ROADMAP candidate is the more direct
   fix for today's specific observed failures.
2. **RAG, if built, should be scoped as "Agentic RAG" by construction** (DeepDelve is already
   multi-agent) — the taxonomy paper's own finding that this exact category is the least
   empirically validated in the literature is a real reason for caution, not a reason to avoid it
   outright: DeepDelve's own track record of finding and fixing real bugs the literature hasn't
   even studied yet (phantom-document cascades, quota-exhaustion spirals, routing failures) is
   itself evidence this project can handle novel-territory engineering carefully.
3. **CORRECTION, found after this section was written**: the "prior RAG failure" turned out to be
   in THIS project's own history, not a different one — `src/utils/knowledge_cache.py`, deleted
   commit `929b987` (2026-07-11), confirmed via `session_status/2026-07-13.md`. It wasn't real RAG
   (no embeddings/chunking/vector retrieval at all, just an exact-string-match Q&A cache) and its
   actual failure wasn't a "cascade blindness" case this taxonomy would predict — it was a
   benchmark-isolation bug: during model bake-off comparisons, a later model's trial hit an earlier
   model's cached answer for the same query and reproduced it near-verbatim, invalidating
   independent A/B comparison. This taxonomy's failure modes (chunking/embedding/retrieval/
   generation-stage issues) mostly don't apply to what actually broke — the fix needed is per-
   model/per-trial cache isolation during comparative benchmarking, not a retrieval-architecture
   fix. Full detail in ROADMAP.md's "RAG-augmented small model" entry (Strategic options, item 5).
4. **A narrower goal (persistent cross-run knowledge cache supplementing web_search, not replacing
   it, and not a full multi-hop Graph-RAG layer) is better justified by this research than a
   maximal one** — DeepDelve's existing Searcher→Analyzer chain already provides a
   multi-hop-reasoning-equivalent mechanism (F9's territory) without vector retrieval, so the
   highest-value RAG contribution is likely in the "avoid re-researching the same verified fact
   across runs" space, not in replacing the live web-search-based discovery process itself.
5. **Three real graph-RAG projects reviewed as possible complements, 2026-07-22 — all reviewed and
   NOT adopted, consistent with point 4's own conclusion above.** User asked to check
   `HKUDS/LightRAG`, `HKUDS/RAG-Anything`, and `microsoft/graphrag` against DeepDelve's actual
   `rag_cache` (`src/utils/rag_cache.py` — a lazy-loaded, flat semantic-similarity cache over
   verified `(source_url, summary)` atomic findings via `all-MiniLM-L6-v2`, deliberately not a
   graph). All three are real, mature, actively maintained projects, but architecturally heavier
   than what point 4 already concluded DeepDelve needs:
   - **LightRAG** (MIT, 38k+ stars, EMNLP 2025): full dual-layer vector+knowledge-graph RAG.
     Requires an LLM call PER TEXT CHUNK for entity/relation extraction during indexing, 4 separate
     storage backends (production use needs external Postgres/Neo4j/Milvus, not just files), 44+
     config env vars. Real multi-hop reasoning DeepDelve doesn't need (its Searcher→Analyzer chain
     already covers this, per point 4) at a real per-chunk LLM-call cost this project's own
     local-hardware-constrained history treats as expensive.
   - **RAG-Anything**: built ON TOP of LightRAG specifically for multimodal content (images,
     tables, equations via MinerU/LibreOffice/VLM). DeepDelve's fetched content is web pages
     processed as text/markdown — no evidence anywhere in the codebase that image/table/equation
     extraction is a real gap. A dependency-heavy solution to a problem DeepDelve doesn't have.
   - **Microsoft GraphRAG**: heaviest of the three — full community-detection (graph clustering +
     hierarchical summarization) explicitly built for GLOBAL SENSEMAKING queries over large corpora
     (~1M-token datasets in its own paper, arXiv:2404.16130), with indexing costs its own README
     calls "expensive... start small." Not officially supported by Microsoft. Wrong shape entirely
     for DeepDelve's actual use (caching individual verified atomic facts across runs, not
     summarizing a large static corpus).
   **Verdict for all three: reviewed and not adopted** — real, credible systems solving a
   different, heavier problem than the one `rag_cache` was deliberately scoped narrow to solve.
   Recorded here so a future session doesn't re-propose the same three repos without this context.

## 9. Is DeepDelve's verification architecture novel, or documented prior art? (2026-07-26)

**Why this exists**: §7 already asked and answered a narrower, more defensive question ("is
DeepDelve's verification layer more elaborate than 5 specific comparable projects") and landed on a
carefully bounded claim. This section asks the sharper question directly: has *anyone* — industry
project or academic paper — already built the specific combination of things DeepDelve's
verification layer does, motivated by the same problem (local, sub-30B models doing open-ended
research synthesis, with no test-suite-style oracle available)? Prompted by the user noticing that
most public agent projects converge on `SKILL.md`-style prompt/playbook files rather than a real
structural verification pipeline, and wanting to know whether DeepDelve has drifted into a genuinely
under-documented approach worth writing up as methodology, or is quietly reinventing something that
already has a name. Researched via a dedicated web-research pass (WebSearch/WebFetch against primary
sources — repo READMEs, papers, Anthropic's own engineering writeup — not search-snippet skimming).

**DeepDelve's architecture, restated precisely for this comparison** (current as of this session,
`src/engine/completion.py`/`src/engine/orchestrator.py`):
- A priority-ordered pipeline of dozens of independent, pure-function structural checks
  (`COMPLETION_CHECKS` then `GROUNDING_CHECKS`), each targeting ONE specific, previously
  live-observed local-model failure mode against ground-truth run state, not an LLM judge — plus a
  starvation guard so a low-priority check gets a turn if a higher-priority one keeps re-firing
  without progress.
- A "Write → Review → Fix" dispatch loop: writer roles (FindingsWriter/Builder) draft in a FRESH
  context with zero shared history with the Planner; a separate PeerReviewer (also fresh context)
  reviews; a corrective pass runs if flagged.
- Deterministic, non-LLM salvage/fallback paths for known LLM failure shapes (e.g. assembling
  `findings.md` directly from already-verified structured data when a writer returns nothing usable
  twice in a row).
- Small non-generative specialist models replacing LLM judgment wherever possible: a frozen
  sentence-embedding + logistic-regression classifier for hallucinated agent-ID routing, an NLI
  model for grounding, a reranker for retrieval.
- A verdict-matrix regression test pinning every check's exact recorded problem name + a
  distinctive phrase from its corrective message — testing the verification LOGIC itself, not just
  agent output, specifically because two checks' branches once silently merged (an `elif` bug) and
  only this caught it.

### What already exists elsewhere (each piece has real, found prior art)

- **Deterministic verification layers over agent output exist, but concentrated in domains with a
  natural pass/fail oracle.** A Claude Code hook-based tool ("Vector"/"Checkout," via a ZenML LLMOps
  case study, [zenml.io/llmops-database/deterministic-verification-layer-for-ai-coding-agents](https://www.zenml.io/llmops-database/deterministic-verification-layer-for-ai-coding-agents))
  verifies coding-agent output against predefined test criteria and retries on failure — the
  closest real match to "treat agent output like a CI/linter gate" found anywhere. But code has
  tests as a natural oracle; open-ended research synthesis doesn't, which is exactly why DeepDelve
  had to build bespoke checks (fetched-URL cross-referencing, task-drop detection, PeerReviewer
  lying-about-having-verified detection) instead of reusing a test suite.
- **NLI-based citation/grounding verification is a real, published technique**, not a DeepDelve
  invention: VeriCite ("Towards Reliable Citations in RAG via Rigorous Verification," SIGIR-AP 2025,
  [dl.acm.org/doi/10.1145/3767695.3769505](https://dl.acm.org/doi/10.1145/3767695.3769505)) retains
  only citation-claim pairs above an NLI entailment threshold — worth comparing DeepDelve's own NLI
  grounding-check threshold against VeriCite's published (θ=0.8) calibration methodology.
- **VERIMAP** ("Verification-Aware Planning for Multi-Agent Systems," EACL 2026,
  [arxiv.org/abs/2510.17109](https://arxiv.org/abs/2510.17109)) is the closest academic analog to a
  structural check pipeline: a planner encodes Python + natural-language verification functions per
  subtask, executed by a separate Verifier module before a Coordinator proceeds. Task-general (not
  research/citation-specific), doesn't include DeepDelve's small-classifier-replaces-judgment angle
  or the fresh-context Write→Review→Fix loop, but its DAG-shaped "one explicit verification function
  per subtask" framing is worth adopting to formalize DeepDelve's own problem-routing tuples more
  legibly.
- **Independent-context critic > same-context self-critique is an established, literature-backed
  distinction**, not just intuition: Reflexion (Shinn et al., NeurIPS 2023,
  [openreview.net/pdf?id=vAElhFcKW6](https://openreview.net/pdf?id=vAElhFcKW6)) and Self-Refine —
  the standard "self-correction" pattern most frameworks default to — use SAME-context self-critique
  (one model, one context, playing generator/critic/refiner). Current literature explicitly states
  "a growing body of evidence indicates that intrinsic self-correction without external signals
  remains fundamentally unreliable — motivating the use of an independent critic rather than
  self-evaluation" ([zylos.ai/research/2026-05-12-agent-self-correction-reflexion-to-prm](https://zylos.ai/research/2026-05-12-agent-self-correction-reflexion-to-prm)).
  DeepDelve's fresh-context PeerReviewer (no shared history with the Planner, specifically to avoid
  re-conditioning on a prior wrong draft and to bound context growth) sits on the literature-backed
  correct side of this distinction — a legitimate citation to justify the design choice in any
  future writeup, not a novel insight in itself.
- **Small frozen classifiers replacing LLM judgment for a decision is precedented** (RouteLLM-style
  logistic-regression-over-embeddings routing between models) — found only as a secondary-source
  reference, not independently verified against RouteLLM's own primary source, and for model
  ROUTING specifically, not DeepDelve's exact use (catching a hallucinated agent-ID before dispatch).
- **A separated, dedicated citation-verification pipeline stage is precedented in a major published
  system**: Anthropic's own "How we built our multi-agent research system"
  ([anthropic.com/engineering/multi-agent-research-system](https://www.anthropic.com/engineering/multi-agent-research-system))
  uses a dedicated CitationAgent as a late-pipeline step — but it stays LLM-based throughout (no
  deterministic non-LLM fallback), and the system's own reliability strategy otherwise leans on
  generic "retry logic and regular checkpoints" plus LLM-as-judge evaluation, not a taxonomy of
  dozens of named failure-mode checks.

### What was checked and found to NOT have this (comparative survey, primary sources read)

- **GPT Researcher** (assafelovic/gpt-researcher): quality control is "breadth over depth" (scrape
  20+ sources, pick the most frequent claim) — no dedicated critic agent, no structural validation,
  no non-LLM fallback documented.
- **Stanford STORM**: "verification" is really diversity-of-perspective during research (simulated
  multi-perspective conversations), not post-hoc structural checking of the output. No fresh-context
  reviewer/fix loop, no non-LLM checks.
- **dzhng/deep-research**: intentionally under 500 LOC, breadth/depth iterative refinement, no
  verification layer beyond re-querying.
- **Tongyi-DeepResearch**: reliability addressed almost entirely through training (GRPO RL,
  agentic pre-training on synthetic trajectories) rather than an inference-time structural
  verification layer — "verification" in its own materials refers to validating training policies
  in a simulated environment, a training-time concept, not a runtime completion-check pipeline.
- CrewAI/AutoGen/CAMEL/LangGraph agentic-RAG were checked only via search snippets, not primary
  docs — treat "no structural layer there either" as plausible but genuinely unconfirmed, not a
  sourced claim. A future writeup needs to verify these directly before making comparative claims.
  Perplexity's and OpenAI's own "deep research" system writeups were not investigated at all this
  pass.

### Claude Skills (`SKILL.md`) — confirmed to be solving a different problem, not a lesser version of this one

Skills package procedural/institutional knowledge ("how to do X our way") to supplement training-data
gaps — not a reliability or verification mechanism
([claude.com/skills](https://claude.com/skills)). Independent commentary found explicitly frames
Skills as having their own reliability problems distinct from what they promise: activation failure
(the model may not trigger the skill at all) and execution failure ("individual steps inside it,
especially late-stage verification, lose the same competition [for attention]" — Medium, ["Claude
Skills Have Two Reliability Problems, Not
One"](https://medium.com/@marc.bara.iniesta/claude-skills-have-two-reliability-problems-not-one-299401842ca8)).
This directly confirms the user's original observation: Skills are playbook/prompt documents betting
on the model reading and following instructions correctly under load — the exact category of fix
this project's own history (`ARCHITECTURE.md`, `ROADMAP.md`'s repeated "prompt-only fix didn't hold"
entries) has independently found doesn't hold for local models, approached from a completely
different angle and confirmed by outside sources rather than this project's own experience alone.

### What no source found combines

Dozens of independently-named, priority-ordered structural checks, each targeting one specific
empirically-catalogued (not generically-taxonomized) local-model failure mode + a starvation guard
for that priority queue + a verdict-matrix regression test pinning the verification LOGIC itself (not
just agent output) + all of it consistently motivated by local sub-30B-model unreliability
specifically (every framework/paper found assumes a frontier-class generator, a different reliability
regime entirely) — no single source, industry or academic, was found combining all of these.

### Calibrated verdict

Same posture §7 already established and reinforced here with sharper evidence: **not novel at the
level of individual components** (deterministic checks, independent critics, NLI grounding,
classifier-based routing, and a separated citation-verification stage all independently predate
DeepDelve, each with a real citable source above) — but the **specific combination, granularity, and
depth** (dozens of named checks + starvation guard + a regression test over the verification logic
itself + doing all of it specifically for the local-model regime where no other project or paper
found seems to be operating) has no found precedent. The honest framing for any future writeup:
"a disciplined, unusually deep combination of known techniques applied to an underserved regime,"
not "invented verification for LLM agents from scratch" — same overclaim-avoidance discipline §7
already modeled, now applied to a broader and better-evidenced question.

**Worth adopting**, flagged by this pass:
- VERIMAP's DAG-based verification-function-per-subtask framing, to formalize the completion-check
  pipeline's problem-routing tuples more legibly.
- VeriCite's published entailment-threshold methodology, to compare against (and possibly re-justify)
  the NLI grounding check's own threshold.
- The Reflexion/independent-critic literature as a real citation for the PeerReviewer design choice.

**Explicit gaps, not yet closed**: CrewAI/AutoGen/CAMEL/LangGraph primary docs unread (snippets
only); Perplexity's and OpenAI's own deep-research writeups entirely unchecked. Close these before
any comparative claim against those specific systems ships in a publishable writeup.

### 9a. Gap-closing follow-up (2026-07-26, same day) — all 6 gaps closed, verdict strengthened

Dedicated follow-up pass, primary sources read directly for every item (no snippet-only claims):

- **CrewAI** ([docs.crewai.com/en/concepts/tasks](https://docs.crewai.com/en/concepts/tasks),
  Guardrails). Two flavors: function-based (genuinely deterministic — closest of the six to
  DeepDelve's structural checks) and LLM-based (`LLMGuardrail`, run by the SAME agent's own LLM).
  On failure: "the error is sent back to the agent, and the task is retried" — a same-loop retry,
  not an independent fresh-context critic. No ground-truth comparison, no independent reviewer, no
  priority-ordered pipeline, no starvation guard, no salvage path, no regression test over guardrail
  logic. Partial mechanism overlap (determinism exists for the check itself in the function-based
  case), zero architectural overlap otherwise.
- **AutoGen/AG2** ([docs.ag2.ai/latest/docs/blog/2024/05/24/Agent](https://docs.ag2.ai/latest/docs/blog/2024/05/24/Agent/)).
  Generator+Critic pair, but the critic participates in the SAME running conversation transcript,
  not a genuinely fresh/unshared context — closer to the Reflexion/Self-Refine same-context
  category §9 already distinguishes DeepDelve from. **Caveat**: the one notebook that would show
  whether AG2 ever uses real deterministic tool-grounded feedback (code-execution results as ground
  truth) 404'd on every fetch attempt and could not be verified directly — flagged as unconfirmed,
  not asserted.
- **CAMEL-AI** ([docs.camel-ai.org/key_modules/societies](https://docs.camel-ai.org/key_modules/societies),
  [github.com/camel-ai/camel/wiki/Critic-Agents-and-Tree-Search](https://github.com/camel-ai/camel/wiki/Critic-Agents-and-Tree-Search)).
  Optional in-loop Critic agent, same role-playing conversation, purely LLM-based feedback. Their
  own wiki concedes it "may not really solve the fundamental extrapolation problem." No deterministic
  check anywhere.
- **LangGraph Corrective RAG** (raw notebook,
  [langgraph_crag_local.ipynb](https://raw.githubusercontent.com/langchain-ai/langgraph/main/examples/rag/langgraph_crag_local.ipynb)).
  The most interesting partial match found across all 6: document-relevance grading is an LLM call
  (LLM-as-judge), but when documents grade as irrelevant, the graph deterministically ROUTES to a
  real web-search tool instead of retrying the same LLM. The branch is deterministic; the judgment
  producing it isn't. No independent-context critic (one shared state graph throughout), no
  structural check, no regression test over the grading logic.
- **Perplexity** ([research.perplexity.ai/articles/architecting-and-evaluating-an-ai-first-search-api](https://research.perplexity.ai/articles/architecting-and-evaluating-an-ai-first-search-api),
  [.../rethinking-search-as-code-generation](https://research.perplexity.ai/articles/rethinking-search-as-code-generation)).
  Real, genuine engineering depth — but entirely about retrieval/ranking (span-level relevance
  labeling, cross-encoder reranking, code-generation query orchestration), never citation-to-source
  correctness or claim verification. Explicitly excluded third-party SEO-blog content
  (ziptie.dev/authoritytech.io-style pages) that dominates search results for this query. Honest
  finding: **no primary-source evidence either way** on Perplexity's citation-verification
  mechanism, not a "they don't have one" claim — just not publicly documented in technical depth.
- **OpenAI Deep Research** (the actual [system card PDF](https://cdn.openai.com/deep-research-system-card.pdf),
  read via `pdftotext`, searched for citation/verif/hallucinat/ground-truth terms). This is a
  safety/red-teaming document, not an architecture writeup — citations mentioned exactly once, in
  passing, with no described mechanism. Hallucination is reported as a training-time RL-grading /
  benchmark result (PersonQA), not an inference-time verification layer. **No structural mechanism
  is described in the primary source** — a genuine gap in OpenAI's public disclosure, not evidence
  the mechanism doesn't exist internally.

**Updated calibrated verdict, replacing §9's own**: the gap-closing pass **strengthens** the
existing conclusion; nothing found softens it. Every system examined converges on one of two
shapes DeepDelve was already correctly distinguished from — same-context/same-loop LLM-as-judge
critique (CrewAI's default LLMGuardrail, AG2's shared-transcript reflection, CAMEL's in-loop
Critic, LangGraph's CRAG grader), sometimes with one deterministic ROUTING branch bolted on
(LangGraph's grade→search fallback, CrewAI's function-based guardrails) but never a deterministic
CHECK itself — or no documented verification mechanism at all (Perplexity: real depth exists, just
not on this question; OpenAI: scoped to safety, not architecture). None of the six approaches an
independently-instantiated, zero-shared-history reviewer; none combines a priority-ordered bank of
dozens of named deterministic checks; none has a regression test pinning verification logic
itself; every one assumes a frontier-class or well-resourced generator, not the local sub-30B
regime DeepDelve targets. The honest framing from §9 stands, now with all explicit gaps closed:
"a disciplined, unusually deep combination of known techniques applied to an underserved regime,"
not "invented verification for LLM agents from scratch."

**One residual limitation**: AG2's `agentchat_auto_feedback_from_code_execution.ipynb` notebook
(the one that would show real tool-grounded deterministic feedback, closest analog to DeepDelve's
own checks) could not be fetched (404 on every attempt) — worth a further-targeted look if an AG2
comparison specifically becomes load-bearing for a publishable claim. No other gaps remain open.

