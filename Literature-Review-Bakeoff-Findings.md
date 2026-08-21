# Literature Review: Bake-off Findings (Ornith through Extended Survey)

Part 5a of the [Literature Review](Literature-Review) — Ornith-1.0-9B, the Searcher
over-fetching root cause, and the extended comparative survey.

## 14. Ornith-1.0-9B live bake-off (2026-07-28): a genuine architecture bug found, a real serving-layer gap confirmed, model verdict left open

Full live-benchmark trail for `deepreinforce-ai/Ornith-1.0-9B` (dense, built on Qwen3.5
architecture, MIT licensed) — the "untested middle ground" candidate identified while scoping
alternatives to `gpt-oss:20b`. Five live runs total (one cold pull + smoke test, then four
`--resume-run` attempts against the same interrupted research), two real DeepDelve bugs found and
fixed along the way, one Ollama serving-layer gap isolated and confirmed. Full blow-by-blow in
`session_status/CURRENT.md`; this section is the durable research record.

### 14a. Smoke test and first live run: genuinely strong initial synthesis, but two different failure modes across two attempts

Direct tool-call smoke test (3/3 runs) showed short, bounded reasoning (446-1092 chars) and
correctly-nested `delegate_tasks` calls matching DeepDelve's exact schema — qualitatively the
cleanest smoke-test result of any candidate this project has tested, better than the base
`qwen3:4b`/LoRA candidates tested the same day (see §13/§13a above).

**First full benchmark run**: real, substantial research (28 fetched sources, 0 web_search
failures) but ended in `QuotaAbortException` ("Agent trapped in loop... delegate_tasks") — one
specialist kept re-delegating its own sub-analyzers until the shared quota pool was exhausted.
Never reached the completion-check phase at all.

**Second run (quota bumped 6→12 to isolate whether over-delegation alone was the blocker)**:
produced a real, accepted, grounded `final_report.md` — but it was an honest, near-empty report:
*"No task returned a real citable source URL meeting the threshold for inclusion"* despite 19
newly-fetched, genuinely on-topic sources (arXiv, ACM, IEEE, Springer papers) sitting unused. Every
dispatched Analyzer self-rejected its own real evidence as non-citable. Trivially "grounded" (zero
citations = nothing to be wrong about) but delivered zero actual answer — the mirror image of the
Reddit thread's original "grades its own homework and gives itself an A" concern: this model, this
day, graded its own real evidence an F across the board.

### 14b. Root cause of the stuck-loop failures traced to a real chat-template defect, independently corroborated by the model's own GitHub issues

Checked `deepreinforce-ai/Ornith-1` GitHub issues directly (`gh api`, primary source): #4 ("stuck
in tool loops quite often") and #16 (adds evidence to #4, an 8-hour Claude Code session that
re-fetched the same document 37 times, <1K tokens of real prose across the whole session) both
report the *exact* symptom shape hit here, reproducing independently across VSCode/Continue and
Claude Code — not something specific to this project's harness. HF discussion #42 on the 35B GGUF
names the mechanism: the stock chat template injects an empty `<think>\n\n</think>` block before
tool calls, "poisoning" the model into associating empty thoughts with looping tool invocation, and
separately strips reasoning from past turns, invalidating the KV-cache prefix on every turn. The
fix already existed and was already being investigated this same day for the Qwen3-4B LoRA (§13):
`froggeric/Qwen-Fixed-Chat-Templates`.

**Applied directly to this candidate**: patched the pulled GGUF's `tokenizer.chat_template`
metadata with froggeric's v21.3 template via `gguf_new_metadata.py --chat-template-file` (no
tensor rewrite, ~18s), re-imported as a fresh Ollama tag. Live-retested 3/3: now correctly splits a
two-part request into two separate `delegate_tasks` entries (the base import always merged them
into one) — a real, measurable improvement, not just a placebo.

### 14c. Two genuine DeepDelve architecture bugs found and fixed live, independent of this candidate's own capability

**Bug 1 — `check_not_delegated` scoped to the wrong process.** Already flagged as a known,
deliberately-unfixed gap in `ARCHITECTURE.md` §4: `Ctx.delegated` only checked the CURRENT
process's live quota usage (always 0 at the start of a resumed process), so a resumed Planner
correctly told (via `build_resume_input`) not to re-delegate got `check_not_delegated`'s "your ONLY
next tool call must be delegate_tasks" directive anyway — a live-confirmed direct contradiction
that derailed a resumed run into a `think_tool` reflection loop until forced quota-abort. **Fixed**:
`Ctx.delegated`'s construction in `run_completion_check` now also treats a non-empty
`run_state.data["fetched_urls"]` (already resume-carried-over, ground truth per this project's own
existing philosophy) as proof delegation happened in ANY session. One shared fix site, both
consumers (`check_not_delegated`, `check_missing_artifact`'s redelegation-forbidding message)
benefit.

**Bug 2 — Builder handed an instruction it structurally cannot follow.** Eight
`_BUILDER_FIXABLE_PROBLEMS` grounding checks (`check_no_urls`, `check_regulation_unsupported`,
`check_stub_source`, and others sharing the `_redelegate_directive` helper) explicitly tell the
reader to "delegate a Searcher" / "your ONLY next tool call must be delegate_tasks" when no new
sources exist yet — worded for the Planner, which has `delegate_tasks`. Builder does not (only
`read_workspace_file`/`grep_workspace_file`/`write_workspace_file`/`think_tool`). Live-confirmed: a
Builder correction cycle got stuck narrating *"I will delegate a Searcher... this delegation is
required before any further report writing can occur"* across multiple retries instead of ever
rewriting the file — a reasonably honest reaction to a genuinely impossible instruction, not
misbehavior. `FindingsWriter`'s own dispatch branch already avoided this exact trap (see its own
docstring); Builder's branch never got the same treatment until now. **Fixed**: a shared
`_BUILDER_NO_DELEGATE_CLARIFICATION` string appended to both Builder-dispatch branches, telling it
plainly it cannot delegate and to drop/rewrite the claim instead.

**Both fixes are model-independent** — they would have produced the identical contradiction for
ANY model hitting these paths, not something specific to Ornith. Regression tests added for both
(`test_structural_checks.py`); full suite passing.

### 14d. `edit_workspace_file` added — a real capability gap, not (only) a prompt-wording problem

Even after 14c's fixes, a genuine "drop 3 flagged citations, keep everything else" correction cycle
kept failing: Builder has only `write_workspace_file`, meaning every correction is a full-document
regeneration from a cold context — a much harder task (hold the whole ~15-20KB document plus the
fix instructions, reproduce everything except the flagged spans correctly) than fresh synthesis
from `findings.md`, which this same model did well. Confirmed via the raw session-event log:
one correction attempt made zero write/edit tool calls at all across ~8 minutes of
reading/reflection, and successive full-rewrites fixed the previously-flagged stub citations while
introducing *different* new ones each time (whack-a-mole), never converging.

**Added**: `edit_workspace_file(filename, old_string, new_string, replace_all=False)` — an
old-string/new-string targeted replacement tool (same shape as this project's own editing
convention), wired into both `Builder` and `FindingsWriter`'s tool lists, with its own quota
(`edit_workspace_file: 10`, both `config_template.yaml` and the live config) and instruction text
telling each role to prefer it for a small fix over a full rewrite. Regression tests added (tool
behavior + both roles actually having it wired into `app.py`).

**Live-tested, not yet load-bearing**: the model did not spontaneously reach for the new tool even
on a textbook targeted-fix case in the one live retest performed after adding it — inconclusive on
whether the tool itself changes behavior versus needing an even more explicit steer. Not
contradicted either; the sample size (one attempt) is too small to draw a real conclusion. Left
open for a future session.

### 14e. Serving-layer finding: thinking suppression works on Ollama's native API, leaks on the OpenAI-compat endpoint when tools are present

Precisely isolated via four direct API tests against the froggeric-templated tag, holding
everything else constant:

| Endpoint | Tools present | `think` value | Result |
|---|---|---|---|
| native `/api/chat` | no | `false` | Clean — zero reasoning, `content: "42"` |
| native `/api/chat` | no | `true` | Full reasoning in separate `thinking` field (works as designed) |
| native `/api/chat` | **yes** | `false` | **Clean — zero reasoning, correct tool call** |
| OpenAI-compat `/v1/chat/completions` | **yes** | `false` | **Leaks — short reasoning text in a `reasoning` field** |

The model and the froggeric template's think-suppression mechanism (`ns_state.thinking` forcing an
empty `<think></think>` block) work correctly in every case tested — including the exact
tool-calling shape DeepDelve needs. The leak is isolated specifically to Ollama's OpenAI-compat
translation layer failing to forward `think:false` into the template context when `tools` is also
present in the request — a narrower, more precisely-scoped instance of the same class of gap as
`ROADMAP.md`'s already-accepted "Qwen3 think-mode passthrough" bug, but confirmed here NOT to be
inherent to the model or template: the native endpoint proves full suppression is achievable.

**Real consequence**: DeepDelve is built entirely on an OpenAI-compatible client
(`api.openai_base_url`), so every model this project has ever tested through Ollama has been
subject to this same endpoint-level leak whenever it makes a tool call with thinking nominally
disabled — a small but real, previously-unattributed source of the "reasoning present even with
`enable_thinking: false`" symptom seen across multiple candidates today and in earlier sessions,
distinct from (and narrower than) cases where the underlying model/template genuinely cannot
suppress thinking at all (§13/§13a's Qwen3-4B finding). Not fixable without either switching
DeepDelve to Ollama's native API for at least the tool-calling path, or an upstream Ollama fix to
its OpenAI-compat shim — see `ROADMAP.md`'s Pending section for the resulting design question.

### 14f. Independent community corroboration (2026-07-28, two Reddit threads, r/LocalLLaMA)

Checked user-supplied primary sources directly (not aggregator summaries) after tonight's own
findings, specifically to see whether the looping/stalling pattern was unique to this setup:

- **Looping is widely and independently reported** for both the 9B and 35B variants, across
  multiple unrelated users and harnesses (VSCode/Continue, Claude Code, GH Copilot, Pi): *"the darn
  thing keep looping up over an issue millions times"*, *"It looped so bad for me"*, *"9b tends to
  loop... as long as it has clear instructions, it's pretty great"*. Confirms tonight's struggles
  reflect a real, model-family-wide trait, not something specific to this project's harness or
  hardware.
- **One user reports thinking-ON correlating with looping**: *"I got no loops and it coded fine,
  but I turn off thinking"* — consistent with, but not proof of, the fact that this project's own
  thinking-suppression was never fully clean for Ornith until 14e's endpoint-isolation testing
  (and even then, only via an endpoint DeepDelve doesn't use for its actual agent loop).
- **One user independently reports poor agentic-harness results even with the official/correct
  chat template**: *"I experimented with a few [harnesses], but the results were generally poor
  even when using their official Jinja template"* — tempers how much of tonight's partial
  improvement should be attributed to the froggeric template fix alone versus this being a broader,
  harness-agnostic agentic-reliability limitation of the model family.
- **One blunt outside opinion, independently arrived at**: *"There's no 'good' model at 9B... unless
  you need auto-completion or very simple code snippets, forget it"* — consistent with this
  project's own "no more small models" scoping decision made earlier the same day, from a source
  with no knowledge of that decision.

### 14g. Overall verdict

**Not DISQUALIFIED, not PASSED — left INCONCLUSIVE, deliberately.** Per the Model Evaluation
Standard: every failure mode hit tonight has an independent, non-model explanation attached to it
(a DeepDelve architecture bug fixed mid-session twice, a serving-layer endpoint gap, a missing
editing capability now added) — none of tonight's runs constitute a clean, unconfounded test of
this model's real ceiling. What IS confirmed, positively: the model's initial cold-start synthesis
from real evidence (§14a's `findings.md`, 45 real sources, correct architecture-family coverage
matching the benchmark's own gold reference) was the strongest of any candidate tested this
session. What remains unconfirmed: whether it can reliably close out a correction cycle to a clean,
fully-verified `final_report.md`, even with all three fixes in place. A clean re-test, with a
properly-tracked process this time (see the "resume-run PID tracking" lesson in
`session_status/CURRENT.md`) and enough attempt budget to let the correction cycle actually play
out, is the natural next step whenever this is picked back up — not a re-run of the same
confounded conditions.

### 14h. `api.backend: "ollama"` live verification: a recurring `aclose()` warning investigated and cleared, a real evidence-abandonment gap found unrelated to the new backend

First full end-to-end run through the new `OllamaChatClient` path (`gpt-oss:20b`, the trusted
baseline, isolating the backend as the only variable per the Model Evaluation Standard) surfaced a
repeating `RuntimeError: aclose(): asynchronous generator is already running` / "Task exception was
never retrieved" warning. Checked against primary sources rather than dismissed or assumed
harmful: Python's own asyncio docs (`docs.python.org/3/library/asyncio-dev.html`, "Close
asynchronous generators explicitly") confirm this is a known class of issue — an async generator
that exits early without explicit closure has its cleanup deferred to garbage collection, which can
run "in an unexpected context," including racing with another concurrent task. Traced to the
`ollama` Python package's own `_client.py` (uses `yield`-based async generators internally for chat
streaming, confirmed via direct source read), not anything in DeepDelve's own new backend-selection
code — a pre-existing upstream quirk surfaced for the first time because this project is now
exercising that code path. The docs' own recommended fix (`contextlib.aclosing()`) belongs in
`ollama`/`agent_framework_ollama`, not this codebase.

**Live-traced through the raw session JSON to rule out actual data loss**, not just assumed benign:
every `write_workspace_file`/`read_workspace_file` call whose result window overlapped an `aclose()`
warning was checked directly — no truncated or malformed result found. One real, separate issue
surfaced in the same trace: a single `write_workspace_file` call failed a Pydantic validation
(missing required `filename` field) — a genuine model-generation slip (`gpt-oss` omitted an
argument), confirmed unrelated to the backend by reading `agent_framework_ollama`'s own
`_prepare_tools_for_ollama`: it converts DeepDelve's real `@tool` functions via the same generic
`FunctionTool.to_json_schema_spec()` method both backends share, so the tool schema (including
`required: [...]`) isn't backend-specific. Self-corrected on the very next call, and this project's
own `include_detailed_errors=True` setting (`create_local_agent`) worked correctly through the new
client too, surfacing the real Pydantic error text rather than a generic one.

**A real, separate quality gap found in the same run, also unrelated to the backend**: the final
report dropped genuinely on-topic, well-cited heuristic-algorithm findings (GA, PSO, Bayesian
optimization, simulated annealing — sitting correctly in `findings.md`) in favor of an off-topic
citation (a Maryland school district's payday schedule). `check_report_underuses_findings` didn't
catch it: the aggregate citation ratio (~8 of ~14 sources, ~57%) cleared its 50% threshold, even
though the specific 43% dropped happened to be the most query-relevant content while an irrelevant
source was kept. A real, pre-existing blind spot (measures *how much* evidence survives synthesis,
not *which*) — not something the backend change introduced, but worth a ROADMAP entry of its own if
picked up later.

**Verdict on the backend change itself: no data loss found, no correctness regression found**,
across everything traceable in this run. The `aclose()` noise and the Pydantic slip are both
pre-existing failure classes with their own instrumentation already in place; neither correlates
with the actual content-quality issue found in the same run.

### 15. Ornith-1.0-9B native-backend tool-call corruption: root cause, two ruled-out hypotheses, live-verified fix

Resuming §14's own recommended next step (retest Ornith through `api.backend: "ollama"`) immediately
hit a new failure: `web_search` calls looping with corrupted arguments — the entire arg set wrongly
nested one level under a `"query"` key (`{"query": {"max_results": 10, "query": "...", "topic":
"general"}}`), repeated 15+ times identically, never self-correcting. Killed before it burned the
attempt budget.

#### 15a. Ruled out: multi-turn context pollution

First hypothesis — the model degrading after repeatedly seeing its own identical Pydantic validation
error echoed back. Disproven directly: pulled every `web_search` call's raw arguments from the
session's `ui_events` log in chronological order. The **very first** call was already malformed, and
all 24 retries were byte-identical (same query text, same nested shape, word for word). No drift, no
variation — a deterministic single-shot generation issue tied to the real prompt/tool-schema context,
not something that requires a long conversation to manifest.

#### 15b. Ruled out (as the proximate cause here): tool_call_id collision

Second hypothesis, prompted by an independent Reddit-adjacent lead about Ollama's tool-calling
reliability: `agent_framework_ollama`'s `_parse_tool_calls_from_ollama`
(`_chat_client.py:604`) sets `call_id=tool.function.name` — every `web_search` call in one
conversation gets the *identical* `call_id`. Traced why: Ollama's raw HTTP response DOES include a
genuine per-call `id` (confirmed directly via a raw `curl` probe against `/api/chat`), but the
`ollama` Python package's own `Message.ToolCall` Pydantic model (`ollama/_types.py:290`) only
declares a `function` field — the `id` is silently dropped on parse, forcing the name-based fallback.
Confirmed this is a known, still-open upstream limitation
([ollama/ollama#11417](https://github.com/ollama/ollama/issues/11417) "Consistent Tool Call Ids") and
independently corroborated by an unrelated project, `matthiasn/lotti`'s Ollama inference repository
(PR #3200, closed/unmerged but the relevant file's diff was inspected directly): their own from-scratch
client hits the identical limitation and works around it by maintaining an app-level
`toolCallId → functionName` map, failing loudly (`throw StateError`) rather than silently corrupting
history — their code comment cites the same root fact, that Ollama matches tool results to calls by
function name only, per [Ollama's own docs](https://docs.ollama.com/capabilities/tool-calling).

This is a real, documented limitation worth knowing about for any FUTURE scenario with genuinely
parallel/concurrent same-name tool calls in one turn. It is NOT what caused this specific bug: checked
the real session's timestamps and confirmed DeepDelve's dispatch pattern is strictly sequential (one
outstanding call, one result, before the next call) — the collapsed call_id is never actually
ambiguous under that pattern.

#### 15c. Confirmed root cause: open upstream Ollama bug, Qwen3.6-family template drift

Web research surfaced [ollama/ollama#16383](https://github.com/ollama/ollama/issues/16383)
("qwen3.6 occasionally violates its own tool-call template; qwen3.5 parser returns 500 instead of
tolerating the drift") — still OPEN, fix PR [#16398](https://github.com/ollama/ollama/pull/16398)
unmerged. Qwen3.6-architecture models (Ornith's base) intermittently drift off their own XML
tool-call format, emitting stray/mismatched closing tags (e.g. a spurious `</function_invocation>`
leak from an older training format, per the issue's own captured evidence). When a tag explicitly
declares `PARSER qwen3.5`, this causes a clean, catchable 500. **Our Ornith tag declared no explicit
`PARSER`/`RENDERER`** (`ollama show --modelfile` showed only `TEMPLATE {{ .Prompt }}`, using
whatever GGUF-embedded jinja + Ollama's undeclared-tag fallback handles it) — plausibly why drift
here produced silently corrupted arguments instead of a clean error.

#### 15d. Reproduction methodology — confirmed with DeepDelve's own real wiring, not a synthetic approximation

A simplified synthetic probe (hand-built tool schema, generic system prompt) did NOT reliably
reproduce the bug — underscoring that isolated smoke tests can miss real multi-tool-schema
interaction effects. Built a faithful repro harness instead: imported `orchestrator._build_client`,
`orchestrator._safe_format`, the real `WEB_SEARCHER_INSTRUCTIONS`, `SUBAGENT_DELEGATION_INSTRUCTIONS`,
and the real 4-tool WebSearcher tool list (`web_search`, `fetch_url_to_workspace`, `think_tool`,
`search_verified_findings`) directly from DeepDelve's own source, constructed the agent the same way
`create_local_agent` does, and replayed the real first delegate-task instructions. This reproduced the
"Maximum consecutive function call errors reached (3)" failure against the OLD tag
(`deepdelve-ornith-9b-froggeric`) on the very first turn.

#### 15e. Fix: explicit `PARSER qwen3.5` / `RENDERER qwen3.5`, live-verified

Built `deepdelve-ornith-9b-jsonfmt:latest` from a fresh GGUF copy
(`/mnt/nuevovol/llm-models/ornith-1.0-9b-froggeric-jsonfmt.gguf`, same `gguf_new_metadata.py`
technique as the earlier froggeric patch) with a Modelfile explicitly declaring `PARSER qwen3.5` /
`RENDERER qwen3.5`. Note: declaring `RENDERER qwen3.5` makes Ollama use its own internal built-in
renderer, overriding the GGUF-embedded jinja entirely — so the template's own tool-call-format default
(patched to `'json'` as a first attempt) ended up moot; what actually fixed it was Ollama's own
matched renderer+parser pair, not the template edit.

**Reran the identical repro harness against the new tag: zero "Maximum consecutive function call
errors" across ~10+ real `web_search` calls**, versus the old tag failing by call #5 every time.
**Live-verified again in the real full benchmark run** (`research_output/`
`i_want_documentation_on_heuristic_algoritms_for_de_20260728_233339`, ~47 minutes,
`max_completion_check_attempts: 14`): final summary line reported **`web_search failures: 0/18`** —
a complete elimination of this bug class across a real, full multi-hour run, not just a short probe.

**Ornith's own overall verdict remains open, for an unrelated reason**: the run hit `max_run_minutes`
(45 min) mid-retry-chain while still correcting a genuine, separate content-quality issue
(`findings_underuses_evidence`). `final_report.md` exists (22 real sources fetched) but the system
explicitly flagged it unverified rather than silently accepting it — 6 honest write→review→fix rounds
happened; it simply ran out of wall-clock budget. This is a content-convergence-speed question, not a
new architecture bug — a longer `max_run_minutes` or fewer fixed retry-rounds-per-issue is the natural
next lever, not another root-cause hunt.

## 15. Root cause of a Searcher over-fetching for single-fact tasks, cascading into an unforced re-verification round (2026-08-01)

### Trigger

Live smoke-testing the per-facet Builder dispatch fix (`ROADMAP.md` multi-facet abandonment item,
`session_status/CURRENT.md` open thread 1) with two small, purpose-built 2-facet prompts
(`eval/dataset.jsonl`, `medium` tier) — both timed out (900s) *before ever reaching the
completion-check pipeline*, on prompts asking for genuinely trivial single-answer facts (the men's
100m sprint world record holder, the cause of the 2010 Eyjafjallajökull air-travel disruption).

### What actually happened (traced from `_run_state.json` + `_todos.md` + the session log, not guessed)

The Planner-level plan was correctly scoped from the start — `_todos.md` shows exactly the right
2-task plan (`world_record`, `volcano_disruption`), matching `PLANNER_INSTRUCTIONS`' "Simple factual
query... Dispatch a SINGLE Searcher task" rule (`src/prompts.py:163`). No top-level plan bloat.

The actual budget sink was one level down. `volcano_disruption`'s single `WebSearcher` dispatch
fetched **11 distinct URLs** for a single uncontested fact, despite `WEB_SEARCHER_INSTRUCTIONS`
explicitly saying (`src/prompts.py:322`, step 2): *"Authoritative/official sources... ONE source is
sufficient. Do NOT search further to corroborate an official spec page"* and (step 7, line 333):
*"STOP EARLY... stop searching for MORE sources once you have one good one."* The prompt-level
stopping instruction exists and is explicit; the model did not reliably follow it. Fetching 11
sources exhausted the task's `context_budget_chars` (50000, `config_template.yaml`), which triggered
`orchestrator.py`'s one-shot budget-nudge cutoff (`_run_single_task`, ~line 1059-1070) and appended
`"[SYSTEM: task 'volcano_disruption' hit its context budget — findings below were wrapped up early.]"`
to the returned summary.

That cutoff marker is not itself a bug — it is the intended graceful-degradation behavior. The
cascade is what follows: the Planner's own `ADAPTIVE PLANNING LOOP` instructions
(`src/prompts.py:212-225`) correctly read "wrapped up early" as "did this result actually answer the
slot's question, or come back empty/uncertain?" and dispatched a legitimate follow-up
`volcano_disruption_verification` task — but in the SAME `delegate_tasks` batch, also dispatched
`world_record_verification`, even though `world_record`'s own finding was clean, complete, and
carried no cutoff marker at all. The model did not distinguish "this one needs a follow-up" from
"let me re-verify everything in this batch." `dispatched_tasks` in `_run_state.json` confirms only 8
total top-level+nested dispatches for the whole run (not a delegation explosion) — the cost is
wall-clock per-dispatch (many sequential `web_search`/`fetch_url_to_workspace`/`think_tool` round
trips within the ONE `volcano_disruption` dispatch), not delegation count.

### Literature grounding (checked before writing this up, not asserted from memory)

This is a named, documented failure class, not a one-off quirk of this run:

- **arXiv:2607.05775** ("Beyond the Leaderboard: A Synthesis of Tool-Use, Planning, and Reasoning
  Failures in Large Language Model Agents") names exactly this shape as a termination failure: *"the
  planner doesn't know when it has planned enough... ambiguous success conditions... cause models to
  continue verification passes,"* plus a separate "repeated (redundant) API calls" tool-use failure
  category. Matches both halves of what was observed here (over-fetching within one dispatch, and
  the unforced extra verification task).
- **arXiv:2604.17337** ("AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via
  Reinforcement Learning") targets this problem directly — its own framing is that agents need a
  *trained, adaptive* stopping depth, not a prompted one, because prompt-only "stop when you have
  enough" instructions are exactly what's unreliable.
- The EviOmni vs. Search-R1 comparison (cited via the same search) is the most direct evidence for
  why a prompt-only fix (which `WEB_SEARCHER_INSTRUCTIONS` already has, explicitly) is known to be
  insufficient: *"EviOmni triggers early stopping when sufficient evidence has been gathered, whereas
  Search-R1 continues with redundant searches"* — i.e. the SAME class of model, absent a structural
  stopping signal, is documented to keep searching past a "stop early" instruction on its own.
- Consistent with this project's own already-recorded synthesis (RESEARCH.md §"verification-heavy,
  not coordination-heavy" / MAST's Task Verification failure category, ~23.5% share) — this is a
  concrete, traced instance of that general category, not a new one.

### Prior art from a real, popular open-source project (checked directly, not inferred)

`langchain-ai/open_deep_research` — the most directly comparable project (same Planner/Supervisor
→ Researcher sub-agent shape) — solves both halves of this exact problem with hard, code-enforced
numeric counters, never a prompt-only instruction:

- **`max_react_tool_calls`** (`configuration.py`, default 10): a per-researcher-step tool-call
  *count* ceiling, checked every loop iteration
  (`deep_researcher.py:492`: `tool_call_iterations >= configurable.max_react_tool_calls`). This is
  the direct analogue to DeepDelve's `context_budget_chars` (`config_template.yaml`) — except
  theirs counts tool CALLS, DeepDelve's counts CHARACTERS. A char budget can be blown by one
  verbose synthesis turn, or never trip at all across many cheap calls — it doesn't directly bound
  "how many sources did you fetch," which is the actual quantity that mattered in the
  `volcano_disruption` incident (11 distinct URLs, one dispatch).
- **`max_researcher_iterations`** (default 6): a hard cap on the Supervisor's own
  reflect-and-follow-up loop, checked every iteration
  (`deep_researcher.py:247`: `research_iterations > configurable.max_researcher_iterations`). This
  is the piece DeepDelve is missing entirely — the `ADAPTIVE PLANNING LOOP`
  (`src/prompts.py:212-225`) has no direct "how many times have I replanned" counter at all; it's
  only bounded indirectly via the shared `delegate_tasks` quota and wall-clock budgets
  (`max_run_minutes`), neither of which is a per-run replan-round ceiling.

Both counters are enforced in code on every loop iteration (`>=`/`>` comparisons gating the
Command/exit branch), never left to the model's own judgment call — the same structural-not-prompted
shape the literature above argues for, independently arrived at by a real, widely-used project
solving the identical agent-shape problem.

### Why this matters for DeepDelve specifically, and what it rules out

`WEB_SEARCHER_INSTRUCTIONS` already contains the correct prompt-level guidance (ONE source
sufficient, stop early) — this is not a missing-instruction bug, it's the literature's own point:
instruction-following alone is not a reliable stopping mechanism for local models under tool-use
pressure. Per this project's own established philosophy (`RunState.coverage()`'s docstring: *"small
local models have repeatedly proven unreliable at following new structured-output conventions"* —
the same reasoning that keeps `COMPLETION_CHECKS` structural/deterministic rather than trusting the
model to self-report), the natural DeepDelve-shaped fix direction is a **structural** guard, not
another prompt rewording. Two concrete candidates, both now with a direct working precedent
(`open_deep_research`'s two counters above) rather than invented from scratch:
1. A hard per-task tool-call/source-count cap (DeepDelve's `context_budget_chars` is char-based;
   `open_deep_research`'s `max_react_tool_calls` counts calls directly — a more precise lever on
   "how many sources did you fetch," and gateable tighter for the Planner's own already-existing
   "simple factual query" classification, `src/prompts.py:162-167`).
2. A hard cap on the `ADAPTIVE PLANNING LOOP`'s own replan-round count (DeepDelve currently has no
   equivalent to `max_researcher_iterations` — only indirect bounds via the shared `delegate_tasks`
   quota and `max_run_minutes`), or, more surgically, an orchestrator-level check that only
   escalates a context-budget cutoff to a Planner-visible "needs follow-up" signal when the cut-off
   task's OWN source count is below some minimum (so a task that already gathered 11 sources before
   running out of budget doesn't read as "incomplete" the same way a task cut off after 1 source
   does).

**Implemented 2026-08-01** (per-task fetch cap + softened cutoff wording, see commit/session for
`src/tools/web.py`'s `_specialist_fetch_over_cap` and `src/engine/orchestrator.py`'s
`_cutoff_marker_text`) and **live-tested same day** — with a genuinely mixed result, reported
honestly rather than declared a full fix:

**Confirmed fixed**: the exact traced incident. Rerunning the same two prompts
(`/tmp/facet_smoke_dataset.jsonl`, `eval/runs/20260801_112058`), NEITHER task ran away fetching many
sources this time (2-8 raw fetches per dispatch, well within the new cap), zero fetch-cap rejections
were even needed, and **no context-budget cutoff fired in either run** — the specific mechanism
described above (11 fetches → cutoff → misread-as-incomplete) is gone.

**NOT fixed — a broader, previously-undercharacterized finding**: both runs still timed out at 900s
anyway. The Lisbon/Mexico City run redispatched 3 of its 4 top-level tasks in a second
`delegate_tasks` round; the sprint/volcano run issued **6 total** `delegate_tasks` rounds for a
2-task query — in BOTH cases with **zero cutoff markers anywhere** to have triggered it. This proves
the unforced-replanning behavior is not solely a reaction to the "wrapped up early" wording (which
the softened-marker fix targeted) — it's a more general tendency of this model to keep replanning
regardless of any specific signal in the tool results. That is exactly candidate 2 from this
section's own "why this matters" writeup above (`open_deep_research`'s `max_react_tool_calls`/
`max_researcher_iterations`-style hard replan-round cap on the `ADAPTIVE PLANNING LOOP` itself, not
just softer wording at one trigger point) — deferred at plan time on the working assumption that the
softened marker might be sufficient on its own; live evidence now says it is necessary but not
sufficient.

### Follow-up fix: hard cap on Planner-level replan rounds (2026-08-01, same day)

Scoped and implemented directly in response to the live-test result above — a hard cap on the
PLANNER's own top-level `delegate_tasks` calls, mirroring `open_deep_research`'s
`max_researcher_iterations` directly (a real precedent, not invented from scratch): new
`_planner_delegate_over_cap` (`src/engine/orchestrator.py`, same shape as
`_specialist_delegation_over_cap`), enforced inside the same shared `delegate_tasks` closure,
gated on `delegation_depth_ctx.get() == 0` (the Planner's own calls, as opposed to a Tier-2
specialist's nested ones) rather than the wording of any particular trigger. New
`run_state.data["planner_delegate_rounds"]` counter (deliberately excluded from
`_RESUME_CARRYOVER_KEYS`, same precedent `deepening_round` already sets), new
`settings.max_planner_delegate_rounds` (default 4). Full plan:
`/home/gab/.claude/plans/enchanted-gliding-flame.md` (2026-08-01, second plan of the day).

## 16. Comparative survey extension: 4 more deep research agent projects, plus a live fabrication
test on one of them (2026-08-01)

Continuation of §7's methodology (primary-source code reading, not README-skimming) on four
additional projects, prompted directly by the day's own work: `open_deep_research` was already
cloned to source the `max_researcher_iterations` precedent for §15's replan-cap fix, and reading it
further turned up both a real prior-art idea (per-comparison-element task decomposition) and a live,
directly-observed grounding failure. All four repos cloned to
`/mnt/nuevovol/Projects/AI shit/Building_Tools/` (siblings of this repo, `.gitignore`'d as
project-external): `open_deep_research/`, `local-deep-researcher/`, `deep-research-dzhng/` (dzhng's
project, already covered in §7 under its GitHub description "Open Deep Research" — re-verified here
under its actual repo name to avoid confusion with `langchain-ai/open_deep_research`, a different,
unrelated project despite the similar name), `gpt-researcher/`, `storm/`.

### `langchain-ai/open_deep_research`

- **Architecture**: LangGraph supervisor/researcher graph, not DeepDelve's typed multi-agent
  hierarchy — one `supervisor` node calls `ConductResearch` to spawn parallel `researcher_subgraph`
  instances (`src/open_deep_research/deep_researcher.py:288-305`, `asyncio.gather`), each of which
  runs its own ReAct tool loop then a separate `compress_research` LLM pass
  (`deep_researcher.py:511-583`) before returning to the supervisor.
- **Iteration caps — real, direct precedent for §15's fix, confirmed by reading the enforcement
  code, not just the config docstring**: `max_researcher_iterations` (default 6) and
  `max_react_tool_calls` (default 10) are both hard-enforced with direct integer comparisons every
  loop iteration (`deep_researcher.py:247`, `:492`), and overflow `ConductResearch` calls past
  `max_concurrent_research_units` get an explicit rejection message back to the model
  (`deep_researcher.py:291-321`) rather than being silently dropped — the exact reject-with-reason
  shape `_planner_delegate_over_cap`/`_specialist_delegation_over_cap` already use.
- **A genuinely new, not-yet-applied finding: their "Scaling Rules" directly address DeepDelve's
  open task-naming/facet-collapse problem** (`session_status/CURRENT.md` item 0, the Lisbon/Mexico
  City `visa_requirements` task that silently only ever covered Portugal). `prompts.py:123-136`:
  *"Comparisons presented in the user request can use a sub-agent for each element of the
  comparison... Delegate clear, distinct, non-overlapping subtopics"* plus *"Do NOT use acronyms or
  abbreviations in your research questions, be very clear and specific"* and *"provide complete
  standalone instructions — sub-agents can't see other agents' work."* DeepDelve's own
  `PLANNER_INSTRUCTIONS` single-facet-per-slot rule (`src/prompts.py:184-194`) already forbids
  bundling two topic-facets into one slot, but has no equivalent instruction for the orthogonal
  axis this bug actually hit: splitting per **named comparison subject** (city, product, country)
  and requiring the task name itself to specify which subject it covers. Not yet implemented —
  flagged here as the direct, sourced basis for that fix when it's scoped.
- **Live fabrication test, gpt-oss via this project's own unmodified code** (not DeepDelve's):
  ran `deepdelve-gpt-oss:latest` through all four of `open_deep_research`'s model roles
  (summarization/research/compression/final_report) on "What is the current men's 100m world
  record?" — a single-sub-agent, simple-fact-finding case by their own Scaling Rules, i.e. closest
  to a best case for them. Result: the headline fact (Bolt, 9.58s, 2009 Berlin) was correct, almost
  certainly from the model's own training data rather than the search it ran, but two of four cited
  URLs were dead on direct fetch (`worldathletics.org/records/by-sport/general/men-100-meters` and
  `.../news/record-ratifications/men-100m-bolt-9.58s`, both HTTP 404, checked directly) and one
  supporting claim was fabricated outright (report stated Noah Lyles ran a wind-aided 9.58s; his
  actual 100m PB, verified via web search, is 9.79s, 2024 Paris Olympics — a specific, wrong number
  invented and given a fake supporting BBC citation). The run log showed **19 of 19**
  `summarize_webpage` calls (`utils.py:175-213`) hit their hardcoded 60-second `asyncio.wait_for`
  timeout and fell back to raw content — with `OLLAMA_NUM_PARALLEL=1` (required on this hardware,
  see `README.md`'s Ollama setup section) serializing every parallel `asyncio.gather`'d
  summarization call (`utils.py:108`) behind one GPU slot, a design that assumes cloud-parallel
  model capacity and actively mismatches single-slot local serving. Their termination signal
  (`ResearchComplete`, `state.py:21-22`) is a bare empty-schema tool the model self-reports with no
  structural check behind it, and `compress_research` has no citation-URL-exists verification at
  all (`deep_researcher.py:511-583` — free-text `response.content` returned as-is) — this specific
  failure mode (fabricated citation, wrong supporting fact, shipped as a confident final report) is
  exactly the class of defect DeepDelve's `grounding.py`/`completion.py` pipeline exists to catch,
  and would have caught here (stub-fetch rejection alone kills the two dead URLs; NLI entailment
  would flag the Lyles claim against its own fabricated source).

### `langchain-ai/local-deep-researcher` (package name: `ollama_deep_researcher`)

- **The most directly comparable project by design goal** — LangChain's own local-model-first deep
  research agent (default `local_llm="llama3.2"`, native Ollama/LMStudio base URLs,
  `configuration.py:1-13`). ~1,200 lines total, not multi-agent at all: one linear LangGraph loop
  (`generate_query` → `web_research` → `summarize_sources` → `reflect_on_summary` → loop until
  `max_web_research_loops`, `graph.py:444-465`) building one running summary. Cannot decompose a
  query into independent facets/comparisons the way DeepDelve's Planner attempts — a structurally
  different way of avoiding the facet-collapse bug class: it never attempts multi-facet
  decomposition at all.
- **The single most consequential divergence found this session: `use_tool_calling` defaults to
  `False`** (`configuration.py:57-61`). When false, `get_llm` (`graph.py:97-135`) requests Ollama's
  raw `format="json"` mode instead of native function-calling, and
  `generate_search_query_with_structured_output` (`graph.py:44-95`) parses the JSON response by
  hand with an explicit `fallback_query` on any parse failure — a deliberate, load-bearing fallback
  path, not dead code. This is the opposite bet from DeepDelve's own stated model-selection
  philosophy (`README.md`'s tool-call-support verification step; candidates disqualified for
  unreliable `tool_calls` per `MODELS.md`) — real evidence that the team building the most
  local-model-specific reference implementation in this space did not trust native tool-calling
  enough to make it the default, even though Ollama has supported it for the models they target.
  Both are defensible engineering bets; recorded here as a documented counter-data-point against
  DeepDelve's tool-calling-required stance, not a recommendation to switch (switching would be a
  large architectural change DeepDelve's entire tool-based dispatch model depends on, not scoped
  here).
- **No citation-to-claim verification** — sources are deduplicated and appended as a flat list at
  `finalize_summary` (`graph.py:387-418`), never checked against the summary text.

### `dzhng/deep-research` — re-confirmed under its actual repo name, one new finding beyond §7

§7 already covers this project's minimalism and lack of a verification layer accurately (confirmed
again this session, same file: `src/deep-research.ts`). One angle §7 didn't name explicitly, worth
adding: **its control flow is entirely host-code-driven recursion, not model-driven ReAct** — breadth
halves every level (`newBreadth = Math.ceil(breadth / 2)`, `deep-research.ts:230`), and the LLM only
ever fills `generateObject`/zod-schema slots at fixed call sites (`generateSerpQueries`,
`processSerpResult`, `writeFinalReport`) — the model is never asked "should I search more?" the way
DeepDelve's Planner is via its `ADAPTIVE PLANNING LOOP`, or the way `open_deep_research`'s supervisor
is via `ResearchComplete`. This sidesteps §15's entire problem class (a model that won't stop
replanning) **by construction**: if the model never holds iteration-control authority, there's
nothing for it to over-exercise. A genuinely different fix family from either §15's hard cap (limit
the model's authority) or a smarter prompt (persuade the model to use its authority well) — worth
naming as a third option for future iteration-control problems, though adopting it for DeepDelve
would mean giving up the Planner's ability to genuinely adapt its plan to what it finds, which is a
real capability trade-off, not a strict improvement.

### `assafelovic/gpt-researcher`

- **By far the largest, most production-hardened codebase surveyed in this section** (~9,900 lines
  under `gpt_researcher/`) — the closest thing to a "mature OSS competitor" of the projects checked
  today. Has a real swappable-retriever abstraction (`gpt_researcher/retrievers/` — 19 separate
  provider modules: tavily, brave, serpapi, arxiv, semantic_scholar, pubmed_central, searx, custom,
  etc., all behind one interface) — genuinely more mature than DeepDelve's own current state, where
  today's own Tavily-wiring work found DeepDelve has no such abstraction (`web_search` hardcodes
  `ddgs`; MCP servers like Brave/Tavily are a structurally separate, second tool the model must be
  separately told to prefer, not an interchangeable backend for the same tool). Worth naming as a
  concrete gap: if DeepDelve adds a third/fourth search backend later, a real `Retriever` interface
  (as `gpt_researcher/actions/retriever.py` demonstrates) would scale better than another bespoke
  MCP-server-plus-prompt-mention pair.
- **`SourceCurator`** (`gpt_researcher/skills/curator.py`) — a dedicated LLM pass that ranks/filters
  gathered sources by credibility and relevance *before* they reach the writer, separate from both
  search and report generation. Still pure LLM self-judgment (no structural check backing it,
  `curator.py:58-96` just parses whatever JSON the model returns, falling back to the unranked list
  on any parse failure) — a real idea (separate the "is this source good" decision from "what does
  this source say") but not a verification mechanism in DeepDelve's sense, since nothing confirms
  the LLM's credibility judgment against anything external.
  **`gpt_researcher/skills/deep_research.py`** (their own dzhng-lineage breadth/depth recursive mode,
  explicitly the same architecture family as `deep-research-dzhng/` above, evolved further) has a
  fix (`deep_research.py:493-511`, comment referencing their own issue **#1579**) for stopping
  descent when every branch at a level fails, rather than recursing forever on empty learnings —
  independent confirmation, from a different, more mature project in the same architecture lineage,
  that dzhng's silent-per-branch-failure gap (flagged as a real weakness above) is not
  hypothetical: GPT Researcher's own maintainers hit it in production and had to patch it.
- **Defensive multi-strategy structured-output parsing** (`deep_research.py:48-116`,
  `_extract_json_payloads`/`_load_repaired_json`/regex-line-fallback chain) — cascades from
  `json_repair.loads` down to hand-rolled regex line matching before giving up, rather than crashing
  or silently returning nothing on the first malformed response. DeepDelve's own tool-calling
  architecture mostly sidesteps this class of problem (native tool schemas are framework-validated,
  not free-text-parsed), but this is a real, battle-tested hardening pattern worth keeping in mind
  for any future DeepDelve code path that does have to parse free-text model output by hand.

### `stanford-oval/storm` (NAACL 2024, "Assisting in Writing Wikipedia-like Articles From Scratch
with Large Language Models")

- **The one project in this whole survey (today's four plus §7's five) that is not a variant of
  "decompose into search queries, iterate, synthesize."** STORM's actual research contribution is
  **persona-diversity-driven facet discovery**: `persona_generator.py` first pulls the table-of-
  contents structure from real Wikipedia pages on related topics (`get_wiki_page_title_and_toc`,
  grounded in real external reference structure, not just prompted brainstorming) and uses that as
  grounding for an LLM call (`GenPersona`, `persona_generator.py:53-63`) that proposes N distinct
  "Wikipedia editor" personas, each representing a different perspective/role/affiliation on the
  topic. `knowledge_curation.py`'s `ConvSimulator` then runs a simulated multi-turn dialogue per
  persona — a `WikiWriter` persona asks questions, a `TopicExpert` persona answers them with real
  grounded search per turn (`knowledge_curation.py:25-81`) — so each persona drives its own
  independent research thread before everything is merged into one outline and article.
- **This is directly relevant to DeepDelve's still-open task-naming/facet-collapse problem**
  (`session_status/CURRENT.md` item 0) as a structurally different fix family from
  `open_deep_research`'s prompt-rule approach above: instead of (or in addition to) telling the
  Planner "name each comparison subject explicitly," generate diverse perspectives on the query
  FIRST, each of which naturally drives its own research thread — for "Lisbon vs. Mexico City,"
  perspective-generation grounded in what similar comparison queries typically need would plausibly
  surface "visa-Lisbon," "visa-Mexico," "cost-Lisbon," "cost-Mexico" as four separate threads more
  reliably than hoping a single top-down planner's task-naming discipline holds under model
  fallibility — because the diversity comes from generating N different vantage points BEFORE
  decomposition, not from getting one planner's decomposition right in one shot. Not scoped or
  recommended for implementation here — a materially larger architectural change than either of the
  above two prompt-level ideas (would mean adding a whole new pre-Planner stage) — but the most
  novel, best-grounded idea in this survey for that specific open problem, worth remembering when
  that fix actually gets scoped.
- **No verification/grounding layer of DeepDelve's kind** — STORM's own quality mechanism is entirely
  upstream (better facet coverage via personas) rather than downstream (checking citations after the
  fact); a citation is whatever URL the `TopicExpert`'s search returned, unchecked against final
  article text for entailment or contradiction.

### Updated synthesis (extends §7's, does not replace it)

Nine projects now read directly across two sessions (§7's five: Tongyi DeepResearch, dzhng/
deep-research, CYC2002tommy's Deep Science Writer, SkyworkAI/DeepResearchAgent, nashsu/llm_wiki;
today's four: `open_deep_research`, `local-deep-researcher`, `gpt-researcher`, STORM). §7's own
qualifications (different projects solve different problems; "most sophisticated" ≠ "most
validated"; no survey is exhaustive) still hold and are reinforced, not weakened, by today's
additions — GPT Researcher in particular is a materially larger, more mature codebase than anything
in §7's set, and it still has no verification layer comparable to DeepDelve's for the same reason
§7 already named: different projects are optimizing different axes (retriever breadth and
production polish, in GPT Researcher's case, not post-hoc fabrication defense). The live gpt-oss
fabrication test on `open_deep_research` is the most concrete evidence yet, on this exact local
model, for why that verification layer earns its complexity rather than being defensive
over-engineering: an unmodified, well-regarded reference implementation produced a fabricated fact
and two dead citations on the simplest possible case, with no structural mechanism anywhere in its
own code that would have caught it.

Two concrete, sourced ideas from today are now on record as candidate future work, deliberately not
implemented in this session (survey was the explicit deliverable requested): (1) `open_deep_research`'s
per-comparison-subject task-naming rule, a small prompt-level fix; (2) STORM's persona-diversity
facet discovery, a larger architectural one. Both target the same currently-open bug
(`session_status/CURRENT.md` item 0) from different angles and different cost levels.

