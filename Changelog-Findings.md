# Changelog: Findings From Live Testing

Part 2 of the [Changelog](Changelog) — informational findings not yet acted on.

### Findings from live testing (informational, not yet acted on)


- **SOTA literature review, durable conclusions merged 2026-07-20** (full detail, primary-source
  citations, and still-open leads in `RESEARCH.md`, which stays the standalone working document).
  - **MAST's 14-mode failure taxonomy (arXiv:2503.13657, NeurIPS 2025) maps closely onto this
    project's own bug catalog**, confirming DeepDelve's failures are named, published patterns
    rather than idiosyncratic bugs: FM 2.6 "Reasoning-Action Mismatch" = the "narrate instead of
    write" bug; FM 1.5 "Unaware of Termination Conditions" = the over-research/STOP-EARLY problem;
    FM 3.2/3.3 "No/Incorrect Verification" = the entire reason the grounding-check layer exists;
    FM 1.1 "Disobey Task Specification" = the exclusion-enforcement bug class. A follow-on
    production-telemetry replication (639K steps/23.6K runs, one closed-alpha platform) found
    verification gaps dominate real deployment failures while coordination failures nearly vanish
    (1.14% of runs) — closer to DeepDelve's own lived experience than MAST's benchmark-derived
    aggregate, though caveated as one platform, not peer-reviewed. A large-scale coding-agent study
    (arXiv:2605.29442, 16,118 validated episodes) independently found the same two DeepDelve
    patterns (inaccurate self-reporting ≈ "narrate instead of write"; constraint violation ≈
    exclusion-enforcement) in a totally different agent domain — real, cross-domain corroboration,
    not a DeepDelve-specific quirk.
  - **Three independent sources now converge on "verification/architecture amplifies a capable
    model, it doesn't rescue an incapable one"**: the capacity-floor paper (arXiv:2601.16280, 14B
    "minimum viable" for tool invocation), PIVOT (arXiv:2605.11225, "repair quality remains bounded
    by the underlying model reasoning capacity"), and ATLAS/AdaMAST (its own 8pp residual gap on
    OlympiadBench, attributed to an "architectural-vs-parametric distinction"). Relevant to every
    future decision about fixing a small-model gap with more structure vs. a bigger/better model.
  - **A third, distinct candidate mechanism for the recurring "real fetched content silently
    vanishes during final synthesis" pattern** (already independently observed 3 times in this
    project — quota-starvation drop, heterogeneous-tiering drop, citation-truncation drop, each
    fixed individually; see the scattered incidents at lines ~481, ~689, ~966, ~1440, ~1858 above).
    "Lost in the Middle" (arXiv:2307.03172, TACL 2024, foundational/highly-credible) shows models
    use context well at the start/end and poorly in the middle — a candidate SECOND cause distinct
    from truncation, not yet checked against DeepDelve's own findings-ordering. PIVOT
    (arXiv:2605.11225) adds a candidate THIRD: 100% of its tested models' thinking tokens fire on
    the FIRST turn (task decomposition), 99.2% of final-synthesis steps get ZERO thinking tokens,
    REGARDLESS of how large the thinking budget is raised — models don't naturally allocate
    reasoning to synthesis/verification, only to planning. None of these three are confirmed as
    DeepDelve's own root cause; each is a real, externally-sourced, testable hypothesis for the
    still-open "common structural cause" investigation already flagged in this file.
  - **CONFIRMED, 2026-07-21 — a 4th, DeepDelve-internal mechanism, ground-truthed against real
    `_run_state.json` files on disk, not a literature hypothesis.** Directly answers the
    heterogeneous-tiering incident's own open question above ("no quota exhaustion is visible in
    this run's own attempt log") — the missing variable was never a quota at all.
    - **Mechanism**: `sub_agent_timeout_minutes` (`src/engine/orchestrator.py:701-703,721-738`) is
      a hard wall-clock cutoff on a sub-agent dispatch's ENTIRE stream, independent of the quota
      pools and invisible to `completion_check_attempts`' logging. It can fire AFTER a
      Searcher/WebSearcher has already fetched a real URL (via `fetch_url_to_workspace`,
      tracked in `task_fetched_urls_ctx`) but BEFORE the model emits its synthesized summary text —
      leaving a `run_state.findings` entry with a REAL `source_url` whose entire `summary` is
      verbatim `"[SYSTEM: task '<name>' cut short -- sub_agent_timeout_minutes (N) exceeded...]"`,
      zero actual content. When `check_thin_coverage` (or a completion-check retry) redispatches
      the SAME `task_name` — a fresh-context dispatch with no memory of the earlier partial
      progress — the retry sometimes narrates genuinely good synthesized content but without
      re-fetching a URL this round (relying on reasoning/recall, or citing something not captured
      as a real fetch), landing in `add_finding`'s task_name-fallback bucket (see the source_url
      fabrication fix earlier this file). **The real content and its real URL end up split across
      two separate, un-mergeable `findings` entries for the same task** — one has the citable URL
      with nothing worth citing, the other has real content FindingsWriter cannot legitimately cite
      (per its own "never a bare task name" rule, correctly enforced). Net effect: the whole topic
      silently vanishes from `findings.md`, with nothing in the attempt log pointing at why.
    - **Confirmed NOT a one-off, ground-truthed against every real run on disk** (107
      `_run_state.json` files under `research_output/`): 44 findings entries across 9 distinct runs
      show the exact real-URL + timeout-cutoff-only-summary pattern. In 3 of those 9 runs, the full
      split-brain pattern is present — a same-`task_name` entry with substantial real-looking
      content (300+ chars) under the task-name-fallback `source_url` — confirmed reproduced across
      THREE different dates and backends: `20260714_201217` (`top_heuristics`), `20260718_141225`
      (the exact heterogeneous-tiering A/B run analyzed above — `background_heuristics`'s two
      cutoff entries carry the real `sciencedirect.com`/`forecastio.ai` URLs with nothing but the
      cutoff message, while a THIRD `background_heuristics` entry has a genuinely detailed N-BEATS/
      TFT/arXiv writeup under the bare task-name fallback), and `20260721_174718` (this same
      session's killed `qwen3:8b` vLLM re-test run).
    - **Candidate fixes, not yet implemented, pending user sign-off (touches the shared dispatch
      loop, every sub-agent's blast radius)**:
      1. **Ring-fence the timeout, mirroring the existing quota-fairness fix.** `check_quota`
         already ring-fences remaining QUOTA for a task that's shown real fetch activity (see the
         quota-starvation incident above); the same philosophy applied to
         `sub_agent_timeout_minutes` (extend the deadline once, by a bounded amount, for a task
         that has a real `task_fetched_urls_ctx` entry but hasn't finished synthesizing) would
         prevent the cutoff from ever severing a real fetch from its own summary in the first
         place — closest to a true root-cause fix, most consistent with prior art in this codebase.
      2. **Give a retry context of its own prior partial progress.** A redispatch of a `task_name`
         that already has an on-disk fetched file from an earlier cut-short attempt currently starts
         from a totally blank slate. Telling it explicitly ("you already fetched `<url>`, saved as
         `<filename>` — delegate it to an Analyzer now instead of searching again") would let the
         retry finish the SAME real work instead of restarting and orphaning it.
      3. **Contain, don't recover**: at minimum, a `findings` entry whose entire summary is the
         cutoff system message should be excluded from `_build_findings_source_material`'s citable
         entries (same treatment as today's non-http fallback fix) and named in the uncited-tasks
         note instead — turns a silent loss into an explicit, acknowledged gap even without
         recovering the content. Smallest fix, but doesn't rescue anything.
    - **1+3 IMPLEMENTED, 2026-07-21**, after a dedicated pre-implementation audit against the real
      code and external prior art (not just re-reading the plan). Audit found the recommendation
      itself sound but surfaced one real, non-obvious implementation risk before it shipped: an
      unbounded deadline extension could push a dispatch's `task_deadline` past `_build_client`'s
      own `sdk_timeout` (floored at 3600s), reintroducing the exact "SDK's blunt timeout wins the
      race" bug that timeout's own comment already documents fixing once. Reference check: Temporal's
      documented pattern for this exact failure class (long LLM activity, timeout severs partial
      progress) is heartbeat-and-resume — record partial progress as a heartbeat, extend the
      deadline instead of killing the activity — structurally identical to fix 1, confirming it's
      the standard answer, not a bespoke hack. Separately checked whether "just add real
      checkpointing" (candidate fix 4, previously deprioritized) has become easier anywhere since —
      no: LangGraph, the most checkpoint-mature agent framework, still has no native mid-node
      partial-state persistence in 2026 (its own forum confirms the workaround needs a raw async
      generator with every field manually wired to reducers, "fragile and easy to misconfigure"),
      confirming fix 4 was correctly scoped as new capability, not underestimated.
      - **Fix 1** (`src/engine/orchestrator.py`): `_ring_fenced_deadline` (new pure function, ~line
        171, next to `_extract_excluded_topics`) computes the capped extension —
        `min(task_start + sub_agent_timeout_minutes*2*60, task_start + sdk_timeout_ceiling-60)` —
        so the fix can never reintroduce the SDK-race bug. `_sdk_timeout_ceiling_seconds` (new, in
        `create_local_agent`, mirrors `_build_client`'s own `sdk_timeout` formula exactly) is the
        cap. `_try_extend_deadline_once` (new closure in `_run_single_task`, next to `task_deadline`)
        checks `task_fetched_urls_ctx` and extends once per dispatch; wired into both cutoff sites
        (the `remaining <= 0` branch and the `asyncio.TimeoutError` except, ~line 900-920) via
        `continue` instead of an immediate cutoff.
      - **Fix 3** (`src/engine/completion.py`): `_CUTOFF_ONLY_SUMMARY_RE` (new, right before
        `_build_findings_source_material`) matches the cutoff marker text when it's the ENTIRE
        summary (not when real content precedes it — a partial synthesis still gets shown). A
        matching entry now falls into the existing `uncited_task_names` branch instead of being
        rendered as a citable `### Source:` entry.
      - Both covered by `test_structural_checks.py` (new assertions: `_ring_fenced_deadline`'s cap
        math including the case where the SDK ceiling leaves no room to extend at all;
        `_CUTOFF_ONLY_SUMMARY_RE` against both marker variants and against real-content-plus-marker
        summaries) — full suite still passes.
  - **Comparative survey against 5 other real deep-research-agent projects** (Tongyi DeepResearch,
    dzhng/deep-research, CYC2002tommy/Deep-Research-Agent, SkyworkAI/DeepResearchAgent, nashsu/
    llm_wiki — all already credited in README's References) answered a deliberate test question from
    the user honestly: DeepDelve's 10-layer grounding pipeline is more elaborate than any of the 5
    for the SPECIFIC problem of post-hoc citation verification on a small/local model — but this is
    explicitly NOT "most sophisticated deep research agent, period." Tongyi DeepResearch solves
    reliability via a much larger purpose-trained model, a different and likely more effective lever
    DeepDelve's own local-only constraint doesn't have access to; and "sophisticated mechanism" is
    not the same claim as "proven real-world catch rate" — most of DeepDelve's own grounding checks
    still lack real-captured-fabrication test coverage (see "Test coverage debt" note in session
    history). See `RESEARCH.md` §7 for the full, appropriately-bounded writeup.
  - **A non-generative routing-classifier design for `delegate_tasks`** is now a scoped "Pending"
    item (see above) rather than a research note, prerequisite data already confirmed sufficient.
- **Full grounding/completion-check compliance audit (2026-07-18), all 12 README-claimed guarantees
  re-verified against the actual code, not just the docs.** Checked each of: URL grounding with
  path-boundary matching, content-level zero-fact-overlap, non-URL citation detection, regulation-
  identifier check, stub-fetch detection, `uncited_claims`, NLI entailment
  (`nli-deberta-v3-small`), atomic-claim segmentation (`decompose_claim_segments`), FEVER-style
  cross-source contradiction, topical relevance (`bge-reranker-v2-m3`), coverage accounting
  (`RunState.coverage()`), and the `test_structural_checks.py` verdict-matrix pin. **All 12 found
  genuinely implemented and reachable from the real completion-check flow** (`GROUNDING_CHECKS`/
  `COMPLETION_CHECKS` in `src/engine/completion.py:563-582`) — no dead code, no orphaned function,
  no early-return that silently skips a check, no always-false gating condition. Every check fails
  open (returns `None`) on model-load failure rather than crashing a run, confirmed as deliberate
  documented behavior rather than an oversight. `check_not_grounded`'s ordering as the last, generic
  catch-all in `GROUNDING_CHECKS` is deliberate so the more specific verdicts fire first. Net: the
  README's grounding-guarantees section does not overclaim relative to the code as of this date.
- **Grounding check verifies provenance, not topical relevance.** A live GOA (Grasshopper Optimization Algorithm) research query got a citation from `globaldrivetozero.org` — actually fetched, and sharing surface terms like "GOA"/"Goa" — that's actually about the Indian state of Goa's EV policy, not the algorithm. The URL-presence + term-overlap check passed it because it only checks "was this fetched" and "do terms overlap," not "is this source about the same subject." Acronym collisions are the clearest way to trigger this; unclear how common the failure mode is outside them. **Fixed 2026-07-14 — see "Completed" (Phase 4, `topical_relevance_problem`).**
- **JS-gated pages return bot-challenge stubs, not content.** Several fetches (Cloudflare "Just a moment...", a "Human Verification" page, a Prezi slide deck) came back as 16-18 byte stubs since the fetcher doesn't execute JavaScript. *(Fixed for most cases — see "Completed": headless/headed-browser fetch fallback, 2026-07-14. Recovers Springer (headless-sufficient) and MDPI (needed headed). NOT a universal fix: a genuine Cloudflare Turnstile challenge (ScienceDirect) resists both headless AND headed Chromium regardless of patience or `navigator.webdriver` spoofing — confirmed to be automation/CDP-fingerprint detection, not a solvable timing issue, and deliberately not pursued further; see the ScienceDirect sub-bullet above for the full investigation. Still correctly falls through to the stub flag rather than silently failing.)*
- **A citation being present in a report's "Sources" list doesn't mean it was fetched.** Across several market-research runs, more than half of named sources were routinely never actually fetched (recalled from the model's training data) — and when independently fact-checked, specific statistics tied to unfetched sources were measurably wrong, usually understated.
- **Hard exclusion rules ("do not research sector X") repeatedly fail to hold**, confirmed across at least 2 independent runs with different prompt wordings: an explicitly-excluded "Agricultural"/"agribusiness" sector got researched and included in the final report anyway — once purely from memory, once with the model actually delegating and fetching a real source for the excluded sector. Simply naming the exclusion in the prompt isn't enough; `delegate_tasks`'s existing dispatch-time skip (`_extract_excluded_topics`) only stopped NEW research on the topic, not the topic showing up in the final report anyway via a sibling task's tangential findings. **Fixed 2026-07-14** — see "Completed" below (`check_excluded_topic`).
- **Non-URL "citations" evade the grounding check entirely.** A live report sourced several claims to `"Expert opinion from a cold storage facility manager in Colombia"` — not URL-shaped, so `extract_cited_urls` never sees it, even though it's exactly as ungrounded as a fabricated URL. The grounding check's whole model is "cross-reference cited URLs against fetched URLs" — a citation with no URL at all currently gets a free pass. **Fixed — see "Completed" above (`non_url_citation_check`).**
- **Scaling down scope (12 sectors → 5) improved surface polish, not actual grounding rate.** A 5-sector re-run produced far more plausible-looking, consistently-formatted citations than a 12-sector run, but cross-referencing against `_run_state.json`'s real `fetched_urls` showed most of them were still fabricated — only 5 URLs were ever fetched all run, while the final report cited well over twice that many distinct domains. Fewer sectors did not proportionally reduce the fabrication rate.
- **Shared cumulative `web_search` quota pool can starve a specific task of the ability to
  synthesize what it already fetched (2026-07-14).** Live sales-forecasting benchmark run
  (`research_output/i_want_documentation_on_heuristic_algoritms_for_de_20260714_225720/`): the
  final report was well-grounded on its technical content but silently dropped the Colombia
  cultural-context section (holidays/paydays) ENTIRELY, despite the query explicitly requiring it
  and the research genuinely happening — NOT the same bug as the FindingsWriter dedup fix shipped
  earlier this session (that fix worked correctly here; the empty-summary entry reached
  FindingsWriter's material intact, there was just nothing usable in it).
  `SubAgent_Colombian cultural events affecting sales` was dispatched 4 separate times across the
  run's retries. Dispatch #1 genuinely fetched 2 real sources
  (`timeanddate.com/holidays/colombia/2024`, an ADP payroll-calendar article) but its
  `RunState.add_finding` entries have EMPTY summaries — it fetched but never got to actually
  analyze/synthesize before being cut off. Dispatch #4 (the last one) has a real summary, but it's
  just an apology: *"I've reached the maximum number of web-search calls allowed for this session
  (15). No sources were successfully fetched..."* Root cause: `web_search`'s quota
  (`build_quota_pool`) is ONE shared, cumulative pool across every sub-agent in the run — other
  tasks (particularly "Top 5 common heuristic algorithms," which shows heavy repeated web activity
  in this run's findings) burned through the pool first, so by the time the Colombia task got
  redispatched on retries #3/#4, the shared quota was already exhausted, and it could never finish
  analyzing the sources it originally fetched. **Partially fixed 2026-07-18 — see "Completed" above
  (`check_quota`'s ring-fence)**, which addresses angle (b) below (a dispatch that already fetched
  something real no longer gets hard-blocked mid-synthesis). Angles (a)/(c) remain open — candidate
  angles: (a) a per-task reserved minimum quota allotment, (b) [addressed] protecting/ring-fencing a
  task's remaining quota once it's shown real fetch activity (distinguishing "genuinely
  progressing but interrupted" from "never started"), (c) some kind of fairness/round-robin
  ordering across redispatched tasks instead of first-come-first-served on a shared pool. Distinct
  from `retry_quota_topup` (which already tops up the pool between completion-check ROUNDS) —
  this is about fairness WITHIN a round, across concurrently/sequentially dispatched sibling
  tasks sharing the same pool.

- **gpt-oss hallucinates entire tool names, not just filenames (2026-07-12).** Distinct from the
  fuzzy-filename problem fixed this session (a real tool called with a garbled argument) — this is
  the model inventing a function that was never in its schema at all: `grep_search?` and `justify`
  both fired as literal function-call names in one live run (heuristic-algorithms sales-forecasting
  query), 3 occurrences total. Each one only cost a turn (clean error, `malformed_tool_call_nudge`
  path, sub-agent recovered without stalling) but three in a single run is a real pattern worth its
  own investigation, not noise to fold into the filename fix.
  - **Investigated 2026-07-14 — no code fix, re-tested live, existing infra already covers it.**
    Re-ran the EXACT same benchmark query live (`research_output/i_want_documentation_on_heuristic_
    algoritms_for_de_20260714_225720/`, 939.3s, clean pass, converged by attempt 3): **zero**
    hallucinated-tool-name errors this time, out of 11 total tool errors recorded (all legitimate —
    a real missing-field validation error, a real missing file, expected quota-exhaustion
    messages). Doesn't prove the underlying tendency is gone (one run against one prior run is weak
    evidence either way — could be genuine improvement from the many structural fixes shipped since
    2026-07-12, or just run-to-run variance), but two things make further code investment
    unjustified without stronger recurrence evidence: (1) the tool schema the model sees is the
    real, structural OpenAI-style function-calling schema (name/description/params passed via the
    API's own `tools` parameter), not prose — occasional hallucination despite having the correct
    schema in context is a generation-sampling failure, not a missing-information one, so "tighter
    prompt framing" was never likely to help; (2) `tool_result_error_nudge`
    (`src/engine/orchestrator.py:268`, shipped 2026-07-14, AFTER this finding was first recorded)
    already generically pattern-matches the exact `Requested function "..." not found` error text
    and gives a corrective nudge — so even if this recurs, it's no longer a silently-wasted turn,
    it costs at most one extra turn with real guidance, same fix that already closed the "zero
    recovery path" gap for this exact error class. Revisit only if this resurfaces with real
    frequency data across multiple runs, not as a standalone investment.
- **gpt-oss endgame-collapse reproduced again, fresh data point (2026-07-12), now also observed
  INSIDE Builder (2026-07-13).** Same live run above: 9 completion-check attempts, cascading
  `web_search`/`grep_workspace_file`/`fetch_url_to_workspace` quota exhaustion across multiple
  re-delegation rounds (including a genuine `QuotaAbortException` nested-agent abort), before
  finally falling back to the quarantine-restore path at attempt 9/9 — the query (peer-reviewed
  sourcing for heuristic algorithms + deep learning + multi-franchise sales forecasting, a 3-way
  AND) never had a real source satisfying all three criteria. Already tracked as a known gap (runs
  11/13) — not a new finding on its own, but confirms it's not resolved and reproduces on a
  genuinely hard query, not just a fluke. **Re-tested 2026-07-13 against the same exact query after
  the Builder architecture shipped**: the collapse shape moved, it didn't disappear — Build→Review→Fix
  correctly fired 3 times on real `not_grounded` problems, but on attempts 4-6 Builder itself ran out
  of the shared `write_workspace_file` quota and fell back to narrating the report as chat text
  instead of writing it (Builder's own output: "I'm unable to create new files because the
  `write_workspace_file` quota has been exhausted") — the identical failure shape the Planner used
  to exhibit, now happening one level down. The quarantine-restore fallback still worked exactly as
  designed both times: final artifact carries a loud warning banner (or is fully restored from the
  best surviving quarantined draft) instead of a fabricated clean-looking report or a lost one. See
  "Pending" below for the quota-sharing angle this surfaced.
- **Line-scoped claim grounding (2026-07-12):** `claim_grounding_problem` compared WHOLE-report terms against each source, so generic shared terms masked per-claim fabrication (run 12's flagship figure was absent from its cited source but passed via other lines' overlap). Now each line with a fetched citation is checked against its own source(s) — the regulation-check pattern generalized; conservative as before (≥1 checkable term + zero overlap only, URL slugs stripped).
- **Structural eval scorer (2026-07-12):** new `eval_type: structural` in `eval/evaluate.py` — rubric tier 1 scored deterministically from `_run_state.json` + workspace files (cited⊆fetched, findings.md grounded, no salvage/quarantine banner, no unresolved final problem), which no other scorer read at all.
- **Four concrete findings from a fresh live run of the standing sales-forecasting benchmark
  (2026-07-13, later the same day the Builder loop shipped)** — user killed the run after it
  stalled; each finding traced to an exact file/line, not guessed:
  - **`_strip_trailing_punct` (`src/utils/grounding.py:59-66`) didn't strip a trailing `*`.**
    *(Fixed 2026-07-14.)* Builder's own citation format `**[Title](URL)**` puts `**`
    immediately after the link's closing `)` with no space; the existing unbalanced-`)`-stripping
    loop only fired when the string *ends* with `)`, so a URL ending in `)**` was never cleaned up.
    Confirmed live: two of this run's four completion-check attempts were `not_grounded` verdicts
    citing the literal string `...546e2a498c2f)**` as "unverified" — a genuinely-fetched,
    correctly-cited source false-flagged as hallucinated purely by this string-handling gap,
    burning half the run's retry budget on a checker bug, not a model failure. Fix: added `*` to
    the initial `rstrip()` char set, stripped BEFORE the balanced-paren check so a bold-wrapped
    URL's real trailing `)` is exposed to it correctly (verified against a bold URL that also has
    its own internal balanced parens, e.g. a Wikipedia disambiguator page — both layers now
    resolve in the right order). Two new assertions in `test_structural_checks.py`.
  - **Sub-agent "tool not found"/"argument parsing failed" errors had zero recovery path.**
    *(Fixed 2026-07-14.)* Confirmed via code trace: these come back from `agent_framework`'s SDK
    as in-band tool-result text, never as exceptions, so they never reached `_run_single_task`'s
    `except` block and never triggered the existing `malformed_tool_call_nudge` (which only covers
    transport-level "error parsing tool call" failures). Confirmed live: a `SubAgent_BuilderFix`
    retry hallucinated a call to `delegate_tasks` (Builder's real tool list never includes it — the
    model invented the call, not a config leak); a separate sub-agent called a malformed
    `grep_workspace?`; `PeerReviewer` tried reading a nonexistent `workspace.txt`. Each burned a
    turn with no corrective nudge of any kind, unlike the Planner's own conversation. Fix: new
    `engine/orchestrator.py::tool_result_error_nudge`, a sibling of `malformed_tool_call_nudge`
    scoped to the exact SDK error strings pulled from `agent_framework/_tools.py` source (not
    guessed) — `Error: Requested function "{name}" not found.` (hallucinated tool name),
    `Error: Argument parsing failed.` (rejected arguments), and `tools/fs.py`'s
    `Error: '{filename}' not found.` (missing file). Wired into `_run_single_task`'s stream loop:
    the pending nudge is overwritten on every `function_result` seen, so a LATER successful call
    after an earlier error (the model already self-correcting within the SDK's own internal turn)
    clears it — only an error still standing at the end of the stream gets nudged, capped at 2
    retries like `malformed_retries`. Deliberately narrow (three specific, evidence-backed error
    shapes, not every possible tool failure) so a legitimate business-logic error (a real search
    that genuinely failed, a quota genuinely exhausted) doesn't get blindly retried when that
    wouldn't help — verified against both the three matching cases and two non-matching ones (a
    real fetch-success string, `web_search`'s own timeout error) with no false positives. New
    assertions in `test_structural_checks.py`. **Deliberately NOT extended to the Planner's own
    loop** (`run_agent`/`run_cli` in `engine/tui.py`) despite this project's usual TUI/CLI parity
    rule — this is a reasoned scope decision, not an oversight: the Planner already has independent
    recovery via its multi-attempt completion-check loop (several full outer retries across an
    entire run, each with fresh nudges and quota top-ups), unlike a sub-agent's single one-shot
    dispatch with no outer safety net at all — the asymmetry this fix closes is specific to
    sub-agents, not a gap in the Planner too. **Relationship to the researched LangGraph
    `RetryPolicy` pattern** (see the earlier-recorded research-pass note): that pattern's
    retryable-vs-fatal split maps onto DIFFERENT layers of this codebase rather than one function —
    the genuinely *retryable* class (timeout, rate-limit, transient parse garble) is exactly what
    `web_search`'s own daemon-timeout fix and the SDK's built-in 429/5xx backoff already handle;
    `tool_result_error_nudge` covers what that pattern calls *fatal* (hallucinated tool name,
    rejected arguments) — except here "fatal" doesn't mean "give up," it means "immediately
    actionable by telling the model exactly what's wrong," which is what the nudge does.
  - **`web_search`/`probe_search_health` (`src/tools/web.py`) had no outer wall-clock timeout.**
    *(Fixed 2026-07-14.)* `DDGS()` is built with no explicit timeout at either call site, relying
    on the `ddgs` library's own internal 5s-per-engine default — not a real ceiling, since `ddgs`
    runs engines in a `ThreadPoolExecutor` and its context-manager exit calls `shutdown(wait=True)`,
    which blocks until every thread finishes regardless of the nominal per-engine timeout. Confirmed
    live: the process ended up blocked with one established TCP connection open 9+ minutes to a
    yandex.ru-resolving IP (not an intentional backend anywhere in this codebase — almost certainly
    a redirect inside `ddgs`), local model unloaded, GPU idle. Generalizes the already-tracked
    "no liveness/stall detection" gap (previously scoped to hosted/NIM runs only) to local
    `web_search` too. Fix: `tools/web.py::_run_with_daemon_timeout` — a real `threading.Thread(daemon=True)`
    with `.join(timeout)`, not a bare `asyncio.wait_for(asyncio.to_thread(...))`. That distinction
    mattered in practice: a plain `wait_for` DOES unblock the awaiting coroutine on time, but its
    underlying executor thread is not a daemon thread, so if the search call never actually returns
    (confirmed against two real GitHub issues, `HKUDS/nanobot#2804` and `microsoft/amplifier#219`,
    describing `ddgs`'s `primp` Rust HTTP client blocking below anything asyncio can interrupt), the
    orphaned thread then blocks the WHOLE PROCESS from exiting cleanly at the end of a run — verified
    directly with a `time.sleep(999)`-hung call: bare `wait_for`/`to_thread` times out the caller
    fine but the process itself never exits; the daemon-thread version times out the caller AND lets
    the process exit cleanly. `settings.web_search.timeout_seconds` (default 20), shared by both
    `web_search`'s two attempts and the pre-run `probe_search_health` check
    (`src/engine/tui.py`, `run_cli`). Process-based isolation (spawn+kill a subprocess) was
    considered and rejected — it would require calling `ddgs` from a picklable module-level worker,
    breaking the existing in-process `ddgs.DDGS` monkeypatch test in `test_structural_checks.py`
    since a subprocess re-imports fresh, unpatched modules; the daemon-thread approach closes the
    same gap (including the exit-hang) without that cost.
  - **Sub-agent status widgets had no staleness indication.** *(Fixed 2026-07-14.)*
    (`src/engine/tui.py`, `handle_agent_update`). Unlike `ProcessingWidget`/`ToolCallWidget`'s
    animated timers, the per-sub-agent `Static` widget showed `"▶ {agent_name} executing..."` with
    no timer and no upper bound — if the underlying dispatch never resolved (exactly what the stall
    above causes), it stayed frozen on "executing" forever with zero visual signal anything was
    wrong. Same bug *class* as the already-fixed `ProcessingWidget` elapsed-counter issue, but that
    fix never got applied here — this is what "stuck agent" looked like from the user's side that
    night. Fix: new `SubAgentStatusWidget` class (mirrors `ProcessingWidget`'s animated-dots +
    live elapsed-seconds pattern exactly), swapped in at the one mount site in
    `handle_agent_update`; `mark_finished(elapsed)` replaces the old one-shot `.update(...)` call
    on completion. Also wired into `/stop`'s existing widget-cleanup block (alongside
    `ToolCallWidget`/`ProcessingWidget`/`ThinkingWidget`) so a manually-stopped run marks these
    stopped too instead of leaving them frozen mid-animation — a related gap the bare `Static`
    couldn't have supported anyway (no `mark_stopped` method existed to call).
  - Full prioritized fix plan (strip-punct fix → search timeout → sub-agent error nudge → widget
    staleness indicator) was written to a local plan file during triage. All four items fixed
    2026-07-14 — see "Completed" above/below.
  - **Builder's `write_workspace_file` quota was shared with the Planner and every prior Builder
    dispatch, with no guaranteed headroom of its own.** *(Fixed 2026-07-14.)* On a long, many-retry
    run, the shared pool could be exhausted by the time a later corrective Builder dispatch needed
    it, degrading Builder to narrating the report as chat text instead of writing it — the same
    "narrate instead of write" failure the Planner used to be prone to, now one level down.
    `retry_quota_topup` already topped up the pool on every completion-check retry, so this wasn't
    starved by DEFAULT config, but a config with a low `write_workspace_file` limit/topup would
    starve Builder specifically. Fix: new `engine/completion.py::_ensure_builder_write_quota_headroom`,
    called right before every `_dispatch_build_review_fix` dispatch (after the existing per-attempt
    `topup_quota_pool`) — tops up ONLY `write_workspace_file`, and only by the exact headroom this
    one cycle could need (2 units: Builder's initial rewrite + one possible corrective Fix pass),
    not a blanket amount that would also quietly inflate the Planner's own budget. Chose this over
    the other option on the table (a separate Builder-reserved quota pool) because a reserved pool
    would work against `build_quota_pool`'s deliberate one-shared-cumulative-pool-per-role design,
    not just extend it. New unit tests in `test_structural_checks.py` (near-exhausted pool topped
    up to exactly 2 headroom, a pool with plenty already left untouched — no silent inflation —
    and a pool missing the key entirely, no `KeyError`).


