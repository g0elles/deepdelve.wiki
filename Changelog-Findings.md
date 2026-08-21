# Changelog: Findings From Live Testing

Part 2 of the [Changelog](Changelog), informational findings not yet acted on.

**SOTA literature review, durable conclusions merged on 2026-07-20.** Full detail, primary source
citations, and still open leads live in the [Literature Review](Literature-Review), which stays
the standalone working document. MAST's 14 mode failure taxonomy (arXiv:2503.13657, NeurIPS 2025)
maps closely onto this project's own bug catalog, confirming DeepDelve's failures are named,
published patterns rather than idiosyncratic bugs. Its "Reasoning-Action Mismatch" mode matches
the "narrate instead of write" bug, "Unaware of Termination Conditions" matches the over research
and stop early problem, "No/Incorrect Verification" is the entire reason the grounding check layer
exists, and "Disobey Task Specification" matches the exclusion enforcement bug class. A follow on
production telemetry replication across 639,000 steps and 23,600 runs on one closed alpha platform
found verification gaps dominate real deployment failures while coordination failures nearly
vanish, closer to DeepDelve's own lived experience than MAST's benchmark derived aggregate, though
caveated as one platform, not peer reviewed. A large scale coding agent study across over 16,000
validated episodes independently found the same two DeepDelve patterns, inaccurate self reporting
matching "narrate instead of write" and constraint violation matching exclusion enforcement, in a
totally different agent domain, real, cross domain corroboration, not a DeepDelve specific quirk.

Three independent sources now converge on "verification and architecture amplify a capable model,
they don't rescue an incapable one": the capacity floor paper (14B as the "minimum viable"
threshold for tool invocation), PIVOT (repair quality remains bounded by the underlying model's
reasoning capacity), and ATLAS/AdaMAST (its own residual gap on a benchmark, attributed to an
"architectural versus parametric distinction"). That's relevant to every future decision about
fixing a small model gap with more structure versus reaching for a bigger or better model.

There's also a third, distinct candidate mechanism for the recurring pattern where real fetched
content silently vanishes during final synthesis, already independently observed 3 times in this
project through quota starvation drops, heterogeneous tiering drops, and citation truncation
drops, each fixed individually. "Lost in the Middle" shows models use context well at the start
and end and poorly in the middle, a candidate second cause distinct from truncation, not yet
checked against DeepDelve's own findings ordering. PIVOT adds a candidate third: across its tested
models, all of the thinking tokens fire on the first turn, task decomposition, and the vast
majority of final synthesis steps get zero thinking tokens regardless of how large the thinking
budget is raised, meaning models don't naturally allocate reasoning to synthesis or verification,
only to planning. None of these three are confirmed as DeepDelve's own root cause, each is a real,
externally sourced, testable hypothesis for the still open "common structural cause"
investigation.

**Confirmed on 2026-07-21, a fourth, DeepDelve internal mechanism**, ground truthed against real
`_run_state.json` files on disk, not a literature hypothesis. This directly answers an earlier
heterogeneous tiering incident's own open question, where no quota exhaustion had been visible in
that run's own attempt log, since the missing variable was never a quota at all. The mechanism:
`sub_agent_timeout_minutes` is a hard wall clock cutoff on a sub agent dispatch's entire stream,
independent of the quota pools and invisible to the completion check attempt log. It can fire
after a Searcher has already fetched a real URL but before the model emits its synthesized summary
text, leaving a findings entry with a real source URL whose entire summary is verbatim a cutoff
system message, zero actual content. When a later retry redispatches the same task name, a fresh
context dispatch with no memory of the earlier partial progress, the retry sometimes narrates
genuinely good synthesized content but without re fetching a URL this round, landing in a
task name fallback bucket instead. The real content and its real URL end up split across two
separate, un-mergeable findings entries for the same task, one has the citable URL with nothing
worth citing, the other has real content FindingsWriter can't legitimately cite per its own "never
a bare task name" rule. Net effect: the whole topic silently vanishes from `findings.md`, with
nothing in the attempt log pointing at why.

This was confirmed not to be a one off, ground truthed against every real run on disk at the time,
107 `_run_state.json` files. 44 findings entries across 9 distinct runs showed the exact real URL
plus timeout cutoff only summary pattern, and in 3 of those 9 runs the full split brain pattern was
present, reproduced across three different dates and backends. Three candidate fixes got
identified, not yet implemented at the time, pending sign off since they touch the shared dispatch
loop. The first, ring fencing the timeout the same way the existing quota fairness fix does,
extending the deadline once by a bounded amount for a task that's shown real fetch activity but
hasn't finished synthesizing, was seen as closest to a true root cause fix. The second, giving a
retry context of its own prior partial progress, explicitly telling it "you already fetched this
URL, saved as this filename, delegate it to an Analyzer now instead of searching again." The
third, contain rather than recover, excluding a findings entry whose entire summary is the cutoff
message from the citable list and naming it in the uncited tasks note instead, turning a silent
loss into an explicit, acknowledged gap even without recovering the content.

Fixes 1 and 3 got implemented on 2026-07-21, after a dedicated pre implementation audit against
the real code and external prior art, not just re reading the plan. The audit found the
recommendation sound but surfaced one real, non obvious implementation risk before it shipped: an
unbounded deadline extension could push a dispatch's deadline past the SDK client's own timeout
ceiling, reintroducing the exact "SDK's blunt timeout wins the race" bug that had already been
fixed once elsewhere. A reference check found Temporal's own documented pattern for this exact
failure class, a long running activity where a timeout severs partial progress, is
heartbeat and resume, record partial progress as a heartbeat and extend the deadline instead of
killing the activity, structurally identical to fix 1, confirming it's the standard answer, not a
bespoke hack. A separate check on whether real checkpointing had become easier anywhere found no,
LangGraph, the most checkpoint mature agent framework, still had no native mid node partial state
persistence, confirming that fuller fix was correctly scoped as new capability, not underestimated.
The two shipped fixes: a new pure function computing the capped extension so the fix can never
reintroduce the SDK race bug, and a new closure that checks for real fetch activity and extends
the deadline once per dispatch, wired into both cutoff sites. And a new regex that matches the
cutoff marker text only when it's the entire summary, not when real content precedes it, so a
matching entry now falls into the existing uncited tasks branch instead of being rendered as a
citable source entry.

**A comparative survey against 5 other real deep research agent projects** (Tongyi DeepResearch,
`dzhng/deep-research`, `CYC2002tommy/Deep-Research-Agent`, `SkyworkAI/DeepResearchAgent`, and
`nashsu/llm_wiki`, all already credited in the [References](References) page) answered a
deliberate test question from the user honestly: DeepDelve's 10 layer grounding pipeline is more
elaborate than any of the 5 for the specific problem of post hoc citation verification on a small
or local model, but this is explicitly not "most sophisticated deep research agent, period." Tongyi
DeepResearch solves reliability via a much larger purpose trained model, a different and likely
more effective lever DeepDelve's own local only constraint doesn't have access to, and
"sophisticated mechanism" isn't the same claim as "proven real world catch rate," since most of
DeepDelve's own grounding checks still lack real captured fabrication test coverage. See part 3 of
the [Literature Review](Literature-Review-Architecture-Synthesis) for the full, appropriately
bounded writeup.

**A full grounding and completion check compliance audit** on 2026-07-18 re verified all 12
README claimed guarantees against the actual code, not just the docs: URL grounding with path
boundary matching, content level zero fact overlap, non URL citation detection, the regulation
identifier check, stub fetch detection, uncited claims, NLI entailment, atomic claim segmentation,
FEVER style cross source contradiction, topical relevance, coverage accounting, and the structural
test suite's verdict matrix pin. All 12 were found genuinely implemented and reachable from the
real completion check flow, no dead code, no orphaned function, no early return that silently
skips a check, no always false gating condition. Every check fails open, returning `None`, on
model load failure rather than crashing a run, confirmed as deliberate documented behavior rather
than an oversight. Net: the README's grounding guarantees section did not overclaim relative to the
code as of that date.

**The grounding check verifies provenance, not topical relevance.** A live query researching the
Grasshopper Optimization Algorithm, abbreviated GOA, got a citation from a site that was actually
fetched and shared surface terms like "GOA"/"Goa," but was actually about the Indian state of
Goa's EV policy, not the algorithm. The URL presence and term overlap check passed it, since it
only checks "was this fetched" and "do terms overlap," not "is this source about the same
subject." Acronym collisions are the clearest way to trigger this. This was fixed on 2026-07-14,
see part 4 of the [Literature Review](Literature-Review-Architecture-Synthesis)'s topical
relevance check writeup.

**JS gated pages return bot challenge stubs, not content.** Several fetches, a Cloudflare "Just a
moment..." page, a "Human Verification" page, a Prezi slide deck, came back as tiny stubs since
the fetcher doesn't execute JavaScript. This got fixed for most cases by the headless and headed
browser fetch fallback on 2026-07-14, which recovers Springer (headless was enough) and MDPI
(needed a headed browser). It's not a universal fix though: a genuine Cloudflare Turnstile
challenge, on ScienceDirect specifically, resists both headless and headed Chromium regardless of
patience or spoofing `navigator.webdriver`, confirmed to be automation or CDP fingerprint
detection, not a solvable timing issue, and deliberately not pursued further. It still correctly
falls through to the stub flag rather than silently failing.

**A citation being present in a report's Sources list doesn't mean it was fetched.** Across
several market research runs, more than half of named sources were routinely never actually
fetched, recalled from the model's training data instead, and when independently fact checked,
specific statistics tied to unfetched sources were measurably wrong, usually understated.

**Hard exclusion rules like "do not research sector X" repeatedly fail to hold**, confirmed across
at least 2 independent runs with different prompt wordings: an explicitly excluded sector got
researched and included in the final report anyway, once purely from memory, once with the model
actually delegating and fetching a real source for the excluded sector. Simply naming the
exclusion in the prompt wasn't enough, `delegate_tasks`'s existing dispatch time skip only stopped
new research on the topic, not the topic showing up in the final report anyway via a sibling
task's tangential findings. Fixed on 2026-07-14 via `check_excluded_topic`, see the
[Completed](Completed-II) list.

**Non URL "citations" evade the grounding check entirely.** A live report sourced several claims
to a bare description like "Expert opinion from a cold storage facility manager in Colombia," not
URL shaped, so the URL extractor never sees it, even though it's exactly as ungrounded as a
fabricated URL. The grounding check's whole model was "cross reference cited URLs against fetched
URLs," so a citation with no URL at all currently got a free pass. Fixed via the non URL citation
check, see the [Completed](Completed-II) list.

**Scaling down scope, from 12 sectors to 5, improved surface polish, not actual grounding rate.**
A 5 sector re run produced far more plausible looking, consistently formatted citations than a 12
sector run, but cross referencing against the real fetched URL log showed most of them were still
fabricated, only 5 URLs were ever fetched all run while the final report cited well over twice
that many distinct domains. Fewer sectors did not proportionally reduce the fabrication rate.

**A shared cumulative `web_search` quota pool can starve a specific task of the ability to
synthesize what it already fetched.** Found on 2026-07-14 in a live sales forecasting benchmark
run. The final report was well grounded on its technical content but silently dropped the
Colombia cultural context section entirely, despite the query explicitly requiring it and the
research genuinely happening, and this wasn't the same bug as an earlier FindingsWriter dedup fix,
that fix had worked correctly here, the empty summary entry reached FindingsWriter's material
intact, there was just nothing usable in it. The Colombian cultural events task got dispatched 4
separate times across the run's retries. The first dispatch genuinely fetched 2 real sources but
its finding entries have empty summaries, it fetched but never got to actually analyze or
synthesize before being cut off. The last dispatch has a real summary, but it's just an apology
that the maximum number of web search calls had been reached and no sources were successfully
fetched. Root cause: `web_search`'s quota is one shared, cumulative pool across every sub agent in
the run, and other tasks burned through the pool first, so by the time the Colombia task got
redispatched on later retries, the shared quota was already exhausted and it could never finish
analyzing the sources it originally fetched. This was partially fixed on 2026-07-18 by the quota
ring fence in the [Completed](Completed-II) list, which addresses the case of a dispatch that
already fetched something real no longer getting hard blocked mid synthesis. Two other angles
stayed open at the time: a per task reserved minimum quota allotment, and some kind of fairness or
round robin ordering across redispatched tasks instead of first come first served on a shared
pool.

**gpt-oss hallucinates entire tool names, not just filenames.** Found on 2026-07-12, distinct from
the fuzzy filename problem fixed that same session, since that was a real tool called with a
garbled argument, while this is the model inventing a function that was never in its schema at
all, two clearly invented function names fired as literal function call names in one live run, 3
occurrences total. Each one only cost a turn, since the existing error nudge path let the sub
agent recover without stalling, but three in a single run was a real pattern worth its own
investigation. Investigated further on 2026-07-14, no code fix needed, since re testing live found
zero hallucinated tool name errors on the exact same benchmark query out of 11 total tool errors
recorded, all legitimate. This didn't prove the underlying tendency was gone entirely, one run
against one prior run is weak evidence either way, but two things made further code investment
unjustified without stronger recurrence evidence: the tool schema the model sees is the real,
structural function calling schema, not prose, so occasional hallucination despite having the
correct schema in context is a generation sampling failure, not a missing information one, and a
generic tool result error nudge shipped the same day already pattern matches this exact error text
and gives a corrective nudge, so even if it recurs it costs at most one extra turn with real
guidance rather than a silently wasted one.

**gpt-oss endgame collapse reproduced again**, a fresh data point on 2026-07-12, now also observed
inside Builder on 2026-07-13. The same live run hit 9 completion check attempts, cascading quota
exhaustion across multiple re delegation rounds, before finally falling back to the quarantine
restore path, on a genuinely hard three way AND query that never had a real source satisfying all
three criteria. This confirmed the gap wasn't resolved and reproduces on a genuinely hard query,
not just a fluke. Re tested on 2026-07-13 against the same exact query after the Builder
architecture shipped: the collapse shape moved, it didn't disappear, the Build to Review to Fix
loop correctly fired 3 times on real unsupported problems, but on later attempts Builder itself
ran out of the shared `write_workspace_file` quota and fell back to narrating the report as chat
text instead of writing it, the identical failure shape the Planner used to exhibit, now happening
one level down. The quarantine restore fallback still worked exactly as designed both times.

**Line scoped claim grounding**, shipped 2026-07-12: `claim_grounding_problem` used to compare a
whole report's terms against each source, so generic shared terms masked per claim fabrication.
Now each line with a fetched citation gets checked against its own source, the same pattern
already proven for the regulation check, generalized.

**A structural eval scorer**, shipped 2026-07-12: a new `eval_type: structural` in
`eval/evaluate.py` scores rubric tier 1 deterministically from the real run state and workspace
files, cited URLs being a subset of fetched ones, findings.md being grounded, no salvage or
quarantine banner, no unresolved final problem, none of which any other scorer had read at all.

**Four concrete findings from a fresh live run of the standing sales forecasting benchmark**, on
2026-07-13, later the same day the Builder loop shipped. The user killed the run after it stalled,
and each finding traced to an exact file and line, not guessed. First, `_strip_trailing_punct`
didn't strip a trailing asterisk. Builder's own citation format puts two asterisks immediately
after the link's closing parenthesis with no space, and the existing unbalanced paren stripping
loop only fired when the string ended with a bare parenthesis, so a URL ending in `)**` was never
cleaned up. Confirmed live: two of this run's four completion check attempts were unsupported
verdicts citing a literal truncated string as "unverified," a genuinely fetched, correctly cited
source false flagged as hallucinated purely by this string handling gap, burning half the run's
retry budget on a checker bug, not a model failure. This got fixed on 2026-07-14 by adding the
asterisk to the initial strip character set, applied before the balanced paren check.

Second, sub agent "tool not found" and "argument parsing failed" errors had zero recovery path.
Confirmed via code trace that these come back from the agent framework's SDK as in band tool
result text, never as exceptions, so they never reached the dispatch loop's own error handling and
never triggered the existing malformed tool call nudge, which only covers transport level parsing
failures. Confirmed live: a corrective Builder retry hallucinated a call to `delegate_tasks`, a
tool never in Builder's real tool list, meaning the model invented the call, not a config leak; a
separate sub agent called a malformed search function; PeerReviewer tried reading a nonexistent
file. Each burned a turn with no corrective nudge of any kind, unlike the Planner's own
conversation. Fixed on 2026-07-14 with a new `tool_result_error_nudge`, a sibling of the existing
malformed tool call nudge, scoped to the exact SDK error strings pulled directly from the
framework's own source, not guessed. This was deliberately not extended to the Planner's own loop
despite the project's usual TUI/CLI parity rule, a reasoned scope decision: the Planner already has
independent recovery via its multi attempt completion check loop, unlike a sub agent's single
one shot dispatch with no outer safety net at all, so the asymmetry this fix closes is specific to
sub agents, not a gap in the Planner too.

Third, `web_search`/`probe_search_health` had no outer wall clock timeout. The search client is
built with no explicit timeout at either call site, relying on the underlying library's own
internal per engine default, which isn't a real ceiling since the library runs engines in a thread
pool and its context manager exit blocks until every thread finishes regardless of the nominal per
engine timeout. Confirmed live: the process ended up blocked with one established TCP connection
open for over 9 minutes to an unrelated resolving IP, not an intentional backend anywhere in this
codebase, almost certainly a redirect inside the library, with the local model unloaded and the GPU
idle. Fixed on 2026-07-14 with a real daemon thread and a join timeout, not a bare async wait,
since that distinction mattered in practice: a plain async wait does unblock the awaiting coroutine
on time, but its underlying executor thread isn't a daemon thread, so if the search call never
actually returns, confirmed against two real GitHub issues describing the same underlying HTTP
client blocking below anything asyncio can interrupt, the orphaned thread then blocks the whole
process from exiting cleanly at the end of a run. Verified directly with an artificially hung call:
the bare async version times out the caller fine but the process itself never exits, while the
daemon thread version times out the caller and lets the process exit cleanly.

Fourth, sub agent status widgets had no staleness indication. Unlike the animated timers on other
widgets, the per sub agent status widget showed "executing..." with no timer and no upper bound, so
if the underlying dispatch never resolved, exactly what the stall above causes, it stayed frozen on
"executing" forever with zero visual signal anything was wrong. This was the same bug class as an
already fixed elapsed counter issue elsewhere, but that fix had never gotten applied here. Fixed
2026-07-14 with a new widget class mirroring the same animated dots and live elapsed seconds
pattern, wired into the same manual stop cleanup path so a manually stopped run marks these
stopped too instead of leaving them frozen mid animation.

A fifth, related item also got fixed the same day: Builder's `write_workspace_file` quota was
shared with the Planner and every prior Builder dispatch, with no guaranteed headroom of its own.
On a long, many retry run, the shared pool could be exhausted by the time a later corrective
Builder dispatch needed it, degrading Builder to narrating the report as chat text instead of
writing it, the same "narrate instead of write" failure the Planner used to be prone to, now one
level down. The existing per retry topup meant this wasn't starved by default config, but a config
with a lower limit or topup would starve Builder specifically. Fixed with a new function that tops
up only the `write_workspace_file` quota, and only by the exact headroom that one cycle could need,
right before every Build to Review to Fix dispatch, chosen over a separate Builder reserved pool
since that would work against the deliberate one shared cumulative pool per role design rather than
just extend it.
