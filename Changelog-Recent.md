# Changelog: Recent, Part I (2026-07-28 through 2026-09-09)

Part 1 of the [Changelog](Changelog), most recent entries first. Continues into
[Part II](Changelog-Recent-2).

## 2026-09-09: rag_cache grounding contradiction fixed, Tongyi-DeepResearch-30B-A3B closed out

Same day, later work. A follow-up QA-audit pass (same criteria as the earlier one below) targeted
`settings.rag_cache` (default off, "new, unvalidated against live traffic" per its own config
comment) and found a real, confirmed-via-source contradiction: `search_verified_findings`'s own
instructions tell the Searcher to cite a cache hit's `source_url` directly, skipping a fresh
fetch, but the grounding pipeline's hard gate (`real_grounding_problem`, plus `fully_ungrounded`/
`partially_ungrounded` for `findings.md`) only ever accepted URLs actually fetched that run.
Following the tool's own instructions got that exact citation flagged as hallucinated,
self-defeating the whole feature. Fixed with a new `verified_cache_urls_ctx`
(`utils/run_state.py`, kept deliberately separate from `fetched_urls` so a cache-only citation
never gets treated as "a real file exists on disk for this"), unioned into all three citation
gates through one new shared helper. Traced and wired resume/follow-up parity per
ARCHITECTURE.md's own checklists. Separately, `rag_cache.lookup()` never filtered by the `model`
field `save()` already recorded, despite this project's own hard-learned rule (from the deleted
`knowledge_cache` incident) that any persistent cross-run cache must be isolated per model, now
fixed.

Then closed out the Tongyi-DeepResearch-30B-A3B candidate (see "Disqualified" on
[Model Bake off](Model-Bakeoff) for the full verdict). Researched the runaway-generation finding
before building anything: ruled out an architecture/training mismatch (the model's own technical
report describes compact, not extended, per-step reasoning) and ruled out a sampling-parameter
fix via a live A/B test (temperature 0.2, this project's own config, terminated MORE reliably
than the model's Modelfile-recommended 0.6, the opposite of generic "avoid greedy decoding"
advice). Root-caused instead to a documented failure class of aggressively-quantized reasoning
models, EOS/stop-token probability degradation under low-bit GGUF quantization, with primary
literature and a same-family precedent to back it. Implemented `settings.max_generation_tokens`
(default 12000) as the standard mitigation for that failure class, a genuine infrastructure fix
independent of Tongyi's own fate.

The re-test that followed caught a second, more interesting bug: the cap's first implementation
was silently inert on Ollama's OpenAI-compat endpoint. `agent_framework_openai`'s client
translates the generic `max_tokens` field to `max_completion_tokens` before sending the request,
correct for real `api.openai.com`, but Ollama's compat shim silently ignores that newer field
name. The original unit test only checked the returned options dict, never the actual wire
request, so it passed while doing nothing; a live re-test showed the same generation blow past
40,000, then 62,000, decoded tokens with the "cap" active. Fixed properly by routing the cap
through `extra_body["max_tokens"]` specifically for the Ollama-shim path, verified twice before
re-running: a direct SDK-level call and the full live re-test itself, both confirmed generation
now stops exactly where configured. One real-world complication along the way: the first stuck
run left an orphaned `llama-server` process that outlived the client disconnect and needed a
privileged kill to clear, a known Ollama/llama.cpp limitation, not a DeepDelve bug.

With the cap correctly engaged, the clean re-test finished in 320 seconds instead of a 27-minute
runaway, but the model still never called `delegate_tasks` once across 4 completion-check
attempts, zero findings, zero fetched URLs. Three live runs now, three distinct serious failure
modes (fabrication, an uncapped runaway, zero delegation even once safely capped), clearing this
project's own Model Evaluation Standard bar for a final verdict: DISQUALIFIED. The generation cap
itself stays, a real safety net for every future candidate regardless.

## 2026-09-09: hostile QA audit finds and fixes a live api.py/run_cli behavioral drift

A hostile QA/business-logic audit, baselined on README.md/ARCHITECTURE.md before touching any
code, found three real issues. Two small, independent fixes landed immediately: an async grounding
check (`academic_citation_existence_problem`/`_semantic_scholar_lookup` in `utils/grounding.py`,
opt-in via `academic_citation_verify`) was doing a blocking `time.sleep` plus a synchronous
`httpx.get` from inside the async completion-check pipeline, freezing the whole event loop (and
every concurrently-dispatched sub-agent with it) for the duration of each academic-citation lookup;
fixed by offloading the call to a worker thread via `asyncio.to_thread`. Separately, `api.py`'s
single-flight job queue, the one thing standing between concurrent research runs and corrupting
shared module-level globals per ARCHITECTURE.md §5, had zero test proving it actually serializes
two jobs; added a scenario to `test_api.py` proving max-concurrency stays at 1 with strict
start/end ordering.

The third finding was the still-open ROADMAP.md item on the three independently hand-maintained
run-lifecycle loops (`run_cli`, `run_agent`/`BasicTuiAgent`, `api.py`'s `_run_research`): a past
robustness fix landing in two surfaces and silently missing the third. Rather than attempt the full
multi-hour unification in one pass (the TUI's approval handling executes tools client-side against
a live widget, a structurally different mechanism from CLI/API's callback-based approval, exactly
the "extract and see what breaks" risk ROADMAP itself warns against), three parallel research
passes traced all three loops in full first. That research surfaced a real, currently-live bug:
`api.py`'s `QuotaAbortException` handler still `break`s straight out of the loop instead of
falling through into `run_completion_check`, the exact mistake `run_cli` fixed on 2026-08-27 and
never propagated here, discarding real fetched research with zero quarantine-restore/salvage
attempt on a forced abort. Fixing it needed an explicit `else:` guard around the malformed-tool-call
classifier, since a bare fall-through let the exception reach `classify_malformed_retry`, which
doesn't recognize it and re-raises, a mistake test_api.py caught immediately during the fix. Testing
also surfaced a second, more direct bug not in the original triage: `iter_agent_stream` raises
`asyncio.TimeoutError` the instant the wall-clock deadline has passed, and `api.py` had no handler
for it at all (only `run_cli` did), a real mid-run deadline hit crashed the whole API job
uncaught, since `classify_malformed_retry` doesn't recognize a bare `TimeoutError` either. Both
fixed by mirroring `run_cli`'s exact structure, plus two smaller drift gaps (the post-loop
deadline check now narrates instead of silently forcing the final-verdict path, and
`context_budget_chars` accounting now counts completion-check-injected message text the same way
`run_cli` does). `test_api.py` extended accordingly; full `test_structural_checks.py` (19 files)
and `ruff check` unaffected.

## 2026-09-07: a fifth `check_missing_specific_item_per_facet` bug, two file splits, and three system diagrams

Closed out a genuinely different-topic calibration run for the two items left open since
2026-08-30 (all prior calibration for both checks below had come from the same Germany/Japan
renewable-energy query). A live Canada/South Korea AI-safety-regulation run against the
production model found a real fifth bug in `check_missing_specific_item_per_facet`: a report
nesting each named law under its own dedicated `###` subsection heading beneath a facet's `##`
heading (`## 2. Canada` → `### 2.1 Safe Social Media Act`) wrongly flagged Canada as missing a
named law even though two real ones were right there. Neither of the check's existing two tiers
matched — the parent heading names the facet but its own pre-subsection body has no regulation,
and each child heading names a regulation but no facet, so it fell into the shared tier with
nothing in its own short body to anchor proximity to. Fixed by tracking the nearest ancestor
dedicated heading's facet and `#`-level and inheriting it into any deeper child section naming
zero facets of its own, verified directly against the real incident report (false positive
before the fix, clean pass after). The same run's single `editorializing_problem` firing turned
out to be un-auditable after the fact — the returned detail string only ever recorded the
citation URL, never the flagged claim's own wording, so once the report was rewritten there was
no way to judge true or false positive. Fixed that observability gap so a future firing can be
judged from `_run_state.json` alone; the calibration count stays at one confirmed real incident,
`editorial_detection_check` stays off by default.

A ponytail-audit of `completion.py`/`completion_checks.py` (prompted by "this file is too huge")
found the actual logic lean — every check traces to a real live incident, nothing speculative —
but `completion_checks.py` itself had grown to 2098 lines. Split it along the same
`COMPLETION_CHECKS`/`GROUNDING_CHECKS` boundary the routing tuples already draw: a 76-line shared
core, a 1038-line `completion_checks_structural.py`, and a 1036-line `completion_checks_grounding.py`.
The audit's own first-pass instinct to also delete `completion.py`'s re-export block as dead code
turned out to be wrong once the real blast radius was traced — over 50 scattered import sites in
`test_structural_checks.py` alone depend on `engine.completion` as a stable facade — so that part
was left fully intact. The much bigger, harder sequel: splitting `test_structural_checks.py`
itself, which had grown to 10,701 lines as one single `main()` function (814 top-level
statements, 199 chronologically-ordered scenarios, several sharing fixtures set up once early and
reused bare thousands of lines later). A Python `ast`-based static checker traced all 479
cross-section name dependencies back to their defining section before any text was moved,
confirming a proposed 19-file topic split had zero cross-file violations once a small shared
import header covered the handful of genuinely reused names. Verified via a sorted-line-set diff
(every non-blank line identical, same order, across the original and all 19 extracted files) and
the full suite producing byte-identical output to before the split; `test_structural_checks.py`
itself is now a ~95-line thin orchestrator, same filename and invocation, so CI needed zero
changes.

Also installed the `archify` Claude Code skill and used it to build three interactive HTML system
diagrams, checked into `diagrams/`: a whole-project architecture map (entry points through the
completion-check engine, with the grounding trust boundary marked around untrusted fetched web
content), a workflow diagram of the completion-check retry loop itself (later enriched with cards
pulled directly from `ARCHITECTURE.md`'s three-bucket check invariant and its four routing
tuples), and a sequence diagram of one research query's agent-to-agent calls end to end. Real
methodology finding worth keeping: the diagram viewer scales a whole diagram down based on how
much its authored width exceeds the available panel width, so a narrow-but-tall diagram doesn't
get enough width-driven shrink to also compress its height into a normal desktop viewport —
deliberately widening the viewBox (while watching the smallest label's projected font size)
forces the right amount of scale-down.

## 2026-08-29 through 2026-08-30: three completion-check fixes, a new facet-completeness check, and the editorializing whack-a-mole root-cause fix

Live testing the synthesis-attribution fix (below) turned up two more real bugs the same day: a
Japan sub-agent that hit its context budget before reading any of five real fetched sources, then
narrated a false "unable to retrieve" summary that evaded every null-finding check because the
existing regex only matched wall-clock-timeout wording, not the context-budget-cutoff banner; and
`check_propagated_ungrounded_content` correctly detecting a citation-misattribution problem with no
actual fix path at all, just a Planner nag, so a real run exhausted its retry budget and fell back
to a stale, off-topic salvage report. Both fixed same day: a length-gate-free context-budget-cutoff
signal for the first, and adding `propagated_ungrounded` to the Builder-fixable problem set for the
second, live-verified against the real incident's saved data each time. A new
`check_missing_query_facet` structural check also shipped, catching the Planner researching only
one side of an explicit multi-facet query ("compare X and Y" ending up with only X) — the project's
gpt-oss:20b baseline's own known gap.

Fixing propagated_ungrounded's dispatch path exposed the deeper pattern underneath: a live run
still didn't converge, whack-a-moling across six different grounding problems in sequence as each
got fixed in turn (`propagated_ungrounded`, `non_url_citation`, `uncited_claims`,
`claim_unsupported`, `topical_mismatch`) over 14 attempts. Diffing four rejected drafts against the
final report found one shared root cause behind all of them: the model attaching its own editorial
inference to a real citation as if the source had said it — e.g. calling a source's own described
tariff structure "atypical" when the source presents it as its normal, automatic behavior. A full
personal read (all 16 pages) of RAGTruth (arXiv:2401.00396) confirmed this is a named, documented
phenomenon ("Subtle Introduction of Baseless Information") with no cheap deterministic detector in
the literature — the paper's own best method needed a fine-tuned classifier.

Two real classifier models were tried as a fifth grounding layer, both calibrated against the same
real incident's actual saved rejected drafts, not synthetic examples. LettuceDetect (a ModernBERT
RAG-QA span detector) was tried first and decisively discarded on both its base and large
checkpoints: 0/1 true positive, up to 5/5 false positives on clean, honest report content. MiniCheck
(Tang et al., purpose-built for claim-vs-document support classification rather than span
detection) correctly caught the real target but initially false-positived on the model's own
honest hedge language ("unit inferred", "no subsequent source confirms") — fixed with a narrow
hedge-marker exception, the same style as this project's existing null-finding-detection
vocabulary. A hand-rolled reimplementation of MiniCheck's own scoring recipe was tried before the
official package and produced garbage (a truncation bug silently dropped the claim text entirely)
— the official `minicheck` package, correctly configured, is what actually shipped. A second real
bug surfaced live during calibration itself: an evidence-window cap of 20,000 characters was
silently truncating away content MiniCheck's own chunk-and-aggregate algorithm needed to confirm a
claim, flipping a genuinely well-supported sentence to a false positive — fixed by raising the cap
to 50,000 characters, matching this project's own existing `context_budget_chars` convention. Final
result through the real pipeline function: 6 for 6 correct on the one verified incident. Landed
opt-in, default off (`editorial_detection_check: false`) — calibrated against exactly one real
incident, explicitly not broad validation; a supplementary search across 11 more real run
directories found no further genuinely-verifiable samples, confirming the failure mode is rare and
occasion-specific rather than something a larger phrase-matched dataset could easily be built from.

## 2026-08-18 through 2026-08-19: the coordination-layer ablation study closed, plus a real Searcher/Analyzer root cause fix

Closed the C.8 controlled-ablation study started 2026-08-17 (full detail in the
[Literature Review](Literature-Review-Bakeoff-Findings-2)'s ablation section). The two remaining
mechanisms, `rename_reject_escalation` and `tool_failure_streak_guard`, deliberately did not get
their own ablation run: both were built in direct response to a real live incident already, so their
load-bearing-ness already had independent evidence, and any further run was confounded anyway by a
same-day config change (below). The study's actual goal, MAST/Illusion-of-Multi-Agent-Advantage
style causal validation of coordination-layer complexity, was satisfied by the two mechanisms that
were tested.

The single biggest quality lever found in that same ablation data: the Searcher/Analyzer instance of
the "zero trailing text" mechanism this project already tracked for writer roles (a dispatch calls a
tool then ends its turn with no narration at all) turned out to be the original, longest-standing
case of the pattern, and had only ever been detected downstream, never actually recovered. Auditing
one ablation run's own workspace found real, freshly fetched sources landing with a completely empty
finding summary at rates from 60 to 100 percent on several tasks, not a rare edge case, a major,
previously invisible tax on real research capacity, since the downstream exclusion made it look like
"no sources found" rather than "sources found, never synthesized." Fixed by granting one extra turn
with a synthesis nudge whenever a research-tier dispatch called a tool but produced zero text, gated
to Searcher/Analyzer roles specifically since writer roles already have their own mechanism.

A separate fork analysis mining the same 6 ablation workspaces for problems beyond the two already-
fixed bugs found every visa or regulatory topic task hitting the per-task delegation cap and burning
turns on rejected retries instead of ever completing real analysis. The cap had been deliberately
tightened from 4 to 3 on 2026-07-26 for the opposite reason, a trivial single-fact query over-
delegating 6+ Analyzers, so bumping it back to 4 was a real trade-off, not a free fix, and confounds
every already-recorded ablation result run at the old cap. A dedicated regression check confirmed
the bump didn't reopen the original over-delegation problem it was tightened for.

Separately, the citation-misattribution grounding fix from a few days earlier got its last residual
gap closed: the same specific-figure checker now also flags mixed-case named-entity tokens (like a
misattributed portal name) verbatim-absent from their cited source, not just numeric figures,
closing the exact gap the original incident's own "MiConsulado" reference exposed. Named-requirement
phrases stay out of scope by design, a phrase can be paraphrased without changing its truth, so a
verbatim check there would over-fire.

## 2026-08-19 through 2026-08-20: `ministral-3:8b` investigated to a BLOCKED verdict, three real engine bugs found and fixed along the way

Full verdict and evidence trail live in [Model Bake off](Model-Bakeoff). This entry covers the three
real, permanent DeepDelve-side fixes the investigation surfaced along the way, independent of this
candidate's own fate.

`check_report_underuses_findings` had a boundary bug: `ratio >= threshold` let a report through when
it dropped exactly half its real sources (2 of 4 cited, ratio exactly 0.5 against a 0.5 default
threshold), silently passing any run landing precisely on the threshold. Caught by directly reading
a 0.750-scored report rather than trusting the score, the report was missing an entire city from a
two-city comparison query despite `findings.md` having clean sources for it the whole time; three
real baseline `gpt-oss` runs at the identical score genuinely covered both cities, confirming this
wasn't normal for that score band. Fixed: `>=` to `>`, now fails closed on the boundary. The existing
structural test suite's scenario for this exact check had been asserting the old pass-on-boundary
behavior explicitly; updated to assert the corrected fail-closed behavior instead.

The writer-dispatch fallback path's error handling was undiagnosable: five `except Exception:` sites
around `_dispatch_writer_review_fix` discarded the real exception entirely, no message, no
traceback, logged nowhere, so a Review/Fix-stage failure could only ever be described as "something
raised," never root caused. Fixed to `except Exception as e:` with `{type(e).__name__}: {e}` folded
into the notify message at all five sites. This immediately paid for itself the same session: it
surfaced a crash on the very next run that a prior, unrelated fix had wrongly been credited with
avoiding, see below.

A new `_is_transient_ollama_json_error`/`_dispatch_task_retrying_transient_json_error` wrapper
retries a writer dispatch once, unchanged, specifically for a narrow, real, open upstream Ollama bug
(`ollama/ollama#6351`, `#12064`) that corrupts a tool call's JSON whenever its argument content
contains a raw newline. Wired into all four dispatch call sites inside `_dispatch_writer_review_fix`
(Write, Write-retry, Review, Fix), the one shared choke point every writer role routes through, so
one fix covers Builder, FindingsWriter, and both of their per-facet dispatch variants at once. Live
tested: confirmed insufficient on its own at low temperature, since near-deterministic decoding
reproduces the same broken byte sequence on retry, the exact operating mode this model needs per its
own vendor docs for reliable tool calling. Kept in the codebase regardless, since it's still a
correct, real mitigation for any candidate hitting this bug under normal sampling temperatures, just
not sufficient alone for a model pinned to near-zero temperature.

## 2026-08-17: seven real bugs found and fixed across 6 live runs

Closed the "per source evidence crowding" item that had stood as the top priority since 2026-07-22,
then kept live testing the standing Lisbon versus Mexico City prompt through 4 more runs, root
causing each new failure via direct reads of the run state and session transcript.

`RunState.coverage()` gained an empty summary exclusion: a real URL used to count as covered even
when its summary was completely empty, a sub-agent ending its turn with zero trailing text and no
cutoff marker at all, a third, previously undetected synthesis-vanishing mechanism, measured at 25
to 42 percent of all findings across two live runs. A ledger rollup fix credited a top-level task
with real evidence its nested Analyzer children had found but the verification ledger never counted.
A task-name-churn fix addressed the rename detector's raw text similarity scoring far too low on a
real full-sentence paraphrase, so a facet redispatched 3 times under 3 different names was never
recognized as one rename.

The actual root cause of "per source evidence crowding": `add_finding` attaches one shared summary
to every URL fetched in a turn, so a stub-source flag about one co-fetched URL wholesale excluded the
record for all of them, confirmed live when a real price figure got thrown away alongside an
unrelated flagged page. Fixed by scoping the exclusion to the finding's own source URL. A
`read_workspace_file` exact-repeat quota dedup stopped one dispatch from burning its entire quota on
identical repeated calls before finishing its actual edit work. A warning-marker leak, a direct side
effect of the evidence-crowding fix, caused a finding that correctly stayed citable to still carry
raw warning text into `findings.md`, which then re-flagged itself, a self-inflicted loop confirmed
via 3 byte-identical rejected draft snapshots; fixed by stripping the marker text before rendering.

Two real issues were found and deliberately left open: a writer role dispatch can end with zero
output after a structural write gate blocks it, the same zero-trailing-text mechanism now confirmed
to hit a writer role too, worse since nothing gets written at all; and why FindingsWriter's rebuild
sometimes fails to self-correct a flagged citation across multiple retries. Both need proper scoping,
not a tail-end patch.

## 2026-08-16: four completion check bugs found by repeatedly live testing one prompt

Five consecutive live runs of the same benchmark, 45 to 68 minutes each, each producing a different
real bug, chased down via the run state and report files, not log lines alone. A mid-session user
correction ("you're too confident") caught a case where the system log looked like healthy progress
while the actual report on disk was still badly incomplete.

A directive-oscillation bug: a task verification check's "stop redelegating" directive could get
silently reversed by a later quota refill, reissuing "redelegate" for a task already told to stop;
fixed with a sticky per-task ledger flag. A cross-tier starvation bug: the existing starvation guard
only protected grounding checks from a repeating problem within the same check, but a run where a
different completion check won every attempt starved a grounding check built to catch a report
dropping most of its requested facets for an entire run; generalized to the whole tier, live
confirmed working across 11 attempts post-fix. A write-gate bug: the structural write-first gate only
accepted the full-file write tool, but it's also armed for narrower add-only correction dispatches
whose own instructions say to use the edit tool instead, so the gate's own block message actively
steered the model toward the full overwrite its instructions forbade, silently destroying facets a
prior round had added, firing 20 times in one non-converging run; fixed, zero occurrences post-fix.
An entity-mismatch bug in the rename detector false-positived on two independently dispatched tasks
sharing a template (two cities' rent facets differing only in name), silently marking one city's real
facet superseded, never appearing anywhere with no gap flagged; fixed with proper-noun extraction
requiring the two tasks' actual named subjects to overlap before trusting a high text-similarity
score, unit tested but not yet live reconfirmed.

A related item found but deliberately not fixed: a single task fetching many real sources can still
crowd FindingsWriter's synthesis even after the per-facet dispatch fix, since that fix scopes by
task, not by individual source; confirmed live when several source headings got a placeholder despite
real content existing, and Builder then fabricated plausible numbers for the gapped sources.

## 2026-08-04: the first hosted frontier model test, DeepSeek V4 Flash and Pro, disqualified

The first hosted, non-local model tested against the real pipeline, 4 runs across both the web UI and
headless harness on the complex Colombia B2B benchmark. Two real, reusable harness bugs surfaced.
First, a new `api.backend: "openai_hosted"` option: the existing thinking-mode control is a local
serving convention a real hosted API just ignores, confirmed live that DeepSeek defaulted to thinking
on regardless; the new backend looks up each hosted provider's own documented convention instead,
though this alone didn't fix DeepSeek's failure, whose verbosity was ordinary content, not leaked
reasoning. Second, a guardrail starvation bug in the API server's own context-budget cutoff, an
unconditional force-jump to the end that gave a genuinely working check zero real retries before
salvage on a verbose model; brought to parity with the CLI's existing two-stage nudge-then-cutoff.

With both fixed, DeepSeek still failed on genuine model unreliability: 0.2/1.0 for Flash and 0.0/1.0
for Pro (despite ~3x the price) against `gpt-oss:20b`'s 0.7 baseline. The real cause: DeepSeek
re-fabricates the same citations on redo, correctly caught by the task verification check refusing to
let the run advance. Not disqualified for tool-calling mechanics, clean in 3 of 4 runs, or for "no
write access" confusion, since the Planner genuinely has no write tool by design and DeepSeek's own
statement to that effect was accurate.

## 2026-07-29: "no proper report despite solid findings" investigated end to end

The user rejected an earlier session's diagnosis that the report-writing stage wasn't structurally
overwhelming models, insisting on a fresh whole-repo pass instead of trusting the prior conclusion. A
dedicated catalog pass found 17 distinct report-writing incidents across 5 patterns spanning the
project's whole history and every model ever tested, including the trusted baseline. Two real root
causes got fixed, both grounded in checked literature and both live verified (full detail in
[Completed](Completed-I)'s evidence-coverage and check-priority-shadowing entries).

A live smoke test also caught a real gap in the project's own verification process: the first "smoke
test passed" read of a 48-minute run checked only for crashes and false positives, never what the
report actually said. The user rejected that outright, "this is not acceptable, no proper report
made," and was right: the report used a fabricated inline numbering scheme with no reference list at
the bottom, unverifiable despite passing URL-presence grounding, plus a claim attributed to a source
that, read directly, never mentions it, the exact concrete bug (an uncited-claims check never getting
a turn because a different check kept winning) fixed the same session. Read the actual output, not
just the check log, before calling any smoke test conclusive.

## 2026-07-28: the Ornith-1.0-9B bake off, left inconclusive

Full detail in [Model Bake off](Model-Bakeoff) and the [Literature Review](Literature-Review-Bakeoff-Findings).
Five live runs surfaced a genuinely strong cold-start synthesis (45 sources, correct architecture
family coverage) but never converged on a clean, verified final report. The looping root cause traced
to the stock chat template's empty think-block injection defect, independently corroborated by the
model's own GitHub issues and Reddit threads, a real model-family trait, not a DeepDelve-specific
one, fixed via a community patched template. Two model-independent DeepDelve architecture bugs also
got found and fixed along the way (a "not delegated" check scoped to the wrong process, and Builder
being handed a directive worded for a delegation tool it doesn't have), plus a new
`edit_workspace_file` tool for targeted corrections, and a real serving-layer thinking-suppression
leak isolated on the OpenAI-compat endpoint specifically when tools are present. Final verdict: left
inconclusive, not disqualified, not passed, since every failure mode had an independent non-model
explanation attached.

## 2026-07-28: fine tuning resumed, a combined 7-dimension GRPO round trained and held-out evaluated

Resumed on the explicit condition that every documented reward dimension be accounted for first,
after auditing found 3 real gaps (missing generators, one reward function never actually trained)
and closing all three the same day. The round trained on `Qwen/Qwen3-4B` with a rank-16 LoRA across 7
task types and 302 rows (up from 3 types and 158 rows), the project's "one combined retrain, never
piecemeal" rule honored fully this time. It took 5 attempts, with 2 real crash bugs found and fixed
via live training, both genuine unguarded model-output edge cases, not hypothetical, one fixed with a
shared helper rather than four separate patches, with checkpointing added afterward so a future crash
costs at most ~50 steps.

Held-out evaluation on 39 prompts never seen in training, extended from 2 dimensions to all 7:

| Dimension | base | fine-tuned | delta |
|---|---|---|---|
| thin_coverage | 0.542 | 1.000 | +0.458 |
| citation_grounding | 0.615 | 0.781 | +0.167 |
| findings_evidence | 0.562 | 1.000 | +0.438 |
| tool_name | 0.925 | 1.000 | +0.075 |
| stale_findings | 1.000 | 0.875 | -0.125 |
| uneven_task_investment | 1.000 | 1.000 | 0.000 |
| task_verification_flagged | 1.000 | 1.000 | 0.000 |
| combined overall | 0.747 | 0.926 | +0.179 |

A real, generalized improvement, not memorization: the two hardest, most load-bearing dimensions
improved substantially on topics never trained on. Two caveats: stale findings regressed on only 2
held-out prompts, plausibly noise, and citation grounding, the dimension tied most to actual
hallucination risk, improved but didn't reach ceiling. Not yet a live-verified result, just an
offline reward score; deployability would need loading the LoRA into a real run and benchmarking it
live, the same standard every candidate is held to.
