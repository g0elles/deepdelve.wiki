# Literature Review: Hardware & Serving

Part 4 of the [Literature Review](Literature-Review), ROCm versus CUDA, Ollama and llama.cpp
tuning, and the Qwen3 think suppression investigation.

## Solutions for recurring citation fabrication across independent dispatches

Done on 2026-07-26. This exists because of two live incidents, same shape, different domains,
on 2026-07-24 and 2026-07-26. A Searcher cites a plausible but wrong near duplicate URL, the
grounding check layer detects the mismatch at generation time and embeds a warning directly into
that finding's own summary text, and a later fresh context FindingsWriter dispatch is handed that
exact warning text as part of its evidence base, and cites the bad URL anyway, across 7 independent
attempts in the 2026-07-26 run. A separate, related problem surfaced the same run: the
deterministic FindingsWriter salvage assembles `findings.md` directly from raw structured evidence
when the LLM produces nothing, but that raw evidence can itself already carry the same fabricated
citation, so the salvage inherits the poison.

**Why the embedded warning gets ignored, a real, cited mechanism, not folklore.** DeepDelve's
warning is phrased as a negative instruction, "Do not treat X as sourced," and negation
specifically is documented as fragile in exactly this way. "Don't Think of the White Bear: Ironic
Negation in Transformer Models Under Cognitive Load" (arXiv:2511.12381) argues suppressing a
concept requires the model to first internally activate it, which can prime reproduction of the
forbidden content instead of avoiding it, with circuit analysis showing middle layer attention
heads amplifying the forbidden token even as earlier layers attempt suppression, a directly
plausible mechanism: naming the bad URL inside the warning re activates it as a salient token, and
FindingsWriter reproduces it. "When Prohibitions Become Permissions: Auditing Negation Sensitivity
in Language Models" (arXiv:2601.21433) found small models swing up to 76 points between "should X"
and "should not X" framings, since instruction following often operates via surface pattern
matching, not true negation semantics. A related, corroborating paper, "The Attentional White Bear
Effect in Transformer Language Models" (arXiv:2605.28639), backs the same finding. And "The
Compliance Gap: Why AI Systems Promise to Follow Process Instructions but Don't" (arXiv:2605.01771)
is a broader, more general finding: agents frequently acknowledge process or constraint
instructions embedded in context without executing on them at generation time, directly matching
DeepDelve's own already catalogued failure taxonomy via MAST's "Disobey Task Specification" mode.
This gets compounded by the already established Lost in the Middle effect if the warning sits mid
context in a long evidence dump.

One honest gap, explicitly not overclaimed: no paper was found directly A/B testing "structural
removal" against "textual warning" as a controlled comparison and declaring removal empirically
superior. The recommendation below is a strong inference from the negation fragility literature
plus what CRAG and Self-RAG actually do, not a directly cited head to head result.

**What CRAG and Self-RAG actually do**, checked against the primary papers directly, not a
downstream implementation. CRAG, Corrective Retrieval Augmented Generation (arXiv:2401.15884), uses
a separate, lightweight fine tuned evaluator, not the generator LLM, not a prompted LLM call, to
score each retrieved document. On high confidence, a decompose then recompose step splits documents
into short "knowledge strips," re scores each strip, and discards strips below threshold, only
surviving strips reach the generator's context at all. That's deterministic, structural filtering
gated by a trained scorer, not a warning left in place. Self-RAG (arXiv:2310.11511) generates
reflection tokens per passage, then uses them as hard or soft constraints during decoding, failing
passages are structurally excluded from influencing output, not annotated and left in context. Both
converge on the same architectural choice DeepDelve doesn't currently make for this specific
failure: evaluate once, then structurally exclude, rather than leave flagged content in context with
an instruction to avoid it.

**Cross attempt memory of confirmed bad items, a named, real pattern.** CiteGuard, "Faithful
Citation Attribution for LLMs via Retrieval-Augmented Validation" (arXiv:2510.17853), defines an
exclusion set of flagged items across iterations, with the searchable space at each later iteration
shrinking to exclude everything previously flagged bad, structurally removed from what later
attempts can even retrieve. That's directly applicable prior art for a persistent, cross dispatch
blocklist: don't just warn each fresh dispatch, shrink what it's allowed to see. A related, softer
pattern turns up in deep research agent hallucination literature (arXiv:2604.03173), "memory
screening" against criteria including "instruction suppression" and "source trust" before
re entering context.

On annotation versus removal specifically for fact verification, no controlled comparison study got
found directly stating annotation only is empirically worse than removal, a genuine gap, not
manufactured. Indirect support only: grounding evaluation surveys (arXiv:2407.12858) and selective
RAG work (arXiv:2605.03534) both frame the production system choice as "route to answer or abstain"
when a claim can't be verified, exclusion or abstention over the unverifiable claim, not annotation
and hope, but this is inference from adjacent framing, not a direct citation for the specific claim.

**The recommendation**, a synthesis, not a direct citation, flagged as such: fix in the
deterministic Python layer, not the prompt, consistent with every other fix that's actually held in
this project's history, now independently corroborated by the negation fragility literature above.
First, for the recurring fabrication problem, when the grounding check flags a finding's citation as
a mismatch, also set a structural flag on that finding record. When the evidence assembly function
builds FindingsWriter's evidence, strip or excise the bad URL and claim pairing from flagged
findings entirely, instead of relying on the inline warning string to do the enforcement work,
mirroring CRAG's strip level removal or Self-RAG's hard gating, filter before the generator sees
it, don't ask it to self censor mid generation. Second, a run level blocklist, mirroring CiteGuard's
exclusion set pattern, a small persistent set of confirmed bad claim and URL pairs, filtered
against by every later evidence assembly point, Searcher retries, FindingsWriter retries, and the
deterministic salvage path, deliberately the same shared filtering step fixing both problems at
once rather than two separate patches, since the salvage path currently reads raw findings data
directly, so routing it through the same filter closes the second problem for free once the first
filter exists. Third, keep the textual warning as cheap defense in depth only, not the primary
enforcement mechanism, don't invest further effort in strengthening or repositioning the warning
wording itself, since the negation fragility research suggests that's fighting the actual failure
mode rather than removing it.

## Is ROCm the reason so many vLLM bake off candidates showed edge case instability?

Done on 2026-07-26, and did the community build something better for consumer AMD GPUs? Prompted
by a same day vLLM bake off session that disqualified or discarded 9 candidates in a row, several
with genuinely weird low level symptoms, a silent zombie process crash with zero traceback,
intermittent empty JSON arguments despite a normal completion token count, one garbled tool call
marker, alongside the expected model capability failures. The user asked directly: is this
hardware, an RX 9060 XT, gfx1200, RDNA4, this project's only GPU, the actual common cause, and
would CUDA or a community optimized alternative have avoided it?

**What's confirmed ROCm or hardware specific, and what isn't.** Confirmed, from this session's own
live evidence plus primary source verification, not just inferred from the symptom shape:
`bitsandbytes`'s ROCm support gate is real and version pinned, this project's installed vLLM
requires a specific minimum bitsandbytes version on ROCm, higher than what's required elsewhere,
and this environment ran exactly that minimum floor, not a version with real production mileage
above it. Community trackers document that bitsandbytes quantization on ROCm was reportedly non
functional as recently as roughly 2024 to 2025, meaning the working but flaky support observed live
that day was a recently landed capability, not a mature one. vLLM's own official blog, checked
directly, confirms a real, current, two tier support split: the optimized attention backend targets
only AMD's data center CDNA3 hardware, and consumer Radeon GPUs get routed to a baseline backend
specifically because the optimized primitives aren't available for them, AMD and vLLM's own current
engineering priority, not a stale complaint. A secondary source claimed vLLM's AMD CI pass rate
jumped dramatically after a dedicated AMD CI pipeline went live, but that specific number couldn't
be independently verified against vLLM's own blog, treated as plausible directional context, not a
confirmed hard number.

Not ROCm specific though, and this covers the majority of that day's actual disqualified verdicts,
confirmed by cross backend reproduction: the thin coverage non convergence pattern reproduces
identically on the same model across both Ollama and vLLM, two completely different serving
stacks, different precision paths, ruling out a ROCm or quantization cause for this specific
failure class, it's a genuine small or mid size local model self correction limitation. The
narrate instead of call pattern is a text generation level behavioral choice, not a numerical
precision artifact, the same failure shape has been documented on Ollama hosted candidates earlier
in this project's history too. And fabricated or hallucinated content is a model behavior failure
mode, not a backend one. The conclusion on the core question: ROCm's relative immaturity,
specifically for bitsandbytes quantization on consumer RDNA as opposed to data center CDNA,
plausibly explains the low level edge case instability seen that day, crashes, malformed JSON at 25
to 50 percent rates, but doesn't explain the majority of actual disqualifications, which are model
capability limits that reproduce identically on other backends and precisions. Switching this
project to a hypothetical CUDA setup would likely reduce the flaky, crashy tail, but wouldn't have
changed most of that day's verdicts.

**Did the community build something better for consumer AMD hardware specifically?** Yes, but not
the framework or backend expected, and one flashy specific claim got checked and shouldn't be
repeated as fact. `llama.cpp`'s ROCm/HIP backend, which is what Ollama uses under the hood, the
exact serving layer this project moved away from earlier the same session, is repeatedly described
across independent sources as mature and reliable for RDNA consumer cards, with zero documented
quantization correctness complaints found across this research, versus vLLM and bitsandbytes'
documented history of not working at all until recently. This got confirmed via a detailed,
real hardware, community maintained GitHub discussion covering RX 7800 XT and 7900 XTX numbers
extensively, purely performance focused, no correctness bugs reported anywhere in the thread.
`llama.cpp` also ships a Vulkan backend, independently community optimized for RDNA. But a specific
claim that Vulkan beats ROCm by 20 percent on RDNA4, from a personal blog, couldn't be verified, the
source blocked automated fetching, and is directly contradicted by the more thorough, multi
contributor GitHub discussion above, where real users show ROCm and Vulkan trading wins depending
on workload shape on the same card. That 20 percent figure shouldn't be cited, and should be
flagged as a rejected, unverifiable claim if it resurfaces. No dedicated third party "ROCm fork
optimized specifically for consumer RDNA" project got found by name in this research beyond
`llama.cpp` itself and its Vulkan backend, the real story is that `llama.cpp`/`ggml`'s own upstream
project, not a fork, already is the community's consumer AMD optimized answer, and has been for
longer than vLLM's ROCm story has existed in any serious form.

**The implication for this project**, not yet acted on at the time. This session's earlier move
from Ollama to vLLM was made specifically to rule out two confirmed Ollama serving layer bugs, the
think mode passthrough and a nested array stringification bug, as possible causes of prior
disqualifications, and that reasoning still held for the candidates it was meant to isolate. But
this research suggested the swap was a lateral trade, not a strict upgrade, for this specific
hardware: it removed two known Ollama bugs at the cost of trading into vLLM and bitsandbytes on
ROCm's own, much younger, less battle tested failure surface. Neither backend is unconditionally
better here, they have different real bug classes, and `llama.cpp`/Ollama's HIP path has the
mileage and maturity edge specifically for consumer RDNA. Decided and acted on the same session:
reverted to Ollama as the permanent serving backend, an explicit, informed tradeoff, not a full
reversal of these findings, the two original Ollama bugs that motivated dropping it in the first
place are still real and still apply to the candidates they affect, accepted as the cost of
`llama.cpp`/HIP's serving layer maturity edge on this specific hardware.

## Ollama and llama.cpp tuning knobs for this specific hardware

Done on 2026-07-27, research only, nothing changed live at the time. The hardware: an AMD Radeon RX
9060 XT (gfx1200, RDNA4), 17GB VRAM, ROCm 7.2.4, a Ryzen 5 9600X with 6 cores and 12 threads, 30GB
system RAM, Ollama 0.31.2. This was prompted by wanting to know whether standing up a raw
`llama.cpp server` instead of tuning Ollama's existing knobs is worth the backend swap risk this
project already walked back once with vLLM.

Flash attention and KV cache quantization are the two real free levers, per Ollama's own FAQ docs.
`OLLAMA_FLASH_ATTENTION` defaults to false or auto and was unset on this machine at the time,
confirmed via checking the running service configuration directly. `OLLAMA_KV_CACHE_TYPE`, which
defaults to f16 and can be set to q8_0 or q4_0, only takes effect when flash attention is on,
setting the cache type alone with flash attention off does nothing. q8_0 gives roughly half the KV
cache memory with negligible quality loss per published perplexity numbers, and q4_0 gives roughly
a quarter with small to medium quality loss. This isn't universal though, it's gated by a model
architecture allowlist, not just the backend, confirmed allowlist includes `gemma3`, `gptoss`,
`gpt-oss`, `mistral3`, `qwen3`, `qwen3moe`, `qwen3vl`, and `qwen3vlmoe`, while other architectures
silently fall back to f16 with no error (`ollama/ollama#13337`). The project's default `gptoss`
architecture is on the list, so this is actually usable here.

A documented ROCm crash mode on this exact GPU model turned out to be the important finding:
`ggml-org/llama.cpp#21376` describes the RX 9060 XT (gfx1200) at 16GB VRAM, an exact match for this
machine, and the ROCm/HIP backend hard crashing with an out of memory error turning into a segfault
when the KV cache allocation doesn't fit in remaining VRAM after model weights load, instead of
degrading gracefully. The same config on Vulkan spills to system RAM instead of crashing. This was
reported unresolved as of the research date, no maintainer fix found. Directly relevant here, since
this box already runs close to the ceiling, with zero reserved VRAM headroom by default, turning on
flash attention to push context higher without also reserving overhead headroom risks hitting
exactly this crash.

rocWMMA, the flash attention accelerator, does have real support on gfx1200, though it was
unconfirmed at the time whether Ollama's own builds ship with it. The primary ROCm/rocWMMA repo
confirms gfx1200 and gfx1201 are officially supported, correcting an outdated aggregator claim
found earlier in this research pass that said RDNA3 only. However, rocWMMA flash attention requires
a llama.cpp compile time flag, and whether Ollama's official prebuilt ROCm binaries ship with that
flag on wasn't confirmed at the time, that would need checking Ollama's release build scripts
directly. Ollama also ships an experimental Vulkan backend, on by default at the time. Given the
crash finding above, Vulkan may actually be the more crash resilient backend for this specific GPU
under VRAM pressure, a different claim than the rejected "20 percent faster" one, this one is about
crash behavior under VRAM pressure, corroborated by a live GitHub issue against this exact card.

A few other confirmed tunables, read directly from Ollama's own config source: `OLLAMA_NUM_PARALLEL`
was already correctly set to 1 in this machine's live config, `OLLAMA_GPU_OVERHEAD` defaults to 0
bytes and is likely mitigation for the crash mode above, `OLLAMA_SCHED_SPREAD` spreads layers
across multiple GPUs and is irrelevant here since there's only one real GPU, and
`OLLAMA_IGPU_ENABLE` defaults to true, and this machine has an integrated Raphael GPU present
alongside the discrete card, though it couldn't be confirmed at the time whether Ollama was
scheduling anything onto it. A couple of things stayed genuinely open, not enough primary source
coverage to act on: prompt processing batch size tuning, and CPU thread count tuning for this
specific chip, deliberately not guessed from general knowledge. The implication, not yet decided or
acted on at the time: the two candidate changes with actual primary source backing were turning on
flash attention plus q8_0 KV cache for the `gpt-oss` model, since it's architecture allowlisted and
a real VRAM and context win, and setting an explicit GPU overhead value before doing that,
specifically because of the crash mode found above. Whether to trial Vulkan as the primary backend
instead of ROCm was a separate, bigger decision, trading ROCm's maturity edge for Vulkan's crash
resilience under VRAM pressure, and hadn't been benchmarked on this hardware at all yet.

## Qwen3 think suppression: an unfixable serving layer bug, or a fixable chat template gap?

Done on 2026-07-28, prompted by a user supplied primary source, a Reddit report describing the
exact unbounded reasoning loop pattern this project independently hit the same day. Two claims from
that thread got checked against primary sources rather than taken at face value.

The first claim: a numeric reasoning token budget, not a boolean disable, is the community's real
fix. Multiple commenters reported that a boolean thinking disable is unreliable even on their own
setups, and that what actually works is capping reasoning at a fixed token budget via `llama.cpp`'s
own reasoning budget controls. Checked against Ollama's own docs, Ollama's real native control is a
top level `think` field, true or false, or a level string for `gpt-oss` family models specifically,
genuinely different from what this project's own client had been sending, which used OpenAI and
vLLM conventions, not native Ollama ones. Ollama's docs confirm no equivalent to a maximum thinking
token count exists on either endpoint, the numeric budget lever the Reddit thread describes is real
for raw `llama.cpp` server deployments, not currently available through Ollama at all. Live tested
against both of this project's actual Ollama endpoints the same day, on the same hardware: sending
the correct native disable field directly to the native endpoint for `qwen3:4b` still produced a
full, unabbreviated reasoning block inline in the actual content field, not even routed to the
separate reasoning field the docs describe for models that support it. This confirmed the already
known "Qwen3 think mode passthrough" bug isn't an artifact of using the wrong parameter name, the
correct, documented native field fails identically, ruling out a caller side mistake.

The second claim: is the actual root cause a chat template bug, not an unfixable serving bug? A
commenter reported the real fix for a related Qwen3.6 problem was swapping in a community patched
chat template, not a serving layer flag. Checking that repo's own README directly, it documents
several real, specific template bugs, most relevantly an "agentic loop stalling" bug where the
official template's practice of injecting an empty think block trains a "toxic learning pattern"
causing a very high premature end of turn stalling rate, the model aborts a turn instead of
following through with content or a tool call. This is a structurally different bug from this
project's own symptom though, not the same one, this project's own smoke tested template, derived
from Ollama's own imported GGUF template, does the opposite, it unconditionally opens a bare think
block at generation start with no forced empty closing branch for the nothink case at all, so the
model just keeps reasoning indefinitely rather than aborting early. Two different template defects,
same family, opposite failure shape, confirming the underlying claim, that Qwen chat template
correctness genuinely governs think block behavior, without over claiming that the community fix
applies unmodified here. One real caveat, not glossed over: that README states coverage for "Qwen
3.5 and 3.6 variants" specifically, not explicitly the plain Qwen3 4B family this project's own LoRA
fine tune is built on, so applicability there was a plausible lead, not a confirmed fix.

This left the standing "accepted, unfixed" bug framing looking premature. A prior entry in this
project's own history had accepted Qwen3 think mode passthrough as a known, permanent tradeoff, but
this research suggested the actual defect looks more like this project's specific Modelfile
template lacking a conditional nothink closing branch other Qwen3 chat templates, including
community patched ones, do implement, a fixable, template level gap, not an inherent Ollama or
llama.cpp serving limitation. Checked directly the same session: a related model's Modelfile in
this project had no literal Go template think handling logic at all, it used Ollama's newer
built in model specific renderer and parser plugin system instead, a structurally different
mechanism from the hand written template the plain `qwen3:4b` import carried, which had no renderer
or parser directives at all. So the working case wasn't "a template with the right conditional
branch" as originally guessed, it was a different, newer Ollama subsystem entirely that the 4B
import didn't use. This revised, rather than invalidated, the fixable not serving bug framing: the
fix path most likely wasn't "patch the Jinja style template," it was confirming whether Ollama ships
a `qwen3` family renderer and parser pair the way it does for `qwen3.5`, and whether that's what
actually needed wiring up for the 4B model.

A same day follow up tested the renderer and parser hypothesis live, and rejected it, not just left
it unconfirmed. Checking Ollama's own source directly found no dedicated plain `qwen3` renderer
existed at all, only `qwen3.5`, `qwen3coder`, and `qwen3vl` variants, and the registry lookup for
the `"qwen3.5"` name has no model architecture gating at all, so a Modelfile can request that
renderer against any GGUF regardless of its actual reported architecture. Reading the renderer's own
source directly confirmed it does exactly what was hoped when not thinking, it emits a forced,
closed empty think block before the assistant turn starts, the precise mechanism this project's
legacy template lacked. Live tested against this project's actual `qwen3:4b` GGUF, building a
throwaway Ollama tag using that renderer instead of the legacy template: the renderer swap loaded
and worked structurally, a sanity check with thinking explicitly enabled produced clean, correctly
separated reasoning and content fields, confirming the renderer itself functions correctly against
this GGUF. But setting thinking to false still failed to suppress reasoning, the model generated a
full reasoning block anyway, immediately after the renderer's own forced empty think prefix, and in
this run also emitted a hallucinated extra tool call, copied straight out of the renderer's own
tool call format instructions, repeated 5 times.

The verdict: this rejects, not just leaves unconfirmed, the "wrong serving mechanism" hypothesis for
this specific model. Four independent combinations had now been tested and uniformly failed to
suppress thinking on this exact Qwen3-4B checkpoint, the OpenAI style flag with the legacy template,
the native think field with the legacy template on both endpoints, and now the native think field
with the same battle tested renderer and parser that works correctly for the related 3.6 model. The
common factor left standing is the model checkpoint itself, not the serving mechanism, this
specific Qwen3-4B weight set appears not to reliably honor a forced empty think instruction the way
Qwen3.5 and 3.6 do, regardless of how correctly that instruction is delivered, consistent with, but
narrower than, the community fix's own explicit "Qwen 3.5 and 3.6" scoping, their fix, and Ollama's
own working mechanism, may simply not transfer to plain Qwen3 at all. No further serving layer or
template lever got identified to try, the next investigation, if pursued, would need to look at the
model or training side, for instance whether the LoRA's own training data ever included
nothink formatted examples, rather than anything Ollama configurable.
