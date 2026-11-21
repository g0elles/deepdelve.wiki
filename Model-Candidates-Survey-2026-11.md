# Model Candidates Survey (2026-11-20)

A survey of models released since the last [Model Bake off](Model-Bakeoff) round, done while the Phase 3 comparison runs (wiki [Writer Redesign Plan](Writer-Redesign-Plan) row 3) used the GPU. It lists candidates for two roles: the general model (planner, judge, writer) and a new role, the decision model. Nothing here is a verdict: verdicts need the [Model Evaluation Standard](Roadmap) (raw-API test of the operating mode, candidate as the only variable, at least two runs).

## Method and limits

* **Sources:** ollama.com/library sorted by newest and each model's own library page; the Hugging Face API (`/api/models`, trending and newest text-generation models, plus searches for decision, grounding, citation and deep-research models) and model card metadata; one fetched `generation_config.json`.
* **Constraints applied:** fits the 16 GB GPU with the pipeline's 16,384-token context (every `call_json` and compiled-writer call requests `num_ctx` 16384); runs on Linux and ROCm through Ollama (MLX-only models excluded); thinking can be switched off or is absent.
* **Limits:** sizes, licences and descriptions are what the publishers state on their pages. No benchmark here is independent and nothing was run during the survey. Model names released after the assistant's training data were read from their pages, not recalled.

## 1. Queued: qwen2.5-14b-agent (user's custom Modelfile)

* Built 2026-11-05 from `~/Documents/Projects/Models/Modelfiles/qwen2.5:14b/Modelfile.qwen-agent`: `FROM qwen2.5:14b` (14.8B, Q4_K_M, 9.0 GB, stock Qwen2.5 tool template, default Qwen system line) with `num_ctx` 32768, `num_gpu` 99, temperature 0.2, top_p 0.9, repeat_penalty 1.05. Nothing in it is specific to coding despite its header.
* The pipeline overrides `num_ctx` to 16384 per request, so about 9 GB of weights plus about 3 GB of KV cache (estimate from the architecture, to be confirmed with rocm-smi under load).
* Vendor sampling (Qwen/Qwen2.5-14B-Instruct `generation_config.json`, fetched 2026-11-20): temperature 0.7, top_p 0.8, top_k 20, repetition_penalty 1.05. The pipeline sends temperature 0 to every model, so all candidates are compared at the same setting.
* No thinking mode. Prior data: one of five models in the 2026-11-19 scope-judge A/B (out rows kept 19 to 18 of 44, a fail like the others).
* Plan: raw-API check, VRAM check, then the c2 to c4 comparison queries, two runs each.

## 2. General models released recently

| Model | Source | Size, type | Licence | Fits 16 GB? | Note |
|---|---|---|---|---|---|
| `bonsai-2` / `prism-ml/Ternary-Bonsai-2-27B-gguf` | Ollama, HF | Qwen3.8-27B base, ternary weights, about 8.3 GB (also 2b, 4b, 9b) | Apache 2.0 | Yes | Only new 27B-class model that fits; thinking, tools, 262K context. Thinking off must be raw-tested. Top general pick |
| `OVHaiLLM/Olala-v1.0-mini-7A1B` | HF | 6.8B MoE, 1B active | Apache 2.0 | Yes | Multilingual, reasoning tag; small active size |
| `LiquidAI/LFM2.5-24B-A2B-GGUF` | HF | 24B MoE, 2B active, about 14 GB at Q4 | "other" (Liquid licence, unread) | Tight | |
| `sensenova/SenseNova-Loop-9B` | HF | 9B | Apache 2.0 per a third-party conversion | Yes | Gated, purpose unknown |
| `XHToken/Spark-X2.6-4B` | HF | 4B | Apache 2.0 | Yes | On-device agents |
| `mimo-v2.6` | Ollama | 9B | MIT | Yes | Is MiMo-V2.6-Distill-Qwen-9B, already in the [Comprehension Diagnostic](Comprehension-Diagnostic) (94 of 101) |
| `qwen3.8` | Ollama | only 27b, 18 GB at Q4 | | No | Its ternary form is bonsai-2 |
| `inkling-2-mini` | Ollama | 26B, 5.4B active, 20 GB | | No | |
| `flint` | Ollama, HF | 39.8B MoE, 23 GB | | No | Coding agents |
| NousResearch Arete-27B, Whittle-Next-27B-A3B, Nanbeige4.3-33B, Maxwell-V1-Flash (36.8B) | HF | 27B to 37B | | No | |
| `lfm3` | Ollama | 1.7B only | | Yes | Too small for the writer role |

Excluded on sight: uncensored and abliterated finetunes, community distills of Qwen3.5-9B (base already tested), cloud-only and 100B+ models (Kimi K3.1 Pro, Mistral Large 4, Muse Spark Open, GLM-5.3, DeepSeek-V4.1-Flash, MiniMax M3.1 Flash, Nemotron 3.5 Super). No research-agent model newer than Tongyi-DeepResearch-30B and Marco-DeepResearch-8B, both already tested.

## 3. Decision models (new category)

Ollama added decision models on 2026-09-29 (ollama.com/blog/decision-models; endpoint `/v1/systemone`, Ollama 0.35 or later; ours is 0.40.9). A request carries a `state` (text or JSON) and named typed questions: `noul` (yes/no, returns the probability of true), `choice` (options, returns a probability each) and `score` (ordered levels). Every option is scored in one forward pass and no text is generated; answers to different questions are independent. Input must fit 64 KiB of text and the loaded context.

This matches the judgements that failed on general models in the [Writer Scope and Coverage Probes](Writer-Scope-And-Coverage-Probes): a single yes/no call on a sentence or quote, where the literature that worked (LANCER's pointwise yes/no logit) used probabilities, not generated verdicts.

| Model | Base, size | Licence | Usable here | Note |
|---|---|---|---|---|
| `pplx-decider-flash` | Qwen3.5-4B, 5.6 GB | Apache 2.0 | Yes | Perplexity reports 58.88 on its Decision Index 0.3 (60.05 one question per request) vs 68.09 for the 27B `pplx-decider` (17 GB, does not fit) |
| `clef-flash` | 9B, 11 to 12 GB | Apache 2.0 | Yes | Multimodal |
| `d3` | 2b, 4b, 9b, 27b | Apache 2.0 | Yes (up to 9b) | |
| `autotrust-jev` / `autotrust/AutoTrust-Decider-Mini-9B` | 9b (35b too big) | Apache 2.0 | Yes | Most downloaded on HF (about 494K) |
| `tev1` | 0.8b, 4b | MIT | Yes | Together AI, experimental |
| `startlux-models/StartLux-Decision-v1.1` | 0.8B to 27B GGUF | | Yes (Instant variants, no thinking) | HF only |
| `nimble-v3` | Qwen3.5-9B | CC BY-NC 4.0 | Noncommercial only | Earlier `nimble` has a different licence |
| `kev`, `strands-decider` | | | No | Apple Silicon MLX runner only |
| `laya` | ModernBERT-large, 421M | | Possibly (CPU) | |

## 4. Status and next steps

* Downloaded 2026-11-20 (user approval): `clef-flash`, `d3:4b-q8_0` (`pplx-decider-flash` failed: MLX-only tags, see section 5).
* Decision probe pre-registered in `eval/decision_probe/PREREG.md`: scope (542 labelled judge candidates, the scope probe's bar) and answerability (486 labelled facet and quote pairs; precision 0.85, recall 0.80, pick 0.90), one question per request, both models, after the comparison batch and the qwen runs.
* General-model shortlist after qwen2.5: `bonsai-2:27b` (needs download approval and a thinking-off raw test).

## 5. Qwen tool calls on Ollama, and MLX (researched 2026-11-20)

**Tool-definition bug (ollama/ollama#14601, open).** Since v0.14.0 Ollama passes tools to templates as types whose `.Function` has no JSON `String()` method, so a template line `{"type": "function", "function": {{ .Function }}}` prints Go struct syntax, not JSON. The user's `qwen2.5-14b-agent` template has exactly this line (stock Qwen2.5 template). A third-party measurement in the issue (same GGUF, prompt as the only variable, 40 cases) found tool selection unaffected but exact arguments 31/40 under Ollama's rendering against 39/40 with the correct JSON schema, on qwen2.5:0.5b; qwen2.5:1.5b was unaffected on that set. Fix PR #18391 ("render tool function and parameters as JSON") is open since 2026-09-11; no release up to v0.40.17 mentions it.
* Template fix, confirmed by the issue reporter: `{{ .Function | json }}`. Prepared as a derived model in `eval/qwen_toolfix/Modelfile` (`qwen2.5-14b-agent-jsonfix`, original untouched) with a raw `/api/chat` check `eval/qwen_toolfix/raw_tools.py` (12 cases, structured `tool_calls`, right tool, exact arguments), to run original against fix.
* Server-wide alternative from ollama/ollama#19524 (closed): `OLLAMA_GO_TEMPLATE=false` drops the Go template so the runner uses the model's embedded Jinja template with llama.cpp's grammar-constrained tool calls. It fixed qwen3:8b there but not qwen2.5-coder:7b (calls still came back as JSON in `content`), and it would change serving for every model, so it is not used during comparisons.
* Scope: the evidence pipeline and the compiled writer call models with a JSON `format` schema, not the `tools` parameter, so the template bug does not affect the c2 to c4 comparison runs. It matters for the free-form agent loop.

**MLX.** Ollama's MLX engine runs safetensors models. It is on by default on Apple Silicon; on Linux it is an optional source build whose only documented GPU backend is CUDA 13 with cuDNN 9 (docs/development.md). No official ROCm backend exists. A one-person fork, `maternion/ollama-rocm-mlx` (MIT, 0 stars, last update 2026-09-28), adds an MLX ROCm backend for gfx1200, tested on an RX 9060 XT with ROCm 10; this machine has ROCm 7.2.4, and the fork replaces the system Ollama through a source build and a piped install script. Not adopted. MLX is not needed for the probe: `clef-flash`, `d3` and `tev1` ship GGUF (`q8_0`) tags. `pplx-decider-flash` ships only MLX-format tags on Ollama (pull failed with "this model requires MLX support"); Perplexity's GGUF is on Hugging Face but an import may not carry Ollama's decision capability, so `d3:4b-q8_0` replaced it.

**Version note.** This machine runs Ollama 0.40.9. Release notes add `d3` in v0.40.11, `d1` in v0.40.12 and AutoTrust in v0.40.15 (current: v0.40.16, v0.40.17 pre-release), so `d3` may need an upgrade; checked by a raw call before the probe.

Sources: github.com/ollama/ollama/issues/14601, /issues/19524, /pull/18391, release notes v0.40.10 to v0.40.16, raw.githubusercontent.com/ollama/ollama/main/docs/development.md, github.com/maternion/ollama-rocm-mlx README.

Sources (sections 1 to 4): ollama.com/library (newest), ollama.com/blog/decision-models, docs.ollama.com/api/systemone, ollama.com/library/{model} pages, huggingface.co/api/models, huggingface.co/Qwen/Qwen2.5-14B-Instruct generation_config.json, model cards named above.

## 6. Decision-model probe result (2026-11-20): FAIL, closed for clef-flash and d3:4b

Pre-registered in `eval/decision_probe/PREREG.md` before any run; per-row output in `eval/decision_probe/runs/`. Ollama 0.40.9 (no upgrade needed; both models answer on `/v1/systemone`). The endpoint ignores `options.num_ctx`; the publishers' Modelfiles set 16384 (clef-flash, 14.4 GB VRAM) and 4096 (d3); every probe input is under about 100 tokens. No text is generated, so sampling does not apply.

| Task | Bar | clef-flash (9B) | d3:4b-q8_0 |
|---|---|---|---|
| S, scope (542 rows, 44 out) | flag at least 2/3 of out rows, at most 15% of not-out | 19/44 = 0.43, 4.0% (AUROC 0.797) | 16/44 = 0.36, 7.0% (AUROC 0.785) |
| A, answerability (486 pairs) | precision 0.85, recall 0.80, pick 0.90 | 0.883, 0.739, 0.915 (AUROC 0.835) | 0.809, 0.876, 0.898 (AUROC 0.808) |

Round 2 (pre-registered amendment, same bars): the highest-ranked decision models that run as GGUF in Ollama within 16 GB, chosen from the JevBench leaderboard (benchmarkheaven.com/jev-models, 2026-11-19), where clef-flash scores 42.2 and the 4B d3 (board name d3-mini) 50.8.

| Task | nimble-v3:9b-q8_0 (CC BY-NC 4.0, board 56.5) | d3:9b-q8_0 (Apache 2.0, unranked) |
|---|---|---|
| S, scope | 25/44 = 0.57, 25.9% (AUROC 0.735) | 26/44 = 0.59, 10.8% (AUROC 0.852) |
| A, answerability | 0.904, 0.756, pick 0.941 (AUROC 0.859) | 0.845, 0.782, pick 0.949 (AUROC 0.796) |

All four models fail both tasks as tested: one long, LLM-style rule sent as `instructions`, no `criteria`, fixed 0.5 cut-off. That closes this way of asking, not decision models for these judgements. Decision models score answer tokens in one pass and are trained on short single-fact questions with true/false criteria (the documented format), and per-row probabilities sat mostly between 0.1 and 0.9.

An exploratory cut-off sweep on the same per-row files (post hoc, so not a pass) splits the two tasks: on answerability, a cut-off meeting both pair-level bars exists for clef-flash (0.24), d3:4b (0.61) and nimble-v3:9b (0.26), so the 0.5 cut-off, not the ranking, failed them; the fair test is a cut-off set on one labelled set and checked on a fresh one. On scope, no cut-off meets the label-grade bar for any model, but d3:9b is a near miss: at the cut-off that catches 30 of 44 out-of-scope rows it flags 15.5% of the rest, about 3 rows over the 15% limit. A round 3 for scope in the documented format (one short question with true/false criteria) was planned and closed without running after four EGM reviews (`eval/decision_probe/PREREG.md` Amendment 3). On these labels a model that follows the criteria cannot reach the bar: the final wording exempts about 15 of the 44 out-of-scope rows (heat pump vs boiler or oil furnace comparisons, heat-pump water heaters, Dutch truck charging), capping a faithful model near 29/44 against a 30/44 bar. The labels are also inconsistent on comparator sentences (near-identical heat-pump-vs-oil-furnace sentences labelled out, in or general), so no short single rule matches them.

**Status:** scope by decision model is closed on these labels; the blocker is the label definition, not the model. Next step, if pursued: re-label the contested comparator rows under a written rule, then pre-register afresh. Answerability by decision model is open: a cut-off set on one labelled set and checked on a fresh one. One line is worth a separate test: on answerability both 9B models clear the pick bar (0.941, 0.949, against 0.913 for the current `facet_unanswered` picker) but miss on recall. A pick-only use would need its own pre-registration on a fresh labelled set; tuning the threshold on this set would be post hoc. The pipeline's existing `facet_unanswered` picker stays (0.913 pick on the same set). clef-flash is close on answerability (fails on recall only); a larger or newer decision model would need its own pre-registered run.
