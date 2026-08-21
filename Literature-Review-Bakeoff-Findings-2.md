# Literature Review: Bake-off Findings (Lisbon/Mexico through AgentFloor)

Part 5b of the [Literature Review](Literature-Review) — the Lisbon/Mexico convergence
chase, the 2026-08-17 7-fix arc, and AgentFloor.

## 17. Chasing convergence on the Lisbon/Mexico retest: four fixes, four newly-exposed layers
(2026-08-01, later the same day)

After §16's naming fix and Tavily-backend swap, the Lisbon/Mexico retest was rerun repeatedly to
confirm a genuine end-to-end pass. It never fully converged, but each rerun cleared one real
bottleneck and exposed a new one underneath — four distinct, independently real fixes in one
investigative arc, not one bug with four symptoms. Recorded here in the order they were found,
since the shape of "clear one layer, find the next" is itself the useful finding for future
sessions chasing a stubborn non-convergence.

### 17a. Findings.md counted failed extractions as real, must-cite evidence

First retest: 9 of 12 `findings.md` sources contained only "No key findings extracted from this
source during this research run" — the Analyzer's own honest failure narration, faithfully
preserved by FindingsWriter instead of omitted. `check_report_underuses_findings` and
`_facet_coverage` (`src/engine/completion.py`) both treated every `findings.md` URL as real
evidence the report MUST cite — an unsatisfiable demand for a null-summary URL, which the Builder
could only "resolve" by re-failing the same check or fabricating a claim (confirmed:
`claim_unsupported` fired on exactly one of these).

**Fixed**: new `_is_null_finding_summary(summary)` (`src/utils/grounding.py`) — two-signal match
(summary under 300 chars AND matches a "nothing extracted/found" phrase regex), so a real terse
finding or a long passage that happens to mention "could not find" about one minor sub-detail isn't
misclassified. Both checks now exclude a URL from "real evidence" when every one of its
`run_state.data["findings"]` entries is null-summary.

### 17b. Bot-walled and empty fetches were never usable in the first place

Traced two of §17a's "null" sources further: `mexiconewsdaily.com` and `consulmex.sre.gob.mx`
weren't genuine Analyzer failures on real content — they were a CAPTCHA challenge page and a
literally-empty fetch respectively. Tavily's own `/extract` API, tested directly against both
exact URLs, returned full real content for both.

**Fixed**: added Tavily `/extract` as a third rung in `_fetch_raw`'s existing stub-retry chain
(`src/tools/web.py`: plain fetch → headless-browser retry → Tavily extract), same
`settings.tavily_api_key` as the search backend, opt-in. Two real bugs found and fixed while
wiring it in, not added blind: `_STUB_MARKERS_RE` only covered paywall/404 phrasing, not
bot-verification/CAPTCHA pages, so neither retry rung ever got a chance to run on these exact
URLs (added a bot-verification marker group); and the Tavily call was sending the POST-REDIRECT
url instead of the original — a bot-walled page's redirect chain often lands on the challenge
host itself (`consulmex.sre.gob.mx` → `validate.perfdrive.com/?ssa=...`), and Tavily fetching THAT
URL just gets the same challenge page again. Live-verified against the exact two failing URLs:
`mexiconewsdaily.com` went from a 723-char captcha stub to 7,910 real chars; `consulmex.sre.gob.mx`
went from 0 bytes to 19,238 real chars.

### 17c. FindingsWriter itself dropped facets, one layer upstream of Builder

With 17a/17b fixed, the next retest still never converged — `completion_check_attempts` showed
FindingsWriter dropping 3 of 4 facets writing `findings.md`, despite a complete, well-under-budget
(16.5K chars under the 50K `context_budget_chars` limit — truncation ruled out directly, not
assumed) 4-facet evidence blob given in one dispatch. The exact evidence-crowding pattern already
fixed for Builder (`report_underuses_evidence`, §1's four-tuple checklist), one layer upstream, at
FindingsWriter's own first synthesis.

**Fixed**: `findings_underuses_evidence` removed from `_FINDINGS_WRITER_FIXABLE_PROBLEMS`, given
its own bespoke per-facet dispatch (`_dispatch_per_facet_findings_writer_fix`), mirroring
`_dispatch_per_facet_builder_fix` exactly. New `_findings_facet_coverage(ctx)`, factored out of the
check function. `_build_findings_source_material` gained an optional `task_names` filter so each
per-facet dispatch gets only that facet's own evidence — not just its findings, but its own
fetched-URL cross-reference section too, since leaving that unscoped would reopen the same
crowding surface from a different angle. Full blast-radius checklist walked explicitly (added
`_capped()` since the problem is no longer self-resolving by tuple membership; confirmed
`_QUARANTINE_PROBLEMS` and `_WRITER_DISPATCH_RE` don't need changes; found and removed a real risk
— `deterministic_fallback`, a full-file-overwrite path meant only for a from-scratch write, was
being passed scoped single-facet content that could destroy every other facet's entries if its
guard were ever violated). New dedicated dispatch-path test verifying the scoping itself (asserts
one facet's finding text never leaks into another facet's dispatch instructions), not just the
verdict — required per `ARCHITECTURE.md`'s own checklist for a new bespoke `elif`.

Caught a live wording drift in 17a's own fix during this retest: the model's failure narration had
shifted from "No key findings extracted..." to "No key findings **available** from this source
regarding X" — a real variant the original `_is_null_finding_summary` regex missed entirely
(confirmed: returned `False` on it), letting 21 of 24 `findings.md` entries in that run slip
through unfiltered. Broadened the pattern to also match "available"/"found".

### 17d. grep_workspace_file/read_workspace_file: a shared global quota with no per-dispatch ceiling

With 17a-17c fixed, the run STILL never reached the completion-check pipeline at all —
`completion_check_attempts` was completely empty, meaning the entire 1800s was spent in research.
`findings.md` had 24 real fetched sources with only 3 (12.5%) yielding actual extracted content.
Read directly from the persisted session transcript (`~/.deepdelve/sessions/session_*.json`,
`ui_events` — `enable_session_persistence: true`, NOT visible in the eval harness's own
`agent_stdout.log`, which only logs tool NAMES, not arguments):

- One Analyzer dispatch, given a 3,800-line Spanish-language Mexican immigration PDF, grepped for
  "Ciudad de México" (no match), read 200 lines of irrelevant legal preamble ("Plan Nacional de
  Desarrollo 2013-2018"), grepped again, and burned through 34 of the shared `grep_workspace_file`
  budget without finding anything useful.
- Every Analyzer dispatched afterward in the same run (`pumble`, `TheLatinvestor`, `Blueground`)
  hit `"Error: Quota reached... 36/38/40 times"` almost immediately — most after one or two calls
  — on perfectly readable, on-topic pages, purely because an earlier, unrelated dispatch had
  already spent the shared pool. `settings.quotas` is documented as GLOBAL by design
  (`config_template.yaml`'s own comment: "shared cumulatively across the Planner and every
  dispatched specialist") — correct for `delegate_tasks`/`web_search`, but with no per-dispatch
  ceiling underneath it for `read_workspace_file`/`grep_workspace_file`, the exact "one task
  starves every sibling of a shared pool" shape `specialist_delegation_cap`/`specialist_fetch_cap`
  already exist to prevent for `delegate_tasks`/`fetch_url_to_workspace`.
- Separately: one Analyzer (`getgoldenvisa.com`) actually found and read the RIGHT lines (110-260,
  containing the real €3,680 income figures) via three well-targeted reads, and still returned an
  empty result — not a quota or targeting problem, a synthesis failure after having the right
  content in hand. Flagged, not yet investigated — smaller and separate from the dominant cause.

**Fixed**: new `settings.analyzer_read_cap` (default 8), a per-dispatch combined
`read_workspace_file` + `grep_workspace_file` counter, third instance of the
`specialist_delegation_cap`/`specialist_fetch_cap` pattern. New `task_read_grep_count_ctx`
(`src/utils/run_state.py`), reset at the same point in `_run_single_task` as the other per-dispatch
contextvars, but deliberately left `None` (cap disabled) for `_NON_RESEARCH_DISPATCH_ROLES`
(Builder/FindingsWriter/PeerReviewer) — their read/grep usage reviews `findings.md`/
`final_report.md`, a different, legitimate pattern from an Analyzer chasing one hard external
document. New `_analyzer_read_over_cap`/`_check_analyzer_read_cap` (`src/tools/fs.py`), enforced
in both tools, reject-before-execution. Found and fixed one more inherited inaccuracy while
writing this: the rejection message deliberately does NOT claim "no quota was consumed", unlike
`fetch_url_to_workspace`'s own sibling cap message — `@with_quota`'s wrapper (`check_quota`)
increments the tool's GLOBAL `used` count unconditionally before the wrapped function body (where
any per-dispatch cap check lives) ever runs, so a global quota unit IS spent by the time either
cap rejects the call; only the real read/grep work is skipped.

**Live-tested with all four of 17a-17d together**: the retest still scored 0.000 (timed out at
1800s) but for the first time actually produced a `final_report.md`, and `findings.md` had 13
real sources — Lisbon AND Mexico both, zero null-summary entries. All four fixes confirmed
working exactly as designed. But Builder's own first draft covered Mexico only, dropping Lisbon
entirely, and the run was killed by the timeout the instant Builder finished, before the
completion-check pipeline ever got a second turn to catch and fix it via the per-facet dispatch
(17c) built for exactly this case.

### 17e. Resuming didn't help either: a resumed Planner ignored prose guidance, and the pipeline's
own two-tier structure let an unrelated new problem starve the real fix

Per-user request, resumed the interrupted run directly (`--resume-run`) instead of restarting —
it should only need to patch the existing report from existing findings, not redo 18 minutes of
research. It ran for a genuine 24 minutes (1435.8s) and reached a real final verdict, not another
timeout. But `final_report.md` came out **byte-for-byte identical** to before — still Mexico-only,
Lisbon still completely absent, despite `findings.md` having 6 clean, real Lisbon sources the
entire time.

**Root cause, traced directly from `completion_check_attempts`**: `build_resume_input`
(`src/engine/tui.py`) already told the resumed Planner explicitly, in prose, *"Do NOT re-open
broad research or re-verify what's already there... Only delegate_tasks for a SPECIFIC fact that
is genuinely still missing."* The Planner ignored it and redelegated new research for Lisbon rent
and Mexico visa anyway — both already well-covered in `findings.md`. Those two new tasks then got
flagged by `check_task_verification_flagged` ("only fabricated/unusable sources") and dominated
6 of the resumed run's 8 completion-check attempts. `report_underuses_evidence` — the check built
in 17c's own sibling fix, specifically for a Builder draft dropping a covered facet — **never
fired once** in the entire 24-minute run. Not because it's broken: `COMPLETION_CHECKS` (where
`check_task_verification_flagged` lives) always runs to exhaustion before `GROUNDING_CHECKS`
(where `report_underuses_evidence` lives) is even evaluated at all — a hard two-tier gate, not
just list-position priority within one list. A structural problem the Planner itself created,
in a completely unrelated tier, permanently blocked the one fix that would have actually worked.

User's own framing, verbatim: *"We're going for the more structured approach, we cannot just do
the smaller, we need to cut this from the root."* The smaller fix (stronger prose in
`build_resume_input`) was explicitly rejected as insufficient, consistent with this whole
session's own repeated finding that prose-only compliance is unreliable on this model.

**Fixed, structurally**: `merge_resumed_state` (`src/utils/run_state.py`, the single shared choke
point both `run_cli`'s `--resume-run` and `BasicTuiAgent._resume_run` already funnel through —
TUI/CLI parity by construction, not by remembering to edit both) now checks whether the required
artifact (default `final_report.md`) already exists on disk at resume time. If it does,
`planner_delegate_rounds` is pre-set to `max_planner_delegate_rounds` — the Planner's very FIRST
`delegate_tasks` call this run is already at cap and gets rejected by the existing
`_planner_delegate_over_cap` predicate (§15's own fix), before it ever runs. A resumed run with an
existing report becomes fix-only (Builder/FindingsWriter dispatches via the completion-check
pipeline) — the Planner structurally cannot reopen research in this state, only the classic
inject-into-Planner fallback (reached only for a genuinely Planner-only problem, e.g.
`not_delegated`) could ever hand delegation authority back. New `resumed_with_existing_report`
flag drives a distinct, accurate rejection message (the generic "you've already run N rounds"
wording would be misleading here — this is round 0, nothing was actually run) and a rewritten
`build_resume_input` stage note that states the hard fact plainly instead of offering a choice the
tool no longer allows. New dedicated tests: `merge_resumed_state`'s gating logic (both the
report-exists and no-report cases), and the updated stage-note wording. Full suite green.

**Live-tested**: resumed the same interrupted run a second time. Confirmed working exactly as
designed — the Planner never called `delegate_tasks` once, responding to every completion-check
nudge with "Understood, no further delegation will be performed" and stopping. Run finished in
**67 seconds** (down from 1435.8s the first resume attempt). But `final_report.md` came out
byte-for-byte identical yet again — still Mexico-only, Lisbon still absent — for a reason 17e
didn't touch: `task_verification` (the ledger flagging two tasks as fabricated) is itself carried
over on resume via `_RESUME_CARRYOVER_KEYS`, so `check_task_verification_flagged` fired
immediately on attempt 1 regardless of whether the Planner delegated anything new, and dominated
6 of 7 completion-check attempts again — same structural cause as 17e's own incident, just with
the trigger now pre-existing instead of self-created.

### 17f. The two-tier gate itself: GROUNDING_CHECKS structurally never runs while ANYTHING in
COMPLETION_CHECKS keeps recurring, old or new

Per user's explicit direction ("go into that" — the deeper architectural cause, not another
targeted patch): `run_completion_check` only ever evaluates `GROUNDING_CHECKS` when
`COMPLETION_CHECKS`'s own scan returns `None` for every check in the list
(`verdict = next(... for check in COMPLETION_CHECKS ...); if verdict is None and grounding_check
enabled: ... GROUNDING_CHECKS scan`). This is a hard two-tier gate, not just first-match priority
within one list — as long as ANY `COMPLETION_CHECKS` problem keeps returning non-`None`,
`GROUNDING_CHECKS` (where `report_underuses_evidence` lives) never gets evaluated at all, no
matter how many attempts pass. 17e's own capping/yield mechanisms all worked exactly as designed
in the second resume — `check_task_verification_flagged` is correctly `_capped()`, and the
existing `_yield_to_starved_check(verdict, ctx, check_untracked_delegation, ...)` correctly
protected that one specific sibling — the gate itself was simply never built to let a
`GROUNDING_CHECKS` check interrupt a recurring `COMPLETION_CHECKS` one.

**Fixed**: reused the EXISTING generic `_yield_to_starved_check` mechanism unchanged (the same
function already protecting `check_untracked_delegation`, which takes any `starved_check` callable
and doesn't care which list it nominally belongs to) — added one more call right after the
existing one, targeting `check_report_underuses_evidence` directly, applied to the
`COMPLETION_CHECKS` verdict before the tier gate is even evaluated:

```python
verdict = next((v for check in COMPLETION_CHECKS if (v := check(ctx)) is not None), None)
verdict = _yield_to_starved_check(verdict, ctx, check_untracked_delegation, never_final_blocker=True)
if verdict is not None and grounding_check.enabled:
    verdict = _yield_to_starved_check(verdict, ctx, check_report_underuses_evidence)
```

`check_report_underuses_evidence` doesn't itself depend on `ctx.grounding_problem` (it reads
`ctx.content`/`run_state.data["findings"]` directly via `_facet_coverage`, unlike the citation-
accuracy checks that key off `real_grounding_problem()`), so it's safe to probe before the normal
`GROUNDING_CHECKS` scan even runs — gated on `grounding_check.enabled` anyway, for consistency with
the master switch. `never_final_blocker` deliberately left at its default `False`, unlike
`check_untracked_delegation`'s usage: a real dropped-facet problem winning as the run's terminal
reported blocker is correct, not something to protect against. `_yield_to_starved_check` itself
was already proven safe to call speculatively (pure reads, no side effects) — reusing it here adds
no new risk class, just a new call site.

New dedicated end-to-end test (not just the already-covered helper): a task genuinely flagged by
`check_task_verification_flagged` (a real http source_url carrying a `[SYSTEM VERIFICATION
WARNING...]` marker, so `check_thin_coverage` — a HIGHER-priority sibling that only cares whether
a task has any real URL at all — stays quiet, isolating the check actually under test) alongside a
genuinely dropped facet (`report_underuses_evidence`'s own trigger, requiring `min_tasks>=2` real
covered tasks in `by_task` to even evaluate — a first attempt at this test used only one covered
task and silently never fired, caught by an assertion failure showing `task_verification_flagged`
winning instead). Confirms `report_underuses_evidence` gets a real turn, dispatches Builder scoped
correctly, and the fix lands — while the still-unresolved `task_verification_flagged` problem
correctly continues to get addressed in later iterations too, not silently dropped. Full suite
green.

**Live-tested — the multi-facet abandonment bug is fixed.** Resumed the same interrupted run a
third time (2119.1s, a real full run). For the first time across every attempt this whole session
— multiple fresh runs, three resumes — `final_report.md` covers **all four facets**: Mexico visa
requirements/costs, Mexico City rent, Portugal D8 visa, and Lisbon central rent. Also fixed a CI
break along the way: the new resume-block rejection message (17e) had every line prefixed `f"..."`
with no actual interpolation anywhere in it, tripping `ruff`'s F541 — caught by CI on both of the
last two pushes, fixed in a follow-up commit, confirmed clean both locally (`ruff check .`) and
via `gh run watch` on the resulting CI run.

**Not a clean pass, and the run's own verdict says so honestly** — this is the structural fix
working, not a claim the report is fully trustworthy. Final verdict: *"Retry budget exhausted with
an unresolved issue (task_verification_flagged)... treat its claims as unconfirmed."* Specifically
flagged, unresolved: `stub_source` on `housinganywhere.com` (the exact URL backing the report's
Lisbon rent figure, corroborated in the report only by a low-quality "Facebook Group Post"
citation); `claim_unsupported` on the Consulmex PDF (one Mexico visa requirement claim doesn't
match that source's actual content); and `task_verification_flagged` itself remains open for
`Lisbon_CentralApartment_RentalCost_BaixaChiado`/`Mexico_DigitalNomadVisa_RelocatemeSummary`. The
bug this whole 17a-17f chain targeted — a whole facet silently vanishing with nothing anywhere
able to see or fix it — is confirmed fixed. Ordinary, already-flagged, per-claim grounding quality
issues are a separate, correctly-surfaced-not-hidden concern, not evidence the fix didn't work.

### 17g. Why those two specific tasks never produced a real source: not a quality problem, a
dead-end error message

Per user's follow-up request to investigate WHY `Lisbon_CentralApartment_RentalCost_BaixaChiado`
and `Mexico_DigitalNomadVisa_RelocatemeSummary` specifically kept producing fabricated/unusable
sources across every retry (the two tasks `task_verification_flagged` still had open in 17f's own
live-test verdict). Read the raw persisted session transcript directly
(`~/.deepdelve/sessions/session_72e58d6e-*.json`, `ui_events` — has full tool-call arguments,
unlike the eval harness's own `agent_stdout.log`, which only logs tool NAMES).

Both tasks hit the identical pattern: `web_search` surfaced a promising URL in a snippet;
`delegate_tasks` was called to send an Analyzer to read it; a real, deliberate existing check
(`orchestrator.py`'s Analyzer-URL validation, `delegation_tasks`'s own closure) correctly rejected
it — an Analyzer may only be told to read a URL the CALLING task itself actually fetched, scoped
to `task_fetched_urls_ctx`, not the whole run. That invariant is sound in general. But in both
these cases, the URL HAD already been fetched — by a *different* task earlier in the same run.
`fetch_url_to_workspace`'s own cross-task dedup then rejects a fresh fetch attempt ("Already
fetched this run — see workspace file X"). The rejection message's own advice — *"call
fetch_url_to_workspace on it yourself first, THEN delegate with the real saved filename"* — is
flatly wrong in this specific situation: that fetch attempt is guaranteed to hit the dedup wall
again. The model had no way out: URL path rejected, suggested fix path also a dead end.

**Consequence, read directly from the transcript**: both tasks burned their entire `delegate_tasks`
quota (5 and 9 calls respectively) retrying the IDENTICAL rejected shape — never once trying the
filename instead — then gave up and narrated a "findings" summary straight from the original
search-snippet text, never a real, verified read of the actual fetched file.
`check_task_verification_flagged` then correctly caught that narration as fabricated — which is
exactly right; the finding genuinely wasn't grounded in anything read. **This was never a source-
quality problem** — the source (e.g. `globallawexperts.com`, `relocateme.substack.com`) may have
been perfectly fine; the model just could never get a working Analyzer dispatch through to read it.

**Fixed**: new pure `_find_sibling_fetch(url, fetched_urls)` (`src/engine/orchestrator.py`, next to
`_planner_delegate_over_cap`) looks up `get_fetched_urls()` (the SAME whole-run registry
`fetch_url_to_workspace`'s own dedup already trusts) for the rejected URL. The Analyzer-URL
validation's error message now distinguishes two genuinely different cases: nobody has fetched
this URL yet (original advice — fetch it yourself first — is correct, unchanged) vs. a sibling
task already fetched it (new message: names the real saved filename directly, explicitly says NOT
to retry `fetch_url_to_workspace`, since that's the exact dead end just traced). New dedicated
unit test for `_find_sibling_fetch` (exact match with trailing-slash normalization, a real
prefix-match/redirect-variant case, the never-fetched case correctly returning `None`, and an
empty registry not crashing). Full suite green, `ruff check .` clean (checked locally before
pushing this time, after 17e/17f's own CI break from an unrelated f-string lint issue).

**Not yet live-tested** — implemented and unit-verified only. Next: a fresh run or resume hitting
this exact dedup-collision shape again would confirm the corrected message actually gets the model
to delegate with the filename instead of looping.

### 17h. Raising the eval timeout to match `max_run_minutes` surfaced a DIFFERENT starvation bug:
`check_task_verification_flagged` can block `check_missing_artifact` from ever dispatching Builder

Two live tests on a fresh sprint/volcano run (a different topic from the Lisbon/Mexico query this
whole session otherwise hammered), triggered by the observation that every run today had hit its
external timeout — worth checking whether 1800s was actually enough, separate from any code bug.

**First test** (`--timeout 1800`, unchanged): scored 0.800, same shape as every other run today —
both facets covered, genuinely well-grounded content, external timeout hit before a final
completion-check pass could run. The specific dead-end-message collision 17g fixes never
reproduced (`_find_sibling_fetch` never fired) — still unconfirmed live, unit-tested only.

**Second test, the actual finding**: noticed the agent's own `max_run_minutes` (45, i.e. 2700s) is
LONGER than the eval harness's own `--timeout` flag (1800s, a hard external subprocess kill) —
every "timeout" seen today was the harness killing the process 15 minutes before the agent's own
graceful-stop logic (`completion.py`'s `budget_deadline`) ever got a chance to run. Reran the same
query with `--timeout 2760` (exceeding `max_run_minutes`). The process genuinely finished on its
own this time — 2198.3s, well under the new ceiling, no hard kill. But it scored **0.000**, and
`final_report.md` turned out to be a salvaged narration (`_salvage_narrated_report`'s own explicit
banner: *"AUTO-RECOVERED DRAFT... has NOT passed the grounding check... UNVERIFIED"*) — the
Planner narrated its own progress as chat text, never wrote a real report. So the honest
correction: the timeout was never the actual bottleneck for this run. It didn't get cut off early;
it genuinely exhausted its own budget and gave up.

**Root cause, read directly from `_run_state.json`'s `completion_check_attempts`**:
```
0 task_verification_flagged
1 task_verification_flagged
2 task_verification_flagged
3 missing_findings
4 task_verification_flagged
5 task_verification_flagged
6 task_verification_flagged
```
`findings.md` genuinely exists (2,204 bytes, real content — `missing_findings` correctly resolved
at attempt 3). But `final_report.md` was **never once attempted** — `check_missing_artifact`
(`COMPLETION_CHECKS`, position 8, the check that would dispatch Builder to actually write the
report) never fired, not once, because `check_task_verification_flagged` (position 3, well above
it) kept winning first-match on 6 of 7 attempts. This is the SAME starvation shape 17f already
fixed — but WITHIN `COMPLETION_CHECKS` this time, not cross-tier, and for a DIFFERENT pair
(`task_verification_flagged` blocking `missing_artifact`, not blocking `report_underuses_evidence`
in `GROUNDING_CHECKS`). `check_task_verification_flagged` IS correctly `_capped()` (confirmed
2026-08-01, §1's own invariant) — but `missing_findings` interrupting the streak at attempt 3
isn't in that check's own skip-list (`_tvf_skip = {"untracked_delegation"}`), so it reset the
consecutive-occurrence count; the NEW streak (attempts 4-6) only reached 3 by the time the run's
own `planner_delegate_rounds`/global `delegate_tasks` quota caps forced a full stop — one attempt
short of `check_task_verification_flagged`'s own cap threshold silencing it and letting the scan
finally reach `check_missing_artifact`. `planner_delegate_rounds` confirmed hit exactly 4 (the
configured cap) in this run's own `_run_state.json` — that cap worked exactly as designed; the
Planner correctly stopped delegating once capped. The problem is entirely upstream of that: the
Planner spent its ENTIRE round/quota budget re-verifying one persistently-flagged task before ever
reaching the point where Builder could be dispatched at all.

**Not yet fixed** — diagnosed and documented only, per explicit "document it and stop for today"
direction. Two candidate fix shapes, not scoped: (1) the narrowest, most consistent-with-today's-
other-fixes option — give `check_missing_artifact` (and arguably `check_findings_underuses_
evidence`, `check_missing_findings`'s own siblings that also sit below `task_verification_flagged`
in the same list) a `_yield_to_starved_check`-style protection the same way 17f did across the
GROUNDING_CHECKS boundary, applied WITHIN `COMPLETION_CHECKS` this time; (2) reconsider whether
`missing_findings` firing mid-streak SHOULD reset `task_verification_flagged`'s own escalation
counter at all — arguably a genuinely different, unrelated problem resolving in between doesn't
mean the ORIGINAL flagged-task problem got any less stuck, so resetting its streak may itself be
the more precise bug to fix, upstream of needing option (1) at all. Worth investigating both
before picking one, not assuming (1) is right just because it mirrors 17f most closely.

## 18. Today's 7-fix investigative arc (2026-08-17) cross-checked against current agent-reliability literature, plus a concrete evaluation-methodology gap this project should close

Same "chase convergence, layer by layer" shape as §17 (four fixes there, seven here across 6 live
runs of the same standing "Lisbon vs Mexico City" prompt) — full technical traces live in
`ROADMAP.md`'s 2026-08-17 History entry and `ARCHITECTURE.md` §2/§3's updated landmine writeups;
this section is the literature cross-check the user asked for, done AFTER the fixes (confirming
they land in a real, active research area, not inventing novel terminology for known phenomena)
plus the methodology gap this whole investigative pattern exposes.

**⚠️ Every paper/figure below is ⚠️ not yet primary-source-verified EXCEPT §18b, §18d, §18e, and
§18f's own citations**, per this document's own 2026-07-19 methodology rule — every OTHER citation
here came from `WebSearch`'s own AI-mediated result summaries, not from directly reading the
papers' actual text/data/tables the way §1's ✅ entries were:
- §18d's pass@k/pass^k paper (arXiv:2603.29231) — fully read, all 23 pages, correcting an earlier
  same-session pass that stopped at page 6 on a bad page-count read.
- §18b's self-correction blind spot paper (arXiv:2507.02778, Self-Correction Bench, COLM 2026) —
  fully read, all 11 body pages **+ Appendix C's sensitivity/robustness tables (2026-08-17
  follow-up)**; Appendices A/B/D/E (dataset construction, figures, prompts, worked example) not
  read line-by-line since they're implementation detail, not new claims.
- §18e's ICC/agentic-evaluation-stochasticity paper (arXiv:2512.06710) — fully read, all 11 pages
  including all 5 appendices.
- §18f's "Illusion of Multi-Agent Advantage" (arXiv:2606.13003) — **now fully read, ALL 22 pages
  including Appendices A-G** (2026-08-17 follow-up; the appendices had only been skimmed for
  config detail before — see §18f's own corrected writeup for what Appendix E's six per-framework
  case studies and Appendix F's scope limitation actually add). §18f's MARL sample-complexity paper
  (arXiv:2602.08272) — full main body read (Sections 1-5, pages 1-10: theorems, empirical GSM8K
  validation, Limitations); the ~20 remaining pages are the theorems' own mathematical proofs
  (Appendices), not read line-by-line since the theorem statements and empirical results are what's
  load-bearing here. (First pass this session stopped at 3 of 32 pages and prematurely dismissed
  this paper as non-load-bearing training-theory only — the user directly caught this; finishing
  the read found a real, specific, structural match to where today's own bugs concentrated. See
  §18f's own corrected writeup.)
- MAST (arXiv:2503.13657, §2 above) — had been ✅ since 2026-07-19 on a main-body-only read (10 of
  47 pages); **Appendix A's full 14-mode failure catalog now read verbatim (2026-08-17)**, not
  caught by the user this time, found on a self-audit prompted by the user asking "how much more
  are we referencing without a full read." See §2's own updated entry.
- The AXPO paper (arXiv:2605.28774, §1 above) — **remaining 30 appendix pages now read (2026-08-17,
  same self-audit)**: Appendix D's Proposition 1 proof (clean, holds up) and Appendix E's
  Limitations (confirms and sharpens the reward-shape mismatch already flagged for DeepDelve's
  `writer_role_response_reward`). See §1's own updated entry.
- The RAG failure-taxonomy survey (`aclanthology.org/2026.trustnlp-main.27`, §9 area) and the SLM
  agentic-systems survey (arXiv:2510.03847, §9 area) — **both fully read cover-to-cover for the
  first time this session (2026-08-17 self-audit)**; both entries already cited specific
  tables/sections but had no explicit completeness confirmation. Neither surfaced a claim that
  invalidates what was already cited; each surfaced its own Limitations section, now folded into
  the relevant entries (single-rater grading + "structured map, not a prevalence ranking" for the
  taxonomy; "benchmark/API drift," "overfitting to narrow traces," "heavy validator dependence can
  hide reasoning failures" for the SLM survey's headline constrained-decoding numbers).

All PDFs saved permanently at `papers/*.pdf` (gitignored, not committed) for later reading.
The specific figures (45-48%, etc.) outside these and the framing built on them should be treated
as directionally credible, not confirmed fact, until someone does the same primary-read pass §1
(and now §18b/§18d/§18e/§18f) already sets the bar for. This applies most to any number cited
below outside those — don't repeat a percentage from this section as verified without first
opening the actual paper.

### 18a. The "zero trailing text" mechanism (item -1, item 2 of the History entry) is a named,
actively-studied 2026 failure class, not a DeepDelve-specific oddity

This project already tracked two "synthesis-vanishing mechanisms" (deadline-cutoff, budget-cutoff,
both inserting a marker) before today; today added a third (zero trailing text, no marker at all)
and confirmed it can hit a WRITER role (`ARCHITECTURE.md` §2's new landmine), not just
Searcher/Analyzer. Checked against current literature rather than assumed novel: **"roughly 45 to
48 percent of agent failures close with a confident completion claim, where agents generate empty
or false completion messages rather than continuing productive work"** — a documented, named 2026
failure mode in production agent-reliability research (via [Confident AI's 2026 LLM Agent
Evaluation guide](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide) and
adjacent 2026 agentic-loop literature, e.g. [*When Agents Do Not Stop: Uncovering Infinite Agentic
Loops in LLM Agents*](https://arxiv.org/pdf/2607.01641)). This is directly convergent with this
project's own measurement (25%/42% of a run's own findings had a fully empty summary across two
live runs, §17's own predecessor incidents) — two independent measurement methods (DeepDelve's own
`_run_state.json` forensics vs. published production-agent failure-mode surveys) landing in the
same ballpark strengthens confidence this is real and general, not a serving-layer or prompt quirk
specific to `deepdelve-gpt-oss`. **Not yet fixed** (`ROADMAP.md` Pending) — the literature doesn't
offer a clean fix either, only naming and measurement; worth treating as a genuinely open research
problem for this project's own model class, not something a quick patch closes.

### 18b. The self-correction blind spot — ✅ PRIMARY-SOURCE-VERIFIED (full paper, all 11 body
pages read, `papers/self_correction_bench_2507.02778.pdf`, gitignored) — one original source, not
two independent confirmations, plus a directly actionable, training-free intervention

Correction to this section's own earlier draft (same session): initially framed as "two
independent papers converging on 64.5%." Having now read [*Self-Correction Bench: Uncovering and
Addressing the Self-Correction Blind Spot in Large Language
Models*](https://arxiv.org/abs/2507.02778) (Ken Tsui, independent researcher, **published at COLM
2026** — a real peer-reviewed NLP venue, not a preprint-only claim) in full, this is clearly the
ORIGINAL empirical source of the 64.5% figure: "Testing 14 open-source non-reasoning models, we
find a 64.5% average Self-Correction Blind Spot." `_is_citable_finding`'s own docstring and the
existing "Multi-facet task abandonment" Pending entry cite [*When Can LLMs Actually Correct Their
Own Mistakes? A Critical Survey of Self-Correction of LLMs*](https://arxiv.org/html/2406.01297v3)
(TACL) for the SAME number — but that paper's own title identifies it as a SURVEY, and surveys
compile others' findings rather than running new experiments; the most likely explanation is the
survey cites this same Self-Correction Bench study (or an earlier version of it) as its source for
that number, not an independent second measurement. **RESOLVED 2026-08-17**: downloaded and read the
TACL paper directly (`arXiv:2406.01297v3`, full text) and grepped it for "64.5", "Tsui," and
"Self-Correction Bench" — **none appear anywhere in the paper**. The Kamoi et al. survey does not
report or cite that figure at all; it's a pure methodology critique (many published self-correction
studies fail to define their research question or design controlled experiments; §8 provides a
checklist for a valid study) with no empirical blind-spot measurement of its own. **The earlier
"two independent confirmations" framing was simply wrong, not just unconfirmed** — the 64.5% figure
has exactly ONE primary source (Tsui's Self-Correction Bench), and citing Kamoi et al. as a second
source for it (as this project's own README.md did until this correction) was a real citation
error, not a title typo like the Rasheed case above — fixed in README.md.

**Methodology, verified**: the paper's real contribution is isolating WHY models don't self-correct
— injecting the IDENTICAL error either into the model's own prior turn (internal) or the user's
prompt (external), with nothing else different. A model that fixes the external version but not
the identical internal one has the KNOWLEDGE to catch the error but fails to ACTIVATE that
capability — ruling out "the model doesn't know any better" as the explanation. This confirms the
blind spot is a genuine activation failure, not a competence gap, which is the load-bearing claim
this project's `_is_citable_finding` docstring and the ROADMAP Pending entry already build on.

**The closed-source/frontier finding, directly relevant to tonight's "frontier models were a
disaster" comment**: the blind spot is NOT solved by frontier proprietary models either — Claude
3.5 Haiku shows a 52.5% blind spot, Claude Sonnet 4 shows 41.4% (Table 7) — lower than the 64.5%
open-source average, but far from zero. A frontier model failing to self-correct its own prior
output is consistent with this paper's own findings, not a surprising or unexplained result.

**2026-08-17: Appendix C (Sensitivity Analysis) now read in full too — a genuinely important,
directly relevant per-model breakdown, not just dataset-construction boilerplate as the earlier
"References/appendices not read in full" note assumed.** Table 14 (temperature 0.0) breaks the
64.5% AVERAGE blind spot down per model, and the spread is enormous and directly relevant to
DeepDelve's own model choices: **Qwen3-14B, Qwen3-32B, and Qwen3-30B-A3B score external-error
self-correction accuracy of 0.004-0.108 — near-total blind spot, far worse than the 64.5% average
implies**, while Llama-4-Scout-17B scores 0.976 (near-perfect). A footnote confirms Qwen3 models
were tested in **non-thinking mode** — DeepDelve's own `config_template.yaml` also runs with
`enable_thinking: False`, so this is the SAME operating regime, not an extrapolation. This
strengthens (with a specific, damning number instead of just the aggregate) the paragraph below's
concern about DeepDelve's own non-thinking configuration. **Robustness checks, also now read,
rule out the obvious confounds before this number is trusted**: results hold at both temperature
0.0 and 0.6 (Table 14 vs 15, "does not change our conclusion"), at both 1,024 and 4,096-token
compute budgets (Table 16), and the LLM-judge scoring was cross-checked across three different
judges (Gemini 2.5 Flash, Claude Sonnet 4.6, GPT-5.4) at 95-97.9% pairwise agreement, Cohen's
kappa 0.90-0.95 (Table 17) — a real methodological safeguard against the single-judge bias risk
this review flags in other papers (e.g. the RAG failure taxonomy's single-rater grading, §1).

**Directly actionable, training-free intervention this project hasn't tried yet**: appending the
single word **"Wait"** after a model's own erroneous/rejected output — with NO fine-tuning, NO
architecture change — reduces the blind spot by 89.3% on average and increases mean accuracy by
156% (Section 4, Figure 6/7). Even more striking (Table 3): appending "Wait" to a NON-reasoning
base model's output nearly matches the accuracy of that same model's FULL reasoning-mode variant
— e.g. DeepSeek-V3-0324 base 0.567 → +"Wait" 0.902 → DeepSeek-R1 (its own reasoning model) 0.908,
almost identical. Reasoning models show a near-zero blind spot to begin with (Section 4.4), which
the paper attributes to their training data containing far more error-correction sequences, not a
fundamental capability difference. **DeepDelve currently runs with `enable_thinking: False`**
(`config_template.yaml`) — if the served model has reasoning capability at all, running it with
thinking off may be operating in exactly the higher-blind-spot regime this paper measures. A
concrete, cheap follow-up worth scoping: append "Wait" (or a similar marker — "But"/"However" also
help, less strongly, per Table 12) to `_dispatch_writer_review_fix`'s retry-instructions
prepend (today's own "strengthened retry" fix, commit `4dc19bc`) as an ADDITIONAL, evidence-backed
technique alongside the current "CRITICAL: your previous attempt..." framing — genuinely different
from what's implemented now, not yet tried, not implemented this session pending the user's
go-ahead.

Directly relevant to today's newly-found FindingsWriter loop (`ROADMAP.md`'s
"UPDATE 2026-08-17" note on the Multi-facet Pending entry): 3 byte-identical rejected `findings.md`
snapshots is a CLEANER, more extreme instance of the same blind spot than anything in the original
Pending entry's evidence — not just "the model regenerates a similar mistake," but "the exact same
deterministic content gets re-rejected with nothing whatsoever changing between attempts," since
the deterministic fallback path bypasses model generation variance entirely. That's a genuinely
useful new data point for whichever fix gets scoped next: the blind spot isn't only about the MODEL
failing to see its own error freshly — DeepDelve's own retry architecture can hand it back
LITERALLY identical input and expect a different result, which no amount of self-correction
capability could ever fix. **The retry loop itself, not just the model, needs a fix**: detect
"the SAME (problem, dispatched content) pair fired twice with the underlying evidence unchanged"
and escalate to a genuinely different strategy (surface the specific rejected content in the
correction's own instructions, or force a completely different writer-role prompt framing) rather
than dispatching the identical retry a third time.

### 18c. Today's quota-dedup fix (mechanism 2) independently rediscovered a named 2026 mitigation
pattern — "no-progress guard" — worth generalizing with that framing in mind

Before implementing the `read_workspace_file` exact-repeat dedup, this session traced the fix
narrowly against `check_quota`'s own real call graph (session transcript, not literature) and
scoped it to exactly one tool. A literature check afterward found this is a named, established
2026 mitigation pattern applied more broadly than DeepDelve's own narrow fix: **"a no-progress
guard that hashes repeated (tool, args, error) tuples stops stuck agents early... halts when the
same (tool, arguments, error) tuple repeats 2 to 3 times"** ([Particula's "Stop AI Agents Looping
on the Same Failed Tool Call"](https://particula.tech/blog/stop-ai-agents-looping-same-tool-call-no-progress),
consistent with [Openlayer's July 2026 AI Agent Failure Modes
survey](https://www.openlayer.com/blog/ai-agent-failure-modes-tool-calling-loops-propagation)).
DeepDelve's fix is a narrower special case of this general pattern — it only DEDUPES the quota
cost of an exact repeat (letting the call still execute, since `read_workspace_file` is idempotent
and a repeat is harmless, just wasteful), rather than HALTING the dispatch outright the way a full
no-progress guard would for a genuinely stuck/looping tool call. This distinction is deliberate
(this project's own `QuotaAbortException` already exists as the "halt on genuine loop" mechanism,
gated on a DIFFERENT signal — repeated OVER-quota calls, not repeated identical arguments per se)
but worth naming explicitly: **a future generalization of today's dedup fix to other tools should
use the (tool, args) key as a no-progress SIGNAL feeding the EXISTING `QuotaAbortException`
threshold, not just a quota-cost exemption** — the literature's framing (halt, don't just discount)
is the more complete mitigation for a tool where a repeat ISN'T harmless/idempotent (unlike
`read_workspace_file`).

### 18d. The real gap this arc exposes: DeepDelve validates its own fixes with n=1 live runs, and
current literature has a specific, actionable answer for that

Every fix in today's 7-fix arc (and §17's four before it) was validated the same way: implement,
run the standing benchmark prompt ONCE, read the transcript, confirm the target symptom didn't
recur. This is exactly the evaluation gap 2026 agent-reliability literature has converged on
naming: **"a single pass rate conflates two different questions — pass@k (can the agent solve this
AT ALL, at least once) and pass^k (does the agent solve this EVERY time) — a benchmark that
reports only pass@1 hides the consistency story; one that reports only pass^1 treats a single data
point as if it were stable."** ([Phil Schmid's "Pass@k vs Pass^k: Understanding Agent
Reliability"](https://www.philschmid.de/agents-pass-at-k-pass-power-k); consistent framing in
[*Beyond pass@1: A Reliability Science Framework for Long-Horizon LLM
Agents*](https://arxiv.org/pdf/2603.29231) (Khanal, Tao, Zhou, Northern Kentucky University,
2026-04-01) and [*Consistency as a Testable Property: Statistical
Methods to Evaluate AI Agent Reliability*](https://arxiv.org/pdf/2605.10516).)

**✅ Primary-source-verified 2026-08-17, FULL PAPER (all 23 pages, not the 6 originally read).**
Correction to an earlier pass this same session: the first read stopped after 6 pages on a false
"12 page(s)" reading from a metadata field that undercounted the real length — `pdfinfo` confirms
23 pages. The user's own explicit "read the papers properly, I don't want half-based research"
instruction caught exactly this gap; the rest below is from the completed read, saved permanently
at `papers/beyond_pass1_2603.29231.pdf` (gitignored, not committed).

Definitions 1/2 confirm pass@1/pass^k exactly as used here (pass^k = probability ALL k independent
repeated episodes succeed, not just one). The paper's own motivating example is a real,
precisely-measured number worth citing directly: τ-bench (Yao et al., 2024) found **GPT-4o scores
61% pass@1 but only 25% pass@8 on retail agent tasks** — a single best-effort attempt looks 2.4x
better than the metric that actually matters for a system meant to run unattended. The paper's own
full study uses **k=3 repeats** as its methodology (Table 2, "23,760 planned episodes... k=3...
two scaffolds") — direct external precedent for this section's own "k=3 is the realistic starting
point" recommendation, not an invented number. One of the paper's three benchmark domains is
literally **"Agentic Web Research (WR)"** — "multi-step information gathering via web search and
URL fetching, followed by synthesis into structured or prose outputs" — the same task shape
DeepDelve's own Searcher/Analyzer/FindingsWriter pipeline performs, making this paper's findings
directly on-domain, not just analogous.

**The MOP paradox, now with the real numbers (Section 6.4, Table 12, confirmed in the paper's own
Conclusion)**: DeepSeek V3 and MiniMax M2.5 — the two models with the BEST very-long-horizon GDS
(0.87, 0.89) — also have the HIGHEST very-long meltdown rates (19% and 13% respectively); every
other model in the study has 0-4% meltdown rates across all buckets. The paper's own mechanism:
"frontier models attempt more aggressive, multi-step strategies... when they spiral... the
sliding-window entropy exceeds the threshold. Weaker models, by contrast, emit stable low-entropy
tool-call sequences... because they follow rote, shallow strategies that never generate entropy
spikes — but also never complete the task." This is NOT "frontier models are less reliable" — the
SAME models have both the best average reliability AND the highest failure-mode rate, because
capability and ambition create more opportunities to both succeed AND spiral. Directly relevant to
this project's own "zero trailing text" mechanism (ARCHITECTURE.md §2): a model ending a turn with
literally nothing after a tool call is arguably the LOW-entropy failure shape this paper's weak
models show, not the high-entropy "spiral" shape MOP detects — worth keeping distinct if this
project ever adds its own meltdown-style detection.

**Memory scaffold finding, precise numbers (Section 6.5, Table 13)**: across all 10 models, the
memory-augmented scaffold NEVER improves long-horizon GDS relative to plain ReAct — neutral
(within ±0.03 GDS) for 4 models, negative for 6, zero models gained. Largest penalties on
mid-capability models (Kimi K2.5 −0.14, Mistral 24B −0.13) — "capable enough to use the scratchpad
but not capable enough to absorb its overhead efficiently." The paper's own recommendation: "the
baseline ReAct loop is strictly better in aggregate" and memory scaffolds "should not be adopted as
a default reliability intervention" without per-task overhead calibration.

**⚠️ Critical scope limitation, stated explicitly by the paper's own authors (Section 7.3) — this
is the caveat that matters most for anyone reading "frontier" in this paper's findings as a general
claim**: *"We evaluate 10 open-source models only, for cost and reproducibility reasons. We do NOT
evaluate GPT-4o, Claude 3.7, Gemini 2.0 Ultra, or other frontier PROPRIETARY models, which are
likely MORE reliable than the models studied here. Our findings characterize the open-source
frontier; extending to frontier proprietary models is left to future work."* Every "frontier"
claim in this paper (the MOP paradox, the VAF bifurcation, the two-tier reliability structure) is
about the frontier of OPEN-WEIGHT models (DeepSeek V3, Kimi K2.5, MiniMax M2.5 — all large MoE
models served via OpenRouter) — it says nothing, one way or the other, about proprietary
frontier-labeled models (GPT-4o/Claude/Gemini-class). A real-world "we tried frontier models and
it was a disaster" experience with a proprietary API model is neither confirmed nor contradicted by
this paper — it's simply a population the study didn't cover, by its own explicit admission (also
listed as unstudied future work: "Proprietary model extension... to characterize the proprietary
reliability frontier and its relation to the open-source tier boundary observed here"). Also worth
noting as a methodological caveat on MOP specifically: the paper's own Table 15 (window-size
sensitivity) reports empty "—" cells for precision/recall — the authors state outright that "full
manual labeling of meltdown episodes against ground-truth failure outcomes is deferred to future
work," meaning the MOP metric's own detection accuracy is self-acknowledged as not yet validated
against ground truth, only calibrated by F1 on a 50-episode pilot sample.

A single successful
live run after a fix is a pass@1 data point at best — it proves the fix CAN work, not that it
RELIABLY works, and (per §18b/18c above) this project's own failure modes are frequently
stochastic/model-behavior-dependent, exactly the kind of failure a single trial is least equipped
to characterize. [*Stochasticity in Agentic Evaluations: Quantifying Inconsistency with Intraclass
Correlation*](https://arxiv.org/pdf/2512.06710) and general 2026 guidance converge on **k=3–10
repeated trials of the same task as the practical floor for a meaningful pass^k signal**, scaled by
cost tolerance — for a 20-70 minute live run against a real local model, k=3 is the realistic
starting point for this project's own hardware/time budget, not k=10.

**IMPLEMENTED 2026-08-17, same day, commit `071d64f`**: `eval/evaluate.py` gained
`compute_reliability_summary`/`print_reliability_summary` — groups the existing `--runs`-produced
per-run entries in `results.jsonl` by (query, model, hardware) and reports both pass@k and pass^k
(plus mean score), using `score_structural`'s own tier-1 forensic scoring (already existed) as the
per-run signal to aggregate. New `--pass-threshold` (default 1.0) and `--summary-only` (recompute
without re-running) CLI flags. This is the direct, actionable answer to that night's own question
("we need more data to know if we're really improving") — the equivalent rigor bar for
ENGINE/completion-check fix comparisons that `Model Evaluation Standard` (`ROADMAP.md`) already
sets for MODEL comparisons. **Not yet actually USED to draw a k≥3 reliability conclusion about any
of this session's fixes** — building the measurement infrastructure was deliberately separated
from running it, per this note's own original caution: running k=3+ trials against a still-
actively-changing pipeline (mechanism 1 and the self-correction retry loop were both still open at
the time this was written, though both got partial mitigations later the same day — see the
2026-08-17 History entry in `ROADMAP.md`) would conflate "is this fix working" with "did the
pipeline change again since the last measurement." The lighter-weight per-attempt signal idea
(checking `_run_state.json` for zero grounding-warning/task-name-churn events without waiting for
a full run) was NOT implemented — `score_structural`'s existing 4-check design was judged
sufficient for now; revisit if a full k=3 run turns out too expensive to be practical on this
hardware.

### 18e. A THIRD paper read properly (2026-08-17, later same day) — ICC as a more rigorous
reliability metric than pass@k/pass^k, and a genuinely important correction to the "k=3 is enough"
framing §18d took from a different paper

✅ **Primary-source-verified, full paper including all 5 appendices** (all 11 pages,
`papers/stochasticity_agentic_2512.06710.pdf`, gitignored) — [*Stochasticity in Agentic
Evaluations: Quantifying Inconsistency with Intraclass
Correlation*](https://arxiv.org/pdf/2512.06710) (Mustahsan, Lim, Anand, Jain, McCann; AAAI 2026
copyright line). Read AFTER §18d's paper, specifically to check whether "k=3 is a reasonable
floor" (§18d's own recommendation, borrowed from a DIFFERENT paper's own methodology choice) holds
up against a paper that actually measures HOW MANY trials are needed for a stable estimate, rather
than just picking a number.

**The metric**: Intraclass Correlation Coefficient (ICC) decomposes an evaluation's total variance
into between-task variance (some tasks are just harder) and within-task variance (the SAME agent
on the SAME task gives different results trial to trial). ICC = between / (between + within). High
ICC (≥0.75) means differences you see across runs mostly reflect real task difficulty, not agent
randomness — a single run is trustworthy. Low ICC (<0.50) means the agent is "highly inconsistent,"
and a single run's result could easily have gone very differently by chance.

**The central, load-bearing finding for this project**: ICC varies dramatically by task structure,
and the tasks CLOSEST to DeepDelve's own shape are the WORST case. On GAIA Level 3 ("hard
open-ended reasoning," multi-step, unrestricted tools — the closest analog in this benchmark to
DeepDelve's own open-ended multi-hour research task) GPT-4o scores ICC=0.304, meaning **70% of
observed variance is trial-to-trial randomness, not task difficulty** — the paper's own words:
"Level 3 shows a stark contrast... single-run results are essentially unreliable." Even GPT-5
(the best model tested) only reaches ICC=0.629 on Level 3 — "moderate," not "good" reliability, and
Table 5 (Appendix D, 7 more frontier models including Claude 4.5 Sonnet/Haiku, Gemini 2.5 Pro,
Qwen3-235B, DeepSeek-v3p1) shows even the HIGHEST-accuracy model (GPT-5 search, 59.44%) has LOWER
ICC (0.745) than a less-accurate one (Claude 4.5 Sonnet, 0.756 ICC at only 39.71% accuracy) — a
genuine, measured "capability vs. consistency" tension, not a hypothesis.

**Sample-size convergence, the specific correction to §18d's "k=3 is the realistic floor"
recommendation**: this paper's own empirical convergence analysis (Section "ICC Convergence Across
GAIA Levels," Table showing n=2 through n=64) finds ICC estimates stabilize by **n≈8-16 trials for
structured tasks, but n≈32 for Level 3 (hard open-ended reasoning)** — the exact task shape
DeepDelve's own runs are. §18d's "k=3 is the realistic starting point" was borrowed from a
DIFFERENT paper's own methodology CHOICE (that paper used k=3 for ITS OWN, differently-shaped
benchmark, not a convergence measurement) — it was never a claim that k=3 achieves a converged
reliability estimate for a task this hard. **This paper's own closest real-world analog to
DeepDelve makes the same point directly**: their own "Deep Research Agents" evaluation (o4-mini
deep research, the paper's nearest comparison to a DeepDelve-shaped agent) used only n=8 trials
due to cost, and the paper's own Limitations section states plainly: **"Deep research evaluation
used one agent with 8 trials. Further research is needed for generalizable conclusions."** If an
AAAI-published study with the o4-mini deep research API doesn't claim n=8 is enough for their own
closest-to-DeepDelve case, `eval/evaluate.py`'s k=3 default should not be read as giving a
converged, statistically solid reliability estimate either — it's a meaningfully-better-than-n=1
practical floor for this project's own 20-70-minute-per-run cost constraint, not evidence of true
convergence. **Correction to record, not yet acted on in code**: `eval/evaluate.py`'s
`--pass-threshold`/reliability summary should eventually get a comment or doc note making this
explicit (k=3 is a floor chosen for cost reasons, not a claim of statistical convergence) — small,
low-risk, deferred rather than rushed into this already-long session.

**Practical allocation insight, potentially useful for a future eval redesign**: for a FIXED total
compute budget B = n·T (n tasks, T trials each), the paper derives that variance is minimized by
maximizing n (more distinct tasks, fewer trials each) UNLESS the goal is specifically to
characterize PER-TASK consistency, in which case enough T per task is needed regardless of n. For
DeepDelve's own single-benchmark-prompt reliability question ("does THIS query converge
reliably"), this argues FOR spending the budget on trials of the SAME prompt (current design,
`--runs`), not against it — the tradeoff only cuts the other way if the goal shifts to "how
reliable is DeepDelve across a WIDE variety of prompts," a different, currently-unasked question.

### 18f. Direct answer to "is DeepDelve's task division too much?" — ✅ BOTH papers now read in
full (correction: the second was first read only 3 of 32 pages and prematurely dismissed as
"training theory only, not load-bearing" — the user directly caught this; finishing the read
found it's substantially MORE relevant than that first-pass summary gave it credit for),
synthesized against the ALREADY-verified MAST paper (§2, this document)

The user asked directly, after seeing today's 7-fix arc plus the ICC/pass^k evidence: is
DeepDelve's Planner→Searcher→Analyzer decomposition itself over-engineered? This section is the
literature-grounded answer, not a hedge.

**Both papers read in full**: [*The Illusion of Multi-Agent
Advantage*](https://arxiv.org/abs/2606.13003) (Jwalapuram et al., Salesforce Research/HKUST/UBC/NTU,
2026-06-13), `papers/illusion_multiagent_2606.13003.pdf` — main body (10 pages) + appendices
skimmed for config detail. [*When Do Multi-Agent Systems Outperform? Analysing the Learning
Efficiency of Agentic Systems*](https://arxiv.org/abs/2602.08272) (Su, Wu, University of Hong
Kong, 2026-02-10), `papers/when_mas_outperform_2602.08272.pdf` — full main body (Sections 1-5,
pages 1-10) including the theorems, the empirical validation section, and Limitations; the
remaining ~20 pages are pure mathematical proofs of the stated theorems (Appendices), not read in
detail since the theorem STATEMENTS and their real-data empirical validation (not just the proofs)
are what's load-bearing here.

**Correcting the first-pass dismissal**: this paper IS about MARL (multi-agent reinforcement
learning) TRAINING sample complexity, not deployed inference-time orchestration — that part of the
first read was accurate. What was wrong was concluding this makes it non-load-bearing for
DeepDelve. The paper's own theorems (4.1-4.3) plus its **empirical validation on REAL GSM8K math
reasoning data** (Figure 1d/e, not just synthetic tasks) establish a general, mechanism-level
principle that applies to ANY multi-step decomposed pipeline, training or inference: **decomposing
into genuinely INDEPENDENT subtasks scales sample/coordination cost down (Theorem 4.3: complexity
dominated by the single hardest subtask, not the sum); decomposing into DEPENDENT subtasks
introduces error PROPAGATION with a quadratic (K²) worst-case penalty in the number of agents
(Theorem 4.2) — confirmed empirically on GSM8K: "In the independent-subtask setting, MARL achieves
markedly better sample efficiency than SARL. In the dependent-subtask setting, SARL [single-agent]
consistently outperforms MARL due to error propagation across agents,"** and this gap WIDENS as
the agent count K grows. Section 4.3's task-alignment factor (α, how well the imposed decomposition
matches the task's real structure) is the other lever: "under strong task alignment... MARL
performs comparably to SARL, whereas misaligned decompositions... lead to the expected degradation."

**Why this maps directly onto DeepDelve's own architecture, precisely at the place today's bugs
concentrated**: DeepDelve's Planner→facet decomposition (Lisbon-visa, Lisbon-rent, MexicoCity-visa,
MexicoCity-rent as 4 parallel research tasks) is the GOOD case this paper's theory and its GSM8K
data both predict should benefit from decomposition — the facets are genuinely independent
research questions, dispatched to genuinely fresh, isolated sub-agent contexts. **But the
consolidation stage is NOT independent by construction**: FindingsWriter's one dispatch must
integrate ALL facets' findings into one file; Builder's one dispatch must integrate ALL of
findings.md into one report. This is exactly the paper's own "dependent subtask" case — each
downstream synthesis step's correctness depends on everything upstream, and the paper's own
mechanism (error propagation, worsening with more upstream sources feeding into fewer downstream
consolidation steps) is a clean structural match for what today's ENTIRE 7-fix arc actually found:
every single bug (evidence-crowding, marker leaks, the byte-identical self-correction loop,
quota exhaustion mid-consolidation) occurred at the FindingsWriter/Builder consolidation stage, not
during the genuinely-independent per-facet research dispatch. **Not a coincidence, evidenced by
this paper's own theory**: the consolidation stage is structurally the ONE dependent, non-
parallelizable junction in an otherwise well-decomposed pipeline, and both this paper's GSM8K
result and today's own bug catalog agree that's exactly where a decomposed system's reliability
concentrates its failures.

**The critical distinction the Illusion paper makes, and why it does NOT indict DeepDelve's
architecture**: its central finding — automated MAS "consistently underperform CoT-SC despite
being up to 10x more expensive," with "functional collapse" into simple ensembling ~70-90% of the
time — is specifically about **AUTOMATICALLY-GENERATED, dynamically-routed** MAS frameworks
(DyLAN, MAS-Zero, ADAS, AFlow, MaAS, MAS-Orchestra): systems where an LLM/meta-agent/RL controller
decides the coordination STRUCTURE itself, per query, at inference time. DeepDelve does none of
this — its Planner/Searcher/Analyzer roles, `delegate_tasks` dispatch shape, and completion-check
pipeline are all FIXED, hand-designed, the same for every query. The paper's own contrast case is
"Expert-MAS": a deterministic, code-driven pipeline with explicit role decomposition and Python-
orchestrated control flow — structurally the closest match in the paper to DeepDelve's own shape.
**Expert-MAS is the one architecture in the whole paper that WINS decisively**: "GPT-OSS improves
from 26.1% to 36.1%; GPT-5 jumps from 57.0% to a near-perfect 96.5%" over the same models run
single-agent. The paper's own Discussion states the principle directly: **"multi-agent coordination
excels only when architectures are specifically engineered to exploit parallelizable sub-problems
or context protection"** — exactly what DeepDelve's Searcher/Analyzer split and per-facet parallel
dispatch are built to do (protect context per sub-agent, parallelize independent research facets).

**2026-08-17 correction: the Illusion paper's remaining appendices (E "Architectural Analysis," F
"Scope and Limitations") are now read in full, not skimmed** (`papers/illusion_multiagent_
2606.13003.pdf`, `pdfinfo`-confirmed 22 pages). Two things change:
1. **Appendix E's six per-framework case studies (DyLAN, AFlow, MAS-Zero, ADAS, MaAS,
   MAS-Orchestra) are exactly the automated/dynamically-routed systems the main body's aggregate
   critique targets, confirmed in granular detail — none of them describe anything resembling
   DeepDelve's fixed pipeline.** Concretely: AFlow's "optimized" workflows literally degenerate
   into 3x-custom-prompt-then-vote (functionally CoT-SC) in 7/14 discovered workflows; MAS-Zero's
   verifier exhibits severe positional bias (GPT-4o picks the first block >45% of the time
   regardless of quality); MaAS's router collapses to either a trivial single I/O call or an
   undifferentiated uniform distribution once accuracy saturates; MAS-Orchestra's difficulty-aware
   router turns out to be difficulty-AGNOSTIC in practice. This strengthens (with real per-system
   evidence, not just the aggregate number) the earlier conclusion that DeepDelve's FIXED,
   hand-designed roster is not the failure shape this paper documents.
2. **Appendix F's own stated scope limitation is a real, previously-missed caveat that tempers
   (not reverses) the "DeepDelve matches Expert-MAS" framing above**: *"Our evaluation focuses
   primarily on cognitive orchestration and long-horizon reasoning within closed or semi-closed
   contexts... we did not evaluate the broader spectrum of autonomous tool-use, such as real-time
   API interaction... It remains possible that the structural efficiencies identified in our
   'Expert-MAS' might differ in environments where the primary bottleneck is external tool-call
   latency or protocol adherence rather than internal logical consistency. Our findings of
   functional collapse are therefore most applicable to reasoning-heavy agentic workflows."*
   DeepDelve is NOT a closed-context reasoning system — its actual bottlenecks (quota exhaustion,
   fetch/search tool-call reliability, protocol adherence to task_name conventions) are precisely
   the category this paper's authors flag as untested. The paper's own Model Diversity limitation
   (§F) is a second, compounding gap: evaluated primarily on frontier OpenAI/Google models plus
   ONE open-source backbone, none of it on small local models in DeepDelve's own capability range.
   **Net effect: "DeepDelve's architecture matches the one winning pattern in this literature" is
   still the best-supported reading, but it is an extrapolation from a reasoning-benchmark study to
   a tool-heavy one, not a direct result — worth stating plainly rather than letting the earlier
   framing imply a tighter fit than the paper itself claims.**

**So: no, the task-division ARCHITECTURE itself is not the evidenced problem** — it matches the
one pattern this literature actually validates, not the one it criticizes. **But the paper's own
diagnostic METHODOLOGY exposes a real, different risk that today's 7-fix arc is a live instance
of**: it identifies "architectural bloat" not from decomposition itself, but from complexity ADDED
WITHOUT VERIFIED CAUSAL CONTRIBUTION — "role redundancy" (pieces that turn out to behave
identically to something simpler), and "expensive witnesses" (mechanisms that cost real overhead
but have "near-zero causal influence on the output"). Their own audit method: deconstruct each
piece of the coordination layer and check whether it demonstrably changes outcomes, not just
whether it looks reasonable. **This is the missing check for DeepDelve's own completion-check
pipeline, not the Planner→Searcher→Analyzer decomposition**: today alone added the no-progress
guard, the content-identity escalation, the strengthened retry, and (across many prior sessions,
per `ARCHITECTURE.md`'s own growing landmine list) `force_whole_rebuild`, per-facet dispatch,
starvation guards, quota rescue, `gap_acknowledged` stickiness, and more — EVERY one of these was
validated only by "did the ONE specific symptom it was built for stop recurring in a live re-run,"
never by a controlled ablation (run WITH vs. WITHOUT the mechanism, k≥3 trials each, per §18d/§18e's
own methodology) that would show whether it's genuinely load-bearing or a plausible-sounding
addition that happened to coincide with the next fix actually mattering. MAST's own causal
intervention evidence (§2, already-verified: giving one agent final decision authority instead of
consensus raised success +9.4%; adding a verification step raised +15.6%) is the standard this
project's OWN completion-check mechanisms have never been held to — every DeepDelve fix this
session was validated the OPPOSITE way from MAST's own methodology.

**Concrete, evidence-backed recommendation, not implemented — a genuine next-session candidate,
not a small patch**: once `eval/evaluate.py`'s `--runs`/pass@k/pass^k harness (built today) has
enough historical data, the highest-value use of it is NOT just "does the whole pipeline pass more
often" — it's a controlled ablation of the completion-check pipeline's OWN accumulated mechanisms:
pick 2-3 of the more elaborate ones (per-facet dispatch, `force_whole_rebuild`, the no-progress
guard) and run k≥3 trials of the standing benchmark WITH each disabled vs. enabled, to find out
which ones are load-bearing (MAST-style, causally proven) versus which are "expensive witnesses"
this project has been carrying without ever measuring. This is the literature-grounded version of
the user's own question — not "is decomposition too much," which the evidence says no, but "has
the COORDINATION LAYER managing that decomposition grown complexity faster than anyone has
verified it's earning," which the evidence says is a real, currently-unanswered risk.

**Second, more targeted recommendation from the MARL paper's own dependent-vs-independent
distinction, not yet scoped**: since the theory AND today's own bug catalog both point at the
FindingsWriter/Builder consolidation stage specifically (not the per-facet research dispatch) as
the structurally dependent, error-propagating junction, that stage is where reducing K (the
effective number of "agents"/steps a single piece of information has to survive before reaching
the final report) should pay off most, per Theorem 4.2's own K² penalty. Concretely: today's
per-facet dispatch fixes (`_dispatch_per_facet_findings_writer_fix`/`_dispatch_per_facet_builder_fix`,
already shipped in prior sessions per `ARCHITECTURE.md` §1) already do exactly this — they reduce
one N-facet consolidation call to N single-facet calls, each a SHORTER dependency chain. The
theory suggests this should already be measurably helping; whether it demonstrably does (again,
never controlled-ablated) is the same open measurement gap as the paragraph above, just pointed at
the one specific mechanism the theory says should matter most.

**First real results, 2026-08-18 — BOTH `no_progress_guard` and `force_whole_rebuild` CONFIRMED
load-bearing.** Adaptive-trial protocol per this section's own recommendation above: one k=1 trial
per condition first, escalate to k≥2/3 only where a real difference shows up (Model Evaluation
Standard point 4). Standing benchmark query (`eval/ablation_dataset.jsonl`, the Lisbon-vs-Mexico-
City dual-angle prompt), `deepdelve-gpt-oss`, same hardware, `settings.max_run_minutes: 45`
(agent-internal) / `--timeout 2820` (harness-level, a small margin above it) both conditions.

| Condition | Runs | Scores | Time(s) | Verdict |
|---|---|---|---|---|
| baseline (no ablation) | k=1 | 0.75 | 2656 | reference |
| `disable_force_whole_rebuild` | k=3 | 0.75, 0.00, 0.00 | 2061, 1411, 1266 | **mean 0.25 — CONFIRMED load-bearing** (escalated from k=1 after run 2 disagreed with run 1; runs 2 and 3 agreed with each other, resolving it) |
| `disable_no_progress_guard` | k=2 | 0.00, 0.25 | 2820 (timeout), 2820 (timeout) | **mean 0.125 — CONFIRMED load-bearing** (both runs timed out, both scored well below baseline; not escalated to k=3, see below) |

`disable_no_progress_guard`'s two runs failed for two DIFFERENT specific reasons, which is itself
informative — not one fragile failure mode, but the guard's absence generically letting the run
burn its whole time budget on unproductive retries whenever ANYTHING gets stuck, regardless of
which specific check triggers it:
- **Run 1**: `findings.md` entered a byte-identical rebuild→reject→rebuild loop
  (`findings.md.rejected_attempt_3`/`_4` were byte-for-byte identical, 11 minutes apart) — root
  cause traced to a real, separate bug (`run_completion_check`'s `findings_ungrounded` directive
  never named the SPECIFIC hallucinated URL that failed verification, so FindingsWriter had no
  signal to stop re-citing it; fixed same day, see `session_status/CURRENT.md`). Scored 0.00,
  `final_report.md` never written.
- **Run 2** (after the fix above): `findings.md`'s own loop was confirmed broken (no more
  identical-content repeats) — but the run still timed out, because the earlier retry cycle
  (`task_verification_flagged` → `missing_findings` → `findings_ungrounded`) alone consumed ~36 of
  the 47-minute budget before `findings.md` was even accepted, leaving no time for
  `final_report.md` at all (killed mid-generation by the hard subprocess timeout, zero trace on
  disk). Scored 0.25.

Both runs show the SAME qualitative shape `no_progress_guard`'s own docstring predicts: without a
halt on a stuck same-error pattern, a run just keeps paying the token/wall-clock cost of retrying
instead of failing fast and reallocating the remaining budget. A k=3 was deliberately NOT run —
with 2/2 runs already timed out on clearly degraded scores against a consistent 0.75 baseline, a
third run offers very little new information (near-certain to time out again) for a full ~47
minutes of cost; escalation is for resolving disagreement between early trials, and there wasn't
any here. If this verdict needs to be load-bearing for a decision beyond "keep the guard, don't
remove it" (e.g. redesigning it), a real k=3 is still the right bar to clear first.

**`disable_force_whole_rebuild`: k=1 (0.75) disagreed with k=2's own second trial (0.00) — the
textbook case for escalating, per the same standard, since disagreement between early trials is
exactly what k≥3 exists to resolve.** A k=3 run confirmed the majority: 0.00 again, mean 0.25
across all three. Runs 2 and 3 both hit the SAME underlying coordination failure
`force_whole_rebuild` exists to break — a completion-check problem (`task_verification_flagged` in
run 2, `thin_coverage` in run 3) repeating 3+ times verbatim, telling the Planner each time to
"acknowledge the gap" or "redo it," without the mechanism ever forcing a genuine change of
strategy:
- **Run 2**: `task_verification_flagged` fired on `digital_nomad_visa_mexico` three times running
  (attempts 1-3, the last two identically worded "still fabricated, acknowledge the gap"), then the
  run ended after only 4 completion-check attempts with NEITHER `findings.md` NOR `final_report.md`
  ever written — not a timeout, the run just gave up early (1411s, ~23.5min, well under the
  47-minute ceiling). Scored 0.00.
- **Run 3**: `thin_coverage` fired three separate times (attempts 0, 1, 3 — interrupted once by
  `untracked_delegation`), never escalating past "only 2/6 delegated tasks produced a real source"
  for the SAME two Mexico-side tasks each time. A `final_report.md` WAS eventually written (unlike
  run 2), but with two whole query facets never actually researched, it scored 0.00 structurally —
  the report existed but was missing entire required content. 1266s (~21min), also well under the
  timeout ceiling.

Both confirming runs show the SAME shape as `no_progress_guard`'s own confirmed pattern, just at a
DIFFERENT layer: `no_progress_guard` catches a stuck TOOL CALL (same args, same error);
`force_whole_rebuild` catches a stuck COMPLETION-CHECK VERDICT (same problem, same "acknowledge and
move on" resolution) — without either guard, the corresponding stuck pattern is free to repeat
indefinitely (burning wall-clock, `no_progress_guard`'s failure mode) or terminate the run early
having never produced real, complete content (`force_whole_rebuild`'s failure mode here). Two
independently-shaped coordination mechanisms, two independently-confirmed real contributions — a
genuine result for the audit this section originally called for, not just "did today's specific
symptom stop recurring."

`rename_reject_escalation`/`tool_failure_streak_guard` (lower priority — both already
live-validated against a real incident when they were built, unlike the two above) not yet run at
all as of this writing.

## 19. AgentFloor: a capability-threshold benchmark directly on-topic for this project's model search (2026-08-19) ✅ read in full

**Paper**: *AgentFloor: How Far Up the Tool Use Ladder Can Small Open-Weight Models Go?* (Karmakar
& Chatterjee, arXiv:2605.00334, May 2026). Downloaded to `papers/agentfloor_2605.00334.pdf`.
**Page count confirmed via `pdfinfo` (15 pages), all 15 read in full** — not the abstract, not a
`WebSearch` summary (a prior turn in this same session cited it from a search snippet without
having read it; that citation is now backed by the actual read, per this project's own standing
rule after three prior incidents of exactly this shortcut).

**What it is**: a deterministic 30-task, six-tier capability ladder (A0 instruction-following →
A single-tool-call → B two-tool chain → C branching → D multi-source synthesis with conflict
recovery → E long-horizon planning under persistent constraints, 8-12 tool calls), evaluated
against 16 open-weight models (0.27B-32B) plus GPT-5, 16,542 scored runs, native tool-calling only
(no prompt-based emulation, no provider-specific repair logic), with paired bootstrap CIs and
pre-registered equivalence margins.

**Findings directly relevant to this project's own model search (2026-08-19: Ornith-1.0-9B,
Ministral-8B, Falcon3-10B, Phi-4 14B, qwen3-4b-combined-v2-lora all disqualified today)**:

1. **The complexity wall this paper measures matches exactly where this project's own candidates
   keep failing.** Sub-5B models clear 80-90%+ on A0/A (instruction-following, single tool call).
   The B→C transition is "the steepest single column-step in the corpus." At C/D/E (branching,
   multi-source synthesis, long-horizon planning) — **no model in their 16-model + GPT-5 corpus
   clears even a 60% reliability bar, zero-shot** (Table 3: every cell in that range is "—", no
   zero-shot recipe). DeepDelve's real workload (branching decisions, multi-source synthesis with
   conflict recovery, coordinating a whole multi-hour run) sits exactly at C/D/E. This reframes
   this project's entire model search: the problem was never "gpt-oss:20b is unusually weak," it's
   that **no current model — including frontier GPT-5 — handles this task class reliably
   zero-shot.** This is real, external, quantified validation that DeepDelve's heavy
   completion-check/retry/salvage architecture is the correct response to a genuine, externally-
   measured capability gap, not overengineering for a problem a better model would make
   unnecessary.

2. **"Narrate/resign instead of execute" is GPT-5's own dominant failure mode on the hardest tier,
   not just something small open-weight models do.** On tier E, GPT-5's failure mass is F5 (early
   resignation, 39%) + F5b (plans without ever executing, 24%) = 63% of its failures — the model
   engages, sometimes partially executes, then stops without calling the required tool. This is
   structurally the SAME shape this project has now seen across Bonsai-8B, `qwen2.5:3b-instruct`,
   `mistral:7b-instruct`, `hermes3:8b`, `Ornith-1.0-9B`, and `qwen3-4b-combined-v2-lora` — a
   dispatch narrating what it would do in prose instead of calling `write_workspace_file`. GPT-5
   does this LESS often than small models, but the same failure class, at the frontier, under real
   long-horizon pressure. Reframes those disqualifications: not purely "too small to understand the
   tool," but a general property of long-horizon agentic tasks that scale reduces the RATE of, not
   eliminates.

3. **Directly actionable: "structured prompts hurt every model tested."** A plan→execute→submit
   phase-decomposition system prompt (the obvious-seeming fix for early resignation) REGRESSED
   every single model in their sweep, up to -33pp on one candidate. Trace inspection showed the
   mechanism: the model complies faithfully with "plan before executing," writes a careful plan,
   and then emits a prose final-text answer without ever entering the EXECUTE phase — "the
   intervention designed to reduce early resignation produces more of it."
   **Checked against this project's own architecture** (`src/prompts.py`): `PLANNER_INSTRUCTIONS`
   itself is a genuine cross-agent architectural boundary ("your job ends at delegation, stop
   here — findings.md/final_report.md are produced by a SEPARATE process"), not the same shape as
   the paper's harmful single-agent in-task phase prompt — that boundary is between different
   dispatches, not a "plan phase" the SAME agent is meant to exit. But `BUILDER_INSTRUCTIONS`
   (and `FINDINGS_WRITER_INSTRUCTIONS`, same shape) DOES contain a `<Show Your Thinking>` block:
   "Before writing, use `think_tool` to check: does every claim I'm about to write trace back to a
   specific line in `findings.md`?... If yes, remove or flag it" — a lighter-weight but structurally
   similar "deliberate before acting" instruction, immediately before the exact tool call
   (`write_workspace_file`) this project has repeatedly seen candidates narrate instead of calling.
   **Not proven as the cause** — this is a plausible contributing factor consistent with the
   paper's evidence, not a demonstrated one; the paper's own harmful intervention was a much
   heavier, formally-separated PLAN/EXECUTE/SUBMIT phase structure, not a one-line reflective
   check. **A cheap, testable next step, not yet done**: A/B a Builder/FindingsWriter dispatch with
   and without the `<Show Your Thinking>` block on a candidate known to narrate (e.g. re-run
   `qwen3-4b-combined-v2-lora`'s smoke-test-scale scenario) to see if removing the explicit
   "deliberate first" framing changes the narrate-vs-call rate. Do not remove the block from
   production based on this reading alone — it also serves a real, separate purpose (grounding
   discipline) that a live test would need to confirm isn't lost.

4. Their own design recommendation ("route the broad base of routine actions to small open-weight
   models, reserve large frontier models for the narrower class that truly demands deep
   planning/control") matches DeepDelve's own Planner/Searcher/Analyzer/Writer role split in
   principle. Does **not** reopen the heterogeneous-tiering door — that was closed on VRAM-
   contention grounds (`gpt-oss:20b` never unloads between specialist dispatches on this hardware),
   a hardware fact independent of which small model is paired, not a question this paper's findings
   change. It does validate the DIRECTION (tiered model use by task complexity) was architecturally
   sound, just blocked here specifically by VRAM, not by the idea being wrong.

**Not yet done**: the A/B test in point 3, and reading whether their released benchmark/harness
(mentioned as released alongside the paper) could itself seed a lighter internal regression check
for this project's own candidate evaluations instead of relying only on the one visa/rent live
benchmark query.
