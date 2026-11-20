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

* Downloaded 2026-11-20 (user approval): `pplx-decider-flash`, `clef-flash`.
* Decision probe pre-registered in `eval/decision_probe/PREREG.md`: scope (542 labelled judge candidates, the scope probe's bar) and answerability (486 labelled facet and quote pairs; precision 0.85, recall 0.80, pick 0.90), one question per request, both models, after the comparison batch and the qwen runs.
* General-model shortlist after qwen2.5: `bonsai-2:27b` (needs download approval and a thinking-off raw test).

Sources: ollama.com/library (newest), ollama.com/blog/decision-models, docs.ollama.com/api/systemone, ollama.com/library/{model} pages, huggingface.co/api/models, huggingface.co/Qwen/Qwen2.5-14B-Instruct generation_config.json, model cards named above.
