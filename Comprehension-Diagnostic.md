# Comprehension Diagnostic (reading vs writing, 2026-10-24 to 25)

Question: when the sources are real full-text papers, does a local model fail at reading them or at writing from them? Protocol, keys and per-item grades live in `eval/comprehension/` (paper text stays local). Single run per model, one labeller, labelling after the first sets was not blind: these are diagnostics, not verdicts under the Model Evaluation Standard.

## Design
* 10 papers (5 biomedical, 5 other fields), all 2026, CC BY, chosen by a fixed rule. 101 keyed questions: number, comparison, limitation, direction, and "not stated" traps. Two papers reached the model garbled by PDF conversion (kept on purpose).
* Reading (R): whole paper in context (num_ctx 65536, temperature 0.2), one question at a time, graded against the key.
* Writing (W): one Builder call from a perfect hand-made findings file; every claim-bearing unit labelled for defects, severity 1 to 3.
* Rules fixed in advance: reading is a bottleneck above 20 percent wrong or invented; writing above 10 percent defective units.

## Results
| Model | Right (of 101) | Partly | Wrong | Invented | Empty | s/answer | Defective units | Sev 3 |
|---|---|---|---|---|---|---|---|---|
| gemma4:12b | 91 | 6 | 4 | 0 | 0 | 8 | 11.7% | 0 |
| gpt-oss, think=low | 85 | 6 | 8 | 2 | 0 | n/a | 20.3% | 0 |
| granite4.2:8b | 84 | 12 | 5 | 0 | 0 | 16 | 29.0% | 1 |
| Bolt-E4B | 82 | 13 | 6 | 0 | 0 | 9 | 11.6% | 0 |
| gemma4:e4b | 77 | 13 | 11 | 0 | 0 | 9 | 13.3% | 1 |
| gpt-oss, default | 74 | 3 | 5 | 0 | 19 | n/a | 15.4% | 0 |
| ornith-1.5:9b | 74 | 4 | 2 | 0 | 0 | n/a | 10.9% | n/a |

"Right" includes a correct "not stated". Writing rows use the same unit rule for every report.

## Conclusions so far
* Reading is not the main bottleneck for the better models (under 20 percent wrong or invented everywhere once empties are fixed). Writing is at or just above the 10 percent line even from perfect input.
* The gpt-oss default empties (19) were reasoning spirals; `think=low` removes them. This corrects the earlier note that the flag cannot change gpt-oss behaviour: it has no off, but low effort changes it. Low effort did not improve writing (20.3% vs 15.4%, noise to worse).
* Gemma 4 12B is the strongest reader; Bolt-E4B writes best among the small models and reads better than its base (gemma4:e4b).
* Granite 4.2 8B is the weakest writer: copies findings, rarely cites, invented confidence intervals once.
* Every model fails the same trap items: HIV vs school-children significance, "all correlations under 0.8", the 34.2% reward claim, text vs table quantization wording, ablation ranking. Those are the items to watch in any agent run.

## No-thinking format per model (raw-tested on Ollama 0.40.9)
* gemma4 family, Granite 4.2, Bolt-E4B: `think=false` is a real off (0 thinking characters). Gemma 4 puts `<|think|>` in the system turn; E2B/E4B emit no thought channel when off; 12B/26B/31B end the template with an empty thought channel, which Ollama's parser strips.
* Bolt-E4B: the imported GGUF had a generic template; a Modelfile with `RENDERER gemma4` and `PARSER gemma4` is needed for the switch to exist (false: 74 tokens vs about 240 with thinking).
* gpt-oss: no off, only low, medium, high.

## Not yet done
Ling-3.0-tiny, MiMo-V2.6-Distill-Qwen-9B, Marco-DeepResearch-8B, Tongyi-DeepResearch, optional Mellum. Per-model maximum useful context, speed and VRAM on the 16 GB card (num_ctx, KV-cache quantization, flash attention) are still to be measured.
