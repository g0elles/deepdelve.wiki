# Model Bake off

The full local model bake off history and verdicts, moved from `MODELS.md`. 27+ candidates tried
against DeepDelve's real multi agent roles, evaluated on two live benchmarks. `gpt-oss:20b` is
still the only one with a full pass on both. Passing an isolated tool call smoke test is never
sufficient, every candidate here was run through the actual pipeline. Full evidence trail lives in
the [Changelog](Changelog); this page is just the verdict summary. Verdicts follow the project's
own Model Evaluation Standard in `ROADMAP.md`: a discard needs more than one run, and serving layer
bugs get named explicitly rather than blamed on the model.

**As of 2026-08-29**: the original ranked research-report candidate list AND two rounds of fresh
literature search are now all fully exhausted — every named candidate found is DISQUALIFIED or
BLOCKED, including a same-day Hermes-4-14B template fix that genuinely worked in isolation but
still failed the real benchmark for a third, different reason, and `Qwen3.5:9b` (the strongest
newcomer — cleared every raw API-level check cleanly, including a live re-test of the Qwen3-family
think-mode bug, and showed the healthiest real-benchmark behavior of any small candidate this
whole bake-off: no fabrication, no malformed calls, no leaked reasoning across 4 runs — but still
0/4, hitting the same write-tool/time-budget ceiling every other small model has). A follow-up
search in gpt-oss:20b's OWN size class (~13-24B dense, or MoE) also closed the same day: two
independent dense ~24B architectures (`devstral:24b`, `mistral-small3.2:24b`) both hit an
~18-19 tok/s hardware ceiling, discarded without a benchmark run — see `ROADMAP.md`'s Model
Evaluation Standard point 7 for the generalized finding (dense >12B doesn't work on this GPU tier
at all; MoE "active param" savings don't apply to local VRAM either). No successor to `gpt-oss:20b`
has been found in ANY size class tried; `gpt-oss:20b` remains the only clean pass.

## Passed

**`gpt-oss:20b`** (~13GB). The default. 7/10 on Colombia B2B, real grounded reports on sales
forecasting re runs. High run to run variance but bad runs are honest, not fabricated. One standing
gap: on multi facet queries it reliably abandons the harder half rather than fabricating, confirmed
even after every pipeline bug was fixed, a genuine model capability limit, not a bug. Its own chain
of thought stays cleanly isolated by Ollama, so it doesn't pollute output.

## Disqualified

| Candidate | Size | Verdict |
| :--- | :--- | :--- |
| `qwen3.6` (35b a3b) | ~23GB | Researches well, reconstructs cited URLs from filenames at synthesis. † |
| `mistral-nemo:12b` | ~7-8GB | Genuine research happens, but joins the `thin_coverage` non convergence family on both Ollama and vLLM. |
| `nemotron-3-nano:4b` | ~3GB | Mixed root cause across 2 rounds (6 runs): a real behavioral gap (calls `web_search` but never `fetch_url_to_workspace`, 0 real sources), one concurrency/infra ambiguity, one confirmed Ollama XML tool-call parser crash (serving bug, not model quality). Retested clean under the full 2026-08-27 pipeline fixes, unchanged: 0.0/0.0/0.0. |
| Gemma 4 12B (`SetneufPT`) | ~7.2GB | Reasoning loop near the end, repeated delegation rejections. Retested with the attempt-budget fix (3→10): the qualitative retry-loop bug is genuinely gone, but this surfaced a root-caused, non-fixable hardware compute ceiling — 32.2 tok/s on this RX 9060 XT vs. 62.7 (`gpt-oss:20b`)/86.2 (`nemotron-3-nano`), confirmed against a third-party RX 7900 XTX benchmark reporting 35-45 tok/s for the same model. Genuine speed ceiling, not a bug. |
| `gemma4:e4b` (elastic 4.5B-effective) | ~7.5GB | The best showing of any small candidate tried: 2 of 3 runs produced genuine, non-salvage `final_report.md` with real citations, not fabrication — limiting factor is coverage breadth (asked for 4-6 niches, delivered 1) and grounding completeness, not total failure. Run 3 reverted to the common narration-collapse pattern (never called `write_workspace_file`). |
| `Hermes-4-14B` (NousResearch, Qwen3-14B base) | ~9GB | Tool-calling itself works cleanly through Ollama (unofficial but functional). Live-tested (not projected from throughput): 0/3 genuine, `planner_delegate_rounds: 0` in every run — the Planner never once called `delegate_tasks`, despite repeated nudges. Worse than `gemma4:e4b`. **Root-caused further and re-tested (2026-08-29)**: pulled the working TEMPLATE from `steelpuddles/hermes-4.3-36B:thinking-tools` (fixes the `.IsThinkSet`/`.Think` conditional this GGUF's auto-generated template lacked) and applied it to a new `deepdelve-hermes4-14b-fix` tag. The fix genuinely worked in isolation — clean reasoning suppression, `delegate_tasks` fired correctly in raw API tests — but the real 3x benchmark still scored 0.000/0.200/0.000 (mean 0.067): under the full production system prompt, the Planner now attempts `delegate_tasks` repeatedly (up to 122 times in one run) but not one attempt ever succeeds (`planner_delegate_rounds: 0`, zero errors — the calls just never land), a third distinct failure shape from the original. Root cause of THAT not pinned down (no raw transcript captured). Stays DISQUALIFIED; tags removed. |
| `Llama-xLAM-2-8b-fc-r` | ~8.5GB | Unblocked via a new generic Ollama↔OpenAI tool-call translation proxy (`finetune/tool_call_proxy.py`, xLAM format parser, 10/10 smoke-test pass) built specifically to rule out the format confound. Proxy held up cleanly (80 requests, 0 errors) — but the model itself still failed: empty-argument tool calls (`{}` on required fields), never broadened past one delegated task despite repeated nudges, and its one task's sources were flagged fabricated. Same outcome shape as the MiniCPM proxy: the connector worked, the model didn't. |
| `IBM Granite 4.1 8B` (`granite4.1:8b`) | ~5.3GB | First-party Ollama library model built for agentic/tool-calling use, and it showed. Best single-run score of any small candidate this bake-off (0.700): 29 correctly-decomposed tasks, correctly rejected delegating excluded-topic work, a genuine mixed verification ledger (not wholesale fabrication). But never called `write_workspace_file` for a real final artifact — 2 retest runs confirmed this recurs (0.0/0.0), one of which hit the wall-clock limit before even reaching a salvage draft. 3 runs total: 0.700/0.000/0.000. |
| `LFM2.5-8B-A1B` (Liquid AI) | ~4.8GB | DISQUALIFIED at the raw API-check stage, no benchmark run needed. Two doc-confirmed blockers (per Liquid AI's own model card, not just live testing): (1) natively writes Pythonic function calls (`<tool_call_start>[func(arg=val)]<tool_call_end>`), not JSON — Ollama's `tools` tag does an incomplete conversion, extracting the function name fine but serializing arguments as a Python-repr string, not valid JSON (same failure SHAPE as `llama3.2:3b`); the card's own documented workaround (ask for JSON via the system prompt) would need a per-model prompt hack, same class of accommodation `xLAM`/`watt-tool-8B` needed. (2) it's a reasoning model with no documented suppression mechanism — `think:false` does nothing, raw `<think>` leaks into `content`. |
| `Qwen3.5:9b` | ~8.5GB | The healthiest small-model behavior in this whole bake-off, still 0/4. Official Ollama build (architecture tag `qwen35`, distinct from the already-disqualified `qwen3`/`qwen3.6` lineage), 47 tok/s. Explicitly re-tested (not assumed fixed) the Qwen3-family think-mode-passthrough bug that hurt earlier candidates: native `think:false` cleanly suppressed reasoning with zero leaked `<think>` tags. 4 runs: 0.200/0.000/0.000/0.000 (mean 0.050) — one run (0.000) was confounded by real search-provider throttling (26/45 `web_search` failures, flagged by the engine itself as environmental), replaced with a clean 4th run (0/25 failures) that still scored 0.000. Across all 4 runs: no fabrication wholesale, no malformed tool-call arguments, no leaked reasoning — genuinely clean mechanics. Failure modes were all the well-known ones: run 1 salvaged after a `think_tool` loop-abort (never called `write_workspace_file`), run 2 ran out of the 18-minute budget mid-retry, run 4 (clean env) hit real `task_verification_flagged` fabrication on 2 of its tasks. |
| `devstral:24b` (Mistral, agentic coding) | ~14GB | DISQUALIFIED on hardware grounds, no benchmark run needed. Tool-calling itself is genuinely clean -- both previously-documented Ollama parser bugs for this model (an extraneous bracket in the tool-call tag, broken multi-tool-call-per-turn handling) do NOT reproduce on this install's Ollama version: a single clean tool_call, a correctly-split 2-task `delegate_tasks` call, and two genuinely independent `tool_calls` in one turn all came back well-formed. But raw throughput: 18.4-19.0 tok/s -- BELOW `gemma4:12b`'s own already-disqualified 32.2 tok/s ceiling at roughly double the dense parameter count (23.6B vs. 11.9B) -- and VRAM sat at 16.0-16.9GB/17GB even before any real conversation, the tightest margin measured this whole bake-off. |
| `mistral-small3.2:24b` | ~15GB | DISQUALIFIED on hardware grounds, same reasoning as `devstral:24b` -- the speed check alone was decisive, no tool-call testing attempted. 24.0B dense, 19.3 tok/s, essentially identical to `devstral:24b` despite a completely different architecture (Mistral3 vs. Devstral's Llama-based arch). VRAM 16.9GB/17GB, ~160MB headroom. Confirms the ceiling is architecture-independent at this size class, not a `devstral`-specific quirk. |
| Gemma 4 12B (`yuxinlu1` fine tune) | ~7.4GB | Repeats `write_todos` with byte identical args even after an explicit stop error, the most severe repetition loop found. |
| Bonsai 8B (1 bit) | ~1.2GB | Research fine, but skips `write_workspace_file` entirely in writer roles. |
| `qwen3:4b` | ~2.5GB | Repeats a canned "scope is complete" response instead of acting on nudges. † |
| `qwen3:8b` | ~8.8GB | Same `thin_coverage` non convergence, confirmed on both Ollama and vLLM with nothink verified clean. |
| `llama3.2:3b` | ~2-6GB | Array arguments come back as JSON encoded strings on Ollama, `llama.cpp`, and vLLM alike, confirmed model side, not serving layer (`ollama/ollama#6155` is not the cause). |
| `qwen2.5:3b-instruct` | ~2-6GB | Writer role never calls the write tool on Ollama; malformed tool JSON on vLLM. Two different failure modes, same verdict. |
| `InternScience/Agents-A1-4B` | ~5.2GB | Fabricates real sounding, never fetched Wikipedia citations; PeerReviewer approves them anyway. † Retested twice more (speed ruled out, 65.6 tok/s): stays DISQUALIFIED (0/3, then 0.2/0.2/0.0) but is the most promising candidate found across the whole bake-off — failures are concentrated (persistent task-level fabrication surviving `force_whole_rebuild`, a `think_tool` spam loop) rather than total capability collapse, and one retest run directly confirmed the `QuotaAbortException` fix converts a total-loss abort into a real, reviewable salvage. |
| `qwen3:4b` + GRPO fine tune | ~4.3GB | The targeted `thin_coverage` bug is gone, but citation fabrication persists untouched. |
| `qwen3-4b-combined-v2-lora` (7 dim GRPO) | ~4.3GB | Held out eval improved 0.615→0.781, real generalization, but citation fabrication and writer convergence still broken at 4B even with reasoning cleanly isolated (retested twice, clean the second time). |
| `Ministral-8B-Instruct-2410` | ~4.9GB | Passes a trivial single arg tool call, fails 3/3 on the real array of tasks schema, narrating JSON as markdown text. |
| `Falcon3-10B-Instruct` (community tool tag) | ~6.3GB | Real tool calling capability (TII's own training data confirms it), but only ~33% reliable, traced to a known Ollama bug where a tool name mismatch causes a silent empty response instead of an error. |
| `granite3.1-dense:8b`, `phi4-mini:3.8b` | 5.0/2.5GB | Both narrate tool calls as literal text despite claimed support. |
| `Phi-4` 14B (community tool tag) | ~9.1GB | 0/9 real tool calls, fully deterministic narration, worse than Falcon3's intermittent failure. |
| `llama3-groq-tool-use:8b` | n/a | Rejected at the schema stage. |
| `hermes3:8b` | ~5GB | Passes the isolated smoke test, but fabricates fictional system error text under DeepDelve's real prompt. |
| `mistral:7b-instruct` | ~5-14GB | Narrates its delegation call as markdown text instead of a real tool call. |
| MiniCPM5 1B | n/a | Zero delegation calls across every independent run, both as a paired specialist and full replacement. |
| `Tongyi-DeepResearch-30B-A3B` (IQ3_XS/Q2_K) | ~13.6GB | DISQUALIFIED after three live runs, three distinct serious failure modes, not one recurring bug. Run 1: citation fabrication. Run 2: an uncapped 27+ minute, 58,000+ token runaway generation with no stop/tool-call token ever emitted. Run 3, after adding a hard `settings.max_generation_tokens` cap specifically for this finding: the same runaway pattern recurred but was correctly bounded to ~12,000 tokens, 320 second clean exit, zero manual intervention, and the model still never once called `delegate_tasks` (0 findings, 0 fetched URLs, 0 sub-agent invocations across 4 completion-check attempts). Root-caused, not guessed: a documented failure class of aggressively-quantized reasoning models, EOS/stop-token probability degradation under low-bit GGUF quantization inflating reasoning-token counts (arxiv 2606.02011, arxiv 2606.25519, same-family precedent unslothai/unsloth#3721). Confirmed not fixable via decoding-parameter tuning: a live A/B test found the project's own lower temperature terminated more reliably than the model's Modelfile-recommended setting, the opposite of generic "avoid greedy decoding" advice. The generation cap itself is a genuine, independently valuable infrastructure fix (kept, applies to every future candidate), but bounding a runaway only converts it into a faster, cleaner failure, it does not restore reliability. |

**Ornith-1.0-9B** (deepreinforce ai, MIT license, ~9.5GB) deserves its own note: this closed a long
standing inconclusive status, since every prior run had an independent, non model confound (a chat
template bug, a native backend corruption bug, two DeepDelve bugs), all now fixed. The clean re
test on 2026-08-19 did real research cleanly, 17 sources, 22 findings, no corruption, no loop, but
at the delegation quota exhaustion point the Planner narrated its wrap up as chat prose instead of
calling the write tool. This is the same "narrate instead of write" failure class seen across most
sub 14B candidates tried, and is genuinely the strongest research quality candidate at this size,
the ceiling isn't research capability, it's converting research into a written artifact under
completion pressure.

## Inconclusive, blocked, or not yet viable

Not disqualifications, each hit an infrastructure or fairness blocker before the model's actual
capability was cleanly tested.

* **`qwen2.5-coder:14b-instruct`**: wrong tool parser on the first attempt (needs `<tools>` tags,
  not Hermes), and even with the correct community parser installed, roughly 50% unreliable
  extraction. Never cleanly resolved either way.
* **MiniCPM3-4B**: promising on paper (BFCL v2 71.6), but a real infrastructure hang, OpenBMB's own
  reference tool parser re scans the entire generation on every token, a catastrophic backtracking
  risk, not a DeepDelve bug. Never reached testing actual research behavior.
* **MiniCPM4-MCP**: real infrastructure built and kept (`finetune/minicpm_tool_proxy.py`, a
  translation proxy for its Python code block tool call format), but the model itself surfaces a
  different reliability problem each run, not yet a stable specialist candidate.
* **`ministral-3:8b`** (~6GB, Mistral's own Dec 2025 core library model, a distinct, newer family
  from the already disqualified October 2024 `Ministral-8B-Instruct-2410`): BLOCKED, not
  disqualified, not passed, by an open, unfixed upstream Ollama bug (`ollama/ollama#6351`,
  `#12064`) that corrupts a tool call's JSON whenever its content contains a raw newline, hit on
  both the native and OpenAI compat endpoints. Isolated smoke tests were the best of any candidate
  tried this session (5/5 and 3/3 real structured calls). Two real setup gaps got found and fixed
  first, a bare Ollama tag silently serving at 4096 tokens instead of this project's 16K floor, and
  a temperature far above Mistral's own documented ceiling for agentic reliability; fixing both
  took the score from a crash to 0.750, tying the `gpt-oss` baseline on one run. But across 5 full
  live runs, the JSON bug fired in 4 of 5, confirmed independent of context, temperature, and
  endpoint choice, and a retry-on-failure workaround didn't help either, since the
  near-deterministic decoding needed for Mistral's own tool calling reliability reproduces the same
  broken byte sequence on retry. The underlying research quality is genuinely good when a run
  completes clean. A real path back to vLLM (which has an official Ministral-3 recipe) was
  researched and ruled out, no pre-quantized checkpoint exists for this model at any size that fits
  this card, and every fallback path either reopens the ROCm bitsandbytes blocker already closed
  elsewhere or adds unproven risk. Closed out pending an upstream Ollama fix or a deliberate future
  AWQ self-quantization effort, not something to retry blindly.

* **`watt-tool-8B`**: BLOCKED, a different failure mode from every candidate above — no
  tool-calling template at all. Tried two independently-maintained GGUF conversions
  (`Nekuromento` and `mradermacher`); both show only `completion` in `ollama show`'s Capabilities
  list, and a raw `/v1/chat/completions` call with a `tools` payload returns a hard Ollama error
  ("...does not support tools"). Confirmed via the actual model card, not just the live
  rejection: the model is trained to emit a custom Python-call bracket notation
  (`[func_name(params=...)]`), not the standard `tool_calls` JSON schema — the same bespoke-format
  failure class as `Llama-xLAM-2-8b-fc-r`, but unlike that one, no proxy was built (would need a
  bracket-notation parser, not a JSON-array one). Both tags removed, no benchmark run attempted.

## Not attempted

`devstral:24b`, GLM 4.7 Flash, and `Ornith-1.0-35B` were all discarded on hardware grounds before
any pull, their real footprint (or the smallest available quant) exceeds this card's 17.1GB VRAM
budget. `ToolACE-8B` (named by a fresh candidate search, 2026-08-28) and `Hammer2.1-7B` (real
weights exist, no confirmed Ollama-compatible GGUF conversion found) stay deprioritized, narrow
function-calling finetunes overfit to schema correctness at the cost of general instruction
following, and neither is independently actionable yet. **`EGPO-4B`** (strong reported multi-turn
numbers from arXiv:2508.05118) was ruled out outright, 2026-08-28: the paper has no code/model
release statement anywhere in its full text, and its only linked repo (a different prior-work
project) explicitly says the weights are still pending internal review — no downloadable
checkpoint exists at all. *AgentFloor: How Far Up the Tool Use Ladder Can Small Open Weight
Models Go?* (arXiv:2605.00334) has since been read in full, see the
[Literature Review](Literature-Review-Bakeoff-Findings-2)'s AgentFloor section for what it found.

## Hosted

**NVIDIA NIM free tier**: best discovery quality of anything tried, but the quota wall kills a run
at around 10 minutes.

**DeepSeek V4 Flash/Pro**: disqualified, both variants, across 4 runs. Two real harness bugs got
found and fixed first (a hosted thinking mode control gap, and a guardrail starvation bug in the
API server's own budget cutoff), but even with both fixed, DeepSeek re fabricates the same
citations on redo, a genuine reliability failure, not an infrastructure artifact. Pro scored worse
than Flash despite costing roughly 3x more. Not disqualified for tool calling mechanics or "no
write access," both were clean or accurate.

## Cross cutting note: the Qwen3 think mode bug

Every row marked with a dagger above was very likely benchmarked with uncontrolled reasoning
leaking into its actual output, not the clean output its score implies. Neither the OpenAI compat
disable flag nor Ollama's own native `think: false` field suppresses Qwen3's reasoning, and native
`think: false` is actively worse than doing nothing, dumping raw chain of thought directly into
`message.content` with no separate field, while `think: true` correctly isolates it. This is
confirmed to be an Ollama bug, not a Qwen3 limitation, since the same model on a real vLLM server
gives clean, unpolluted output. `api.backend: "ollama"` (native `/api/chat`) now gives the same
clean behavior without a full backend swap, live verified for `gpt-oss` and `Ornith-1.0-9B`. Only
`qwen3-4b-combined-v2-lora` has been re benchmarked through this clean path so far; the rest of the
dagger marked rows still stand on their original, likely polluted scores. See the
[Changelog](Changelog) for the full trace.

The meta result across every run and model: no fabricated report has ever gotten past the grounding
gates unlabeled. The defense layer is the validated product; model quality only determines how
often it has to fire.
