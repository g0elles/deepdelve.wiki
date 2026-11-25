# DeepDelve: Attribution by Construction in a Local Deep Research Agent

### What it fixed and what it did not: an engineering case study

**Gabri Elles**
*DeepDelve project, [github.com/g0elles/deepdelve](https://github.com/g0elles/deepdelve)*

## Abstract

A research agent has no test oracle: its errors reach the reader as confident, cited prose. This case study reports how DeepDelve, an open-source deep research agent running every model on one 16 GB consumer GPU, moved from checking small-model output to taking risky steps away from the model. An audit of ten reports from its first, free-form multi-agent design found 99 defects, 21 of them severe, with at least one severe defect in every report, and its deterministic checks flagged none of the severe ones. A diagnostic across 13 local model setups found none of the 12 graded for reading failing a pre-set reading bar, and none shown below a pre-set writing bar. The second design therefore made search, fetch and quote ranking code, and added a compiled writer: code renders verbatim quotes and source numbers, and the model writes only short sentences that lexical rules check against the quotes they cite. Reports did not become complete. None of 36 graded compiled reports made a requested comparison; in two of the three queries, no evidence set held comparable figures for both sides. Across 48 script-checked live runs of one model on eight queries, no compiled report held a figure absent from the saved sources, a property that verbatim evidence and the writer's rules guarantee jointly for multi-digit figures, with no control arm. On controlled input, one model's registered compiled arms gave 12.5% and 9.3% defective model-written sentences against 24.9% for its shipped writer in the same labelling session, and variants designed after a first look at the data gave 4.4 to 5.0%, below the 15.4% threshold. Its baseline was 10.9% in an earlier session, so the gain's size is not established; a second model showed no clear gain. All labels are LLM labels with user spot-checks; full manual labelling comes later. Completeness and measurement are the open problems.

**Keywords:** deep research agents; attribution; citation grounding; small language models; local inference; pre-specified decision rules

## 1. Introduction

A coding agent asked to fix a bug has a built-in oracle in its test suite, while a research agent asked an open-ended question has none, so by the time a process check fails the error is already written into prose that reads as confident and complete [1]. DeepDelve is an open-source deep research agent built for that problem under a hard constraint: every model runs locally on one consumer GPU. This paper reports what the project learned about making such an agent's reports trustworthy, and what it has not yet solved.

Citation quality is weak even at large scale. In the ALCE benchmark, the strongest systems lacked complete citation support about half the time on ELI5, and writing first and citing afterwards gave citation recall 47 percent lower than the vanilla method on ASQA [2]. Small open models were worse: on ASQA, vanilla citation recall ranged from 6 to 51 percent for prompted 7 to 13B models, against about 63 percent for 70B models and 73.6 for ChatGPT [2]. Deployed systems show the same weakness. Rao, Wong and Callison-Burch found 3 to 13 percent of cited URLs hallucinated and 5 to 18 percent non-resolving across more than 220,000 URLs, with deep research agents at 10.7 percent hallucinated against 4.8 percent for search-augmented models, and they state these rates as lower bounds [3]. Zhan et al. found that no one of six mostly proprietary deep research agents was lowest on every hallucination metric, on queries chosen as the most hallucination-prone [4]. If well-resourced systems still cite poorly, a small local model cannot be trusted to cite well by instruction alone.

The regime studied here is a single 16 GB consumer GPU with no fallback to a larger model during a run [1], [5]. Models above about 12B dense parameters are too slow on this card to be practical [6], so the usable models sit at the low end of the citation-quality curve above.

The project went through two eras. In the first, a free-form multi-agent system was made more reliable by removing capabilities from roles and by a growing bank of deterministic checks [1]. A measured diagnosis then showed that the checks were missing the defects that mattered and that, for the defects the audit could see, they arose in writing [7], [5]. In the second era, the project moved evidence selection and citation out of the model: code now chooses and locates verbatim quotes and owns every source number, and the model writes only short sentences that lexical rules check against the quotes they cite [8].

The thesis is bounded by what was measured. Verbatim pipeline evidence and the compiled writer together produced reports with no figure absent from the saved sources in every measured live run, a property the design guarantees for multi-digit figures in model sentences. On controlled input, the compiled writer lowered one model's defect rate against a baseline labelled in the same session, by an amount not yet established. It did not make reports complete. Missing comparisons, dropped request parts and grounded but wrong figures remain. The comparison failure lies in retrieval in two of three queries, and in the third in how the writer groups evidence (Section 6.4). Run-to-run noise now limits what the current test design can resolve.

The contribution is a disciplined combination of known techniques, not a new technique [9]. Its regime is prompted 9 to 12B models on one consumer GPU. The evidence-first attribution methods read for this project (Attribute First, SEMQA, GenerationPrograms) report prompted results only for frontier or 70B models and tested only fine-tuned variants at small scale [10]; ALCE's prompted 7 to 13B results above are the motivation for applying them here. No wider literature search was run for this paper. The contribution has four parts: (a) a defect audit and a reading versus writing diagnostic on local models; (b) a compiled writer in which code owns quotes and source numbers; (c) an evaluation record, with decision rules fixed in advance for most experiments, that includes failed and inconclusive results; and (d) a gap analysis against the first era's open challenges.

## 2. Setting

### 2.1 Hardware and serving

All second-era results come from one consumer GPU and one serving stack. The card is an RX 9060 XT [6] with 16 GB of memory, running one model at a time [5]. Models are served by Ollama through its native `/api/chat` endpoint; records through 2026-10-26 state version 0.40.9 [11]. Under point 7 of the project's Model Evaluation Standard (Section 2.3), a dense model above about 12B parameters is discarded on throughput alone: gemma4:12b measured 32.2 tokens per second, devstral:24b 18.4 to 19.0 and mistral-small3.2:24b 19.3, against 62.7 for gpt-oss:20b (MXFP4 quantization) and 86.2 for nemotron-3-nano (a hybrid architecture). The active parameter count of a local mixture-of-experts model does not reduce its memory cost, since every expert stays resident [6].

### 2.2 Models

Table 1 lists the models. gpt-oss:20b was the first-era default and baseline. On 2026-10-25 it was ruled out as baseline because of hidden reasoning cost, no true off switch and high run-to-run variance, and no replacement has been designated [11]. The second-era tests used ornith-1.5:9b and gemma4:12b, which the Default Model page lists as the two leading candidates [11]. Roadmap point 7 records gemma4:12b as disqualified on throughput [6], and no source reconciles the two records, so its results below are those of a second test model, not of a default candidate. It was kept because the project's probe rule asks for the default model plus at least one other, and with no default designated the two listed candidates fill that role, as the W4 plan states [12]. Thinking controls were raw-tested per model, because a flag's name is not evidence of its effect: a boolean false sends gpt-oss no reasoning instruction, so it runs at its default level [5], and its levels are named in the model card [13].

**Table 1.** Models reported in this paper. Size and served name as recorded.

| Model (Ollama tag or name as recorded) | Size | Thinking in the runs reported | Role in this paper |
|---|---|---|---|
| ornith-1.5:9b | 9B, 6.6 GB on disk [11] | Boolean control, off in the diagnostic [11], [5] | Second-era test model; every live W-series run (Section 2.4) [14]; strongest reader-writer combination in the diagnostic [5] |
| gemma4:12b | 11.9B dense, 8.0 GB [6], [11] | Boolean control, off in the diagnostic [11], [5] | Second test model (A/B, diagnostic, W4 evidence sets); disqualified on throughput [6] |
| gpt-oss:20b | 20B, MXFP4, 13 GB [6], [11] | Levels only, no off mode [5] | First-era default and baseline; superseded [11]; machine second labeller in the audit [7] |
| MiMo-V2.6-Distill-Qwen-9B | 9B, 10 GB [11] | Off [5] | Diagnostic only |
| Tongyi-DeepResearch-30B (IQ3_XS) | 30B, IQ3_XS quantization [5] | No off switch [5] | Diagnostic only |
| Marco-DeepResearch-8B | 8B [5] | No off switch [5] | Diagnostic only |
| AstaBrief 8B | 8B [5] | Own template, no thinking [5] | Diagnostic, writing only (not a reading model) |

### 2.3 Model Evaluation Standard

Every model verdict follows a seven-point standard in the project Roadmap [6]: (1) prove by a raw API request that the operating mode reaches the model; (2) isolate the candidate as the only variable; (3) state the serving backend and version; (4) corroborate a discard with more than one run; (5) keep a verdict changelog; (6) discard a candidate that cannot serve the ~16K-token context floor; (7) discard a dense model above about 12B on throughput.

### 2.4 Experiment discipline, statistics and labelling

Second-era changes were run as a numbered series of work items, W1 to W10, each with a plan file in the repository that states the change, the measure and the bar [15]. Most experiments fixed their bars before any output was read; the exceptions, the post-hoc writer arms (Section 6.1) and the W1 to W3 code fixes, which had no held-out set, are marked where reported [16], [15]. How far a freeze can be checked by an outsider varies, and Table 5 records it per experiment. A public commit of the plan precedes the result for W8, W8b, W4's Amendment 1 and the A/B protocol [6], [17]. The W4 Step A and W7 plans entered git with their labels or result, so their sha256 freeze lines are author-attested [6], [12], [18], as are the probe bars [19]. Per-row outputs are in the repository except where a page says they stay local; the W6 and W7 replay snapshots and the scope-disclosure probe counts are not committed.

Proportions carry Wilson 95 percent intervals over the stated unit [20], [21], and the W8b sign test is one-sided, ties dropped [14]. Units such as sentences are nested in reports and papers, so unit-level intervals are optimistic where that nesting is not modelled.

All labels so far are by an LLM labeller (Claude), working to written rubrics and blind to model and run where the plan states it [21], [12]. The writer A/B labeller was blind to model and seed but, in effect, not to arm, because a compiled report's format is visible [16]. The user's role has been spot-checking only: the project owner reviewed 20 audit findings (10 random severity 3, 10 random severity 1 or 2) and agreed with all 20 [7]; a spot-check was requested for W4 with no result recorded, and the W7 spot-check is pending [12], [18]. A machine second labeller (gpt-oss:20b) re-judged a sample in the audit [7]. No result in this paper has been fully labelled by a human, and full manual labelling by a human is planned for a later stage (Section 10). Script-counted results, such as unsupported figures, invalid citation ids, distinct papers, seconds and check firings, need no labeller.

**Table 2.** Glossary of project terms.

| Term | Meaning |
|---|---|
| W1 to W10 | Numbered second-era work items, each with a plan file in `eval/writer_defects/` [15]. W1 detects Spanish comparison requests, W2 removes duplicate section headings, W3 tightens a cross-source check, W5 retires it [15], [22]. |
| c2, c3, c4 | Comparison queries: semaglutide versus naltrexone for alcohol use disorder; Iceland versus Ireland after 2008; sugar taxes in Mexico versus the UK (asked in Spanish) [19] |
| Facet | One sub-topic of a request in the model-written research plan, with its own questions and entity [23] |
| Unit | One writer call: the overview, or one facet's short paragraph [8], [20] |
| Model-written unit | A labelled sentence, bullet or table row written by the model; code-rendered quotes are excluded [20] |
| Fallback | A failing sentence replaced by a verbatim quote it cited [8] |
| A0 to A4b | Writer A/B arms: A0 shipped writer; A1 prompt rules; A2 prompt with schema-restricted citation ids; A3 compiled; A4 compiled, best of three drafts; A3b, A4b the same after a post-hoc prompt fix [20], [16] |
| ON, OFF | The two arms of a change test, with and without the change [14] |
| A/A pair | Two runs of the same arm on the same frozen plan, to measure run-to-run noise [14] |
| Step A, B-retrieval | W4 stages: offline labelling of saved quotes for comparable pairs; live retrieval runs with targeted questions [12] |
| Skeleton replay | Compiling a worst-case report in which every unit is a verbatim quote, then running the model-free checks on it [24] |
| Reader notes | A mandatory "Reader notes (automatic, unverified)" block that lists check messages as hints [7], [25] |
| Severity 3 | A defect that would mislead a scientist acting on the claim [21] |
| `delegate_tasks`, `facet_unanswered`, `drop_years` | The Planner's delegation tool; the model check of which plan questions no kept quote answers; the code that removes years from search questions [26], [23] |

## 3. Era 1: The Free-Form Agent

This section condenses the first-era whitepaper [1] and is history: the counts below are those of that time unless a later source is named.

### 3.1 Architecture

The first-era agent was a three-tier delegation hierarchy. A Planner delegated to two search specialists (WebSearcher, AcademicSearcher) and two analysis specialists (DocumentAnalyzer, DataAnalyzer). FindingsWriter and Builder were dispatched by the completion-check system in a fresh context, and a PeerReviewer reviewed each output with one corrective re-dispatch [1]. The Planner had no file-writing tool, so it could not write the findings or the report itself. The whitepaper states the principle as "rather than instruct a role not to do something, remove its ability to do it" [1].

### 3.2 Model search

The model pool in this regime proved thin. The bake-off has now tried more than 27 candidates against the real multi-agent roles [27]; at the time of the whitepaper the count was 21, and gpt-oss:20b was the only one with a full pass on both live benchmarks [1]. Serving bugs looked like model failures. Ollama's native `think: false` dumped Qwen3's raw reasoning into the answer while vLLM served the same model cleanly, so early Qwen3 verdicts are flagged as likely polluted [1]. This is why point 3 of the Standard requires the backend and version beside every verdict [6]. The dominant small-model failure was narrating a tool call as text instead of making it: Phi-4 14B made zero real tool calls in nine attempts, and hermes3:8b passed a smoke test, then fabricated system-error text under the real prompt [1]. The pattern recurred in the second era: ornith-1.5:9b passed 5 of 5 isolated tool-call checks and then, in the free-form loop, produced a 77-word draft citing none of 18 fetched sources [28].

MAST attributes 13.2 percent of multi-agent failures to Reasoning-Action Mismatch [29], and Huang et al. report tool success rising from 13.9 percent at 3B to 96.6 percent at 14B on a narrow invoice task [30]. Their 14B threshold sits just above this card's 12B throughput ceiling, which is context for a capability floor, not a prediction for open-ended research.

### 3.3 Enforcement by checks

Prompt fixes did not hold, so enforcement moved into code. Each first-era failure was first addressed with a prompt fix, and each prompt fix was falsified by a live run before a structural fix replaced it [1]. The result was a bank of 27 pure-function checks at the time, 10 completion and 17 grounding checks, evaluated in two tiers with the first match winning [1]. The bank developed its own failure mode. A check near the top of a first-match queue could starve every check below it for a run's whole retry budget, and a 2026-07-24 to 07-31 incident chain found eight real instances, two of them by a standing audit test, before a shared cap fixed the class [26], [1].

The lesson recurred after the whitepaper. On evidence-only runs, the rule against research was one prompt sentence ("Do NOT call delegate_tasks"), and the Planner ran 5 `delegate_tasks` calls and 11 web searches on a run meant to use fixed evidence. The rule is now enforced in the tool quota code, and the Architecture page records the lesson as "A prompt sentence is not enforcement" [26].

### 3.4 Fine-tuning and ablation

Fine-tuning fixed its target and exposed a worse failure. A LoRA on Qwen3-4B aimed at a research-then-stall pattern raised held-out passes from 6 of 8 to 8 of 8; live, the stall disappeared, but 0 of 8 final citations had been fetched [1]. A later combined round was also disqualified live, and fine-tuning is now parked [1], [6]. A small ablation, motivated by Jwalapuram et al.'s warning against complexity added without verified causal contribution [31], [32], found two mechanisms load-bearing: `force_whole_rebuild`, which breaks a loop in which the same completion problem repeats, and `no_progress_guard`, which stops unproductive retries from using up a run's time budget. Disabling them cut the mean score from 0.75 to 0.25 and 0.125 over 3 and 2 runs [1], [32], which is suggestive evidence only.

### 3.5 What the first era left

Two conclusions carried into the second era. First, coverage, grounding and synthesis are separate properties: gpt-oss:20b could produce grounded output while abandoning the harder half of a query, and Ornith-1.0 researched well and then failed to write [1]. Second, the architecture was reactive. Every mechanism fired after a problem had been generated, and the whitepaper concluded that below some capability floor no downstream checking produces a usable result [1]. Whether the checks caught the defects that matter was still an assumption, and the next step was to measure it.

## 4. Diagnosis: Where the Defects Come From

### 4.1 Report defect audit

The audit showed that defects were common and severe before the redesign. Ten finished reports were audited against a protocol written before any of them was read, with a fixed defect taxonomy and a three-level severity scale [7], [21]. The ten reports held 99 defects, 21 of severity 3, and every report contained at least one severity 3 defect (95 percent interval 72 to 100 percent) [7]. Unsupported claims were the largest severe class (16 defects, 7 of severity 3, in 9 reports). Internal contradictions (9 defects, 3 of severity 3), unanswered question parts (6, 3) and relevant saved material left out (6, 3) were next [7]. A source saying congestion pricing would cut costs to $57 billion from $79 billion was reported as cutting them by $57 billion. A drug dose matched only a "5.4 million patients" statistic. Two claims stated the opposite of their own cited source, and Finland's 2025 index score was set against Estonia's 2022 score [7].

The existing checks did not protect the reader. Of four check firings verified, one was a real catch and three were false alarms, one of which held a run for about 30 minutes. No severity 3 defect was flagged by any check, and the scorer passed a report with no inline citations as clean [7]. The page calls this "a sample of four firings, not a rate" [7]. The pattern held on a fresh sample: eight reports drawn by a fixed rule and labelled before any detector ran held 59 defects, 14 of severity 3, with 7 of the 8 affected, and comparisons on mismatched measures were a severity 3 defect in 5 of the 8 [7]. That validation set has had no human review.

The counts are possibly lower bounds, by a non-independent adjudication. The blind machine second labeller agreed with the first labels on 28 of 40 claim-source pairs (kappa 0.40). After adjudication, which the first labeller performed, the first labels were right on 32 of 40 and the second on 36 of 40 [7]. The user's 20 of 20 agreement (Section 2.4) came from a sample weighted to severe findings and has a 95 percent Wilson lower bound, computed here, of 0.84.

### 4.2 Reading versus writing

A second diagnostic separated reading from writing. Twelve setups were graded on reading ten open-access papers (101 keyed questions, whole paper in context). All thirteen wrote reports from ten findings files that were true by construction, so every writing defect belonged to the writer; the thirteenth, AstaBrief 8B, is not a reading model and its reading was not graded [5]. The bars were fixed in advance: reading was a bottleneck above 20 percent wrong or invented answers, writing above 10 percent defective units [5]. The two stages differ in instrument as well as bar: reading is keyed question answering on a whole paper, writing is unit-level defect labelling. No setup failed the reading bar, and no setup was shown below the writing bar. The lowest writing rates were 10.3 percent (gemma4:12b at its largest context) and 10.9 percent (ornith-1.5:9b, 30 of 274 units) [5]; a Wilson interval computed here for ornith's 30 of 274 is 7.8 to 15.2 percent, which contains the bar.

In one same-family pair, writing quality did not follow reading quality. ornith-1.5:9b answered 95 of 101 questions correctly and wrote at 10.9 percent, while MiMo-V2.6-Distill-Qwen-9B answered 94 and wrote at 17.0 percent [5]. Adjacent rows are not distinguishable [5], so this is one pair, not a law. An explicit reasoning level removed all 19 empty answers from gpt-oss and raised reading from 74 to 90 correct, while writing went from 15.4 to 20.5 percent defective [5]. A model trained for cited report writing was unsafe under strict evidence: AstaBrief 8B produced about 39 percent defective units (251 of 650, counted by section), 46 of severity 3, including fabricated citation keys and URLs [5]. Relative to the pre-set bars, writing produced more defects than reading.

### 4.3 First pipeline-path comparison

The stage-graph evidence path, introduced as a side prototype, already removed most invented figures from the old writer's output. On two English queries with one run per cell, no figure in any finished report was absent from every source [28]. The old writer still misattributed: ornith's 1,732-word report cited 19 of 24 sources but attached several figures to the wrong source number, and gemma's repair loop did not converge in 20 minutes [28]. Planning errors resisted simple fixes: four duplicate-facet removal methods were tried on 21 saved plans and none was kept, because embedding similarity could not separate a 0.92 duplicate from a 0.93 legitimate pair and a prompt rule cut facets from 77 to 66 without discrimination [28].

### 4.4 What the diagnosis concluded

The evidence pointed at the writer, and at a fix that did not depend on the model policing itself [7], [5]. That conclusion has a bound. Seven of the ten audited runs reused saved evidence, so retrieval failures were under-sampled by construction [7]. Section 6.4 shows that, once the writer was redesigned, the comparison failure lay upstream in two of three queries, which is the arc of this paper, not a reversal of it. The redesign follows from this diagnosis and from the published attribution literature [10].

## 5. Era 2: Attribution by Construction

### 5.1 Design rationale

The literature already favoured fixing evidence before prose, and it had measured the costs. The project's literature review read ten papers on attribution, planning, constraints and evaluation in full and drew its design from them [10]. Attribute First selects verbatim spans before generating, which made citations about 45 times shorter and roughly halved human verification time, at the price of extra calls and latency [33]. SEMQA's semi-extractive answers were verified more than twice as fast per word, with slightly lower fluency [34]. GenerationPrograms raised attribution F1 by 20 to 39 points over ALCE with GPT-4o, and re-sampling only failing operations was cheaper than reranking whole outputs [35]. These prompted results come from frontier or 70B models [10]. Jwalapuram et al. found that the one architecture to win decisively in their study was a deterministic, code-driven pipeline with explicit role decomposition, although they studied closed-context reasoning, not tool-heavy workflows [31], [32].

Planning needed care as well, and two kinds of plan must be kept apart. The papers read concern content plans for writing from given sources: a 3.8B model's own plans hallucinated about as often as its summaries [36], while removing unanswerable blueprint questions raised attribution by 7.09 points [37]. That supports making the verified evidence table the writer's content plan [10]. They say nothing about the research plan, the facets and questions written before retrieval, which in DeepDelve is still a model output. Constraints should be narrow: format effects are model- and task-dependent and noisy [38], combining tools with a JSON schema dropped tool invocation to 0 percent for every open model tested, including GPT-OSS-20B [39], and a hard schema raised validity from 61.5 to 100 percent while lowering accuracy from 19.7 to 11.0 percent [40]. A grep of DeepDelve's code, recorded in the literature review, found no call that combines a JSON schema with tool availability [41]. Prompt-level levers exist but are shown on short tasks and mostly large models [42].

Citing only fetched pages is now a recommended direction: Rao et al. name restricting URL emission to actually visited pages as one of the two most pressing directions, and in their preliminary experiments gpt-5-nano called a URL-check tool and then ignored it [3]. Removing the capability is stronger than handing the model a verdict it may ignore.

### 5.2 Stage-graph pipeline

The pipeline makes search, fetch and quote ranking code. Its docstring describes it as "plan -> gather -> extract -> evidence table. No report writing." [23]. A planning call writes facets and questions (re-run once if a named entity is missing). Code then searches and fetches, and the extractor runs "BM25 pool -> CPU cross-encoder -> filters -> specificity rerank -> keep top" with no model in the ranking [23], [28]. The remaining model calls are one judge call per facet, the `facet_unanswered` check, and a question reformulation step in later search rounds [23], [12]. Jurisdiction and entity filters decide whether a page or sentence belongs to the country a facet asks about [43], [18]. Each kept quote matches its source after a normalisation that keeps only ASCII letters, with offsets recorded when located [23]. Even here a prompt rule failed: the planner ignored a "no dates" instruction, so code now strips years from its questions [23]. When the pipeline's evidence feeds a report, delegation, search and fetch are refused for the whole run [25], [26]. Figure 1 shows the flow.

**Figure 1.** Era-2 flow. Each box is marked as a model call or code.

```mermaid
flowchart TD
    Q["Request"] --> P["MODEL: research plan (facets, questions)"]
    P --> S["CODE: search and fetch"]
    S --> X["CODE: extract (BM25, cross-encoder, filters, rerank)"]
    X --> J["MODEL: judge per facet; facet_unanswered; reformulation in later rounds"]
    J --> E["CODE: evidence table (verbatim quotes, offsets, source ids)"]
    E --> U["CODE: build units (overview, one per facet)"]
    U --> D["MODEL: draft sentences, best of N"]
    D --> V{"CODE: lexical checks against cited quotes"}
    V -- "fail" --> R["MODEL: one repair"]
    R --> V2{"CODE: checks again"}
    V2 -- "fail" --> F["CODE: verbatim fallback quote"]
    V -- "pass" --> W["CODE: render report, quotes, numbers, gaps, sources, HTML"]
    V2 -- "pass" --> W
    F --> W
    W --> C["CODE: completion checks, advisory, into reader notes"]
```

### 5.3 Compiled writer

The compiled writer limits the model to short sentences checked by lexical rules. Code renders the headings, verbatim quotes, citation numbers, gap statements and the source list, and the model writes only connecting sentences: the overview and one short paragraph per facet [20], [8]. The loop, from the module's docstrings [8], is:

```
for unit in [overview] + facets:              # quotes of that unit only
    for i in 1..N:                            # N = 1 (A3, A3b) or 3 (A4, A4b)
        draft = model(unit quotes, question)
        keep the draft with fewest defects
        if check(draft) is clean: break       # first clean draft wins
    if defects remain: repair = model(best, defects)   # one repair
        keep the repair only if it has fewer defects
    replace each still-failing sentence by a verbatim quote it cited
    if nothing is left: use the unit's most request-relevant quote
render headings, model sentences, quote bullets, gaps, sources
```

A sentence may not cite a source outside its unit's quotes, state a number of two or more digits that none of its cited quotes contains, or introduce an abbreviation or capitalised name the quotes lack [8]. Numbers are compared as digit strings, so separators are ignored ("10,000" equals "10000") and single digits are ignored; names are runs of two or more capitalised words, so capitalisation is the only signal [8]. A sentence may also not frame a quoted figure with a different preposition or scale word, drop a hedge while adding a causal verb, or state a status older than the unit's newest quoted year [25]. Each rule targets an audit defect: the preposition rule answers the "to" versus "by" congestion case, and the status rule answers stale trial status [7].

These rules are lexical. They do not test entailment, polarity or the relation between two entities, so a number-free sentence can still contradict its quote. The module states that "a report can be unverified-fluent at worst, never unsupported" [8], but on clean input 4.4 to 5.0 percent of model-written units in the best compiled arms were still labelled defective (Section 6.1). GenerationPrograms instead checks that each operation's output is entailed by its inputs [35]. Of the entailment checkers tested, a small NLI model was at chance, and MiniCheck, at AUROC 0.81 on 22 LLM-labelled bad pairs, flagged 8 of 57 supported claims at a 0.1 cutoff, too noisy to block a run; it stays opt-in and advisory, unused by the writer [44], [6], [41]. Every report ends with a mandatory reader-notes block worded as hints [7], and an HTML version links each quote to its highlighted span in the saved source [25]. For comparison requests, the writer prints "Comparison asked for: figures are listed per side; no like-for-like comparison was verified." [8], a word match, not a comparison check (Section 6.4). The model therefore owns no source number and cannot state a multi-digit figure that its cited quotes lack.

### 5.4 Relation to prior methods

Each component comes from a cited source. The format, verbatim quotes with source ids plus model-written connectors, is SEMQA's semi-extractive answer [34]; selecting spans before writing follows Attribute First [33]; choosing among several drafts with a cheap verifier follows ALCE's reranking [2]; and repairing only the failing part follows GenerationPrograms [35], a connection the literature review already draws [10]. What differs is fourfold: code, not the model, renders quotes and citation ids; the verifier is lexical, not an entailment model; a sentence that still fails is replaced by a verbatim quote; and the models are prompted 9 to 12B models on one consumer GPU.

### 5.5 What happened to the checks

With verbatim quotes as ground truth, the checks themselves became testable. The redesign sorted checks into four classes with one policy each: satisfied by construction (asserted as invariants), fixable by rendering in code, statistical (false positives measured on pure quotes), and needing research (rendered as a visible "not covered" caveat) [24]. A skeleton replay from 25 saved evidence directories began with 14 of 25 clean and ended with 25 of 25; the causes "were all inconsistencies between the checks and the pipeline's own quote verification, not model behaviour" [24]. The replay covers only model-free checks [24]. On compiled runs, failing checks are advisory and go into the reader notes [25]. The current bank has 15 completion and 18 grounding checks, 33 in all, counted in the code at commit 25d7685 [45].

### 5.6 Language and style

Quotes stay verbatim in their source language, and the structural checks (an identifier outside the allowed set, a figure absent from the quotes) do not depend on English [10]. Haussmann found that translated planning scaffolds did not carry across languages [46], which supports not translating planning scaffolds. The four meaning rules, however, use English word lists, and the code notes that other languages pass them silently [8]. An academic style renders numbered markers with a References list [47].

### 5.7 Reusing this work

The second-era code is on the `writer-redesign` branch, not merged; this paper describes commit 25d7685. After installing the package (`pip install -e .`), a compiled report takes two steps [25], [23]:

```
# from src/: build the evidence table
python -m pipeline.run "<query>" --model <ollama-tag> --out <dir>
# from the repository root: write the compiled report
python src/app.py --prompt "<query>" --pipeline-evidence <dir> --writer-mode compiled
```

The TUI offers `/writer-mode` and the API a `writer_mode` field, and the compiled path is Ollama only [25]. The evidence stage defaults to the configured model [23], which in a fresh install is the superseded `deepdelve-gpt-oss` [25], [11], so pass `--model`. To reuse the writer alone, take `src/writer/compiled.py`: its flow is `evidence.json -> build() -> compose() -> render()`, and the model call is injected as `llm(prompt, schema, temperature, seed)`, so the module tests offline [8]. Its input is a pipeline evidence table: facets in plan order, verbatim quotes per facet and source, and each quote's offsets in the saved page [8], [25]. Every live W-series result here used ornith-1.5:9b [14], and the A/B also used gemma4:12b [16]. Cost is partly measured: the W8b OFF arm's median pipeline time was 101.5 seconds on this card, with the plan precomputed and the writer excluded [14], and A4b took about 1.5 times as long as A3b [16]; writer time, model calls and memory per live report were not measured.

**Table 3.** Era 1 versus Era 2.

| Aspect | Era 1: free-form agent | Era 2: pipeline and compiled writer |
|---|---|---|
| Who searches | Model agents (WebSearcher, AcademicSearcher) [1] | Code search and fetch after a planning call (re-run once if a named entity is missing) [23] |
| Who selects evidence | Model agents (DocumentAnalyzer, DataAnalyzer) [1] | BM25 and cross-encoder in code, one judge call per facet [23] |
| Who writes figures and citations | FindingsWriter and Builder (models) [1] | Code renders quotes and source numbers; model sentences checked by lexical rules [8] |
| How a defect is caught | Checks after the fact, first match wins, rewrite dispatched [1] | Invariants by construction, checks advisory, reader notes [24], [25] |
| Model calls | Every role is a model agent loop [1] | Research plan; judge per facet; `facet_unanswered`; reformulation in later rounds; per writer unit N drafts plus one repair [23], [12], [8] |
| Check count | 27 at the time [1] | 33 now, cross-source check retired [45], [22] |
| Status | Main branch | Side branch `writer-redesign`, not merged [6] |

## 6. Experiments

Table 5 lists the second-era tests with their bars, results and freeze evidence. Labelled results carry the limitation of Section 2.4; script-counted results do not.

### 6.1 Writer A/B, stage 1

The first test asked whether the compiled writer produces fewer defective claims than the shipped writer without lowering coverage, on the true-by-construction findings sets of Section 4.2 [20]. Defects were counted over model-written units only, a rule fixed in advance so that pasted quotes could not lower the rate by dilution [20]. To pass, an arm had to be below 15.4 percent and below its own A0, with zero fabricated citations, no coverage drop and no more severity 3 defects than A0, on the pooled three seeds [20].

ornith's baseline is unstable. In the diagnostic its shipped writer scored 10.9 percent (30 of 274 units, seed 42); in the A/B, with the same script, prompt, findings sets, temperature, context and thinking setting, A0 scored 24.9 percent (69 of 277, seed 0) [16], [5]. Unit counts agree, and only the seed and the labelling session differ; which of the two caused the shift is not established [16]. The cleanest writer evidence is therefore within one session and in one deterministic count. Seed 0 of the registered arms, A0 to A4, was labelled together, and there ornith's registered compiled arms scored 12.5 percent (A3) and 9.3 percent (A4) against 24.9 percent for A0; both met rule 1, with intervals overlapping the threshold [16]. Absent figures, which need no labeller, occurred in 5 of ornith's A0 reports and in none of the compiled ones [16]. Invalid citation ids were zero in every arm, baseline included, so they are no contrast [16].

The headline rates come from post-hoc arms. The first compiled result was a prompt bug: 17 of gemma's 21 A3 and A4 defects came from one overview sentence, and A3b and A4b were designed after seeing seed 0 [16]. They were labelled later, in separate packet sets, and scored 5.0 percent (2.0 to 12.2) and 4.4 percent (1.7 to 10.8) for ornith, below the 15.4 percent threshold [16]. The defects left in compiled reports were meaning-level: a dropped hedge, a missing note that no significance test exists, cited work presented as the study's own, a limitation presented as unanswered, and merged text and table figures [16]. Seed-1 compiled reports identical to their seed-0 twin inherited its label, and 9 of 10 A3b and 4 of 10 A4b reports were identical, so A3b's interval rests on about 11 distinct reports, not 20 [16]. That pooling departs from the protocol's three-seed rule; the protocol's labelling plan allowed labelling seed 0 alone, but does not provide for inherited labels [20]. Units are also nested in 10 papers, so these intervals are too narrow [16]. The registered verdicts stand: gemma's A3 and A4 (30.9 and 31.1 percent) failed rule 1, and after the fix gemma showed no clear gain, at 13.5 percent (8.4 to 21.1) against 14.6 percent (11.6 to 18.2) [16]. Stage 1 is thus passed for ornith on LLM labels, by a labeller not blind to arm and of the same model family that helped write the code; the planned human labelling is the resolution (Section 10).

The prompt-only arms reached low defect rates by saying less. A1 and A2 scored 2.1 and 2.5 percent for gemma and 6.5 and 1.0 percent for ornith, with about half the words, and a keyed-number recall proxy fell from 78 to 71 and 60 percent for gemma and from 100 to 87 and 92 percent for ornith, so both failed the coverage rule [16], as ALCE's copying baseline scored 99.4 on citation quality with fluency of 20.8 [2]. Safety also has a cost in the compiled arms: 23 to 35 percent of ornith's writer units fell back to verbatim quotes [16]. The blinding script removed only code-rendered quote bullets, gap bullets and the source list [48], so fallback quotes stayed in the labelled text, and the records do not say whether the labeller counted them as units: the compiled rate is either partly diluted by verbatim text or a rate among sentences that passed the checks. The compiled arms also bundle a narrower per-unit task with a replace-on-fail filter, and no arm isolates either from code-owned citation, so the evidence supports the package, not one component. Clean single-paper input is easier than real evidence, and stage 2 has not been run.

### 6.2 Scope and coverage probes

Five probes tested add-ons for faults seen in a live smoke run, and none of the five add-ons was kept [19]. A model scope judge failed in opposite directions: ornith flagged 4 of 32 out-of-scope rows pointwise, while gemma flagged 300 of 308 rows that were in scope. A deterministic scope-disclosure rule reached a precision of 0.19 (27 of 139) against a bar of 0.80. In the coverage probe, the existing `facet_unanswered` call (0.826 and 0.913) beat a new answerability prompt (0.739 and 0.826). Overview slots gained +0.084 and +0.052 against a bar of +0.10 and were reverted. A source-figure rule fired 6 times with a precision of 0.33 [19]. The live run behind that last probe cited "117 pounds of CO2 per therm", about ten times the true 11.7, and it was grounded and passed the automatic run checks [19].

### 6.3 Offline fixes (W1 to W3, W5 to W7, W9, W10)

A check with no real catches was retired, and that counts as a result. On 54 saved reports the cross-source contradiction check fired 29 times under old code and 18 under tightened rules, and all 29 hits were labelled junk, partly blind, with 0 real [15]. Live on 2026-09-30, 12 of 13 hits were junk and never converged. After retirement, a skeleton replay of 45 reports showed 0 errors and 0 checks fired [22]. Two retrieval filters were losing evidence upstream of the writer. The pronoun "us" had been read as the United States, and the fix dropped 0 positives on a 17,565-sentence sheet with 150 positives while recovering 26 pages, 15 of them for c3 [43]. An entity-silent sentence rule (W7) passed narrowly: added rows were on topic at 0.816 (Wilson interval 0.764 to 0.859) against a bar of 0.80, and its second bar, added at least as often as removed, passed by 209 to 207, a margin inside labeller error [18]. W7 is kept provisionally, pending the user spot-check. Smaller fixes covered a Spanish comparison pattern and duplicate headings [15] and the numbered academic style [47]. A caption filter (W10) was dropped because naming both sides of a comparison is not comparing them [49].

### 6.4 Comparison probe (W4)

None of the 36 graded compiled reports for three comparison queries compared the two sides it was asked to compare [19]. That count is the firmer result; its causal attribution, at n = 3 queries, is not. Step A labelled 478 saved quotes from 18 evidence sets for comparable pairs [12]. Table 4 gives the result per query. For c3, every pair was the unemployment peak, Iceland's in 2009 against Ireland's in 2012, which the rubric accepts as peak against peak [12]. In 3 of the 5 c3 sets with a pair, the two quotes never reached one model call, and the likely reason is the unit design, not retrieval: a facet unit sees only its own facet's quotes, and the overview adds only quotes naming both sides plus each facet's two most relevant quotes [8], [12]. In the other 2, both quotes reached one call and the report still did not compare [12]. A retrieval arm with targeted questions, run live 8 times, found no pair for c2 or c4 [12]. One writer-side cause is untested: a comparison often needs a derived figure, such as a difference, and the rule against multi-digit figures absent from the cited quotes would reject it. Before a fix made after the probe, the comparison line printed only when no sentence cited two facets, so it appeared in 1 of 18 reports while grading found 0 comparisons; it now prints on every comparison request [12], [8].

**Table 4.** Comparison probe per query (W4) [12], [19]. 36 graded reports from two batches (12 and 24) [12].

| Query | Evidence sets | Sets with a comparable pair | Pair reached one model call | Targeted retrieval (4 runs) | Stage attributed |
|---|---|---|---|---|---|
| c2, semaglutide vs naltrexone | 6 | 0 (1 lenient) | n/a | Both halves found, never in one run | Retrieval |
| c3, Iceland vs Ireland | 6 | 5 (2 distinct pairs) | 2 of 5 (no comparison made); 3 of 5 never | Not run | Writer (2 sets) and unit design (3 sets) |
| c4, sugar tax Mexico vs UK | 6 | 0 | n/a | No UK change found; Spanish questions, language untested | Retrieval |

### 6.5 Scholarly search (W8, W8b)

Scholarly search showed a possible gain that could not be separated from noise, and it failed on latency. W8 failed because its URL-share metric counted the same paper twice (DOI against publisher link) and could not separate the effect from planner variance [50]. W8b froze the planner per pair, added two A/A pairs and committed its scorer before 36 runs [14]. ON cited more distinct peer-reviewed papers in 9 of 10 untied pairs (one-sided sign test p = 0.011, median +2.0). The pre-registered noise rule compared that median with the largest A/A difference; the two OFF-arm A/A pairs differed by 1 and 6 papers, so the rule returned inconclusive [14]. With two pairs, from the OFF arm only, the noise estimate is itself unstable, and the effect is unproven, not shown absent. Median pipeline time was 185.5 seconds ON against 101.5 OFF, +84 against a limit of +60, so the test failed and the change was reverted on 2026-11-23 [14]. The parts-answered bar was never labelled, because the latency bar failed regardless [14]. In W8, the clinical query c2 gained five distinct papers per run that web search did not reach [50], so the idea is unproven at this cost, not dead.

### 6.6 The live invariant

Across 48 live runs of ornith-1.5:9b on eight distinct queries, no compiled report contained a figure absent from the saved sources: 0 in 12 W8 reports and 0 in 36 W8b reports [50], [14]. This is an invariant check, not an experiment. The metric asks whether a figure appears in any saved source [14]; quotes are normalised substrings of saved sources [23]; and the writer refuses any multi-digit number missing from a sentence's cited quotes [8]. For multi-digit figures in model sentences the count therefore holds by construction, and it could fail only through single-digit figures, code-rendered text or a bug. There was no live control arm. The old writer on pipeline evidence also had no absent figures (Section 4.3), so the count credits verbatim evidence and the compiled writer jointly, and a grounded but wrong figure passes it (Section 6.2). Whether each figure sits in the source it is cited to was not script-counted on live reports.

**Table 5.** Experiment summary. Freeze evidence: "public" means a commit of the plan precedes the result; "attested" means the freeze rests on the author's record.

| Experiment | Date | Question | Pre-set bar | Result | Action | Freeze evidence |
|---|---|---|---|---|---|---|
| Writer A/B stage 1 [16] | 2026-10-26 | Compiled writer fewer defects, same coverage? | < 15.4% and < own A0, coverage kept | ornith A0 24.9% vs A3 12.5%, A4 9.3% (same session); A3b 5.0%, A4b 4.4% (post hoc, later session, duplicates pooled); diagnostic baseline 10.9%; gemma 13.5% vs 14.6% | Stage 1 passed for ornith on LLM labels, not blind to arm | Protocol committed before results [17]; A3b, A4b post hoc |
| Scope judge [19] | 2026-11-18/19 | Model flags out-of-scope quotes? | Pre-registered flag rates | Fails in opposite directions | Closed, code deleted | Attested |
| Scope-disclosure rule [19] | 2026-11-18/19 | Dropped year or place detectable? | Precision >= 0.80 | 0.19 (from uncommitted counts) | Not built | Attested |
| Coverage probe [19] | 2026-11-18/19 | New answerability prompt? | >= 0.75 and >= baselines | Existing call beats it | No new prompt | Attested |
| Overview slots [19] | 2026-11-18/19 | Answering quotes first? | +0.10 on both models | +0.084 / +0.052 | Reverted | Attested |
| Source-figure rule [19] | 2026-11-18/19 | Catch grounded but wrong rates? | >= 10 fires, precision >= 0.80 | 6 fires, 0.33 | Not built | Attested |
| Cross-source check, W3 and W5 [15], [22] | 2026-11-20/22 | Cross-source check useful? | None (no held-out set) | 29 hits, all junk | Check retired | Post hoc |
| Comparison probe, W4 [12] | 2026-11-22 | Comparison lost in writer or retrieval? | Pair counts, floor 20 | c3 pairs (2 distinct) never compared; c2, c4 no pair in 8 runs | No build | Step A attested; Amendment 1 public [6] |
| Pronoun fix, W6 [43] | 2026-11-22 | "us" misread as US? | 0 positives dropped | 0 dropped, 26 pages recovered | Kept | Plan, change and result in one commit [17] |
| Entity-silent rule, W7 [18] | 2026-11-22 | Admit country-page sentences? | Added ON >= 0.80; added >= removed | 0.816 (CI 0.764 to 0.859); 209 vs 207 | Kept provisionally, spot-check pending | Attested (hash in plan, committed with result) [6] |
| Scholarly search, W8 [50] | 2026-11-22 | More peer-reviewed sources? | Peer share raised in both pairs | Fail (duplicates, planner variance) | Redesigned | Public [17] |
| Scholarly search, W8b [14] | 2026-11-22/23 | More distinct papers, latency? | Sign test and median > largest A/A difference; <= +60 s | p = 0.011 (one-sided), A/A 1 and 6, +84 s | Reverted | Public [6] |

## 7. Gap Analysis

Measured against the first era's challenges, source numbers are now code-owned and completeness is the main obstacle. Table 6 adapts the Roadmap's gap table with evidence pointers [6]. It compares status across eras and is not a controlled experiment. Here fabrication means a citation id outside the evidence or a multi-digit figure absent from the cited quotes, and is used in that sense from here on.

**Table 6.** First-era challenges and their status now.

| First-era challenge | Status now | Evidence |
|---|---|---|
| Citation fabrication by small local models | Source numbers code-owned; multi-digit figures in model sentences restricted to cited quotes; effect on the audit's other severe classes (unsupported claims, contradictions, non-numeric misattribution) unmeasured | Construction rules [8]; absent figures in 5 ornith A0 reports, 0 in compiled arms [16]; invariant in 48 runs (Section 6.6) |
| Narrating instead of acting or writing | Mostly bypassed | Retrieval and assembly are code [6] |
| Prompt rules do not hold | Still true, now the design principle | Evidence-only rule, `drop_years` [26], [23] |
| Verification mechanisms fail in their own ways | Still real | Cross-source check, 29 hits, all junk, retired [15], [22] |
| Grounded but incomplete reports | Main obstacle now | 0 of 36 compare [19] |
| Single-run verdicts | Second main obstacle | Noise rule inconclusive in W8b [14] |
| Verification overhead unquantified | Still open | Latency failed W8b [14] |
| No small base model worth fine-tuning | Unchanged, parked | [6] |

Completeness fails at planning, at retrieval and at writing. In the audit, question parts were dropped in 6 of 10 reports, including the mechanism half of a psilocybin question and the consequences half of a 1918 influenza question [7]. The planner dropped Ghana from one query entirely [19], and no report made its comparison (Section 6.4). The Roadmap observes that most queries ask for a comparison, and the planner already writes one same-measure question per side, so planner changes alone would not close the gap [6], [19]. Section 6.4 splits the comparison gap between retrieval, the unit design and the writer, and the rule against unquoted multi-digit figures may also block derived comparison figures. Retrieved evidence also goes unused: relevant saved material was left out in 5 of 10 audited reports [7]. Zhan et al. report the same kind of underuse in large agents: small relevant clusters were ignored more often than large ones in every system, and later retrieval was used less [4]. Their backbone ablation, on one system and 20 queries, left these biases roughly unchanged between GPT-4o and GPT-5, and the authors attribute them to the workflow [4]. That is consistent with fixing underuse in code, by how quotes reach the writer, rather than with a larger model. DeepDelve has not measured such effects itself.

The second main obstacle is measurement. In W8b the noise rule returned inconclusive on a sign test that passed, and the Roadmap records that W4, W8 and W8b all ended fail or inconclusive partly because of noise, while each A/B costs GPU hours [6], [14]. Grounded is also not the same as correct: verbatim figures can come from the wrong period or scope, and conflicting figures within one report go unflagged [6]. In the CO2 case of Section 6.2, three other fetched sources gave 5.3 kg per therm, and only cross-reading caught the error, in one real case across 34 runs [19]. Gap statements raise a related problem. Joren et al. define context sufficiency as binary and name that binary label as a limitation; their best autorater judged sufficiency correctly on 93 percent of 115 items [51]. A binary "unanswered" verdict is therefore no safe basis for telling a reader that no evidence exists, and DeepDelve's gap lines speak only about the named quantity [41], [8]. Finally, nothing from the second era ships: the pipeline has lived on a side branch since 2026-09, and the default model, integration shape and merge are undecided [6], [11]. Pre-registration is only partly verifiable from git, and labelling time is itself a bottleneck [6].

## 8. Lessons

Nine lessons follow from incidents in one or both eras. They were learned on one GPU with small models and have not been tested elsewhere.

**Move the risky step out of the model instead of checking it afterwards.** After-the-fact checks flagged none of the audit's severe defects [7]. On controlled input, ornith's compiled arms had no absent figures where its shipped writer had them in 5 reports, and a lower defect rate in the same labelling session [16]. The live invariant is consistent with this, not evidence for it, since it holds by construction (Section 6.6). The general form is to ask, for each defect class, whether code can make it impossible before asking whether it can detect it. An untested hypothesis for adoption: measure your writer's model-written defect rate on true-by-construction input first, since here the compiled writer paid off only for a model well above the bar and not for one near it.

**A prompt sentence is not enforcement.** The Planner ignored "Do NOT call delegate_tasks" [26], and the pipeline planner ignored "no dates" [23]. In both eras the fix was to remove the capability in code [1], [26], [23]. A verdict handed to a model is not enforcement either: in Rao et al.'s preliminary experiments gpt-5-nano called a URL-check tool and ignored its result [3], and the fetched-only constraint they recommend is a capability removal.

**Measure defects before building fixes.** The audit and the diagnostic redirected the project from more checks to a different writer, and they cancelled a planned ten-report batch in favour of a smaller validation set [7], [5].

**Probe before building.** Most second-era probes failed their bars and none of them was kept [19]. The W4 probe moved attention from the writer to retrieval before any planner work started, and its Step A needed no GPU [12]. A failed build costs the build, its tests and its removal, as the reverted overview-slot and scholarly-search changes show [19], [14]; probe cost was not measured against build cost.

**Count the right unit.** W8 counted URLs and so counted papers twice [50], while defect rates counted only model-written units so that quotes could not dilute them [20]. The prompt-only arms show what a low rate can hide [16], and inherited duplicate labels show how a pooled interval can overstate precision (Section 6.1).

**Measure the noise floor before reading an effect.** In W8b two A/A pairs, four extra runs, kept a significant sign test from being reported as an effect; the pre-registered rule returned inconclusive [14]. Two pairs are too few to estimate noise well. More A/A pairs, and a comparison of the distribution of paired differences with the A/A distribution, would make such a rule more informative.

**A check needs its own validation, and retiring one is a result.** Starvation came from the check bank itself [26], the skeleton replay found check bugs, not model faults [24], and the cross-source check was retired with 0 real hits [15], [22].

**Grounded is not correct.** A verbatim figure can still be wrong by a factor of ten [19]. Provenance checks establish where a number came from, not whether the source was right.

**Test a model in its real role.** ornith passed isolated tool checks and failed the real role (Section 3.2), as hermes3:8b had in the first era [28], [1]. Evaluation in the real role, not in isolation, is the test that counts.

## 9. Limitations

**Labelling.** All labels so far are by one LLM labeller, with user spot-checks only, and no result has been fully labelled by a human (Section 2.4). The audit counts are possibly lower bounds, by a non-independent adjudication; the eight-report validation set has no human review; the W4 spot-check has no recorded result and the W7 spot-check is pending [7], [12], [18]. Full manual human labelling will be done at a later stage. Until then, every labelled number in this paper should be read as provisional.

**Sample sizes.** The audit covers 10 reports plus 8, the diagnostic 10 papers, the probes rows from one run, 5 folders (23 parts) or 33 to 34 saved folders, W4 and W8 3 queries, W8b 8 queries with 2 pairs each plus 2 A/A pairs, and the live invariant one model on 8 queries [7], [5], [19], [12], [50], [14]. Conclusions hold at those units, not at the report or sentence level.

**Design of the A/B.** ornith's baseline differs between two sessions with no established cause; the headline arms are post hoc, labelled in a later session and pooled with inherited duplicates; units are nested in papers; the labeller was not blind to arm; fallback units' place in the denominator is not recorded; and stage 2 inside the real loop has not been run [16], [48]. The diagnostic used single runs under heterogeneous conditions [5].

**Self-assessment.** The labeller and the assistant that drafted this paper belong to the same model family (Claude), and the author built the system under test, so self-preference cannot be ruled out. Per-row label files for the audit, W1 to W3, W4 and W7 are in the repository [21], [15], [12], [18]; the writer A/B labels stay local because the reports quote paper text [16].

**What the design cannot see.** The lexical rules miss contradictions, polarity and relations (Section 5.3), and derived comparison figures may be blocked (Section 6.4). Readability and usefulness to an end reader were not measured, although 23 to 35 percent of ornith's units on clean input ended as verbatim quotes [16]; the fallback rate on live evidence was not measured. Robustness to instructions planted in fetched pages is untested [24].

**Language and scope.** Everything is English except one Spanish query (c4) and one Spanish pattern fix [15], [12], and the four meaning rules are English-only [8]. Second-era results come from one GPU and one serving stack [11]. The project is solo and not peer reviewed [1], [9]. No default model is designated and the pipeline is not merged [11], [6], while the shipped README still names gpt-oss as the default [25]. Overhead is measured only as the W8b latency [6].

## 10. Future Work

The first priority is measurement. The Roadmap proposes a fixed evaluation set with verified reference answers, part-level grading and several runs per arm, so that a change can be proven against measured noise [6]. DeepResearch Bench is a published model for part of this: it scores report quality against reference reports and checks statement-URL support separately, and it found that agents differed little on quality but widely on citation accuracy [52]; its judges are proprietary, so it is a model, not a drop-in [52]. Full manual human labelling is planned for a later stage, replacing the current LLM labels with spot-checks; the Roadmap records writer A/B labelling as waiting on labelling time [6]. Future plans should be committed before running or labelling [6] and should use more A/A pairs.

The second priority is comparison-aware retrieval, in which the same measure is searched for each side and the search language follows a foreign country's side [6], [12]. A writer comparison step makes sense only once comparable pairs exist in the evidence [19]. Planner duplicates remain open after four failed removal methods [28], [24].

The third priority is a shipping decision, covering the default model, the integration shape and the merge, together with stage 2 of the writer A/B, which runs the winning arm inside the real loop on three to four full queries against the shipped writer on the same evidence [6], [16]. Planned robustness work includes an injection red-team test that plants instructions in saved sources and measures their survival through extraction, judge, writer and verifier [24]. A later scholarly-search attempt (W8c) would need a new plan and more pairs [14]. Fine-tuning stays parked [6].

## 11. Conclusion

On one 16 GB consumer GPU, moving evidence selection and citation out of a small model changed which failure dominates. Code now ranks and locates verbatim quotes and owns every source number, and the model writes only short sentences that lexical rules check against the quotes they cite. In 48 live runs of one model on eight queries, no compiled report contained a figure absent from the saved sources [50], [14], a property that verbatim evidence and the writer's rules guarantee together for multi-digit figures, with no control arm. On controlled input, the compiled writer removed the absent figures that ornith's shipped writer produced and lowered its defect rate in the same labelling session, from 24.9 percent to 12.5 and 9.3 percent, with post-hoc variants at 4.4 to 5.0 percent [16]. The same baseline measured 10.9 percent in an earlier session, so the size of the gain is open, and gemma showed no clear gain. Fabrication in the narrow sense, an invented source number or multi-digit figure, stopped being the main problem; whether the audit's meaning-level defects fell on live reports has not been measured. Completeness and measurement took fabrication's place.

The first era reached this point the long way. Every prompt fix was falsified by a live run before a structural fix replaced it. The check bank that grew instead fired only after a problem was written, could not rescue output below a capability floor, and starved its own lower checks when one near the top kept firing [1], [26]. Ten audited reports then held 99 defects, 21 of them severe, and no check had flagged a severe one [7]. The reading versus writing diagnostic found none of the 12 setups graded for reading failing the reading bar, and none of the 13 shown below the writing bar [5]: relative to those bars, the models did worse at writing about their sources than at answering questions on them. Attribution by construction applied the first era's own principle, remove a role's ability instead of instructing it, to evidence and citation. Because the audit under-sampled retrieval, the largest remaining gap later appeared upstream of the writer in two of three queries.

That gap is completeness. None of 36 graded compiled reports made the comparison it was asked for: for two of three queries no evidence set held comparable figures for both sides, and in the third the writer's units kept the pair apart or the model did not compare [19], [12]. A verbatim figure can also be wrong, and no provenance check can tell. Noise limits the measurement of fixes, and every labelled number here stays provisional until full manual labelling.

For others building agents on small local models, this is one project's evidence on one GPU and one serving stack, not a general proof. Section 8 gives a working order: make defect classes impossible before detecting them, treat a prompt sentence as a request, probe before building, test models in their real role, validate the checks, and run A/A pairs before reading an effect. Before adopting a compiled writer, measure the current writer on true-by-construction input; here it paid off only where the baseline was well above the bar.

The work that follows is therefore measurement and retrieval first: a fixed evaluation set with verified reference answers, part-level grading and several runs per arm that can separate a real change from noise, and retrieval that searches for the same measure on both sides of a comparison, because a report cannot compare what its evidence never contained. Once retrieval supplies comparable pairs, the writer will need a unit that sees both sides, and only then is another writer change worth testing.

## References

[1] G. Elles, "Engineering reliable local LLM agents: Lessons from building and evaluating DeepDelve (era-1 whitepaper)," DeepDelve project wiki, page Whitepaper-2026-08. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Whitepaper-2026-08 (accessed Nov. 24, 2026).

[2] T. Gao, H. Yen, J. Yu, and D. Chen, "Enabling large language models to generate text with citations," in *Proc. EMNLP*, 2023, arXiv:2305.14627.

[3] D. Rao, E. Wong, and C. Callison-Burch, "Detecting and correcting reference hallucinations in commercial LLMs and deep research agents," arXiv:2604.03173v1, 2026, preprint under review.

[4] Y. Zhan, T. Fan, L. Huang, Z. Guo, and C. Huang, "Why your deep research agent fails? On hallucination evaluation in full research trajectory," arXiv:2601.22984v3, 2026.

[5] G. Elles, "Comprehension diagnostic: Reading versus writing in local models," DeepDelve project wiki, page Comprehension-Diagnostic. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Comprehension-Diagnostic (accessed Nov. 24, 2026).

[6] G. Elles, "DeepDelve Roadmap," DeepDelve project wiki, page Roadmap, sections "Current obstacles (gap analysis, 2026-11-23)", "Model Evaluation Standard" and "Pending". [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Roadmap (accessed Nov. 24, 2026).

[7] G. Elles, "Report defect audit (2026-10-24)," DeepDelve project wiki, page Report-Defect-Audit. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Report-Defect-Audit (accessed Nov. 24, 2026).

[8] G. Elles, "Compiled writer," file `src/writer/compiled.py`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/src/writer/compiled.py (accessed Nov. 24, 2026).

[9] G. Elles, "DeepDelve: A methodology for reliable open-ended research agents on local models," DeepDelve project wiki, page Methodology. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Methodology (accessed Nov. 24, 2026).

[10] G. Elles, "Literature review: The writer role," DeepDelve project wiki, page Literature-Review-Writer-Role. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Literature-Review-Writer-Role (accessed Nov. 24, 2026).

[11] G. Elles, "Default model," DeepDelve project wiki, page Default-Model. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Default-Model (accessed Nov. 24, 2026).

[12] G. Elles, "W4. Comparison asked for, never made: probe plan v3," file `eval/writer_defects/PLAN_W4.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W4.md (accessed Nov. 24, 2026).

[13] OpenAI, "gpt-oss-120b & gpt-oss-20b model card," arXiv:2508.10925, 2025.

[14] G. Elles, "W8b. Scholarly search, second A/B," file `eval/writer_defects/PLAN_W8b.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W8b.md (accessed Nov. 24, 2026).

[15] G. Elles, "Writer defects from the comparison batches: plan," file `eval/writer_defects/PLAN.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN.md (accessed Nov. 24, 2026).

[16] G. Elles, "Writer role A/B results (stage 1)," DeepDelve project wiki, page Writer-Role-AB-Results, including section 5b "Review findings (2026-11-24)". [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Writer-Role-AB-Results (accessed Nov. 24, 2026).

[17] G. Elles, "Commit history of `eval/writer_defects/` (repository) and of the Writer-Role-AB pages (wiki)," DeepDelve source repository and wiki git logs, repository commits 0717572, 2070cc3, 8ea16f4, a93844a, f8f4f5b; wiki commits cdcee34, f48c62c, c6228e2. [Online]. Available: https://github.com/g0elles/deepdelve/commits/writer-redesign and https://github.com/g0elles/deepdelve/wiki/Writer-Role-AB-Protocol/_history (accessed Nov. 24, 2026).

[18] G. Elles, "W7. Entity filter admits entity-silent sentences from a page about the facet's entity," file `eval/writer_defects/PLAN_W7.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W7.md (accessed Nov. 24, 2026).

[19] G. Elles, "Writer scope and coverage probes (2026-11-18 to 2026-11-19)," DeepDelve project wiki, page Writer-Scope-And-Coverage-Probes. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Writer-Scope-And-Coverage-Probes (accessed Nov. 24, 2026).

[20] G. Elles, "Writer role A/B protocol (stage 1)," DeepDelve project wiki, page Writer-Role-AB-Protocol. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Writer-Role-AB-Protocol (accessed Nov. 24, 2026).

[21] G. Elles, "Defect audit protocol," file `eval/audit_runs/PROTOCOL.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/audit_runs/PROTOCOL.md (accessed Nov. 24, 2026).

[22] G. Elles, "W5. Retire `cross_source_contradiction` and 'Where sources differ'," file `eval/writer_defects/PLAN_W5.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W5.md (accessed Nov. 24, 2026).

[23] G. Elles, "Stage-graph pipeline," file `src/pipeline/run.py`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/src/pipeline/run.py (accessed Nov. 24, 2026).

[24] G. Elles, "Writer redesign plan," DeepDelve project wiki, page Writer-Redesign-Plan. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Writer-Redesign-Plan (accessed Nov. 24, 2026).

[25] G. Elles, "DeepDelve README," file `README.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/README.md (accessed Nov. 24, 2026).

[26] G. Elles, "Architecture: The completion-check / writer-dispatch system," DeepDelve project wiki, page Architecture. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Architecture (accessed Nov. 24, 2026).

[27] G. Elles, "Model bake off," DeepDelve project wiki, page Model-Bakeoff. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Model-Bakeoff (accessed Nov. 24, 2026).

[28] G. Elles, "Pipeline model comparison (2026-10-25)," DeepDelve project wiki, page Pipeline-Model-Comparison. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Pipeline-Model-Comparison (accessed Nov. 24, 2026).

[29] M. Cemri *et al.*, "Why do multi-agent LLM systems fail?," in *Proc. NeurIPS Datasets and Benchmarks Track*, 2025, arXiv:2503.13657.

[30] D. Huang, G. Malwe, and Z. Wang, "When agents fail to act: A diagnostic framework for tool invocation reliability in multi-agent LLM systems," arXiv:2601.16280, 2026.

[31] P. Jwalapuram *et al.*, "The illusion of multi-agent advantage," arXiv:2606.13003, 2026.

[32] G. Elles, "Literature review: Bake off findings (Lisbon/Mexico through AgentFloor)," DeepDelve project wiki, page Literature-Review-Bakeoff-Findings-2. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Literature-Review-Bakeoff-Findings-2 (accessed Nov. 24, 2026).

[33] A. Slobodkin, E. Hirsch, A. Cattan, T. Schuster, and I. Dagan, "Attribute first, then generate: Locally-attributable grounded text generation," in *Proc. ACL*, 2024, arXiv:2403.17104.

[34] T. Schuster *et al.*, "SEMQA: Semi-extractive multi-source question answering," arXiv:2311.04886, 2024.

[35] D. Wan, E. Hirsch, E. Stengel-Eskin, I. Dagan, and M. Bansal, "GenerationPrograms: Fine-grained attribution with executable programs," arXiv:2506.14580, 2025.

[36] M. Grenander, S. Varia, P. Czarnowska, Y. Vyas, K. Halder, and B. Min, "Exploration of plan-guided summarization for narrative texts: The case of small language models," arXiv:2504.09071, 2025.

[37] C. Fierro *et al.*, "Learning to plan and generate text with citations," in *Proc. ACL*, 2024, arXiv:2404.03381.

[38] Z. R. Tam, C.-K. Wu, Y.-L. Tsai, C.-Y. Lin, H.-y. Lee, and Y.-N. Chen, "Let me speak freely? A study on the impact of format restrictions on performance of large language models," in *Proc. EMNLP Industry Track*, 2024, arXiv:2408.02442.

[39] F. Li, A. Zhang, and C. Lv, "Constraint tax in open-weight LLMs: An empirical study of tool calling suppression under structured output constraints," arXiv:2606.25605, 2026.

[40] J. Ray, "The constraint tax: Measuring validity-correctness tradeoffs in structured outputs for small language models," arXiv:2605.26128, 2026.

[41] G. Elles, "Literature review: Verified papers," DeepDelve project wiki, page Literature-Review-Verified-Papers. [Online]. Available: https://github.com/g0elles/deepdelve/wiki/Literature-Review-Verified-Papers (accessed Nov. 24, 2026).

[42] W. Zhou, S. Zhang, H. Poon, and M. Chen, "Context-faithful prompting for large language models," in *Findings of EMNLP*, 2023, arXiv:2303.11315.

[43] G. Elles, "W6. Pronoun 'us' read as the United States in pipeline country detection," file `eval/writer_defects/PLAN_W6.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W6.md (accessed Nov. 24, 2026).

[44] L. Tang, P. Laban, and G. Durrett, "MiniCheck: Efficient fact-checking of LLMs on grounding documents," arXiv:2404.10774, 2024.

[45] G. Elles, "Completion and grounding check registry," file `src/engine/completion.py`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/src/engine/completion.py (accessed Nov. 24, 2026).

[46] A. Haussmann, "The challenge of achieving attributability in multilingual table-to-text generation with question-answer blueprints," arXiv:2503.23204, 2025.

[47] G. Elles, "W9. Compiled writer ignores --style academic," file `eval/writer_defects/PLAN_W9.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W9.md (accessed Nov. 24, 2026).

[48] G. Elles, "Blind labelling packets for stage 1," file `eval/writer_ab/blind.py`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_ab/blind.py (accessed Nov. 24, 2026).

[49] G. Elles, "W10. A figure caption chosen as the comparison overview's lead quote (dropped)," file `eval/writer_defects/PLAN_W10.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W10.md (accessed Nov. 24, 2026).

[50] G. Elles, "W8. Scholarly search in the stage-graph pipeline," file `eval/writer_defects/PLAN_W8.md`, DeepDelve source repository, branch writer-redesign, commit 25d7685. [Online]. Available: https://github.com/g0elles/deepdelve/blob/writer-redesign/eval/writer_defects/PLAN_W8.md (accessed Nov. 24, 2026).

[51] H. Joren, J. Zhang, C.-S. Ferng, D.-C. Juan, A. Taly, and C. Rashtchian, "Sufficient context: A new lens on retrieval augmented generation systems," in *Proc. ICLR*, 2025, arXiv:2411.06037.

[52] M. Du, B. Xu, C. Zhu, X. Wang, and Z. Mao, "DeepResearch Bench: A comprehensive benchmark for deep research agents," arXiv:2506.11763, 2025.

## Data Availability

The source code, plan files, scorers and per-row outputs referenced here are in the DeepDelve repository (https://github.com/g0elles/deepdelve), with second-era work on the `writer-redesign` branch at commit 25d7685. The project records cited as wiki pages are in the repository's GitHub wiki. Some model outputs and source texts stay local because they quote licensed material, as the relevant pages state [5], [16].

## Ethics Statement

The work involved no human participants and no personal data. All evaluation inputs are public web pages and open-access papers. The project's audience is researchers, and the report format discloses unverified content through reader notes rather than hiding it.

## Author Contributions (CRediT)

Gabri Elles: Conceptualization, Methodology, Software, Investigation, Validation (spot-checks of LLM labels), Data curation, Supervision, Writing (review and editing). Drafting, analysis assistance and labelling were performed with an AI system, as stated in the AI-use statement.

## Conflict of Interest

The author declares no conflict of interest.

## Funding

This work received no external funding.

## AI-Use Statement

This paper was drafted with Claude (Anthropic) through the academic-research-skills pipeline, from the project's own wiki pages and repository files, under source rules set by the author, and revised after a simulated review panel run by the same model family. All labels reported in the paper (the defect audit, the comprehension and writer A/B labels, the probes, W4 and W7) were produced by an LLM labeller (Claude), blind to model and run where stated; the writer A/B labeller was blind to model and seed but not, in effect, to arm. The author's role in labelling has been spot-checking only, and no result has yet been fully labelled by a human. Full manual human labelling will be done at a later stage. A second machine labeller (gpt-oss:20b) was used in the audit. Much of the project code, including the second-era pipeline and writer, was written with AI assistance (Claude), as the repository commit trailers record. The author reviewed the draft and is responsible for its content.
