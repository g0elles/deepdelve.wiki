# Changelog: Bake off Investigation Log II (2026-07-11 through 2026-07-21)

Part 4 of the [Changelog](Changelog), the model bake off and backend investigation log, later
half.

## `qwen3:8b` vLLM re test, disqualified, run twice, identical failure signature both times

Done on 2026-07-24. The fabrication bug that killed an earlier attempt on 2026-07-21 was already
fixed, so this session re downloaded `Qwen/Qwen3-8B` at bf16 and served it with fp8 dynamic on the
fly weight quantization, since the bf16 checkpoint alone needs about 14.9GB against 15.9GB total
VRAM, no room for KV cache, while fp8 halves weight memory and leaves roughly 4GB for a 16,384 token
KV cache. Model Evaluation Standard point 1 got confirmed via direct curl before benchmarking, not
assumed: passing the thinking disable flag as a top level field over raw HTTP, not nested under a
wrapper that's actually an OpenAI Python SDK convention that doesn't apply to a raw request and
silently gets ignored, a real mistake caught and corrected mid session, gave a clean answer with
zero leakage. A separate direct tool call curl test confirmed clean, correctly shaped output with
the `hermes` parser. Both checks passed.

The full single model benchmark ran twice against the exact same two facet stress test query used
for this session's gpt-oss confirmation. Both runs: `final_report.md` was never written, retry
budget exhausted on thin coverage. Both runs hit the identical completion check attempt sequence, a
remarkably consistent, reproducible failure signature, not a fluke. In both, once thin coverage
fires, the Planner repeats the same narrated summary text verbatim across multiple consecutive
completion check attempts instead of genuinely delegating more research or stopping to let a writer
role take over, the exact same non convergence pattern already documented for `qwen3:4b` and this
candidate's own original, think polluted verdict on Ollama, now confirmed on a clean backend with
verified nothink mode and correct tool calling, closing off the "maybe it was Ollama's serving bug"
possibility this candidate previously had.

A separate, real finding turned up along the way: in both runs, the model repeatedly called an
MCP provided search tool with an invalid optional re ranking parameter, inventing a URL shaped
value for it that the search API rejects with a 422, hitting this project's consecutive function
call error cap 3 or more times per run. This wasn't a hallucinated tool name, the tool itself was
real and correctly configured, the model just doesn't reliably infer "leave this optional parameter
unset" the way `gpt-oss` does. Fixed the same session with an explicit prompt note that this
parameter is optional and warning against inventing a value for it, a low risk mitigation that
should help any model using this tool, not just this candidate.

This verdict meets the Model Evaluation Standard's point about needing more than one run: two clean
vLLM runs here, corroborated by two further independent occurrences of the identical non
convergence signature under different conditions, the original Ollama era verdict for this same
model, and `qwen3:4b` separately, four total occurrences of the same failure class across different
backends and models.

## `InternScience/Agents-A1-4B`, disqualified, run twice, same citation fabrication signature

Done on 2026-07-24. This is a roughly 4 to 5B, Qwen3.5 based multimodal, agentic model, tested via
Ollama after vLLM was abandoned for it. vLLM got abandoned first for a reproducible, fixed size
backend bug, not a config problem: three launch attempts at different context and batch sizes all
failed identically at engine init with an out of memory error trying to allocate exactly 256.00 GiB
every time. That exact same figure at three different configs rules out KV cache sizing, which
would scale with context length, as the cause, most likely a fixed size dummy input in this
model's multimodal vision encoder profiling pass hitting a ROCm specific bug in that vLLM version.
Same failure class as an earlier permanent gpt-oss on vLLM abandonment, a serving backend or
architecture incompatibility, not something fixable by flag tuning, deprioritized per explicit user
instruction to fall back to Ollama if vLLM kept causing problems.

Switched to Ollama using the official GGUF published directly by InternScience, not a third party
quant. Model Evaluation Standard point 1 got confirmed via direct curl against the real endpoint:
plain completion clean, tool calling clean. But nothink mode wasn't honored, neither the standard
disable flag nor Ollama's own native equivalent suppressed reasoning, the model always emits a full
step by step reasoning chain regardless of the request. Unlike the old Qwen3 think mode passthrough
bug though, this didn't pollute the actual content field, reasoning stayed correctly isolated in
its own field the whole time, so this is a latency and token cost caveat, not a correctness break,
caveated with a dagger marker for that reason.

Context got maximized per explicit user instruction to set it up with the max context available,
settling on 200,000 tokens after testing showed the model's native max was fine on paper but razor
thin on free VRAM, too risky for real generation time activation spikes. A full benchmark run
happened twice against the quantum entanglement baseline query. The first, at a shallower depth
preset, hit that preset's own tight completion check attempt cap before a fair shot was given,
confounded, not a clean verdict on its own, but its single attempt already showed the fabrication
pattern below. The second, at the full 8 attempt budget, is the clean, decisive result: 2656
seconds, 13 sources fetched, 0 of 12 search failures, research itself works fine, tool calling is
reliable in practice, not just in the isolated smoke test.

The root cause: FindingsWriter repeatedly fabricates citations to real sounding but unfetched
Wikipedia URLs from its own training knowledge, and PeerReviewer approves the rewrite anyway.
Completion check attempts 3 and 4 both failed with the identical unverified sources problem, citing
the exact same URLs both times, the model regenerates the same fabricated citation across
independent rewrite dispatches, and the reviewer logged "found no issues" on the same ungrounded
content both times, PeerReviewer isn't catching this specific failure mode, only the separate
grounding check does. The run correctly terminated via this project's own consecutive same problem
escalation rather than burning through all 8 attempts blindly, working as designed, not a bug. This
meets the Model Evaluation Standard's point about needing more than one run: two independent runs,
both citing the exact same fabricated Bell Wikipedia URL, not a single run fluke. It's a distinct
failure mode from the other disqualified candidates too, not the thin coverage non convergence
pattern, closer to a separately tested fine tuned model's own citation fabrication failure mode, but
here it resists correction across multiple write review fix cycles even with PeerReviewer's
approval, where that fine tune's version was a partial, improving but not fully closed gap.

## MiniCPM5 1B, evaluated as both a paired specialist and a full single model replacement, disqualified in both forms

Done across 2026-07-20 and 21. The user asked to check other MiniCPM4 family options after the
MiniCPM4-MCP evaluation below, and while research had already flagged this as a sub 1.5B model, far
below this project's own established capacity floor, the user's explicit framing was "one thing is
documentation, another is test, let's try," so it got tested live rather than ruled out on priors
alone.

Integration turned out genuinely simpler than MiniCPM4-MCP, confirmed by reading docs first this
time. MiniCPM5-1B emits XML style tool calls, a format close enough to the Hermes and Qwen
convention that Ollama's built in parser handles it natively, confirmed live, direct calls with a
tools parameter returned correct OpenAI shaped tool calls with zero custom proxy code. OpenBMB even
has an official Ollama deployment cookbook confirming the same integration path and recommended
sampling settings, used exactly as documented, not reverse engineered.

An isolated 5 case smoke test passed 5 of 5, with correct function selection and correct abstention
on a non tool question, honestly declining an arithmetic question rather than fabricating an
answer. One real gap was already visible in this isolated test though: one delegation call dropped
the actual task instructions, keeping only the task name, an argument completeness weakness, not a
format failure.

A live end to end test on the same query used throughout this evaluation produced the single most
favorable MiniCPM result of the day. It correctly found not just the arXiv preprint but also the
actual peer reviewed published version of the same paper, and correctly flagged that a third source
self labels "peer reviewed" without evidence of external review, a more careful preprint versus
published versus self claimed distinction than any earlier gpt-oss or MiniCPM4-MCP run made. The
Rust version came back correct too, and the tool error count was the lowest of any MiniCPM variant
tested, closest yet to the clean gpt-oss baseline. A real problem was still present though: one sub
agent got forcibly aborted twice for a quota loop before finally succeeding on the fourth retry
attempt, the same underlying category as MiniCPM4-MCP's issues, not reliably knowing when to stop,
in a different specific shape.

Then came a correction on 2026-07-21: every result above was very likely produced in unintended
think mode, not the nothink mode intended for this role. The user asked for an in depth read of the
full official documentation and skills tree before treating anything as a settled discard, all 23
currently relevant docs got read directly. This confirmed empirically that every live response from
the model's Ollama tag includes a populated thinking field with real verbose chain of thought, even
with a custom Modelfile injecting an empty think block prefix meant to force nothink mode, the
injection didn't suppress it. This wasn't a mistake unique to this setup either, it's a documented,
vendor acknowledged gap in Ollama's own official cookbook and shared by other edge and consumer
backends, since Ollama doesn't auto evaluate the GGUF embedded Jinja chat template, it falls back
to the Modelfile's own simpler template block instead. Only vLLM and SGLang were found to correctly
implement the real thinking toggle, since both actually evaluate the model's real HF template. The
practical path found: SGLang's own parser for this model only existed on an unreleased branch at
the time, but vLLM was more practical right then, the repo itself ships the needed parser file,
loadable into a normal install with a plugin flag, no from source build needed. The implication:
every positive result recorded above was very likely produced in the heavier, more deliberate think
mode, not the fast, latency bound mode this role actually calls for, so neither the positive
results nor the one real weakness could be trusted as representative of the model's intended
operating mode. This reopened the question rather than closing it either way.

The final verdict came after a genuine nothink mode retest via vLLM. Fixing the pre existing,
broken vLLM install (a missing library, then stale ROCm userspace libraries relative to the current
kernel, fixed via a proper reinstall with no kernel module involved, fully reversible; a
system level driver module attempt tried first failed on a genuine kernel symbol conflict and was
cleaned up before this correct approach was found) got it launched with the real tool call parser
for this model, memory utilization driven down since gpt-oss's usual footprint left no VRAM
headroom, swapping the Planner to a different model for this test only. Confirmed via direct curl
that real nothink mode now worked, no leakage, and DeepDelve needed zero new code for this, since
the client's own default options builder already threads the thinking toggle through at both
dispatch sites. The same live query used throughout this whole evaluation ran again, and the raw
session log told a worse story than the earlier, unintentional think mode run. A genuine content
hallucination reached the final report: the model's own first pass reasoning committed early to a
stale blog post as "the latest stable version," and even though it later correctly fetched the
actually current release page, which plainly stated the real version, confirmed by directly
grepping the saved source file, it never revised its earlier claim, the final report cited the
correct page as the source for the wrong value anyway. This is not a misread ambiguous source case
like an earlier MiniCPM4-MCP filename mistake, the correct number was sitting in a source the model
itself fetched and cited, and it reported the wrong one anyway, traced with certainty to this
model's own Searcher and Analyzer reasoning, not to the temporarily swapped in Planner's own
remediation passes.

`findings.md` itself never passed the grounding check on its own terms either, it shipped as an
auto recovered draft, the model had narrated the findings as chat text instead of calling the write
tool across the full retry budget, so the underlying content was never actually verified before
being carried into the final report. Six identical malformed tool calls also turned up, the model
confusing "fetch a URL" with "read a file I already wrote," calling the fetch tool with a
workspace relative path to a file it had already saved, repeated six times with no self correction.
Two literal placeholder strings for author names also reached the final report uncorrected. The
conclusion: genuine nothink mode was now confirmed reachable and correctly wired end to end, works,
zero new code needed, but this properly configured test was, on content reliability, worse than the
earlier, unintentional think mode run, not better. A single model generated hallucination that
directly contradicts its own cited source, shipped past an already degraded, unverified grounding
path, into the user facing report, is disqualifying for an unsupervised specialist role regardless
of mode. The sub 1.5B parameter budget had been flagged as a priors based concern from the very
start of this evaluation, and this live result confirmed rather than contradicted that prior.

This verdict then got re flagged on 2026-07-21, per the new Model Evaluation Standard's point about
isolation: it didn't actually isolate MiniCPM5-1B as the only variable, since the Planner and
Builder had been swapped off `gpt-oss:20b` to free VRAM for this run, and the uncorrected author
name placeholders were explicitly attributable to that swapped in Builder failing to catch them,
not to MiniCPM5-1B's own output. The traced to source version hallucination and the six malformed
fetch calls were still cleanly attributable to MiniCPM5-1B itself, confirmed via the raw session
log, so the discard wasn't baseless, but it had been reached under a confounded pipeline, not a
clean one. A clean isolated retest, keeping `gpt-oss:20b` in the Planner and Builder seat, was
initially proposed as the outstanding item, but the user rejected pursuing that pairing further at
all, since pairing `gpt-oss:20b` as coordinator with any small model as a specialist is a strategy
the user didn't want tried again regardless of which small model sits in the specialist slot.

A single model bake off run completed on 2026-07-21, clean and decisive: disqualified, no caveats
this time. MiniCPM5-1B got set as the model for every role, not just Searcher and Analyzer, the
same architecture every other bake off candidate in this project was measured under, and the one
evaluation this model had never actually had. It ran with the model's real full context via vLLM,
confirmed via direct curl before running anything: nothink mode clean, same infrastructure verdict
as before. The exact standing sales forecasting benchmark prompt ran against it. The result, traced
through the raw session log: the model called a workspace listing tool once, then `think_tool` with
near identical reflection text about 20 times in a row, burning its entire think tool quota without
ever once calling `delegate_tasks`, no Searcher was ever spawned, no findings were ever written. It
then asserted "I'll compile the findings and final report now based on the delegated tasks," a
flatly false claim since nothing had been delegated and no findings existed, repeated verbatim
several times in the trailing text output. The engine's own "not delegated" check caught this
correctly and the run terminated with no artifact, no fabrication reaching the user, the failure
mode this project's completion checks exist to catch, working as designed.

This cleared every point of the Model Evaluation Standard with no exceptions: operating mode
confirmed via raw API call before scoring, MiniCPM5-1B was the only variable in the entire
pipeline, nothing paired or swapped, backend and version stated. A second corroborating run wasn't
initially executed given how early and total the failure was, dead by turn 20 of a 30 call quota,
zero real work of any kind produced. Point 4 got corroborated with a real second run the same day
though: after this session separately found and fixed a real process hygiene bug, killing an
already running vLLM server with a hard kill signal orphans its engine child process, the user
asked whether that finding could have contaminated this verdict's own VRAM or context state.
Tracing the actual timeline showed the one stale process contamination during this evaluation had
happened before the scored run, so the scored run itself used a clean, correctly provisioned,
freshly confirmed server throughout, the original verdict was never actually contaminated. It got
re run anyway as a precaution, from a freshly clean GPU state, same full context, same nothink
confirmation, and reproduced the identical core failure, more events this time but again zero
delegation calls across the entire run, report never written. Point 4 was now genuinely satisfied,
not just argued around.

The final verdict, now doubly corroborated: MiniCPM5-1B is disqualified as a DeepDelve model
candidate in both forms tested, paired specialist (confounded, not re litigated per the user's own
decision) and full single model replacement (clean, decisive, reproduced on an independent run). No
further MiniCPM5-1B testing was planned.

## Qwen3 family think mode control confirmed broken on Ollama too

Found on 2026-07-21, surfaced while answering the user's direct question about whether the models
already benchmarked might have a nothink mode too, after the MiniCPM5-1B finding above. Every
Qwen3 benchmark row in this project's model table was very likely reasoning polluted. Both
mechanisms DeepDelve could plausibly rely on got tested live against Ollama. The standard thinking
disable flag over the OpenAI compat endpoint, the mechanism DeepDelve actually sends, had zero
effect, confirmed via direct curl, the model still burned its full token budget on unrequested
reasoning. Ollama's own native equivalent field, the mechanism Ollama itself recommends for hybrid
reasoning models and which DeepDelve wasn't sending at all at the time, turned out to be actively
worse than doing nothing: with it set to disable, the model still reasoned at length but the raw,
unstructured chain of thought got dumped straight into the actual content field with no separate
field at all, while setting it to enable correctly separated reasoning into its own field and left
content holding only the clean final answer. The "off" setting was the one that polluted the
model's real working output, "on" was the one that was clean.

This doesn't apply to `gpt-oss:20b`, the current default, since testing the same two mechanisms
against it found it also ineffective at fully suppressing reasoning, its harmony format always
produces an analysis channel by design, not a bug, but critically, Ollama keeps that reasoning
cleanly separated into its own field in both cases, never mixed into content, confirmed via the
client framework's own source. So gpt-oss's inability to fully disable thinking is benign here,
while Qwen3's content pollution bug is not. The implication: several Qwen3 candidates' live Ollama
benchmark runs were almost certainly running with large amounts of uncontrolled reasoning text
bleeding directly into every tool call argument and piece of written output across their entire
benchmarked runs, this whole time, a real, previously unknown contributing factor to their
disqualifying failure modes, layered on top of, not a replacement for, the capacity floor
literature evidence already cited elsewhere.

A retrospective audit later closed this out on 2026-07-28, confirming via a structural scan of
every run folder on disk, searching for the reliable persisted fingerprint of a forced final
cutoff, that no other disqualified candidate beyond the Qwen3 family rows already marked showed
this signature, ruling out the concern spreading further than already known.

The "not yet re tested" blocker eventually got resolved too, on 2026-07-28: at the time this open
call was left, the only known fix was a full vLLM serving stack swap, a big step, since reverted.
A new `api.backend: "ollama"` option added the same day gives the same clean nothink behavior
directly through Ollama's own native endpoint, live verified for `gpt-oss` and `Ornith-1.0-9B`, no
backend swap required.

The bug also got confirmed via vLLM to be Ollama specific, not a Qwen3 model limitation, the same
day it was found. Unloading gpt-oss from Ollama first to free VRAM, `Qwen/Qwen3-4B` launched
cleanly on vLLM. A direct curl against the real server, genuine chat template evaluation, confirmed
the standard disable flag gave a clean answer with zero think content anywhere, while explicitly
enabling it gave the full reasoning block inline in content, Qwen3's own convention keeps it there
unlike gpt-oss's separate channel, confirmed as the model's real, correct behavior, not a bug. A
real tool call request with thinking disabled came back clean too, no reasoning leakage, no stray
text. The conclusion: Qwen3-4B's nothink mode is real and works correctly end to end once served by
something that actually evaluates its chat template, Ollama's failure to do so is entirely Ollama's
own gap, not evidence against the model.

## MiniCPM3 4B, scoped and attempted as a single model candidate, left inconclusive

Done on 2026-07-21, after MiniCPM5-1B's disqualification, checking other real MiniCPM family
candidates. Two other MiniCPM4 variants got ruled out immediately, their own model cards document
no function calling support at all. MiniCPM3-4B looked genuinely promising: a documented BFCL v2
score of 71.6, beating several 7 to 9B models, Apache 2.0, native vLLM model support. An initial
conclusion that no vLLM tool call parser existed for its custom format got corrected by the user,
having only checked the locally installed vLLM package's bundled parsers, not OpenBMB's own repo,
which ships a ready parser and matching chat template for exactly this, needing two small
compatibility fixes for this vLLM version. Confirmed working after patching: real structured tool
calls out of a direct curl test, no narrated JSON.

A real hardware ceiling got found and applied correctly this time before benchmarking: this
model's non optimized in this config KV cache cost forced a real serving ceiling of roughly 6144
tokens on this GPU, well under the project's usual 16K token floor. The first response was to
proportionally scale the project's own context budget setting down and run the benchmark anyway,
but the user corrected this as the wrong general policy going forward, becoming a new Model
Evaluation Standard point: a candidate that can't clear roughly 16K tokens should be discarded
outright on hardware grounds, not accommodated by rescaling the project's own safety margins. This
specific run was allowed to finish anyway since it was already informative either way, but wasn't
treated as the template for future candidates.

The result: a real hang, not a clean pass or fail. The DeepDelve run itself showed zero visible
progress for over 16 minutes past the startup banner. The diagnosis pointed at OpenBMB's own
reference tool parser re scanning the entire accumulated generation text with a nested parentheses
regex on every single streamed token, a known catastrophic backtracking risk class, not something
DeepDelve's own code touches. The hung run got killed rather than let it burn GPU time
indefinitely. This wasn't a capability disqualification like MiniCPM5-1B's, since it never reached
the point of testing MiniCPM3-4B's actual research or delegation behavior at all, so per the Model
Evaluation Standard's point about confirming the operating mode before scoring, it didn't count as
a settled discard. It stayed an open infrastructure question, not "MiniCPM3-4B discarded."

## MiniCPM4-MCP, evaluated as a specialist role candidate

Done on 2026-07-20. Real infrastructure got built and kept, though the model itself wasn't yet
viable. The user surfaced OpenBMB's own repo, and the tool use SFT checkpoint got downloaded, not
the base chat model, since that base checkpoint doesn't inherit the fine tune's tool calling
numbers. A local tag got created with the context set to the model's real native max, confirmed via
the GGUF's own metadata.

A format mismatch got found and solved: this model's own embedded chat template doesn't emit
OpenAI style JSON tool calls, it emits a Python code block format instead, and Ollama's generic
tool calling support assumes OpenAI JSON and fails outright against it. A FastAPI translation
proxy got built, checked GitHub for prior art first, tailored to this model's actual documented
format instead of generic JSON prompting, that builds the model's own function block from an
OpenAI style tools schema, renders full multi turn history into the model's native turn format, and
parses its Python code block output back into OpenAI shaped tool calls JSON. Verified in isolation:
single turn and multi turn round trips, both correct.

New config plumbing, a specialist base URL escape hatch alongside the existing specialist model
option, made this pluggable for a specialist that needs a different endpoint entirely, not just a
different model name. A real bug got caught and fixed while wiring this in: the client object that
actually issues HTTP requests was still hardcoded to the main endpoint even after adding the
override parameter, so the first live test attempt silently bypassed the proxy entirely and hit
Ollama directly, the same format error as before this whole effort. Fixed.

A live end to end result, on the same Rust version and borrow checker query used throughout the
routing classifier verification earlier, held: the proxy received real traffic, tool calls flowed
correctly in both directions, the run completed with a real report. One genuine positive: this
run's chain, routed through this model, surfaced a real academic source the earlier gpt-oss run
never found, alongside the same arXiv paper both runs found. A real, distinctive new failure mode
also surfaced though, not predicted by the isolated tool call test: a nested Analyzer sub agent,
also routed through this model since Analyzer roles share the specialist tier, called its file
reading tools with its own task label instead of a real filename, repeatedly, never correcting
after identical "not found" errors each time, until it had to be re dispatched as a fresh instance
10 separate times. Reliability was also meaningfully worse than the current tier under real load,
53 tool errors this run versus 0 to 8 in clean baseline runs.

The verdict: the translation proxy infrastructure is sound and got kept as a real, reusable project
artifact, genuinely solving the format mismatch problem for any future similarly non OpenAI native
candidate. The model itself wasn't yet a viable specialist role candidate, directly the same
standing lesson this project has hit repeatedly, an isolated tool call test passing does not
predict live multi agent role reliability.

A correction followed the same day: the verdict above had been reached before reading OpenBMB's own
reference implementation and usage docs, and the user caught this explicitly, "I told you to search
implementations and you did the development believing you're a bad ass, don't do the mistake
again, if it's new we need to read documentation." Reading it afterward surfaced two real, concrete
gaps in the proxy, not assumptions: their own reference system prompt has explicit anti repeat tool
call guidance the proxy's system prompt never included, and their reference parser handles
Python keyword colliding argument names and hyphenated tool names via a temp rename round trip that
the proxy's simpler parser silently dropped. Both gaps got fixed, adding the anti repeat guidance
verbatim and replacing the parser with a proper AST walk ported from their own reference code,
verified in isolation against both previously silent parse failure shapes.

A third live test, same query, with both fixes, found the specific bug this was meant to fix,
task name as filename looping, did not recur, confirmed gone. But the run surfaced different
reliability problems in its place: search and fetch quota got exhausted from excessive
re querying rather than converging, the existing topical mismatch check caught the draft report
citing clearly unrelated sources as "Rust" sources, and the final report itself regressed in
accuracy versus the earlier successful run, citing a blog aggregator instead of the real peer
reviewed paper and reporting a slightly stale version number. The revised, still honest verdict:
the doc informed fixes solved the exact bug they targeted, but this model's reliability in this
real multi step research role remained inconsistent run to run, one problem fixed, two different
problems surfaced in its place. Still not a stable specialist role candidate as of this evaluation.

## `Tongyi-DeepResearch-30B-A3B`, two real benchmark attempts, both impractical

This is a 30B MoE model with 3.3B active parameters, same size class as `qwen3.6`, but trained
specifically for long horizon research. Reading the primary paper directly during a comparative
survey confirmed this is a single fine tuned model operating via ReAct or an "IterResearch" based
heavy test time scaling mode, not a multi agent system in DeepDelve's sense at all, no Planner
delegating to typed specialists with independent context, and it has no published runtime grounding
or citation verification layer comparable to DeepDelve's own, reliability comes from the training
pipeline rather than a deployment time safeguard. It's backed by a large, frontier lab scale
research program DeepDelve isn't attempting to match, if adopted it would be solving DeepDelve's
reliability gap by swapping in a much larger purpose trained model rather than by DeepDelve's own
verification layer approach, and would still need DeepDelve's own grounding checks layered on top
if per citation provenance matters for the use case.

A chat template and tool call compatibility check, done on 2026-07-12, resolved the flagged risk: a
community GGUF's chat template parses the model's native tool call XML into real structured tool
calls, verified live via a direct call with a tool schema. A real quick depth trial confirmed
delegation actually gets invoked with real specialist tasks and real fetches, passing the exact bar
another candidate, `devstral:24b`, had failed. The run didn't finish within a 5 minute smoke test
window though, since this model's thinking traces are verbose, so a real benchmark round needed a
longer time budget than the other local candidates, not a template fix.

Two real benchmark attempts followed, both inconclusive on quality, the model wasn't currently
usable at either quant tried, for two different reasons. At Q4_K_M, the run got killed at 1 hour 6
minutes by a `max_run_minutes` bug this exposed and fixed, but the GPU was genuinely computing the
whole time, real progress happened, delegation invoked, real fetches, just far too slow to be
practical. A lighter IQ3_M quant, expected to be the practical answer since it was noticeably
faster on the trivial smoke test, turned out worse on the real workload: over 37 minutes against the
actual Planner system prompt with zero progress, no todos written, no delegation at all, unlike the
heavier quant which had at least made real tool calls in a comparable window. The isolated single
tool call smoke test evidently didn't predict real workload viability at this quant level, a real
trial against the actual multi thousand token Planner prompt was the only test that meant anything,
and neither quant had passed one yet. Not recommended for further local benchmarking without a
materially different quant or a context and prompt length investigation into why the full system
prompt specifically breaks it.
