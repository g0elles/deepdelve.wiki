# DeepDelve Wiki

This wiki holds the historical and reference material that used to live inside the main repo. We
moved it out so the README can stay short and the design and plan documents live here, focused on
what's currently true and currently open. Use the sidebar to jump around, or browse by category
below.

## Design & plans

* **[Architecture](Architecture)**: how the completion-check and writer-dispatch engine works. Read before touching `src/engine/completion.py`, resume, or `RunState.data`. This used to be `ARCHITECTURE.md`.
* **[Methodology](Methodology)**: why the verification layer is built the way it is, and what is novel about it. This used to be `METHODOLOGY.md`.
* **[Roadmap](Roadmap)**: what is done, what is open, and the incident history. This used to be `ROADMAP.md`.
* **[Whitepaper](Whitepaper)**: attribution by construction, what the stage-graph pipeline and compiled writer fixed and what they did not (2026-11). The era-1 whitepaper is archived as [Whitepaper-2026-08](Whitepaper-2026-08).

## History

Dated incident logs and closed out work.

* **[Changelog](Changelog)**: the dated history of the model bake off, live testing incidents, and
  architecture fixes. Split into a few parts (Recent, Findings From Live Testing, and a two part
  Investigation Log). This used to be `ROADMAP.md`'s "History" section.
* **[Completed](Completed)**: finished ROADMAP items, listed flat rather than as a dated log. This
  used to be `ROADMAP.md`'s "Completed" section.

## Model Research

Everything about which model DeepDelve runs on, and why.

* **[Model Bake off](Model-Bakeoff)**: the full local model bake off history and verdicts, one
  entry per candidate tried. This used to be `MODELS.md`.
* **[Model Candidates Survey 2026-11](Model-Candidates-Survey-2026-11)**: models released since the last bake off round that fit 16 GB, the user's qwen2.5-14b-agent Modelfile, and the new decision-model category (`/v1/systemone`).
* **[Fine-tuning](Fine-tuning)**: the GRPO fine-tuning history, from the first feasibility smoke
  test through each trained round's own live verdict.
* **[Literature Review](Literature-Review)**: the SOTA literature review behind DeepDelve's
  architecture decisions, split into six parts by topic (Verified Papers, Leads & Corrections,
  Architecture Synthesis, Hardware & Serving, and a two part Bake off Findings). This used to be
  `RESEARCH.md`. Part 6 is the [writer role](Literature-Review-Writer-Role) review (attributed report generation).
* **[Research notes](Research-Small-Model-Reliability)**: why small models struggle with this design ([Small Model Reliability](Research-Small-Model-Reliability)), why Builder fixes do not stick ([Builder Fix Durability](Research-Builder-Fix-Durability)), how agent harnesses are built ([Harness Design](Research-Harness-Design)), and the literature behind the open items ([Open Items Literature](Research-Open-Items-Literature)). The old `RESEARCH.md §N` references map through the [Section Crosswalk](Literature-Review-Section-Crosswalk). These used to be `RESEARCH*.md` files at the repo root.

## Reviews & Audits

Standalone reviews of DeepDelve against its own goals and against comparable projects.

* **[Academic Compliance Review](Academic-Compliance-Review)**: an audit of DeepDelve against its
  primary reference paper (DelveAgent, arXiv:2606.18648) and the 2026 literature. This used to be
  `feedback/academic_compliance_and_literature.md`.
* **[Comparative Analysis](Comparative-Analysis)**: DeepDelve compared against `nashsu/llm_wiki`
  and `CYC2002tommy/Deep Research Agent`. This used to be `feedback/comparative_analysis.md`.
* **[Landscape Survey](Landscape-Survey)**: a survey of the open source deep research agent
  landscape and the architectural patterns we considered for DeepDelve. This used to be
  `feedback/deep_research_landscape.md`.
* **[Codebase Review](Codebase-Review)**: a strict architecture and code critique of DeepDelve.
  This used to be `feedback/project_review.md`.
* **[Report Defect Audit](Report-Defect-Audit)**: a hand audit of ten finished reports (2026-10-24):
  every cited claim checked against its saved source, defects typed and ranked by severity, and
  what the existing checks did and did not catch. Provisional until the human review is done.
* **[Comprehension Diagnostic](Comprehension-Diagnostic)**: a controlled test of reading versus writing in 13 local model setups on 10 real papers (2026-10-24/25): results, effect of context size and sampling conditions, thinking-control behaviour, threats to validity, and candidate writer-role interventions.
* **[Default Model](Default-Model)**: the one place that states the default and evaluation-baseline model, the evidence behind the candidates, where the name is configured, and the change procedure. The project rules point here.
* **[Pipeline Model Comparison](Pipeline-Model-Comparison)**: first live comparison of ornith-1.5:9b and gemma4:12b on the deterministic evidence path (2026-10-25), the duplicate-facet attempts that failed, and the table of conclusions and the changes they lead to.
* **[Writer Redesign Plan](Writer-Redesign-Plan)** and **[Writer Role A/B Protocol](Writer-Role-AB-Protocol)**: the phased plan for the writer redesign with status, and the pre-registered test of it. Stage 1 results: **[Writer Role A/B Results](Writer-Role-AB-Results)**; the second-labeller procedure is the **[Human Labelling Guide](Human-Labelling-Guide)**. Scope and coverage follow-ups (2026-11-19, all failed their bars): **[Writer Scope and Coverage Probes](Writer-Scope-And-Coverage-Probes)**.

## Reference

* **[References](References)**: the full bibliography behind DeepDelve's architecture decisions.
  This used to be README.md's "References" section.

## Elsewhere

For setup, current architecture, and what's still open, see the main repo:
[README](https://github.com/g0elles/deepdelve#readme),
[ARCHITECTURE.md](https://github.com/g0elles/deepdelve/blob/main/ARCHITECTURE.md),
[METHODOLOGY.md](https://github.com/g0elles/deepdelve/blob/main/METHODOLOGY.md), and
[ROADMAP.md](https://github.com/g0elles/deepdelve/blob/main/ROADMAP.md).
