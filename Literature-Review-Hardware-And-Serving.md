# Literature Review: Hardware & Serving

Part 4 of the [Literature Review](Literature-Review) — ROCm vs. CUDA, Ollama/llama.cpp
tuning, and the Qwen3 think-suppression investigation.

## 10. Solutions for recurring citation-fabrication across independent dispatches (2026-07-26)

**Why this exists**: two live incidents, same shape, different domains — 2026-07-24
(`calendarr.com`) and 2026-07-26 (`insidetx.com`, see `session_status/2026-07-26.md` for the full
live-run trace). A Searcher cites a plausible-but-wrong near-duplicate URL; the grounding-check
layer detects the mismatch at generation time and embeds a warning directly into that finding's own
`summary` text (`[SYSTEM VERIFICATION WARNING: this summary cites 'X', which does not match the
source URL you were actually given... Do not treat the associated claim as sourced when writing
findings.md.]`); a later fresh-context FindingsWriter dispatch is handed that exact warning text as
part of its evidence base — and cites the bad URL anyway, across 7 independent attempts in the
2026-07-26 run. A separate, related problem surfaced the same run: the new deterministic
FindingsWriter salvage (§ see `ROADMAP.md` History, 2026-07-26 entry) assembles `findings.md`
directly from raw structured evidence when the LLM produces nothing — but that raw evidence can
itself already carry the same fabricated citation, so the salvage inherits the poison. Neither
problem is solved by this session's existing fixes; both were flagged live and researched
immediately after, same rigor as every other section here (primary sources, no snippet-only
claims).

### Why the embedded warning gets ignored — a real, cited mechanism, not folklore

DeepDelve's warning is phrased as a negative instruction ("Do not treat X as sourced"), and negation
specifically is documented as fragile in exactly this way:
- **"Don't Think of the White Bear: Ironic Negation in Transformer Models Under Cognitive Load"**
  ([arxiv.org/abs/2511.12381](https://arxiv.org/abs/2511.12381)) — suppressing a concept requires
  the model to first internally activate it, which can PRIME reproduction of the forbidden content
  instead of avoiding it; circuit analysis shows middle-layer attention heads amplifying the
  forbidden token even as earlier layers attempt suppression. Directly plausible mechanism: naming
  the bad URL inside the warning re-activates it as a salient token, and FindingsWriter reproduces
  it.
- **"When Prohibitions Become Permissions: Auditing Negation Sensitivity in Language Models"**
  ([arxiv.org/html/2601.21433](https://arxiv.org/html/2601.21433)) — small models (1-4B) swing up
  to 76 points between "should X"/"should not X" framings; instruction-following often operates via
  surface pattern-matching, not true negation semantics.
- **"The Attentional White Bear Effect in Transformer Language Models"**
  ([arxiv.org/pdf/2605.28639](https://arxiv.org/pdf/2605.28639)) — related, corroborating finding.
- **"The Compliance Gap: Why AI Systems Promise to Follow Process Instructions but Don't"**
  ([arxiv.org/pdf/2605.01771](https://arxiv.org/pdf/2605.01771)) — broader, more general finding:
  agents frequently acknowledge process/constraint instructions embedded in context without
  executing on them at generation time. Directly matches DeepDelve's own already-catalogued failure
  taxonomy (MAST's "Disobey Task Specification," already cited in §1 of this file).
- Compounded by the already-established **"Lost in the middle"** effect
  ([arxiv.org/pdf/2403.05004](https://arxiv.org/pdf/2403.05004)) if the warning sits mid-context in
  a long evidence dump.

**Honest gap, explicitly not overclaimed**: no paper was found directly A/B-testing "structural
removal" against "textual warning" as a controlled comparison and declaring removal empirically
superior. The recommendation below is a strong INFERENCE from the negation-fragility literature plus
what CRAG/Self-RAG actually do (next section), not a directly cited head-to-head result.

### What CRAG and Self-RAG actually do (primary papers read directly, not a downstream implementation)

- **CRAG** (Corrective Retrieval Augmented Generation,
  [arxiv.org/abs/2401.15884](https://arxiv.org/abs/2401.15884)) — a SEPARATE, lightweight
  fine-tuned T5-large evaluator (not the generator LLM, not a prompted LLM call) scores each
  retrieved document. On high confidence, a decompose-then-recompose step splits documents into
  ~3-sentence "knowledge strips," re-scores each strip, and DISCARDS strips below threshold — only
  surviving strips reach the generator's context at all. Deterministic/structural filtering gated
  by a trained scorer, not a warning left in place.
- **Self-RAG** ([arxiv.org/abs/2310.11511](https://arxiv.org/abs/2310.11511)) — generates
  ISREL/ISSUP/ISUSE reflection tokens per passage, then uses them as HARD or soft constraints
  DURING DECODING — failing passages are structurally excluded from influencing output, not
  annotated and left in context.

Both converge on the same architectural choice DeepDelve does not currently make for this specific
failure: evaluate once, then structurally EXCLUDE, rather than leave flagged content in-context with
an instruction to avoid it.

### Cross-attempt memory of confirmed-bad items — a named, real pattern

**CiteGuard** ("Faithful Citation Attribution for LLMs via Retrieval-Augmented Validation,"
[arxiv.org/pdf/2510.17853](https://arxiv.org/pdf/2510.17853)) defines an exclusion set $E_k$ of
flagged items across $k$ iterations; the searchable space at each later iteration is
$D_k := D \setminus E_{k-1}$ — previously-flagged-bad items are structurally removed from what
later attempts can even retrieve. Directly applicable prior art for a persistent, cross-dispatch
blocklist: don't just warn each fresh dispatch, shrink what it's allowed to see. Related, softer
pattern found in deep-research-agent hallucination literature
([arxiv.org/html/2604.03173](https://arxiv.org/html/2604.03173), "memory screening" against
criteria including "instruction suppression" and "source trust" before re-entering context).

**Annotation vs. removal, fact-verification specifically**: no controlled comparison study found
directly stating annotation-only is empirically worse than removal — genuine gap, not manufactured.
Indirect support only: grounding-evaluation surveys
([arxiv.org/pdf/2407.12858](https://arxiv.org/pdf/2407.12858)) and selective-RAG work (SURE-RAG,
[arxiv.org/pdf/2605.03534](https://arxiv.org/pdf/2605.03534)) both frame the production-system
choice as "route to answer or abstain" when a claim can't be verified, i.e. exclusion/abstention
over the unverifiable claim, not annotation-and-hope — but this is inference from adjacent framing,
not a direct citation for the specific claim.

### Recommendation (synthesis, not a direct citation — flagged as such)

Fix in the deterministic Python layer, not the prompt, consistent with every other fix that's
actually held in this project's history (`ARCHITECTURE.md`'s own repeated "prompt-only fix didn't
hold" lesson, now independently corroborated by the negation-fragility literature above):

1. **For the recurring-fabrication problem**: when the grounding check flags a finding's citation
   as a mismatch (the check that currently only ANNOTATES the `summary` field), also set a
   structural flag on that finding record (e.g. `grounding_status: "citation_mismatch"`). When
   `_build_findings_source_material` assembles FindingsWriter's evidence, STRIP or excise the bad
   URL/claim pairing from flagged findings entirely — omit the finding, or keep the source's other
   verified content minus the specific unverifiable citation — instead of relying on the inline
   warning string to do the enforcement work. Mirrors CRAG's strip-level removal / Self-RAG's hard
   gating: filter before the generator sees it, don't ask it to self-censor mid-generation.
2. **A run-level blocklist** (CiteGuard's exclusion-set pattern): a small persistent set of
   confirmed-bad `(claim, url)` pairs in `RunState.data` (check the resume-carryover allowlist per
   `ARCHITECTURE.md` before adding a key), filtered against by EVERY later evidence-assembly point —
   Searcher retries, FindingsWriter retries, AND the deterministic salvage path. This is deliberately
   the SAME shared filtering step fixing both problems at once (the user's own framing: "all the
   eggs in the same basket") rather than two separate patches — the salvage path currently reads raw
   `run_state.data["findings"]` directly, so routing it through the same filter closes Problem 2 for
   free once Problem 1's filter exists.
3. **Keep the textual warning as cheap defense-in-depth only**, not the primary enforcement
   mechanism — don't invest further effort in strengthening/repositioning the warning wording itself
   (front-loading against lost-in-the-middle, escalating severity language, etc.); the
   negation-fragility research suggests that's fighting the actual failure mode rather than removing
   it.

**Implementation touchpoints** (not yet built, this section is research only): the grounding check
that currently annotates `summary` in `src/engine/completion.py`/`src/engine/orchestrator.py`'s
`_run_single_task`; `_build_findings_source_material` (`src/engine/completion.py`) for the
evidence-assembly filter; wherever the deterministic salvage reads raw findings (same function,
`_dispatch_writer_review_fix`'s `deterministic_fallback` caller); `ARCHITECTURE.md`'s resume-
carryover allowlist if a new `RunState.data` blocklist key is added, per its own checklist.

## 11. Is ROCm (not CUDA) the reason so many vLLM bake-off candidates showed edge-case instability, and did the community build something better for consumer AMD GPUs? (2026-07-26)

Prompted by a same-day vLLM bake-off session that disqualified/discarded 9 candidates in a row
(§ROADMAP.md History, 2026-07-26 entries) — several with genuinely weird low-level symptoms (a
silent zombie-process crash with zero traceback, intermittent empty `arguments: "{}"` JSON despite
a normal completion-token count, one garbled `[n {...` tool-call marker) alongside the expected
model-capability failures (`thin_coverage` non-convergence, narrate-instead-of-call). User asked
directly: is this hardware (`RX 9060 XT`, `gfx1200`, RDNA4, this project's ONLY GPU) the actual
common cause, and would CUDA (or a community-optimized alternative) have avoided it?

### 11a. What's confirmed ROCm/hardware-specific, and what isn't

**Confirmed, from this session's own live evidence plus primary-source verification, NOT just
inferred from the symptom shape:**
- `bitsandbytes`'s ROCm support gate is real and version-pinned: `vllm/model_executor/layers/
  quantization/bitsandbytes.py` (this project's installed vLLM 0.25.1) requires
  `bitsandbytes >= 0.49.2` specifically on ROCm (vs. `0.48.1` elsewhere) — this environment runs
  **exactly** `0.49.2`, the minimum floor, not a version with real production mileage above it.
- Community trackers (confirmed via direct fetch, not just search snippets) document that
  `bitsandbytes` quantization on ROCm was reportedly **non-functional** as recently as ~2024-2025
  ([llm-tracker.info/howto/AMD-GPUs](https://llm-tracker.info/howto/AMD-GPUs), dated ~May 2025:
  *"vLLM bitsandbytes quantization does not run w/ ROCm"*) — meaning the working-but-flaky
  support observed live today (6/8, 2/4, 2/3 reliability rates across three different candidates)
  is a recently-landed capability, not a mature one.
- vLLM's own official blog (primary source, fetched directly, Feb 2026:
  [vllm.ai/blog/2026-02-27-rocm-attention-backend](https://vllm.ai/blog/2026-02-27-rocm-attention-backend))
  confirms a real, current, two-tier support split: the optimized `AITER`-based attention backend
  targets **only** `AMD CDNA3 architecture hardware (Instinct MI300X, MI325X, MI355X)`; consumer
  Radeon GPUs get routed to the baseline `TRITON_ATTN` backend specifically because *"AITER
  primitives aren't available"* for them. This is AMD/vLLM's own current engineering priority,
  not a stale complaint.
- A secondary source (CraftRigs, March 2026) claims vLLM's AMD CI pass rate went from 37%
  (November 2025) to 93% (three months after a dedicated AMD CI pipeline went live December 29,
  2025) — **this specific number could NOT be independently verified against vLLM's own blog**,
  which doesn't mention it. Treat as plausible directional context (a real CI pipeline did recently
  launch), not a confirmed hard number.

**NOT ROCm-specific — the majority of today's actual DISQUALIFIED verdicts, confirmed by
cross-backend reproduction:**
- `thin_coverage` non-convergence (`mistral-nemo:12b`, today) reproduces **identically** on
  `qwen3:8b` across BOTH Ollama and vLLM (two completely different serving stacks, different
  precision paths) — ruling out a ROCm/quantization cause for this specific failure class. It's a
  genuine small/mid-size local-model self-correction limitation.
- `not_delegated`/narrate-instead-of-call (`mistral:7b-instruct`, `hermes3:8b`, today) is a
  text-generation-level behavioral choice, not a numerical-precision artifact — the same failure
  shape (narrating a tool call as prose instead of using the API) has been documented on
  Ollama-hosted candidates earlier in this project's history (Bonsai-8B, `qwen2.5:3b-instruct`).
- Fabricated/hallucinated content (Gemma-4-12B's fake context-overflow narrative,
  `hermes3:8b`'s invented system-error text) is a model-behavior failure mode, not a backend one.

**Conclusion on the core question**: ROCm's relative immaturity (specifically for `bitsandbytes`
quantization on **consumer** RDNA, as opposed to CDNA) plausibly explains the LOW-LEVEL edge-case
instability seen today (crashes, malformed JSON at 25-50% rates) — but does NOT explain the
MAJORITY of actual disqualifications, which are model-capability limits that reproduce identically
on other backends/precisions. Switching this project to a hypothetical CUDA setup would likely
reduce the flaky/crashy tail, but would not have changed most of today's verdicts.

### 11b. Did the community build something better for consumer AMD hardware specifically?

**Yes, but not the framework/backend expected — and one flashy specific claim was checked and
should NOT be repeated as fact.**

- `llama.cpp`'s ROCm/HIP backend — which is what **Ollama uses under the hood**, the exact serving
  layer this project moved AWAY from earlier in this same session — is repeatedly described across
  independent sources as mature and reliable for RDNA consumer cards, with **zero documented
  quantization-correctness complaints** found across this research, vs. vLLM+`bitsandbytes`'s
  documented history of not working at all until recently. Confirmed via a detailed, real-hardware,
  community-maintained GitHub discussion
  ([ggml-org/llama.cpp#15021](https://github.com/ggml-org/llama.cpp/discussions/15021)) covering
  RX 7800 XT/7900 XTX numbers extensively — purely performance-focused, no correctness bugs
  reported anywhere in the thread.
- `llama.cpp` also ships a Vulkan backend (RADV), independently community-optimized for RDNA
  (its original author used an RDNA2 device) — a real, actively-developed alternative to ROCm/HIP
  entirely. **But a specific claim that Vulkan beats ROCm by "+20%" on RDNA4 (from a personal blog,
  vachsark.com) could NOT be verified** (the source blocked automated fetching, HTTP 403) and is
  **directly contradicted** by the more thorough, multi-contributor GitHub discussion above, where
  real users show ROCm and Vulkan trading wins depending on workload shape (one prompt-processing-
  heavy case favored ROCm, one token-generation-heavy case favored Vulkan) on the same RX 7800 XT.
  **Do not cite the "+20%" figure — flag as a rejected/unverifiable claim if it resurfaces.**
- No dedicated third-party "ROCm fork optimized specifically for consumer RDNA" project was found
  by name in this research beyond `llama.cpp` itself and its Vulkan backend — the real story is
  that `llama.cpp`/`ggml`'s own upstream project (not a fork) already IS the community's
  consumer-AMD-optimized answer, and has been for longer than vLLM's ROCm story has existed in any
  serious form.

### 11c. Implication for this project, not yet acted on

This session's earlier move from Ollama to vLLM (`project_ollama_dropped` memory) was made
specifically to rule out two CONFIRMED Ollama-serving-layer bugs (think-mode passthrough,
`ollama/ollama#6155` nested-array stringification) as possible causes of prior disqualifications.
That reasoning still holds for the candidates it was meant to isolate. But this research suggests
the swap was a lateral trade, not a strict upgrade, for THIS specific hardware: it removed two
known Ollama bugs at the cost of trading into vLLM+`bitsandbytes`-on-ROCm's own, much younger,
less battle-tested failure surface (this session's zombie crash, intermittent empty-JSON,
garbled markers). Neither backend is unconditionally better here — they have different real bug
classes, and `llama.cpp`/Ollama's HIP path has the mileage/maturity edge specifically for
consumer RDNA. **Decided and acted on, same session**: reverted to Ollama as the permanent serving
backend. `~/.venvs/vllm` and vLLM-specific HF cache checkpoints deleted (~24GB reclaimed);
`~/.deepdelve/config.yaml` back on `http://localhost:11434/v1`/`deepdelve-gpt-oss:latest`,
`settings.skip_chat_template_kwargs` reset to `false`. This is an explicit, informed tradeoff, not
a full reversal of §11a/§11b's findings — the two original Ollama bugs that motivated dropping it
in the first place (think-mode passthrough, `#6155`) are still real and still apply to the
candidates they affect; accepted as the cost of `llama.cpp`/HIP's serving-layer maturity edge on
this specific hardware. Full detail in the `project_ollama_restored` memory / `ROADMAP.md`
History.

## 12. Ollama/llama.cpp tuning knobs for this specific hardware (2026-07-27)

Research only, nothing changed live. Hardware: AMD Radeon RX 9060 XT (gfx1200, RDNA4), 17GB VRAM,
ROCm 7.2.4, Ryzen 5 9600X (6C/12T), 30GB system RAM, Ollama 0.31.2. Prompted by wanting to know
whether standing up a raw `llama.cpp server` (vs. tuning Ollama's existing knobs) is worth the
backend-swap risk this project already walked back once with vLLM (§11).

**Flash attention + KV cache quantization** — the two real free levers, primary source
[Ollama FAQ](https://docs.ollama.com/faq):
- `OLLAMA_FLASH_ATTENTION` default `false`/auto, currently unset on this machine (confirmed via
  `systemctl show ollama`/drop-in inspection — not enabled).
- `OLLAMA_KV_CACHE_TYPE` (`f16` default → `q8_0`/`q4_0`) **only takes effect when flash attention
  is on** — setting the cache type alone with flash attention off does nothing.
- `q8_0`: ~50% KV cache memory, negligible quality loss (published perplexity delta +0.002 to
  +0.05). `q4_0`: ~25% memory, small-medium quality loss.
- **Not universal — gated by model architecture allowlist, not just backend.** Confirmed allowlist:
  `gemma3, gptoss, gpt-oss, mistral3, qwen3, qwen3moe, qwen3vl, qwen3vlmoe` — `command-r`/`llama3`
  silently fall back to f16 with no error.
  [ollama/ollama#13337](https://github.com/ollama/ollama/issues/13337). `deepdelve-gpt-oss` (gptoss
  arch) **is** on the list, so this is actually usable here.

**A documented ROCm crash mode on this exact GPU model — the important finding.**
[ggml-org/llama.cpp#21376](https://github.com/ggml-org/llama.cpp/issues/21376): RX 9060 XT
(gfx1200), 16GB VRAM — exact match for this machine. ROCm/HIP backend hard-crashes
(`cudaMalloc failed: out of memory` → segfault) when the KV cache allocation doesn't fit in
remaining VRAM after model weights load, instead of degrading gracefully. The **same config on
Vulkan spills to system RAM instead of crashing**. Reported unresolved as of research date, no
maintainer fix found. Directly relevant here: this box already runs close to the ceiling
(17GB total VRAM, `gpt-oss:20b` at `num_ctx 16384`, `OLLAMA_GPU_OVERHEAD` unset/`0` = zero reserved
headroom). Turning on flash attention to push context higher, without also reserving overhead
headroom, risks hitting exactly this crash.

**rocWMMA (flash-attn accelerator) support on gfx1200 — real but unconfirmed for Ollama's own
builds.** Primary source [ROCm/rocWMMA](https://github.com/ROCm/rocWMMA) confirms `gfx1200`/
`gfx1201` **are** officially supported (grouped under `gfx12`) — an aggregator claim found earlier
in this research pass ("RDNA3-only") was outdated/wrong, corrected against the primary repo.
However rocWMMA flash-attn requires the llama.cpp **compile-time** flag
`-DGGML_HIP_ROCWMMA_FATTN=ON`. Not confirmed whether Ollama's official prebuilt ROCm binaries ship
with this flag on — would need to check Ollama's release build scripts/CI directly, not done this
pass.

**Ollama ships an experimental Vulkan backend, on by default.** `OLLAMA_VULKAN` defaults to `true`
in current Ollama source (`envconfig/config.go`). Given the #21376 finding above, Vulkan may
actually be the more crash-resilient backend for this specific GPU under VRAM pressure — a
different claim than §11b's rejected "+20% Vulkan speed" one (that was about raw throughput from a
blocked/unverifiable source; this one is about crash behavior under VRAM pressure, corroborated by
a live GitHub issue against this exact card).

**Other confirmed tunables**, read directly from `envconfig/config.go`: `OLLAMA_NUM_PARALLEL`
(already `1` in this machine's live config, correct as-is), `OLLAMA_GPU_OVERHEAD` (bytes, default
`0` — likely mitigation for the #21376 crash mode), `OLLAMA_SCHED_SPREAD` (spreads layers across
multiple GPUs, irrelevant here — only one real GPU), `OLLAMA_IGPU_ENABLE` (default `true` — this
machine has a Raphael iGPU present alongside the discrete card; could not confirm from
`journalctl -u ollama`, which returned no entries, whether Ollama schedules anything onto it —
needs checking Ollama's actual log location before drawing a conclusion).

**Not confirmed / left open, not enough primary-source coverage to act on**:
- `num_batch`/`ubatch` (prompt-processing throughput vs. VRAM tradeoff, general llama.cpp guidance
  is 512-2048) — unconfirmed whether exposed as an Ollama env var or only as a Modelfile
  `PARAMETER`.
- CPU thread count tuning for the 6-core/12-thread 9600X — no primary source found specific to
  this; deliberately not guessing from general knowledge.

**Implication, not yet decided or acted on**: the two candidate changes with actual primary-source
backing are (1) `OLLAMA_FLASH_ATTENTION=1` + `OLLAMA_KV_CACHE_TYPE=q8_0` for the `gpt-oss` model
(architecture-allowlisted, real VRAM/context win) and (2) setting `OLLAMA_GPU_OVERHEAD` to some
explicit headroom value before doing (1), specifically because of the #21376 crash mode on this
exact card. Whether to also trial `OLLAMA_VULKAN` as the primary backend instead of ROCm is a
separate, bigger decision — it would trade ROCm's llama.cpp/HIP serving-layer maturity edge (§11)
for Vulkan's crash-resilience under VRAM pressure, and hasn't been benchmarked on this hardware at
all yet.

## 13. Qwen3 think-suppression: is it actually an unfixable serving-layer bug, or a fixable chat-template gap? (2026-07-28)

Prompted by a user-supplied primary source: a Reddit report ("I ran Qwen 3.6 locally for 45 days,
here are the results", r/LocalLLM) describing the exact "But wait... Actually..." unbounded
reasoning-loop pattern this project independently hit the same day (see `ROADMAP.md`'s
`qwen3-4b-combined-v2-lora` DISQUALIFIED entry). Two claims from that thread, checked against
primary sources rather than taken at face value.

### Claim 1: a numeric reasoning-token budget, not a boolean disable, is the community's real fix

The OP and multiple commenters (`awitod`, `vexatious-big`) report that a boolean thinking-disable
is unreliable even on their own setups ("It does it with Q8 too"), and that what actually works is
capping reasoning at a fixed token budget (~4096 tok) via `llama.cpp`'s own
`--reasoning-budget`-style controls. **Checked against Ollama's own docs
([docs.ollama.com/capabilities/thinking](https://docs.ollama.com/capabilities/thinking)):
Ollama's real native control is a top-level `think` field** (`true`/`false`, or a level string
`"low"`/`"medium"`/`"high"` for `gpt-oss`-family models specifically) — genuinely different from
what this project's `orchestrator.py::_get_default_options()` has been sending
(`chat_template_kwargs.enable_thinking` + `reasoning_effort`, both OpenAI/vLLM conventions, not
native Ollama ones). Ollama's docs confirm **no `max_thinking_tokens`-equivalent exists** on either
endpoint — the numeric-budget lever the Reddit thread describes is real for raw `llama.cpp` server
deployments, not currently available through Ollama at all (native or OpenAI-compat).

**Live-tested against both of this project's actual Ollama endpoints, same-day, same hardware**:
sent the correct native `"think": false` directly to `/api/chat` for `qwen3:4b` — still produced a
full, unabbreviated `<think>...</think>` block inline in `message.content` (not even routed to the
separate `message.thinking` field the docs describe for models that support it). Confirms this
project's already-known "Qwen3 think-mode passthrough" bug is not an artifact of using the wrong
parameter name (`chat_template_kwargs`/`reasoning_effort` vs. `think`) — the CORRECT, documented
native field fails identically. Ruled out: this is not a caller-side mistake.

### Claim 2: is the actual root cause a chat-template bug, not an unfixable serving bug?

A commenter (`i_am_me0_0`) reports the real fix for Qwen3.6's tool-calling/reasoning problems was
swapping in a community-patched chat template
([froggeric/Qwen-Fixed-Chat-Templates](https://huggingface.co/froggeric/Qwen-Fixed-Chat-Templates)
on HuggingFace), not a serving-layer flag. **Checked the repo's own README directly**: it documents
several real, specific template bugs, most relevantly an "agentic loop stalling" bug where the
official template's practice of injecting an empty `<think>\n\n</think>\n\n` block trains a "toxic
learning pattern" causing an "80%+ premature `<|im_end|>` stalling rate" — the model aborts a turn
instead of following through with content or a tool call. **This is a structurally different bug
from this project's own symptom, not the same one**: our smoke-tested Modelfile template (derived
from Ollama's own imported `qwen3:4b` GGUF template, `ollama show qwen3:4b --modelfile`) does the
OPPOSITE — it unconditionally opens a bare `<think>\n` at generation start with no forced-empty
`</think>` closing branch for the nothink case at all, so the model just keeps reasoning
indefinitely rather than aborting early. Two different template defects, same family, opposite
failure shape — confirms the underlying claim (Qwen chat-template correctness, not just serving
flags, genuinely governs think-block behavior) without over-claiming that froggeric's specific fix
applies unmodified here.

**Real caveat, not glossed over**: froggeric's README states coverage for "Qwen 3.5 and 3.6
variants" — it does **not** explicitly claim Qwen3 (4B) family coverage, which is what this
project's own LoRA fine-tune round is built on (`Qwen/Qwen3-4B`). Applicability to the 4B model is
a plausible lead, not a confirmed fix — would need its own direct template swap + live retest
before being treated as resolved, not assumed from the 3.5/3.6-scoped README.

### Where this leaves the standing "accepted, unfixed" bug framing

`ROADMAP.md`'s "Ollama restored" entry (2026-07-26) accepted Qwen3 think-mode passthrough as a
known, permanent tradeoff. This research suggests that framing may be premature: the actual defect
looks more like "this project's specific Modelfile template lacks the conditional nothink-closing
branch other Qwen3 chat templates (including community-patched ones) do implement" — a fixable,
template-level gap, not an inherent Ollama/llama.cpp serving limitation.

**Checked directly, same session**: `ollama show deepdelve-qwen3.6:latest --modelfile` has **no**
literal Go `TEMPLATE` think-handling logic at all — it uses `TEMPLATE {{ .Prompt }}` plus
`RENDERER qwen3.5` / `PARSER qwen3.5`, Ollama's newer built-in model-specific renderer/parser
plugin system, a structurally different mechanism from the hand-written Jinja-style Go template
this project's `qwen3:4b` import carries (no renderer/parser directives at all, `ollama show qwen3:4b
--modelfile` confirms this). So the working case isn't "a template with the right conditional
branch" as originally guessed — it's a different, newer Ollama subsystem entirely that the 4B
import doesn't use. **Revises, doesn't invalidate, the fixable-not-serving-bug framing above**: the
fix path most likely isn't "patch the Jinja-style template," it's confirming whether Ollama ships
(or can be pointed at) a `qwen3`/`qwen3moe`-family renderer/parser pair the way it does for
`qwen3.5`, and whether that's what actually needs wiring up for the 4B model. Not yet acted on —
would need checking Ollama's own renderer registry for a `qwen3` (non-3.5/3.6) entry before writing
any new Modelfile.

### 13a. Follow-up, same day: the renderer/parser hypothesis tested live — REJECTED, not just unconfirmed

Checked Ollama's own source directly (`gh api repos/ollama/ollama/contents/model/renderers`,
primary source, not an aggregator): `model/renderers/` has `qwen35.go`, `qwen3coder.go`,
`qwen3vl.go` — **no dedicated plain-`qwen3` renderer exists at all**. `renderer.go`'s
`rendererForName` switch confirms the `"qwen3.5"` registry name maps to
`Qwen35Renderer{isThinking: true, emitEmptyThinkOnNoThink: true}` and is looked up by bare string
key with **no model-architecture gating** — so a Modelfile can request `RENDERER qwen3.5` /
`PARSER qwen3.5` against ANY GGUF regardless of its actual reported architecture. Read the
renderer's own `Render()` source directly: when not thinking, it does exactly what was hoped —
emits a forced, closed `<think>\n\n</think>\n\n` block before the assistant turn starts
(`emitEmptyThinkOnNoThink` branch) — the precise mechanism our legacy Jinja-style Modelfile
template lacks.

**Live-tested against this project's actual `qwen3:4b` GGUF** (built a throwaway Ollama tag,
`FROM` the exact same blob `ollama show qwen3:4b --modelfile` already uses, with `RENDERER
qwen3.5`/`PARSER qwen3.5` instead of the legacy `TEMPLATE` block): the renderer swap loaded and
worked structurally (`think: true` sanity check produced clean, correctly-separated
`message.reasoning`/`message.content`, confirming the renderer itself functions correctly against
this GGUF). But **`think: false` still failed to suppress reasoning** — the model generated a full
reasoning block anyway, immediately after the renderer's own forced `<think>\n\n</think>\n\n`
prefix, and in this run also emitted a hallucinated extra tool call
(`example_function_name`, copied straight out of the renderer's own tool-call format instructions)
alongside the real one, repeated 5 times.

**Verdict: rejects, not just leaves unconfirmed, the "wrong serving mechanism" hypothesis for this
specific model.** Four independent combinations have now been tested and uniformly fail to
suppress thinking on this exact `Qwen3-4B` checkpoint: `chat_template_kwargs.enable_thinking` +
legacy template, native `think` field + legacy template (both endpoints), and now native `think`
field + the same battle-tested `qwen3.5` renderer/parser that works correctly for
`deepdelve-qwen3.6`. The common factor left standing is the model checkpoint itself, not the
serving mechanism — this specific Qwen3-4B weight set appears not to reliably honor a
forced-empty-think instruction the way Qwen3.5/3.6 do, regardless of how correctly that
instruction is delivered. Consistent with (but narrower than) froggeric's own explicit "Qwen 3.5
and 3.6" scoping — their fix, and Ollama's own working mechanism, may simply not transfer to plain
Qwen3 at all. **No further serving-layer/template lever identified to try** — the next
investigation, if pursued, would need to look at the model/training side (e.g., whether the LoRA's
own training data ever included nothink-formatted examples) rather than anything Ollama-configurable.

