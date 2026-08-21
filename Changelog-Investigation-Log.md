# Changelog: Bake off Investigation Log I (2026-07-11 through 2026-07-21)

Part 3 of the [Changelog](Changelog), the model bake off and backend investigation log, earlier
half.

Real, finished testing and investigation work, every entry here concluded, a model disqualified, a
backend confirmed or rejected, a benchmark scored, not open backlog. Kept separate from
[Completed](Completed) since most entries are investigation conclusions rather than shipped code
changes, and separate from ROADMAP's Pending section since none of it is still to do. See the
[Model Bake off](Model-Bakeoff) page for the current state summary, this is the full evidence
trail.

## Gemma 4 12B, Bonsai 8B, and `qwen3:4b` versus `gpt-oss:20b`

Found and verified on 2026-07-13, smoke tested and partially live tested on 2026-07-14. Two real
local model candidates surfaced by a 3 model research pass, independently verified rather than
taken on trust, since one of the three research responses had fabricated citations. Gemma 4 12B
(Google, Apache 2.0) is a dense, encoder free multimodal model comfortably inside the 16GB ceiling.
Bonsai 8B (PrismML, Apache 2.0) is trained natively at 1 bit precision, only 1.15GB, and scores
73.3 percent on BFCL, beating every model PrismML tested, but drops to 43.8 percent on NexusRaven
versus a much stronger 75 percent for a bigger sibling model, a real and confirmed weakness on
complex tool semantics, not smoothed over in the source.

Derived Ollama tags got created for both, plus two more candidates the user separately surfaced,
`granite3.1-dense:8b` (IBM) and `phi4-mini:3.8b` (Microsoft), both attractive on paper for being
lightweight with a large context window. A real hygiene issue also got found and fixed along the
way: the community uploaded Gemma 4 Ollama tag ships a baked in system prompt telling it to be a
coding agent, verified live it's fully overridden by DeepDelve's own system prompt at runtime so
not a functional bug, but cleaned up in the derived tag's Modelfile regardless since the default is
actively misleading.

A tool calling smoke test against DeepDelve's real `delegate_tasks` schema found `granite3.1-dense`
and `phi4-mini` both failed outright, despite each model card explicitly claiming function calling
support, both narrated the tool call as literal text instead of emitting a real structured
response, every single attempt. This is the identical failure class already documented for
`devstral:24b` elsewhere, a model that narrates perfectly formatted JSON instead of calling the
tool is exactly as unusable as one that can't format JSON at all, since DeepDelve is entirely tool
call driven with no narration fallback. Both got disqualified and their pulls removed. Bonsai 8B and
Gemma 4 12B both passed, real structured tool calls, correctly shaped two task array, with Gemma
4's instructions fields notably more detailed than Bonsai's, a first hint in Bonsai's favor of the
NexusRaven flagged semantic thinness concern, though not yet confirmed at full benchmark scale.

The first real end to end benchmark data point came from Gemma 4 12B: the standing sales
forecasting benchmark ran live end to end and came back `Report: NOT WRITTEN` after 33 minutes, but
a clean, honest failure, not a stall or a silently accepted fabrication, and this run is what
actually validated the same day's 5 reliability fixes end to end, 26 of 26 search calls succeeded
with zero failures, 27 real sources fetched, the grounding check correctly rejected 4 straight
ungrounded findings attempts, and the process exited cleanly with a clear forensic verdict instead
of hanging. The actual failure was model specific: 22 occurrences of a rejected delegation call,
sub agents repeatedly submitting placeholder or cross task dependent instructions, and a visible
reasoning loop pattern near the end before the context budget cut the turn short. Same failure
shape as another candidate elsewhere in this project: passes an isolated schema smoke test,
ceilings on the real multi step benchmark.

Bonsai 8B's own benchmark result came back `Report: NOT WRITTEN` after 484.3 seconds, disqualified
for a more severe reason than Gemma 4's. Research itself worked completely fine, 22 real findings
recorded, 15 real sources fetched, zero search failures, the failure is entirely isolated to the
writer tier roles. Traced through the persisted session log turn by turn, not just the final
verdict: every FindingsWriter retry attempt "finished" and PeerReviewer "found no issues" each
time, yet the missing findings check kept re firing every single retry and `findings.md` never
existed on disk at all by the end. Root cause confirmed by reading the actual logged tool calls:
the first FindingsWriter attempt's only event was a bare, empty text response, it never called the
write tool at all, and the reviewer never called the read tool either, going straight to "REVIEW:
CLEAN" for a file it never opened and that never existed. This repeated across all 8 attempts.
Distinct from and worse than every other failure flavor documented in this project so far, since
those all at least attempted real tool calls, while Bonsai 8B skipped tool calls entirely in a role
requiring read then reason then write composition, even while its simpler single shot Searcher and
Analyzer tool calls worked reliably throughout the same run. This also exposed a real structural
gap worth considering separately: the clean check only string matched the sentinel text with no
verification that a read call actually happened first, a model confident enough to fabricate the
sentinel could defeat the review entirely. Bonsai 8B got ruled out as a `gpt-oss:20b` replacement,
and the review mechanism got hardened the same day to cross check the read quota's used count delta
around the reviewer dispatch, a clean verdict with zero new reads is now treated as issues found.

`qwen3:4b` got added as a fourth candidate, specifically sought out as "Bonsai like but more
context," after Microsoft's own BitNet model turned out not to even run on Ollama and PrismML's own
newer Ternary Bonsai family turned out to be a context downgrade, not an upgrade. `qwen3:4b`
(Alibaba, Apache 2.0) is the real find: 2.5GB at Q4_K_M, with a native context four times Bonsai's,
and an established Ollama tool calling track record already in this project. It passed the real
delegation smoke test cleanly and showed real semantic routing judgment at this early stage, not
just format compliance, correctly sending the more academic task to AcademicSearcher and the
cultural task to WebSearcher rather than routing both identically.

A new reliability finding turned up during Phase 4 smoke testing: as FindingsWriter on a trivially
simple factual query, `qwen3:4b` called the write tool 10 times in a row with near identical
content instead of recognizing the file was already correctly written and stopping, only the
existing write quota correctly halted it. Not a hang, not a code bug, the quota mechanism worked
exactly as designed, but this is a genuine `qwen3:4b` tool calling non convergence pattern, distinct
in shape from Gemma4's own reasoning loop tendency and gpt-oss's hallucinated tool name pattern, a
third distinct flavor of "small local model doesn't recognize task completion" now observed across
three different models in this project.

A full sales forecasting benchmark run on `qwen3:4b` came back inconclusive, not a verdict: the
research phase completed cleanly and the Planner correctly recognized completion and stopped
delegating, but the whole process got killed by the smoke test's own 40 minute outer timeout before
the write review fix cycle could finish. Confirmed via Ollama's own logs this wasn't a hang, right
up to the kill moment it was actively, continuously decoding a response, a fairly high volume of
smaller, somewhat repetitive tool calls in earlier sub agent turns ate enough of the budget that the
writer tier cycle didn't have room left to converge. A conclusive re run on 2026-07-18, with no
outer timeout this time, finally came back `Report: NOT WRITTEN` after about 20 minutes, retry
budget exhausted on an unresolved thin coverage verdict, disqualifying `qwen3:4b` as a `gpt-oss:20b`
replacement. Real research did happen, but only 1 real source ever landed against 4 delegated
tasks, and the disqualifying behavior wasn't the thin research itself, it was the model's response
to being told about it, every one of the 8 thin coverage retries got the same canned non response
verbatim instead of either re delegating differently or actually writing the honest partial report
the nudge was asking for, the same non convergence pattern already flagged above showing up in a
third shape. Two contributing infrastructure factors got kept separate from the model verdict: a
real MCP bug where a country parameter enum didn't include Colombia's code, and one filename not
found error from the known fuzzy filename class. Neither excuses the model's own response though,
since `gpt-oss:20b`'s own re runs on this exact query have hit partial fetch failures too and still
produced a labeled, honest, written report rather than looping on a fixed refusal string. Bake off
conclusion at this point: `gpt-oss:20b` remained the only candidate of seven plus tried so far with
a full, real, benchmark scale pass.

## `qwen3:8b`, disqualified, same failure class as `qwen3:4b`

Found and tried on 2026-07-18, this is Qwen3's 8B dense sibling, distinct from both `qwen3.6` (35b
a3b, already rejected) and `qwen3:4b`. It passed the delegation tool call smoke test cleanly, real
structured two task call, well specified instructions comparable in detail to Gemma 4's. The full
sales forecasting benchmark came back `Report: NOT WRITTEN` after about 17 minutes, retry budget
exhausted on thin coverage, 5 sources fetched, better than `qwen3:4b`'s 1 but still not enough, only
2 of 6 delegated tasks produced a real source. Same disqualifying shape as `qwen3:4b`, doesn't act
on the completion check's corrective nudge. A distinctive final turn behavior is worth noting
though: instead of dispatching a writer role, the model's last response narrated full findings and
report content inline as chat prose, complete with headers and a "Stop here." sign off, and neither
file actually existed on disk. This isn't the same mechanism as Bonsai 8B's writer role tool skip,
since Bonsai had real writer dispatches that skipped the tool call, while this never even got
there, the Planner level conversation narrated instead of accepting the thin coverage verdict and
letting the engine dispatch a writer for an honest partial artifact. `qwen3:8b` got disqualified as
a `gpt-oss:20b` replacement, updating the running tally to 8 candidates tried, `gpt-oss:20b` still
the only full pass.

## `llama3.2:3b`, disqualified at the tool call schema stage, root caused rather than assumed

Found on 2026-07-18, surfaced by a research pass specifically for models lighter than the two
disqualified Qwen3 sizes, targeting their exact failure mode, doesn't follow a corrective
instruction precisely, rather than a raw capability gap. Llama 3.2 3B has the best documented
IFEval and BFCL combination in its weight class and a native Ollama tool call template. It
produced real, structured tool call responses, correct function name, valid top level JSON, but the
`tasks` array parameter's value was itself a JSON encoded string instead of a real array,
reproduced 3 of 3 times against the exact delegation schema.

This got root caused, not just observed: recreating the identical Pydantic model the agent
framework builds from the delegation tool's own type hint and feeding it the same malformed value
confirmed a real rejection, the same message DeepDelve's own detailed validation error feature
would show the model live. Then the full round trip got simulated: feeding the model that exact
real error and asking it to retry. Result: it did not correct the array, it abandoned structured
tool calling entirely, writing a Python code snippet in chat prose, then a hand typed, invalid JSON
pseudo call as plain text. Same "narrate instead of call" disqualifying class as the two schema
stage rejects above, just reached one message later after a correction instead of immediately.
This got disqualified without a full benchmark run, the same evidentiary bar this project already
applies to other schema stage rejects, a model that gets worse after seeing the exact right
correction isn't worth 20 to 40 GPU minutes to find out how it does on the full pipeline.

A documentation check confirmed this is a known, unresolved upstream Ollama limitation at the time,
not something specific to this project's integration or to `llama3.2` itself. `ollama/ollama#6155`,
"Support Nested Parameters for Tools," filed back in August 2024 and still open with no maintainer
fix, documented the identical stringified nested array symptom across several other models, an
Ollama side parser and serialization limitation with array or nested object tool parameters
generally, not a single model's chat template quirk. A separate issue documented Llama 3.2 mangling
scalar parameter types too. No documented workaround existed anywhere in the issue tracker or
community discussion at the time.

A dedicated cross backend experiment then settled the question conclusively: the bug is model side,
not Ollama side. A real, controlled test ran `llama.cpp`'s own official prebuilt ROCm release
directly against the model's own embedded chat template, confirmed genuine by reading the GGUF's
own metadata, against the same two models already tested on Ollama. Result: `llama3.2:3b`
reproduced the identical array stringification bug 3 of 3 times on `llama.cpp`'s own server too,
same failure, completely different serving software, different parser, different tool call
extraction mechanism entirely. `qwen2.5:3b-instruct` produced a clean, correctly typed array 3 of 3
times on the exact same server, matching its behavior on Ollama. This is a clean, well controlled
result, same backend, one model fails consistently and the other passes consistently, meaning the
variable that predicts the bug is the model, not the serving software.

A third backend got added to the same test, native, non Docker vLLM on ROCm, actually run rather
than just theorized. This required manually resolving a long chain of missing shared libraries one
dependency sweep at a time, since no root access was available in this environment, each fetched
directly as a package from AMD's own public ROCm repository and extracted without installing.
Confirmed working, then served the model through vLLM's own purpose built parser for the Llama 3.x
tool call format, its most favorable possible configuration for this exact model family. Result:
identical bug, 3 of 3, the array argument still came back as a JSON encoded string, not a real
array, exactly matching Ollama and `llama.cpp`. Three independent backends, three structurally
different tool call extraction mechanisms, same model, same failure, every time. This is now
definitive, not theoretical: the bug is entirely attributable to `llama3.2:3b` itself, and no
realistic backend migration would recover it.

## `qwen2.5:3b-instruct`, disqualified, a different failure class than `llama3.2:3b`

The second candidate from the same "lighter than the disqualified Qwen3 sizes" research pass. This
one passed the delegation schema test cleanly, 7 of 8 across two batches with one silent empty
response outlier, and does not reproduce the array stringification bug that disqualified
`llama3.2:3b`, so it earned the full benchmark run. That run came back `Report: NOT WRITTEN` after
254.6 seconds, retry budget exhausted on `missing_findings`, much faster to fail than either Qwen3
size because the failure surface is different and narrower: real research did happen, 2 sources
fetched cleanly with zero search failures, and the Planner correctly stopped delegating and let the
engine dispatch FindingsWriter, but FindingsWriter never successfully produced `findings.md` across
all 8 attempts. This is the same root cause already documented for Bonsai 8B, a writer tier sub
agent "finishing" its turn without ever successfully calling the write tool, and it's a second live
confirmation that the earlier hardening, the read quota delta cross check, is working exactly as
designed, every review attempt got a genuine, correctly surfaced "file not found" error rather than
a false clean verdict on a file that was never read. `qwen2.5:3b-instruct` got disqualified as a
`gpt-oss:20b` replacement, bringing the running tally to 10 candidates tried, `gpt-oss:20b` still
the only full pass. The net signal from both new lightweight candidates this session: smaller
models in the 2 to 5B range were failing at two distinct, well characterized points in the
pipeline, schema stage double encoding for one and writer role tool call omission for the other,
rather than one common weakness, which is itself useful evidence that `qwen3:4b` remained the
better fine tuning target, since its own failure, thin coverage non convergence, is the single
narrowest, most well characterized gap of any candidate tried so far.

## `gpt-oss:20b` re confirmed live, same benchmark, same session

On 2026-07-14, the default produced a real, grounded final report in about 18 minutes, 15 sources
fetched, 0 search failures, passing the NLI entailment check along the way. This was the first
fresh confirmation this session that the documented default actually still passes end to end,
directly alongside the same day Bonsai 8B, `qwen3:4b`, and Gemma 4 attempts on the identical query,
the only one of the four to produce a written report at all. The content covered the heuristic
optimization side of the query well but dropped the Colombia specific cultural context research the
run itself actually did earlier, and didn't surface the gold reference's deep learning architecture
families, a real report, correctly grounded, but likely a partial score against the full manual
rubric.

Formally scored on 2026-07-18 against the benchmark's own rubric, this came back 6 out of 10,
"usable with manual verification." Structural integrity scored full marks, both artifacts existed,
every fetched URL was clean. Architecture coverage against the reference scored zero out of two:
the report covered 3 optimization or feature search heuristics but none of the reference's 4
forecasting architecture families, a real, grounded, but structurally different literature set, not
a fabrication. Heuristic optimization coverage scored full marks. Colombia cultural context scored
zero out of two, and this is the more interesting result: the run state showed a Colombia holidays
page had been fetched cleanly alongside one stubbed payroll calendar fetch, yet neither
`findings.md` nor `final_report.md` mentioned Colombia even once, a second, independent live
confirmation of the shared quota pool starvation bug logged elsewhere in this project's history, not
a new bug. Quantitative grounding scored full marks, every reported figure traced to a real fetched
source. Net: the defense layers correctly prevented fabrication on a topically disjoint literature
set, the score ceiling here is entirely the quota starvation bug, not a grounding failure.

## Heterogeneous role tiering: implementation and A/B test

A uniform small model dispatcher had already been tried and rejected on 2026-07-11, scoring 2 out
of 10 across every role. This instead tiered by role, keeping `gpt-oss:20b` for the roles needing
multi step self correction and routing the leaf specialist roles to a new optional
`settings.specialist_model`. The implementation itself was clean: an optional model override on the
client builder, a second client built only when the specialist model is set and differs from the
main one, and the dispatch loop picking the specialist client for the leaf roles. No schema changes
needed, since the routing decision lives entirely at the one dispatch point.

A design flaw got added retrospectively later, per user pushback that this should have been caught
at design time, not after measuring it. The VRAM probe run before writing any code had already
shown the disqualifying fact: this card cannot hold `gpt-oss:20b` and any second model resident at
once. Given that, pairing a heavy coordinator model that must stay loaded for the roles needing
self correction with a light specialist for the remaining roles was never actually lighter in
aggregate VRAM terms, since `gpt-oss:20b` doesn't get unloaded between specialist calls, so the
specialist tier only adds a second model competing for the same fixed budget, guaranteeing constant
eviction and reload thrashing regardless of which small model was chosen. A later 4.2x slowdown was
just the confirming measurement of a result the probe's own numbers already implied, and should have
been treated as a go or no go gate before running the A/B test, not just a footnote alongside it.
The standing implication for any future specialist model retry: before implementing, check whether
the specialist's footprint fits alongside the coordinator model's resident footprint, not just its
own footprint against the total VRAM budget, since if the coordinator model can't be unloaded
between specialist dispatches, tiering cannot reduce peak VRAM pressure, only add to it.

The VRAM probe itself, run before writing any code, confirmed live that this card does not keep two
different Ollama models resident simultaneously, the two models together exceeded the usable
budget, so Ollama evicts the previous model on every switch, measured at roughly 5 to 23 seconds
per switch. A real timed A/B run then confirmed both roles really did route to their intended
model, but the result came in at 4513.1 seconds versus the pure baseline's 1079.1 seconds, 4.2 times
slower, not faster, driven by the reload tax compounding across an unusually retry heavy run.
Worse, the run converged cleanly, no fabrication, real grounding, a report actually written, but the
content itself silently dropped the query's entire main topic, both artifacts ended up 100 percent
about Colombian holidays and payroll, with zero mention of heuristic algorithms or deep learning,
despite the run state confirming the specialist model did eventually fetch two genuinely relevant
real sources for that angle that even show up in the recorded findings. The content existed, the
writer tier synthesis on the coordinator model dropped it anyway. This is a new instance of the
pattern already tracked elsewhere in this project's history, real fetched content silently absent
from final synthesis, previously always tied to an observable quota exhaustion trigger, but no
quota exhaustion was visible in this run's own attempt log, suggesting the underlying issue may be a
broader writer tier prioritization problem, not solely the already scoped quota fairness bug. The
conclusion: tiering the code itself is correct and reusable, but this specific pairing on this
specific hardware was a net loss, slower and lower quality than just running `gpt-oss:20b` alone.
`specialist_model` got left unset in the live config, defaulting to the single model behavior.

## The vLLM bake off re test: candidate verdicts

A plan to re run the full 11 candidate local model bake off via vLLM instead of Ollama got written
on 2026-07-21, since two independent, confirmed Ollama serving layer bugs, the Qwen3 think mode
passthrough failure and the pre existing nested array tool parameter stringification bug, meant
several of the project's own bake off disqualifications might reflect Ollama's own serving bugs
rather than genuine model incapability. The full plan, per candidate VRAM and quantization
feasibility, tool parser mapping, execution order, and the real blockers found during research,
including that this vLLM install had no GGUF support at all and `bitsandbytes` wasn't installed
yet, got scoped explicitly as a multi session effort, not a single sitting.

Two pre flight checks got done and cleared before execution: confirming several needed HF repo IDs
actually existed, and spiking `bitsandbytes` on ROCm with a real functional pass, not just import
success. This GPU's target architecture is on bitsandbytes' officially supported RDNA list, and a
real discriminating test confirmed genuine, working 4 bit quantization on this hardware, not a
silent no op, correct generation output and a real structured tool call both verified. A new
operational lesson also got found mid spike, applying to every vLLM launch and kill in this project
from then on: killing an already running vLLM process with a hard kill signal reliably orphans its
engine child process, since that signal can't be trapped, so vLLM's own shutdown code never runs to
tear down the child, and it keeps holding VRAM indefinitely. The fix: use a plain terminate signal
first and give it a few seconds, only escalating to a hard kill if something's still holding memory
afterward.

`mistral-nemo:12b`'s re test on 2026-07-21 came back blocked, a real infrastructure incompatibility,
not a capability verdict. It loaded cleanly via the venv with 4 bit quantization and the Mistral
tool parser, and the isolated tool call smoke test with DeepDelve's real nested schema passed
cleanly, a genuine structured array, direct confirmation the known Ollama bug is absent on this
backend, exactly as expected. But the full DeepDelve run failed immediately on its very first
request, 100 percent reproducibly, with a 400 error saying chat templates aren't supported for
Mistral tokenizers. This got traced to vLLM's own source: vLLM's Mistral native tokenizer class
unconditionally rejects any request containing chat template keyword arguments, and DeepDelve's
own client unconditionally sends that field on every single dispatch regardless of model family. A
hard, structural mismatch, not something a benchmark run could work around. Both alternate
tokenizer modes got tried and both failed for a different reason each, so no third option existed
in that vLLM version. The verdict stood as blocked, not disqualified and not re testable as is, and
this was later confirmed to affect every other genuine Mistral family repo in the project's
candidate list too, since they all share the same tokenizer format. A client side fix,
`settings.skip_chat_template_kwargs`, landed the same day later and unblocked all three at once, but
`mistral-nemo:12b` itself hadn't yet been re run with the fix applied at the time this entry was
written.

`llama3-groq-tool-use:8b`'s re test came back disqualified on real, documentation grounded evidence,
not a serving stack artifact. Its own native context ceiling is only 8192 tokens, below the
project's usual floor, but this is a permanent model level training fact, not a hardware forced
squeeze, so it got tested at its real native ceiling instead. The first smoke test failed outright,
since this repo's own chat template has zero tool rendering logic at all, a bare vanilla template,
so vLLM's tools parameter never got rendered into the prompt in any form the model could act on,
meaning this first result wasn't a real capability test yet. Reading the model's own documentation
and manually building its documented raw system prompt format instead got 3 of 3 samples producing
genuinely well formed, correctly structured JSON with a real nested array, confirming the known
Ollama bug absent here too, but the model consistently omitted the required XML wrapper tags around
the tool call every single time.

One thing worth recording, caught mid investigation per the user's explicit correction: an early
attempt to fix this by priming the assistant turn with a literal opening tag was an unsourced
generic technique, not verified against this model's own documentation first, and the user stopped
this and asked directly whether the docs had actually been consulted, they hadn't. Going back to
primary sources instead found the credited upstream reference implementation's own parsing code,
which requires the literal wrapper element and returns zero tool calls without it, and confirmed
vLLM's own bundled parser requires the identical token, so this wasn't a vLLM specific integration
gap either, both the reference implementation and vLLM's own parser agree the tags are mandatory.
The verdict, now grounded in real evidence rather than assumption: the model's underlying JSON
generation quality is genuinely good, correct structure, no stringification bug, but it doesn't
reliably emit the wrapper tags any correctly built parser requires, confirmed against two
independent authoritative sources, not just this session's own serving setup. A genuine,
dual confirmed disqualification, not the Ollama artifact this candidate was originally suspected of.

`qwen3:8b`'s vLLM re test got killed mid run after a real DeepDelve side fabrication bug got found
and fixed, with no verdict reached on the model itself yet. Nothink mode was confirmed clean via
direct curl before running, and the run was genuinely progressing, third delegation round, 18
fetched URLs, 19 findings, clearly better behaved than any MiniCPM candidate tried earlier, when a
user requested cross check against the real sources folder caught a real integrity problem: only 15
files on disk against 18 claimed fetched URLs and 19 findings, and 5 of 19 findings had a fabricated
source URL, a leaked task or instruction name string instead of a real URL. This got root caused as
confirmed model agnostic: the dispatch loop's own fallback used the bare task name as the source URL
whenever a dispatched task fetched no URL of its own, with no marker distinguishing it from a real
citation, and the findings assembly function then rendered every finding identically as a source
entry regardless of whether that value was a real URL or the placeholder, so FindingsWriter, on any
model, on any backend, had no structural signal to tell them apart. This was the same mechanism
regardless of which model was serving FindingsWriter, so it wasn't specific to this candidate and
would have equally exposed every other vLLM re test candidate still to come. Fixed by recovering the
real reference URL a Searcher handed its Analyzer before ever falling back to the task name, and by
never rendering a non URL fallback value as a citable source entry, naming those findings in a
separate, explicitly non citable list instead. No past verdict in this project's history got
corrupted by this bug, none of the currently closed vLLM re test verdicts had relied on findings
file content, so none needed re opening. The natural next step: retest `qwen3:8b` fresh now that
the bug was fixed, since this candidate was the most informative next run precisely because it was
the one that surfaced the bug.
