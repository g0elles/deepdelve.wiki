# Literature Review

SOTA literature review backing DeepDelve's architecture decisions. Standalone working document,
started 2026-07-19. Every claim distinguishes **primary-source-verified** (read the actual
paper/data directly) from **not yet verified** (only seen via `WebSearch`/`WebFetch` AI-mediated
summaries) — do not upgrade a claim's confidence without doing the verification pass first.

## Why this exists

DeepDelve's own bake-off (10 local-model candidates, 9 disqualified, `gpt-oss:20b` the only full
pass — see the [Model Bake-off](Model-Bakeoff) page) raised the question of whether the project is
hitting a real, externally-documented ceiling on small-model agentic reliability, or a
DeepDelve-specific gap. This review cross-checks that against current (2026) academic and industry
literature, using exact terminology discovered in primary sources to chain into further relevant
work (citation-chaining / snowball search), rather than generic keyword search alone.

## Methodology note (2026-07-19, self-correction mid-review)

The first pass of this review (papers found via `WebSearch`) was presented with more confidence
than it had earned — `WebSearch`/`WebFetch` return AI-generated summaries, not primary reading, and
several PDF fetches failed to parse. The user caught this and asked for the actual scientific
method: primary sources read directly, claims verified against the actual text/data/tables,
corrections made transparently where the summary was wrong or imprecise. Papers marked ✅ below are
primary-source-verified; papers marked ⚠️ are still only seen via search summary and should not be
treated as verified fact.

## Parts

1. **[Verified Papers](Literature-Review-Verified-Papers)** — primary-source-verified papers, the
   bulk of the review.
2. **[Leads, Corrections & Open Questions](Literature-Review-Leads-And-Corrections)** —
   terminology-chained leads not yet verified, downgraded/corrected citations, rejected reads, and
   open questions.
3. **[Architecture Synthesis](Literature-Review-Architecture-Synthesis)** — the routing-layer
   proposal, comparative survey, RAG reconsideration, novelty assessment, and citation-fabrication
   solutions.
4. **[Hardware & Serving](Literature-Review-Hardware-And-Serving)** — ROCm vs. CUDA, Ollama/
   llama.cpp tuning, and the Qwen3 think-suppression investigation.
5. **Bake-off Findings** — literature cross-checked directly against live bake-off incidents:
   - **[Part I](Literature-Review-Bakeoff-Findings)** — Ornith-1.0-9B, the Searcher over-fetching
     root cause, and the extended comparative survey.
   - **[Part II](Literature-Review-Bakeoff-Findings-2)** — the Lisbon/Mexico convergence chase,
     the 2026-08-17 7-fix arc, and AgentFloor.
