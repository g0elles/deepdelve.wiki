# Writer Scope and Coverage Probes (2026-11-18 to 2026-11-19)

Five pre-registered tests that followed the [Writer Role A/B Results](Writer-Role-AB-Results). They looked at two faults the heat-pump smoke run of 2026-11-18 showed in the [compiled writer](Writer-Redesign-Plan): a sentence that states a figure outside the scope the request names (scope), and an overview that skips a part of the request (coverage). Each test had its bar written before any model output, per-row output kept in the repo, and one labeller who labelled blind to arm. Serving: Ollama, models ornith-1.5:9b and gemma4:12b (the [Default Model](Default-Model) candidates), thinking off, temperature 0. Branch `writer-redesign`.

## Summary

| Test | Files | Bar | Result | Action |
|---|---|---|---|---|
| Scope judge (model decides whether a quote's scope differs from the request) | `eval/judge_scope/` | pre-registered flag rates on out / not-out rows | ornith misses most out rows; gemma flags almost everything | Closed. `judge(query=)` path deleted (422368d) |
| Scope-disclosure rule (deterministic: a year or place in the quote dropped from the written sentence) | scratchpad, numbers below | pooled precision >= 0.80 | 0.19 (27 of 139) | Not built |
| Coverage probe (which kept quote answers each request part) | `eval/coverage_probe/PREREG.md` | answerability arm >= 0.75 and >= baselines | existing `facet_unanswered` 0.826 / 0.913 beats the new prompt | No new prompt; `facet_unanswered` is the picker |
| Overview slots replay (answering quotes first in the overview pool) | `eval/coverage_probe/PREREG_slots.md` | +0.10 facet coverage on both models | +0.084 gemma, +0.052 ornith | Reverted |
| Source-figure probe (order-of-magnitude rate conflict between sources) | `eval/source_figure_probe/PREREG.md` | >= 10 fires, precision >= 0.80 | 6 fires, precision 0.33 | Not built |

Shipped from this work: grounding number forms in `utils/grounding.py:extract_salient_terms` (1.5x, decimal-comma and spaced percents, a93c5fc) and the reader-notes thousands-separator fix in `utils/reader_notes.py:_nocomma` (8bdc52d).

## 1. Literature check

Papers read in full (PDFs in the gitignored `papers/`): Auto-ARGUE arXiv:2509.26184 (5 pp), LANCER arXiv:2601.22008 (17 pp), judgment distribution arXiv:2503.03064 (27 pp), Claimify arXiv:2502.10855 (50 pp), Crucible arXiv:2601.13222 (11 pp), GINGER arXiv:2503.18174 (5 pp), HLTCOE TREC 2025 generation notebook (8 pp). Figures were not readable as text.

* Every system in this set runs a 70B or frontier model for the judging step. The one small-model data point, HLTCOE run 28 with an 8B writer, scored support 0.251 and coverage 0.230 and the authors call it ineffective.
* Claimify (sec. 3.1) keeps context only when it changes the verdict. That points to disclosing scope, not filtering on it.
* arXiv:2503.03064's no-CoT advantage is measured on reward and preference tasks, and Mistral-7B pointwise is an exception (CoT better). It does not license a no-CoT scope judge.
* HLTCOE's "fix cite" (reassign a failing sentence's citation, else drop it) is weaker than what `writer/compiled.py:_replace_failing` already does (swap in a verbatim quote from the cited source, else drop).
* Repos inspected: castorini/nuggetizer (Apache), hltcoe/auto-argue (MIT), DylanJoo/LANCER (README says MIT, no LICENSE file), iai-group/ginger (no license). The prompts are reusable; none of the pipelines is.

Leads not read in full and not relied on: BinEval, CheckEval, TICK, CoveR, QUEST, arXiv:2606.01435.

## 2. Scope judge probe

Rows from the heat-pump run's candidates, labelled "out of scope" or not before the run. Counts are flagged / total:

| Model, design | Out rows flagged | Not-out rows flagged | Grade |
|---|---|---|---|
| ornith pointwise | 4 / 32 | 11 / 366 | Fail (misses) |
| ornith listwise | 16 / 32 | 89 / 366 | Invalid (24 of 398 broke the format) |
| gemma4 pointwise | 25 / 25 | 300 / 308 | Fail (flags almost all) |
| gemma4 listwise | 22 / 25 | 225 / 308 | Fail |

The two models fail in opposite directions, so the fault is the approach, not one model. Gemma's false flags mostly call a narrower quote a different one ("omits the other product", "annual vs lifetime", "names Ontario where the request names no place"), against the written rule. Excluding six debatable rows changes no grade.

## 3. Scope-disclosure rule

A deterministic check on the composed text: a period (year) or place in a quote that the written sentence drops. Corpus: the 33-folder replay on both models (375 and 410 non-extractive sentences; flag rate 10% and 16%). Precision: period dropped 0.26 / 0.33, place dropped 0.07 / 0.00, pooled 0.19 against a bar of 0.80.

False fires came from years that are update, retrieval or publication dates; digit-overlap anchoring ("12 mg", "1.3%" against "13%"); and a place pattern that matched months, organisations and acronyms. 26 of the 27 true fires are one narrow class: the data or survey year of a figure dropped ("(World Bank, 2025)", "a 2015 case study"). A rule for that class alone would be designed on these labels, so it needs fresh evidence folders to test it.

## 4. Coverage probe

5 saved folders, 23 request parts split by hand. Hit = the arm's pick answers the part (rubric in the prereg).

| Arm | ornith | gemma4 |
|---|---|---|
| A new answerability prompt | 0.739 | 0.826 |
| B existing `pipeline.run.facet_unanswered` | 0.826 | 0.913 |
| C relevance prompt | 0.391 | 0.435 |
| D word overlap, no model | 0.217 | 0.217 |

A misses its 0.75 bar on ornith. B clears every threshold set for A on both models, so per the prereg B is used and no new prompt is added. Misses cluster on the Raft/Paxos production-system parts; ornith once took a Vietnam quote for a Ghana part when no Ghana quote existed. The planner's facets already match the request parts, so no splitter is needed. The planner did drop Ghana from h25 entirely; that is a separate gap.

D ranks across all quotes, which is not what the production overview pool does (bridging quotes first, then two per facet). Section 5 tests the real pool.

## 5. Overview slots replay

The change: `facet_unanswered` records which quote answers each question, and `_overview_pool` puts those quotes first in each facet's two slots. Replay on the 33 folders, answering data recomputed per model, pool built with and without it (no writer calls). Label = the facet's slots hold a quote that answers the facet.

| Model | Without | With | Gained | Lost |
|---|---|---|---|---|
| gemma4 | 0.677 | 0.761 | 13 | 0 |
| ornith | 0.677 | 0.729 | 9 | 1 |

155 facets, 128 where the pools differ. Facets with identical pools were not labelled and count as a miss in both arms, which lowers the absolute rates but not the gain. The bar was +0.10 on both models; it failed and the change was reverted.

The live smoke on 2026-11-19 (`research_output/how_do_heat_pumps_compare_with_gas_furna_58773c_20261119_221912`) looked like a win at first: the overview covered cost and emissions. Checked against the evidence, the cost quotes were bridging quotes the old code already picked, and the change added a source stating "117 pounds of CO2 per therm" (about 10 times the true 11.7). The run was grounded and passed the scorecard, but that figure in its overview is wrong.

## 6. Source-figure probe

The smoke run raised a separate question: can code catch a source that is grounded but wrong? Three other fetched sources in that run gave 5.3 kg per therm and 53.1 kg per million Btu. `utils.grounding.cross_source_hits` misses this because it needs a two-word proper-noun subject and compares figures as strings.

Rule tested: a rate in a kept quote ("<number> <unit> per <unit>", units converted for mass, energy, volume, length, area) that another fetched source states at least 5 times higher or lower, with a shared word of four or more letters. Over 34 folders: 6 fires, 2 true (both the 117 lb/therm quote). The 4 false fires compare different quantities in the same units: upstream (well-to-tank) gas, combustion and grid electricity, all "kg CO2e per kWh". Not built. A version that requires two other sources agreeing with each other would remove these four, but it was designed on them and needs fresh folders. One real case in 34 runs makes this low priority.

## 7. Threats to validity

* One labeller for every test.
* The coverage probe has 23 parts, 9 of them from one folder (h25).
* The overview replay measures the pool, which is an upper bound: the writer uses two to four of its sentences.
* Reports that pass grounding and the scorecard can still carry a wrong source figure. Only reading the cited figures against other sources caught it here.

## 8. Comparison-pair probe (W4, 2026-11-22)

Question: none of 36 graded compiled reports for the comparison queries c2 (semaglutide vs naltrexone), c3 (Iceland vs Ireland after 2008)
and c4 (sugar tax, Mexico vs UK) makes the asked comparison. Is that the evidence (no comparable figures retrieved) or the writer?
Plan, rubric and results: `eval/writer_defects/PLAN_W4.md` in the repo (three EGM reviews, frozen before labelling).

* Step A, offline, 478 quotes of the 18 saved evidence sets labelled blind for comparable pairs (same sub-measure, period, form on both sides):
  c3 5/6 sets (writer gap), c2 0/6, c4 0/6 (retrieval gap). The c3 pairs are all one unemployment peak (Iceland 10.3% in 2009 against
  Ireland 16.1% or 15.1% in 2012): only 2 distinct pairs, below the 20-case floor, so the writer probe did not run. In 2 sets the pair
  reached one model call and the report still made no comparison; in 3 it never reached one call.
* B-retrieval, 8 live runs (ornith-1.5:9b), saved planner questions against hand-written questions naming side, sub-measure and period:
  no comparable pair in any set of either arm (bar failed for both queries). c2's targeted questions found both halves (naltrexone -4.7
  points in % heavy drinking days, semaglutide -13.7 points) but in different runs; c4 found no UK consumption change attributed to the
  levy in either arm, in Spanish.
* Reading: the comparison is lost mostly upstream. Planner changes would not fix it (the planner already asks one same-measure question per
  side); the next levers are the search language for a foreign-country side, and a writer step only once pairs exist.
* Also found: the "no like-for-like comparison was verified" line counts any sentence citing two facets as a comparison, so it printed in 1
  of 18 reports while grading found 0 comparisons.

## 9. Scholarly search in the pipeline (W8, W8b, 2026-11-22/23)
* Change tested: one Europe PMC search per facet in the pipeline's first round (OpenAlex as fallback), with abstracts or open-access full
  text kept as sources, and a paper found by both scholarly and web search kept once.
* First A/B (3 queries, 2 pairs): failed. The share-of-URLs metric counted the same paper twice (DOI link vs publisher link) and could not
  separate the effect from planner variance. Fixed the duplicate and redesigned the test.
* Second A/B (8 queries, 2 pairs each, planner frozen per pair, 2 A/A noise pairs, 36 runs, bar frozen before any run): **FAIL**.
  * Distinct peer-reviewed papers: ON ahead in 9 of 10 untied pairs (sign test p = 0.011), median +2, but two OFF runs of the same frozen
    plan differed by 6, so the gain is within run noise.
  * Pipeline time: median +84 s ON (limit +60 s). Cause measured offline: Europe PMC full-text requests often take 12-25 s and then return
    nothing usable.
  * No harm: 0 figures missing from saved sources, no scholarly source cited on the two non-academic guard queries.
* Outcome: reverted. A later attempt would fetch full text alongside the web fetch with a short timeout, once per paper, and needs more pairs
  to beat the noise floor.
* Kept from this batch (W9): the compiled writer honours `--style academic` (numbered markers, list headed References).
