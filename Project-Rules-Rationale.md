# Project Rules Rationale

Why each rule in the repo's `CLAUDE.md` exists. The rules there are the short form; this page keeps the incidents.

## Completion checks and the architecture page
A 2026-07-24 session hit five real bugs in `src/engine/completion.py` in one sitting, several from the "one concept, several places to update by hand" shape. The swallowed-elif bug shipped twice (bd307f4, run 13); `tests/test_structural_checks.py` and its verdict matrix are the pin.

## TUI/CLI/API parity
`--resume-run` existed in the CLI for a full session (2026-07-12) before anyone noticed the TUI had no way to reattach an interrupted run. The run-lifecycle loop was unified on 2026-09-11 (`engine/run_loop.py`), but only the loop body: new surface-level features still need a manual check on each surface.

## Blast radius
Recurring failure: a feature built correctly for the path in front of you while a sibling path (other CLI mode, the log, the eval scorer, a TUI widget) stays unaware of it.

## session_status split trigger
2,000-3,000 words is the standard trigger for a running-memory file (external research on AI-agent memory-bank practice, 2026-09-04; see `session_status/2026-09-04.md`). `CURRENT.md` had reached 5,645 words before anyone checked.

## Evaluate runs unprompted
The 2026-10-21 free-form run passed every completion check with a 384-word report that cited 3 of 15 fetched sources and skipped the query's second half.

## Model Evaluation Standard
Written after two fairness gaps found on re-read: the heterogeneous-tiering result (`gpt-oss:20b` + `qwen3:4b`, 4.2x slower) was a foreseeable VRAM-thrashing outcome that should have been caught before the A/B; and MiniCPM5-1B's FINAL VERDICT swapped Planner/Builder off `gpt-oss:20b` to free VRAM, so it never isolated MiniCPM5-1B. Serving-layer bugs have masqueraded as model failures twice (Qwen3 think-mode passthrough; `mistral-nemo`/`llama3-groq-tool-use`/`llama3.2:3b` nested-array stringification). A stale hardcoded baseline cost a wrong A/B proposal on 2026-10-25. Point 6 added 2026-07-21.

## Thinking controls
`enable_thinking: false` was assumed to mean reasoning off; gpt-oss has only low/medium/high, boolean `false` sends no reasoning instruction at all. Found 2026-09-30 after a 51-minute run spent 48 minutes on hidden reasoning. The 2026-09-25 pipeline finding never reached the main path because other call sites were not grepped.

## Reading papers in full (5+ incidents, 2026-08-17 onward)
1. arXiv:2603.29231 stopped at page 6 of a real 23 (PDF metadata under-reported the count) and written up as confirmed.
2. arXiv:2602.08272 read 3 of 32 pages and dismissed as not load-bearing; the untouched body (pp. 4-12) was the most relevant paper in the review. User: "remember to read the papers properly, you're takin summaries".
3. MAST (arXiv:2503.13657) marked ✅ on 10 of 47 pages; Appendix A's 14-mode catalog never opened, only 4 codes extracted.
4. Same day: 7 papers verified by downloading the PDF and grepping the quote. That caught a real fabricated attribution (Kamoi/64.5%) but is a lesser tier than reading, and was redone properly.
5. Recurred again 2026-08-29 via a subagent summary.
