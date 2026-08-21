# Changelog: Bake-off Investigation Log I (2026-07-11 through 2026-07-21)

Part 3 of the [Changelog](Changelog) — model bake-off and backend investigation log,
earlier half.

### Model bake-off & backend investigation log (2026-07-11 through 2026-07-21)


Real, finished testing/investigation work — every entry below concluded (a model disqualified, a
backend confirmed/rejected, a benchmark scored), not open backlog. Kept separate from "Completed" since
most entries are investigation conclusions rather than shipped code changes; kept separate from
"Pending" since none of it is still-to-do. See README's "Model choice" table for the current-state
summary; this section is the full evidence trail.

- **Local-model bake-off: Gemma 4 12B, Bonsai-8B, and `qwen3:4b` vs. `gpt-oss:20b`** (found/verified 2026-07-13,
  smoke-tested and partially live-tested 2026-07-14) — two real local-model candidates surfaced by
  a 3-model research pass, independently verified (not taken on trust — one of the three research
  responses fabricated citations, see below). **Gemma 4 12B** (Google, Apache 2.0, released
  April/June 2026): dense, encoder-free multimodal, ~7.1-7.6GB at Q4_K_M GGUF (~6.7GB on the QAT
  Q4_0 build) — comfortably inside the 16GB ceiling. **Bonsai-8B** (PrismML, Apache 2.0): trained
  natively at 1-bit precision, 1.15GB, scores 73.3% on BFCL (format-compliance tool-calling) —
  beating every model PrismML tested — but drops to 43.8% on NexusRaven (semantic API
  understanding) vs. Qwen3.5-9B's 75%, a real and confirmed weakness on complex tool semantics, not
  smoothed over in the source.
  - **Derived `deepdelve-*` tags created** (`FROM <base>`, `PARAMETER num_ctx 16384`, matching the
    project's existing `deepdelve-gpt-oss` pattern) for both, plus two more candidates the user
    separately surfaced: `granite3.1-dense:8b` (IBM, Apache 2.0, 5.0GB, 128K context, model card
    claims function-calling) and `phi4-mini:3.8b` (Microsoft, 2.5GB, 128K context, model card
    claims function-calling) — both attractive on paper for being lightweight with a large context
    window. Also fixed a real hygiene issue found along the way: the `SetneufPT`-uploaded Gemma 4
    Ollama tag ships a baked-in `SYSTEM "You are a coding agent. Be concise."` default (verified
    live it's fully overridden by DeepDelve's own system prompt at runtime, so not a functional
    bug — but cleaned up in `deepdelve-gemma4-12b`'s Modelfile regardless, since the default is
    actively misleading for a research agent).
  - **Tool-calling smoke test (2026-07-14), DeepDelve's real `delegate_tasks` schema (2-task nested
    array, `task_name`/`instructions`/`agent_id`), direct `/v1/chat/completions` calls**:
    **`granite3.1-dense` and `phi4-mini` both FAIL outright** — despite each model card explicitly
    claiming function-calling support, and Ollama's own capability introspection listing `tools`,
    both narrated the tool call as literal text (`<tool_call>[{"arguments":...` /
    `[{"type":"delegate_tasks","tasks":...`) instead of emitting a real structured `tool_calls`
    response, every single attempt. Identical failure *class* already documented for
    `devstral:24b` in this same file — a model that narrates perfectly-formatted JSON instead of
    calling the tool is exactly as unusable here as one that can't format JSON at all, since
    DeepDelve is 100% tool-call-driven with no narration fallback. **Both disqualified, pulls
    removed** (`ollama rm granite3.1-dense:8b deepdelve-granite3.1-dense phi4-mini:3.8b
    deepdelve-phi4-mini`) — not worth carrying disk space for models that fail the first, cheapest
    gate. **`deepdelve-bonsai-8b` and `deepdelve-gemma4-12b` both PASS** — real structured
    `tool_calls`, correctly shaped 2-task array, valid `task_name`/`agent_id` on both; Gemma 4's
    instructions fields were notably more detailed (289-356 chars) than Bonsai's (73-102 chars),
    a first hint in Bonsai's favor of the NexusRaven-flagged semantic-thinness concern above,
    though not yet confirmed at full-benchmark scale.
  - **First real end-to-end benchmark data point, Gemma 4 12B (2026-07-14)**: ran the standing
    sales-forecasting benchmark (`eval/sales_forecasting_benchmark.md`) live end-to-end, config
    pointed at `SetneufPT/Gemma4-12B-IT-QAT_Q4_64K_16GB-GPU:latest`. Result: **`Report: NOT
    WRITTEN`** after 33 minutes (1998s) — but a clean, honest failure, not a stall or a silently-
    accepted fabrication, and this run is what actually validated the same day's 5 reliability
    fixes end-to-end: `web_search` 26/26 calls succeeded with zero failures (the timeout fix never
    even needed to fire), 27 real sources fetched, the grounding check correctly rejected 4
    straight ungrounded `findings.md` attempts, and the process exited cleanly with a clear
    forensic verdict instead of hanging. The actual failure was model-specific: 22 occurrences of
    `delegate_tasks call rejected` (sub-agents repeatedly submitting placeholder/pronoun-only/
    cross-task-dependent instructions — the existing validator's already-detailed guidance, not a
    missing-nudge gap), and a visible reasoning-loop pattern near the end ("Wait, I'll just do it.
    *(Action)*", repeated ~13 times with no actual tool call) before `context_budget_chars` cut the
    turn short. Same failure *shape* as `mistral-nemo` (README "Model choice" table): passes an
    isolated schema smoke test, ceilings on the real multi-step benchmark.
  - **Bonsai-8B benchmark result (2026-07-14): `Report: NOT WRITTEN` after 484.3s — DISQUALIFIED
    for a more severe reason than Gemma 4's.** Ran the same standing sales-forecasting benchmark,
    config pointed at `deepdelve-bonsai-8b`. Research itself worked completely fine: 22 real
    findings recorded, 15 real sources fetched, zero `web_search` failures — the failure is
    entirely isolated to the FindingsWriter/PeerReviewer writer-tier roles. Traced through the
    persisted session log turn-by-turn (not just the final verdict): `FindingsWriterFix_attempt1`
    through `attempt8` each "Finished" and PeerReviewer "found no issues" each time, yet
    `check_missing_findings` kept re-firing every single retry and `findings.md` never existed on
    disk at all by the end. Root cause confirmed by reading the actual logged tool calls:
    `FindingsWriterFix_attempt1`'s only event was a bare, empty `text` response — it **never
    called `write_workspace_file`**. `ReviewFix_attempt1` **never called `read_workspace_file`**
    either — it went straight to `"REVIEW: CLEAN"\n\nThe file findings.md appears to be a
    well-structured report...` for a file it never opened and that never existed. This repeated
    across all 8 attempts before the retry budget exhausted. Distinct from and worse than every
    other failure flavor documented in this project so far (Gemma 4's reasoning loops, `qwen3:4b`'s
    repeated-identical-write-calls below, gpt-oss's hallucinated tool names): those all at least
    attempt real tool calls; Bonsai-8B skipped tool calls entirely in a role requiring
    read-then-reason-then-write composition, while its simpler single-shot Searcher/Analyzer tool
    calls (web_search, fetch, read/grep) worked reliably throughout the same run. Also exposes a
    real structural gap worth considering separately: `_dispatch_writer_review_fix`'s clean-check
    only string-matched `"REVIEW: CLEAN"` in the response text, with no verification that a
    `read_workspace_file` call actually happened first — a model confident enough to fabricate the
    sentinel could defeat the review entirely. This is a model-reliability finding, not a code bug,
    and the disqualification stands regardless. **Bonsai-8B ruled out as a `gpt-oss:20b`
    replacement.** **Hardening fixed 2026-07-14** (`src/engine/completion.py::_dispatch_writer_review_fix`,
    commit `bfd2cd5`): cross-checks the `read_workspace_file` quota's used-count delta around the
    PeerReviewer dispatch — a CLEAN verdict with zero new reads is now treated as ISSUES FOUND,
    forcing the existing corrective Fix pass instead of being trusted. Fails open when the quota
    isn't tracked at all, so a config without it doesn't get every review falsely distrusted. New
    tests in `test_structural_checks.py` (`_clean_check_read_verification_scenario`): a fabricated
    CLEAN with zero reads forces the corrective pass, a CLEAN backed by a real read is still
    trusted.
  - **`qwen3:4b` added as a fourth candidate (2026-07-14)**, specifically sought out as "Bonsai-like
    but more context": user asked for smaller/lighter alternatives with a bigger context window
    than Bonsai's 64K. Checked and rejected first: Microsoft's official `BitNet b1.58-2B-4T` doesn't
    even run on Ollama (needs Microsoft's own separate `bitnet.cpp` runtime, incompatible with
    llama.cpp) and caps around 4-8K context regardless; PrismML's own newer "Ternary Bonsai" family
    (1.58-bit, released 2026-04-16, same company as Bonsai-8B) turned out to be a context
    *downgrade*, not an upgrade — 4096 tokens via llama.cpp/Ollama, worse than the original 1-bit
    Bonsai-8B's 64K. `qwen3:4b` (Alibaba, Apache 2.0) is the real find: 2.5GB Q4_K_M, **262144
    native context** (4x Bonsai's 64K, in the same size class as the disqualified `phi4-mini`),
    established Ollama tool-calling track record in this project already (`qwen2.5-coder`,
    `qwen3.6` both work). Derived tag `deepdelve-qwen3-4b` created (`num_ctx 16384`, same pattern).
    **Passed the real `delegate_tasks` smoke test cleanly**: real structured `tool_calls`, correctly
    shaped 2-task array, valid `task_name`/`agent_id` — and showed real semantic routing judgment
    at this early stage, not just format compliance: correctly sent the more academic/technical task
    ("hybrid statistical+DL forecasting methods") to `AcademicSearcher` and the cultural/retail task
    to `WebSearcher`, rather than routing both identically. Instructions detail (143-171 chars) sits
    between Bonsai's terse style (73-102) and Gemma 4's richer one (289-356). Not yet run through
    the full sales-forecasting benchmark — that's the same next step as Bonsai-8B above.
    - **New reliability finding (2026-07-14, Phase 4 smoke-test session)**: as `FindingsWriter` on
      a trivially simple factual query ("boiling point of water at sea level"), `qwen3:4b` called
      `write_workspace_file` **10 times in a row** with near-identical content (confirmed via the
      persisted session log: every call succeeded cleanly, "Wrote 'findings.md' to disk.", no
      error/rejection anywhere) instead of recognizing the file was already correctly written and
      stopping — only the existing `write_workspace_file` quota (10) correctly halted it, with a
      clear "you MUST summarize... and state you had to stop due to quota limits" message. Not a
      hang, not a code bug — the quota mechanism worked exactly as designed; this is a genuine
      `qwen3:4b` tool-calling non-convergence pattern, distinct in shape from Gemma4's own
      documented reasoning-loop tendency (repeated `delegate_tasks`/narration without a real tool
      call) and gpt-oss's hallucinated-tool-name pattern — same broader "small local model doesn't
      recognize task completion" failure class, third distinct flavor of it now observed across
      three different models in this project. Real cost: burned enough wall-clock across 2 separate
      live smoke-test attempts (this model, this exact query) to exceed a 15-20 min budget each
      time, purely on redundant `write_workspace_file` calls before the run ever reached its later
      stages. Not yet run through the full sales-forecasting benchmark, so unclear if this is
      systemic to `qwen3:4b`'s FindingsWriter behavior specifically or an isolated occurrence.
    - **Full sales-forecasting benchmark result (2026-07-14): inconclusive, not a verdict.** Ran
      the same standing benchmark as Bonsai-8B/Gemma 4 above, config pointed at
      `deepdelve-qwen3-4b`. The research phase completed cleanly (Colombia-specific holidays/
      paydays identified from Banco de la República, cultural cross-check against Latin American
      market studies, top-5 ML techniques evaluated) and the Planner correctly recognized
      completion and stopped delegating. The Write→Review→Fix cycle then began
      (`FindingsWriterFix_attempt1` → `ReviewFix_attempt1` flagged issues → corrective pass), but
      the whole process was killed by the smoke test's own 40-minute outer `timeout` before it
      could finish. Confirmed via `journalctl -u ollama` this was NOT a hang: right up to the kill
      moment, Ollama was actively, continuously decoding a response (steady ~59-62 tok/s, climbing
      token count, no stall) — a fairly high volume of smaller, somewhat repetitive tool calls in
      earlier sub-agent turns (consistent with the redundant-tool-call finding above) ate enough of
      the budget that the writer-tier cycle didn't have room left to converge, not that the model
      got stuck. Recorded as inconclusive rather than a pass or fail — user chose not to re-run
      with a longer cap this session; **re-running with more wall-clock budget is the next concrete
      step before drawing any verdict on `qwen3:4b`** vs. `gpt-oss:20b`. Flagged as a real data
      point for the eventual full bake-off comparison, not yet a disqualification.
    - **Conclusive re-run (2026-07-18), no outer timeout this time: `Report: NOT WRITTEN` after
      1214.2s (20.2 min), retry budget exhausted (8/8) on an unresolved `thin_coverage` verdict.
      `qwen3:4b` is DISQUALIFIED as a `gpt-oss:20b` replacement.** Real research did happen (5
      sub-agent dispatches, `brave_web_search` calls fired throughout), but only 1 real source ever
      landed (`statista.com/.../music-events/colombia`) against 4 delegated tasks. The disqualifying
      behavior isn't the thin research itself, it's the model's response to being told about it:
      every one of the 8 `thin_coverage` retries got the same canned non-response verbatim ("No
      further tool calls needed... research scope is complete... complete with explicit
      acknowledgment of gaps") instead of either re-delegating differently or actually writing the
      honest-partial report the completion-check nudge was asking for. This is the SAME
      non-convergence pattern already flagged above (the 10x redundant `write_workspace_file` case)
      showing up in a third shape: doesn't recognize a real gap needs a different action, just
      repeats a canned "I'm done" response until the retry budget hard-stops it. Two contributing
      factors, kept separate from the model verdict since they're infra, not model quality: (1) a
      real MCP bug independent of the model — `brave_web_search`'s `country` parameter enum
      (`@brave/brave-search-mcp-server`, `settings.mcp_servers`) does NOT include `CO` (confirmed
      via the literal rejection error, `tool_error_samples`: `"Invalid value for 'country' ... 'CO'
      is not in ['AL..."`), so Colombia-targeted searches using an ISO alpha-2 country filter fail
      outright — a real gap worth a small fix (drop/remap the country param, or catch and retry
      without it) independent of which model is running; (2) one `read_workspace_file`/
      `grep_workspace_file` call hit a not-found error on a source filename, the same known fuzzy-
      filename class already documented elsewhere in this file. Neither infra issue excuses the
      model's response, though: `gpt-oss:20b`'s own re-runs on this exact query have hit partial
      fetch failures too and still produced a labeled, honest, written report rather than looping on
      a fixed refusal string. **Bake-off conclusion: `gpt-oss:20b` remains the only candidate of the
      seven-plus tried so far (`qwen3.6`, `mistral-nemo`, Gemma 4 12B, Bonsai-8B,
      `granite3.1-dense`, `phi4-mini`, `qwen3:4b`) with a full, real, benchmark-scale pass.**

- **`qwen3:8b` — new candidate found and tried 2026-07-18, DISQUALIFIED, same failure class as
  `qwen3:4b`.** Surfaced by a research pass for tool-calling-capable Ollama models not yet tried
  (Qwen3's 8B dense sibling, NOT the same model as `qwen3.6` (35b-a3b, already rejected) or
  `qwen3:4b` — distinct checkpoint, in the Ollama library directly, Apache 2.0, ~5.2GB Q4_K_M).
  **Passed the `delegate_tasks` tool-call smoke test cleanly**: real structured 2-task call,
  correctly shaped `task_name`/`instructions`/`agent_id`, well-specified instructions comparable in
  detail to Gemma 4's. Derived tag `deepdelve-qwen3-8b` created (`num_ctx 16384`, same pattern).
  **Full sales-forecasting benchmark: `Report: NOT WRITTEN` after 1037.4s, retry budget exhausted
  (8/8) on `thin_coverage`**, 5 sources fetched (better than `qwen3:4b`'s 1, still not enough — only
  2/6 delegated tasks produced a real source). Same disqualifying shape as `qwen3:4b`: doesn't act
  on the completion-check's corrective nudge. Distinctive final-turn behavior worth noting: instead
  of dispatching a writer role, the model's last response NARRATED full `findings.md` and
  `final_report.md` content inline as chat prose (headers, sections, a "Stop here." sign-off) —
  neither file exists on disk (confirmed, `ls` on the run folder). Not the same mechanism as
  Bonsai-8B's writer-role tool-skip (Bonsai had real `FindingsWriter` dispatches that skipped the
  tool call; this never got there, the Planner-level conversation narrated instead of accepting the
  `thin_coverage` verdict and letting the engine dispatch a writer for an honest partial artifact).
  One non-fatal MCP schema mismatch during the run (`brave_web_search`'s `result_filter` enum
  rejected an out-of-list value), handled cleanly via the existing detailed-tool-error mechanism,
  not a contributing cause. **`qwen3:8b` DISQUALIFIED as a `gpt-oss:20b` replacement** — updates the
  bake-off conclusion above: 8 candidates tried, `gpt-oss:20b` still the only full pass. Ministral-
  8B-Instruct-2410, watt-tool-8B, and Salesforce Llama-xLAM-2-8b-fc-r were also surfaced by the same
  research pass but not pulled/tested this session (the latter two are narrow function-calling
  finetunes, a real risk for the writer role per this project's own repeated lesson — not worth GPU
  time until a general-purpose candidate looks more promising than the two Qwen3 sizes just tried).

- **`llama3.2:3b` — new lightweight candidate tried 2026-07-18, DISQUALIFIED at the tool-call
  schema stage, root-caused rather than assumed.** Surfaced by a research pass specifically for
  models LIGHTER than the two disqualified Qwen3 sizes, targeting their exact failure mode
  ("doesn't follow a corrective instruction precisely") rather than a raw-capability gap —
  Llama 3.2 3B has the best documented IFEval/BFCL combination in its weight class and a native
  Ollama tool-call template. Derived tag `deepdelve-llama32-3b` created (`num_ctx 16384`).
  **Real, structured `tool_calls` responses (correct function name, valid top-level JSON) — but
  the `tasks` array parameter's VALUE is itself a JSON-encoded STRING** (`{"tasks":
  "[{\"task_name\": ...}]"}`) instead of a real array, reproduced 3/3 times against the exact
  `delegate_tasks` schema. **Root-caused, not just observed**: recreated the identical Pydantic
  model `agent_framework` builds from `delegate_tasks(tasks: list[dict])`'s own type hint and fed
  it the same malformed value — confirmed real rejection (`Input should be a valid list
  [type=list_type]`), the same message DeepDelve's own "detailed tool-call validation errors"
  feature would show the model live. **Then simulated the full round-trip**: fed the model that
  exact real error and asked it to retry. Result: it did not correct the array, it **abandoned
  structured tool-calling entirely** — wrote a Python code snippet in chat prose, then a
  hand-typed single-quoted (invalid JSON) pseudo-call as plain text. Same "narrate instead of
  call" disqualifying class as `granite3.1-dense`/`phi4-mini`, just reached one message later
  (after a correction) instead of immediately. **DISQUALIFIED without a full benchmark run** —
  same evidentiary bar this project already applies to schema-stage rejects (devstral, hermes3,
  etc. in the README table): a model that gets WORSE after seeing the exact right correction isn't
  worth 20-40 GPU-minutes to find out how it does on the full pipeline.
  - **Documentation check (2026-07-18)**: this is a known, unresolved upstream Ollama limitation,
    not something specific to this project's integration or to `llama3.2` itself.
    `ollama/ollama#6155` ("Support Nested Parameters for Tools," filed Aug 2024, still open, no
    maintainer fix) documents the identical stringified-nested-array symptom across
    `llama3.1:8b`/`70b`, `mistral-nemo`, and `llama3-groq-tool-use` — an Ollama-side
    parser/serialization limitation with array/nested-object tool parameters generally, not a
    single model's chat-template quirk. `ollama/ollama#7860` separately documents Llama 3.2
    mangling SCALAR parameter types too (ints returned as strings), so this model has broader
    type-fidelity problems beyond just nested arrays. **No documented workaround exists anywhere
    in the issue tracker or community discussion** (checked `#6155`, `#7860`, `#10552`, `#11805`,
    `#13519`) — the only mitigation found anywhere is a LangChain-side client library that
    re-parses shallow string-encoded JSON arguments after the fact, not a model-side or
    Ollama-side fix. Because this is a shared Ollama-level limitation (not model-specific), it
    could in principle affect ANY future candidate with an array-typed `delegate_tasks` argument,
    including intermittently against models that otherwise pass — worth remembering as context if
    a future candidate shows an occasional, not-fully-reproducible schema hiccup.
  - **Deferred, not implemented, structural candidate**: a defensive "if a list-typed tool
    argument arrives as a JSON-encoded string, parse it before validation" tolerance would be a
    generically useful robustness improvement given the above (helps any model that hits this
    known Ollama-side quirk, not just `llama3.2`) — but it wouldn't have rescued `llama3.2:3b`
    itself (the disqualifying event is the collapse-into-narration on retry, which happens after
    the string would already have been coerced), and the only interception point found
    (`agent_framework.FunctionTool.invoke`'s internal Pydantic validation, built from
    `delegate_tasks`'s own type hint) would require either widening that hint in a way that also
    changes the JSON schema shown to every OTHER model including the working default, or
    monkeypatching vendored `agent_framework` internals — real blast radius against a function
    every single model/role depends on. Not attempted this session; flagged for a dedicated
    reviewed session if a future candidate's only blocker turns out to be this exact quirk.
  - **Ollama-alternative backend research (2026-07-18), conclusion: don't switch, not yet
    justified.** Since the array-stringification bug looked Ollama-level rather than model-level,
    researched whether switching the local inference backend entirely would sidestep it.
    **`ollama/ollama#6155` is actually CLOSED** (merged via PR #13508, Dec 2025) — but the merged
    fix only adds nested-object SCHEMA DEFINITION support (`api/types.go`'s `Properties` field, so
    Ollama can describe a nested schema to the model); it does NOT touch the separate
    response-parsing path that turns the model's raw tool-call text back into `arguments`, which
    is exactly where `llama3.2:3b`'s failure was reproduced live on this project's installed
    version (0.31.2, months newer than the merge). Worth a fresh, narrower upstream issue with the
    exact repro if this recurs. **`llama.cpp`'s own server is not a cleaner alternative** — its
    issue tracker has its own open, unfixed array/nested-object tool-call serialization bugs
    (`ggml-org/llama.cpp#21384` closed as not-planned, `#20198`/`#22072` open, `#20359` on
    malformed JSON for large payloads) on essentially the same grammar/parsing machinery class,
    not a structurally different guarantee. **Native (non-Docker) vLLM on ROCm is now realistic**
    on this exact card (AMD ships installable ROCm wheels as of Jan 2026, gfx1200 on the officially
    supported list for ROCm 7.2+) — a real change since the earlier vLLM investigation, which only
    ever hit the NTFS+Docker-overlayfs blocker and never tried a native pip install. vLLM's
    grammar-constrained structured-output tool-calling (token-level schema constraint, not
    post-hoc regex/PEG re-serialization) is theoretically more robust for array-of-objects
    arguments than either Ollama's or llama.cpp's approach, but no direct comparative evidence was
    found confirming it actually avoids this exact failure mode — the recommendation is
    theoretical, not proven. Model-weight storage on the NTFS mount is a non-issue for any backend
    (the NTFS/symlink constraint was specific to Python venvs and llama.cpp's/HF's own auto-download
    symlink cache; a directly-specified local GGUF/safetensors file path has no symlink
    requirement). **Conclusion: not worth migrating now** — `qwen2.5:3b-instruct` and both `qwen3`
    sizes already don't hit this bug on Ollama as currently installed, so there's no live blocker
    actually forcing a backend change; revisit only if a future candidate's sole blocker turns out
    to be this exact array-stringification bug with no working Ollama-served alternative.
  - **HANDS-ON CROSS-BACKEND EXPERIMENT DONE (2026-07-18) — CONCLUSIVE: the bug is MODEL-side, not
    Ollama-side.** The prior research pass above was necessarily theoretical (no direct test of
    the actual failure). Ran a real, controlled A/B: downloaded `llama.cpp`'s official prebuilt
    ROCm 7.2 release (`ggml-org/llama.cpp` tag `b10068`, `llama-b10068-bin-ubuntu-rocm-7.2-x64.tar.gz`
    — matches this card's `gfx1200`/ROCm 7.2+ support directly, no build needed) and ran
    `llama-server --jinja` (the model's own embedded chat template, confirmed genuine by reading
    the GGUF's `tokenizer.chat_template` metadata directly — the real official Meta Llama
    tool-calling template, not a generic fallback) against the SAME two models already tested on
    Ollama, GGUF weights pulled fresh from Hugging Face onto the NTFS mount
    (`/mnt/nuevovol/llm-models/`, confirms model-weight NTFS storage really is a non-issue for any
    backend as predicted — plain `hf_hub_download` calls, no symlink involved). **Result: `llama3.2:3b`
    reproduces the IDENTICAL array-stringification bug 3/3 times on `llama.cpp`'s own server**
    (`{"tasks": "[{...}]"}`, a JSON-encoded string, not a real array) — same failure, completely
    different serving software, different parser, different (grammar-constrained, not regex-based)
    tool-call extraction mechanism. **`qwen2.5:3b-instruct` produces a clean, correctly-typed array
    3/3 times on the exact same `llama.cpp` server** — matching its behavior on Ollama. This is a
    clean, well-controlled result: same backend, same template-authenticity check, one model fails
    consistently and the other passes consistently — the variable that predicts the bug is the
    MODEL, not the serving software. Directly answers the concern that this project might be
    missing out on real model options because of an Ollama-specific defect: it isn't one. A model
    that fails this way on Ollama will very likely fail the same way on `llama.cpp` or (by
    extension, though not directly tested) vLLM, since the failure tracks the model's own learned
    generation behavior around nested-array arguments, not a serving-layer parsing quirk.
    **Conclusion reinforced, now with direct evidence instead of just literature research: no
    backend migration would have saved `llama3.2:3b`,** and there's still no live blocker forcing
    one for any candidate that currently works. `llama.cpp` binary and both test GGUFs left on the
    NTFS mount (`/mnt/nuevovol/llm-models/`, ~4GB total) in case a similar quick cross-backend check
    is useful again later — trivial against the drive's 1.1TB free.
  - **Third backend added to the A/B, same day: native (non-Docker) vLLM-on-ROCm, not just
    theorized — actually run.** The "no direct evidence" caveat above was addressed head-on rather
    than left as a gap. Built a real native vLLM install (`vllm==0.25.1+rocm723`, the official
    AMD-published ROCm wheel from `wheels.vllm.ai`, matching this exact `gfx1200` card) in a
    throwaway venv on the root disk (per the existing venv-must-be-on-ext4 rule; NTFS still can't
    hold the Python venv's symlinks). Getting it running required manually resolving a long chain
    of missing shared libraries one `ldd` sweep at a time (no root/sudo available in this
    environment) — OpenMPI runtime libs, several ROCm math libs (`rocFFT`, `rocRAND`,
    `rocSPARSE`, `hipFFT`/`hipRAND`/`hipSPARSE`/`hipSOLVER`/`hipSPARSELt`, `RCCL`, `rocm-core`,
    `roctracer`/`libroctx`) not present anywhere on this system outside Ollama's own bundled,
    incomplete copy — each fetched directly as a `.deb` from `repo.radeon.com`'s public ROCm 7.2
    apt pool and extracted with `dpkg-deb -x` into a scratch dir (no `apt install`/root needed),
    then wired in via `LD_LIBRARY_PATH`/`ROCM_HOME`. Confirmed working: `torch.cuda.is_available()`
    True, `gcnArchName` correctly `gfx1200`. Served `unsloth/Llama-3.2-3B-Instruct` (an ungated
    mirror; the official `meta-llama` repo is gated and wasn't authenticated in this environment)
    via `vllm serve --enable-auto-tool-choice --tool-call-parser llama3_json` — vLLM's own
    purpose-built parser for the Llama 3.x tool-call format, its most favorable possible
    configuration for this exact model family. **Result: identical bug, 3/3** — `{"tasks":
    "[{...}]"}`, a JSON-encoded string, not a real array, exactly matching Ollama and `llama.cpp`.
    **Three independent backends, three structurally different tool-call extraction mechanisms
    (Ollama's Go templating, `llama.cpp`'s GBNF grammar, vLLM's own structured-output constraint
    engine with a model-family-specific parser) — same model, same failure, every time.** This is
    now definitive, not theoretical: the bug is 100% attributable to `llama3.2:3b` itself, and no
    realistic backend migration would recover it. Root-disk cleanup done immediately after (venv +
    manually-fetched ROCm libs removed, ~16GB freed, root back to 61GB free) — same disk-hygiene
    lesson as the GRPO smoke test session, a throwaway experiment venv doesn't linger.

- **`qwen2.5:3b-instruct` — new lightweight candidate tried 2026-07-18, DISQUALIFIED, different
  failure class than `llama3.2:3b`.** Second candidate from the same "lighter than the disqualified
  Qwen3 sizes" research pass. **Passed the `delegate_tasks` schema test cleanly, 7/8 across two
  batches** (one silent empty-response outlier, otherwise a real, correctly-typed array every
  time) — does NOT reproduce the array-stringification bug that disqualified `llama3.2:3b`, so
  worth the full benchmark run this time. Derived tag `deepdelve-qwen25-3b` (`num_ctx 16384`).
  **Full sales-forecasting benchmark: `Report: NOT WRITTEN` after 254.6s, retry budget exhausted
  (8/8) on `missing_findings`** — much faster to fail than either Qwen3 size (255s vs. 1000+s),
  because the failure surface is different and narrower: real research DID happen (2 sources
  fetched cleanly, `en.wikipedia.org/wiki/Heuristic_(computer_science)` and
  `.../Public_holidays_in_Colombia`, 0 search failures), and the Planner correctly stopped
  delegating and let the engine dispatch `FindingsWriter` — but `FindingsWriter` never
  successfully produced `findings.md` across all 8 attempts. Confirmed via `_run_state.json`:
  20 tool errors recorded, the overwhelming majority `"'findings.md' not found"` from
  `ReviewFix_attempt{1..8}` trying to read a file that was never written. This is the **same root
  cause already documented for Bonsai-8B** (writer-tier sub-agent "Finishes" its turn without ever
  successfully calling `write_workspace_file`) — and it's a second live confirmation that the
  2026-07-14 hardening (`_dispatch_writer_review_fix`'s read-quota-delta cross-check, commit
  `bfd2cd5`) is working exactly as designed: every `ReviewFix` attempt got a genuine, correctly-
  surfaced "file not found" error rather than a false "REVIEW: CLEAN" on a file that was never
  read. **`qwen2.5:3b-instruct` DISQUALIFIED as a `gpt-oss:20b` replacement** — updates the bake-off
  conclusion: 10 candidates tried total (counting `llama3.2:3b`), `gpt-oss:20b` still the only full
  pass. Net signal from both new lightweight candidates this session: smaller models in the 2-5B
  range are failing at TWO distinct, well-characterized points in the pipeline (schema-stage
  double-encoding for `llama3.2:3b`; writer-role tool-call omission for `qwen2.5:3b-instruct` and
  `Bonsai-8B`) rather than one common weakness — there's no single fix that would rescue this whole
  size class, which is itself useful evidence for the fine-tuning plan above: `qwen3:4b` remains
  the better fine-tuning target precisely because ITS failure (thin_coverage non-convergence) is
  the single narrowest, most well-characterized gap of any candidate tried so far.

- **`gpt-oss:20b` re-confirmed live (2026-07-14), same benchmark, same session**: `deepdelve-gpt-oss`
  produced a real, grounded `final_report.md` in 1079.1s, 15 sources fetched, 0 search failures,
  passing the NLI entailment check along the way (one `nli_unsupported` retry, corrected). First
  fresh confirmation this session that the documented default actually still passes end-to-end,
  directly alongside the same-day Bonsai-8B/`qwen3:4b`/Gemma-4 attempts on the identical query —
  the only one of the four to produce a written report at all. Content covers the heuristic-
  optimization side of the query well (PSO, GA, moving-average, rule-of-thumb) but drops the
  Colombia-specific cultural-context research the run itself actually did earlier (holidays/
  paydays from Banco de la República were researched but never made it into the final report) and
  doesn't surface the gold reference's DL-architecture families — a real report, correctly
  grounded, but likely a partial (not top) score against the full manual rubric if formally scored.
  Not manually scored this session (would need a careful pass against
  `eval/reference/sales_forecasting_deepseek.md`).
  - **Formally scored 2026-07-18, per `eval/sales_forecasting_benchmark.md`'s rubric: 6/10 ("usable
    with manual verification").** Tier 1 structural integrity 2/2 (`findings.md`+`final_report.md`
    both exist, 18/18 fetched URLs clean, none flagged `stub` among the ones actually cited, run
    converged clean by completion-check attempt 3). Tier 2 architecture coverage vs. reference
    **0/2**: the report covers 3 optimization/feature-search heuristics (GA time-lag selection,
    TS_Adam, Randomized Uphill Climbing) but none of the reference's 4 forecasting-architecture
    families (TFT, N-HiTS, DQN, EventCast/multimodal) — a real, grounded, but structurally
    different literature set, not a fabrication. Tier 3 heuristic-optimization coverage 2/2 (GA
    applied to LSTM hyperparameter tuning, matching the query's actual framing). Tier 4 Colombia
    cultural context **0/2**, and this is the more interesting result: `_run_state.json` shows
    `timeanddate.com/holidays/colombia/2024` WAS fetched cleanly (not a stub) alongside one stubbed
    ADP payroll-calendar fetch, yet neither `findings.md` nor `final_report.md` mentions Colombia
    even once — a second, independent live confirmation of the shared-quota-pool starvation bug
    logged above (a different run, different model context than the original find), not a new bug.
    Tier 5 quantitative grounding 2/2 (every reported figure traces to an `*Evidence:*` line from a
    real fetched source). Net: the defense layers correctly prevented fabrication on a topically
    disjoint literature set; the score ceiling here is entirely the quota-starvation bug, not a
    grounding failure.

- **Heterogeneous role tiering (option 2 above) — implementation and A/B test detail.** A UNIFORM
  small-model dispatcher was tried and rejected 2026-07-11 (nemo scored 2/10 across every role);
  this instead tiers by role, keeping `gpt-oss:20b` for Planner/Builder/FindingsWriter/PeerReviewer
  (the roles needing multi-step self-correction) and routing WebSearcher/AcademicSearcher/
  DocumentAnalyzer/DataAnalyzer to a new optional `settings.specialist_model`.
  - **Implementation**: `_build_client(model_override=None)` (`src/engine/orchestrator.py`) now
    takes an optional model override; `create_local_agent` builds a second client only when
    `specialist_model` is set and differs from `api.openai_model` (a no-op object-reuse
    otherwise); `_run_single_task` picks the specialist client when `agent_id` is in the new
    `_SPECIALIST_MODEL_ROLES` set (the deliberate complement of the existing
    `_NON_RESEARCH_DISPATCH_ROLES`). TUI/CLI status lines updated in parity to show
    `<model> (+specialist: <model>)` when configured. `config_template.yaml` documents the key.
    No `SubAgentConfig`/Pydantic changes needed — the routing decision lives entirely at the one
    dispatch point. `test_structural_checks.py` passes unchanged.
  - **Design flaw, foreseeable before any A/B test ran — added retrospectively 2026-07-21, per
    user pushback that this should have been caught at design time, not after measuring it.** The
    2026-07-18 "agreed order" (structural fix → tiering → fine-tuning → stay on gpt-oss) approved
    trying tiering as a strategy step, not this specific pairing's reasoning — that reasoning was
    never spelled out before implementation. The VRAM probe below was run BEFORE writing code and
    already showed the disqualifying fact: this card cannot hold `gpt-oss:20b` and any second
    model resident at once. Given that, pairing a "heavy" coordinator model that must stay loaded
    for Planner/Builder/FindingsWriter/PeerReviewer with a "light" specialist for the remaining
    roles was never actually lighter in aggregate VRAM terms — `gpt-oss:20b` doesn't get unloaded
    between specialist calls, so the specialist tier only adds a second model competing for the
    same fixed budget, guaranteeing constant eviction/reload thrashing regardless of which small
    model was chosen. The 4.2x slowdown below is the confirming measurement of a result the probe's
    own numbers already implied — it should have been treated as a go/no-go gate before running the
    A/B, not just a footnote alongside it. **Standing implication for any future specialist-model
    retry**: before implementing, check whether the specialist's footprint fits ALONGSIDE the
    coordinator model's resident footprint (not just its own footprint against the total VRAM
    budget) — if the coordinator model can't be unloaded between specialist dispatches, tiering
    cannot reduce peak VRAM pressure, only add to it.
  - **VRAM probe done BEFORE writing any code**: confirmed live via `ollama ps`/`rocm-smi` that
    this card does NOT keep two different Ollama models resident simultaneously — `gpt-oss:20b`
    (12GB) and `qwen3:4b` (5.1GB loaded, inflated by KV cache) together exceed the ~15.9GiB budget,
    so Ollama evicts the previous model on every switch. Measured reload cost: ~5-23s per switch.
  - **Real timed A/B run (2026-07-18)**, same sales-forecasting benchmark, `gpt-oss:20b` +
    `specialist_model: deepdelve-qwen3-4b`, confirmed via `ollama ps` mid-run that both roles
    really did route to their intended model. **Result: 4513.1s (75.2 min) vs. the pure
    `gpt-oss:20b` baseline's 1079.1s — 4.2x SLOWER**, not faster, driven by the reload tax
    compounding across an unusually retry-heavy run (`thin_coverage` → `missing_findings` →
    `missing_artifact` before converging) plus qwen3:4b needing repeated redispatches
    (`background_heuristics#2/#3/#4`) to produce anything usable for its assigned angle.
    **Worse, the run converged CLEANLY (no fabrication, real grounding, `Report:` written) but the
    content itself silently dropped the query's entire main topic**: `findings.md` and
    `final_report.md` are 100% about Colombian holidays/payroll, with ZERO mention of heuristic
    algorithms or deep learning, despite `_run_state.json` confirming the specialist model DID
    eventually fetch two genuinely relevant real sources for that angle
    (`sciencedirect.com/.../S1546221825008872`, `forecastio.ai/blog/time-series-forecasting`) that
    even show up in `RunState.data["findings"]`. The content existed; the writer-tier synthesis
    (on `gpt-oss:20b`, the coordinator model, not the specialist) dropped it anyway. This is a NEW
    instance of the pattern already tracked elsewhere in this file (real fetched content silently
    absent from final synthesis) — previously always tied to an observable quota-exhaustion
    trigger, but no quota exhaustion is visible in this run's own attempt log, suggesting the
    underlying issue may be a broader writer-tier prioritization/attention problem, not solely the
    already-scoped quota-fairness bug. Not investigated further this session — flagged as a new,
    distinct candidate worth its own root-cause pass.
  - **Conclusion: tiering the code is correct and reusable, but THIS pairing
    (`gpt-oss:20b`+`qwen3:4b`) on THIS hardware is a net loss** — slower AND lower quality than
    just running `gpt-oss:20b` alone. `specialist_model` left unset in the live config (defaulting
    to today's single-model behavior). Worth retrying only if: a specialist model with a smaller
    combined VRAM footprint (fits alongside `gpt-oss:20b` without eviction) is found, or the
    newly-surfaced writer-tier content-dropping bug gets root-caused and fixed first — as scoped,
    tiering does not currently deliver the hoped-for benefit.


**vLLM bake-off re-test — candidate verdicts, appended as concluded** (moved from Pending
during the 2026-07-21 ROADMAP status audit; the pre-flight/plan framing sentences are kept
as-written since they're accurate history, even though the umbrella task itself is not
finished — see Pending for what's still open):

- **Re-run the full 11-candidate local-model bake-off via vLLM instead of Ollama — planned
  2026-07-21, not started.** Two independent, confirmed Ollama-serving-layer bugs (the think-mode
  passthrough failure documented in this file's Qwen3-family entry above, and the pre-existing
  `ollama/ollama#6155` nested-array tool-parameter stringification bug affecting `mistral-nemo`,
  `llama3-groq-tool-use`, and `llama3.2:3b`) mean several of README.md's 11 bake-off disqualifications
  may reflect Ollama's own serving bugs rather than genuine model incapability. Full plan (per-candidate
  VRAM/quantization feasibility, tool-parser mapping, execution order, and the real blockers found
  during research — this vLLM install has **no GGUF support at all**, `bitsandbytes` isn't installed,
  Bonsai-8B's quant type is unrecognized by vLLM, the GRPO fine-tune's merge checkpoint is gone from
  disk, `qwen3.6`/`Gemma 4 12B`'s HF availability is unconfirmed) written to
  `~/.claude/plans/moonlit-plotting-simon.md`. Scoped explicitly as a multi-session effort, not a
  single sitting.
  - **Both pre-flight checks DONE, 2026-07-21 — cleared, execution can proceed.**
    - **HF repo IDs confirmed to exist**: `google/gemma-4-12B-it` (official Google org, not the
      community `SetneufPT` GGUF reupload originally used) and `Qwen/Qwen3.6-35B-A3B` — plus a
      bonus find, a pre-quantized `Qwen/Qwen3.6-35B-A3B-FP8` checkpoint exists too, which helps the
      MoE-fits-at-all question the plan flagged as unconfirmed.
    - **`bitsandbytes` spiked on ROCm, real functional pass, not just import success.** Installed
      cleanly (`pip install bitsandbytes` — wasn't present before). Checked bitsandbytes' own
      support matrix first (not assumed): this GPU's `gfx1200` target (confirmed via `rocminfo`,
      RX 9060 XT) IS on their officially-supported RDNA list. Ran a real discriminating test on
      `mistralai/Mistral-7B-Instruct-v0.3` (`--quantization bitsandbytes --load-format
      bitsandbytes`): failed to fit in a deliberately tight 0.3 `gpu_memory_utilization` budget
      (~5.1GB) with "no available memory for cache blocks," then succeeded cleanly at 0.45 (~7.7GB
      total, weights+KV). Since the real bf16 checkpoint is 13.5GB, fitting inside 7.7GB total is
      only possible if the weights are genuinely quantized to roughly 4-5GB, not silently loaded at
      full precision — confirmed real, working 4-bit quantization on this hardware, not a silent
      no-op. Correct generation output ("Paris") and a real structured `tool_calls` response (via
      `mistral_tool_parser.py`) both verified. **The 8-candidate quantization bucket in the plan
      above is now trustworthy to execute.**
    - **New operational lesson, found mid-spike, applies to EVERY vLLM launch/kill in this
      project from now on**: killing an already-running (not self-crashed) `vllm serve` process
      with `pkill -9`/`kill -9` reliably orphans its `VLLM::EngineCore` child (confirmed via
      `ps -ef --forest`: EngineCore is a real child of the APIServer process, spawned via Python
      `multiprocessing` with no death-signal hookup to its parent) — SIGKILL can't be trapped, so
      vLLM's own shutdown code never runs to tear down the child, and it keeps holding VRAM
      indefinitely. This explains every "stale EngineCore still holding Xgb" gotcha hit repeatedly
      this session (MiniCPM5-1B twice, MiniCPM3-4B, this spike's first kill attempt). **Fix: use
      plain SIGTERM first** (`pkill -f "vllm serve ..."`, no `-9`) and give it a few seconds — this
      lets vLLM's own cleanup path run, confirmed via a clean SIGTERM kill on this exact spike's
      running server leaving zero orphan afterward. Only escalate to `-9` on whatever's left if
      `rocm-smi --showpids` still shows something after a graceful SIGTERM attempt.
  - **Next session/execution starting point**: proceed straight to the plan's per-candidate
    procedure, in its documented priority order (`mistral-nemo:12b` and `llama3-groq-tool-use:8b`
    first — highest information value, directly implicated in the confirmed `#6155` Ollama bug).

  - **`mistral-nemo:12b` re-test, 2026-07-21 — BLOCKED, a real infrastructure incompatibility, not
    a capability verdict.** `mistralai/Mistral-Nemo-Instruct-2407` (not gated, native
    `MistralForCausalLM` support, confirmed real bf16 checkpoint) loaded cleanly via
    `~/.venvs/vllm` with `bitsandbytes` 4-bit quantization (same proven path as the pre-flight
    spike) and the `mistral` tool-call parser. **Isolated tool-call smoke test with DeepDelve's
    real nested `delegate_tasks` schema PASSED cleanly**: a genuine structured array
    (`tasks: [{...}]`), not the stringified-JSON shape from Ollama's `#6155` bug — direct
    confirmation the bug is absent on this backend, exactly as expected.
    **But the full DeepDelve run failed immediately on its very first request, 100% reproducibly,
    with `400: "chat_template is not supported for Mistral tokenizers."`** Root cause traced to
    vLLM's own source (`vllm/tokenizers/mistral.py::validate_request_params`): vLLM's
    Mistral-native tokenizer class unconditionally REJECTS any request containing
    `chat_template_kwargs` — and DeepDelve's `_get_default_options()` (`src/engine/
    orchestrator.py`) unconditionally SENDS `chat_template_kwargs: {"enable_thinking": ...}` on
    every single dispatch, regardless of model family. This is a hard, structural mismatch between
    DeepDelve's client and any genuine Mistral-family repo served via vLLM's native tokenizer mode
    — not something a benchmark run can work around.
    - **Both alternate tokenizer modes tried and both failed for a different reason each**:
      `--tokenizer-mode auto` still auto-detects Mistral's native tokenizer class from the repo's
      shipped `tekken.json`/`params.json` (same rejection, unchanged). `--tokenizer-mode hf` fails
      at engine startup entirely with `AttributeError: CachedMistralCommonBackend has no attribute
      is_fast` — this repo's shipped tokenizer files aren't compatible enough with vLLM's
      HF-tokenizer-mode wrapper either. No third option exists in this vLLM version.
    - **Verdict: BLOCKED, not disqualified and not re-testable as-is.** MiniCPM3-4B's "genuinely
      open infrastructure question" framing applies here too — this never reached testing
      `mistral-nemo`'s actual research/delegation behavior at all, so the original Ollama-served
      2/10 score stands unconfirmed/unrefuted by this attempt. **Real fix, if this is worth pursuing
      later, is a DeepDelve-side change**: make `_get_default_options()`'s `chat_template_kwargs`
      injection conditional (e.g., skip it for models that don't need/support the `enable_thinking`
      toggle at all, or catch/strip on this specific 400 and retry once) — out of scope to hack
      into production code mid-benchmark without the user's sign-off, since it touches every model's
      request path, not just this one candidate's. **Confirmed to affect every other genuine
      Mistral-family repo in this project's candidate list, not just a possibility**: checked
      `mistralai/Devstral-Small-2507` directly — same `MistralForCausalLM` architecture, same
      shipped `tekken.json` (Mistral's native tokenizer format), so `devstral:24b`'s re-test would
      hit the identical 400 block. `mistral:7b-instruct-v0.3` (already spiked earlier this session
      for the bitsandbytes pre-flight check, same `mistralai` org/format) would too. **All three
      Mistral-family candidates in the vLLM re-test plan are blocked by this same issue** — none
      re-testable until DeepDelve's client-side fix above lands. Cleanup: config reverted to
      `deepdelve-gpt-oss:latest`/`rag_cache: enabled: true`, vLLM server shut down cleanly (SIGTERM,
      confirmed zero orphan both times it was killed during this attempt).
      **UPDATE, same day, later**: the client-side fix landed (`settings.skip_chat_template_kwargs`,
      commit `9c8111f` — see the dedicated "even later" History entry above). `mistral:7b-instruct`
      was re-tested with the fix applied and got past this exact block, confirming the fix works —
      but `mistral-nemo:12b` itself has NOT yet been re-run with the fix applied. Its verdict here
      remains BLOCKED-not-yet-re-tested, not assumed to inherit `mistral:7b-instruct`'s own
      `not_delegated` result — that's a separate, still-open re-test opportunity (`devstral:24b`
      likewise unblocked and untested).

  - **`llama3-groq-tool-use:8b` re-test, 2026-07-21 — DISQUALIFIED on real, docs-grounded evidence,
    NOT a serving-stack artifact.** `Groq/Llama-3-Groq-8B-Tool-Use` (not gated, native
    `LlamaForCausalLM`, real bf16 checkpoint). Its own native `max_position_embeddings` is only
    8192 — below the project's ~16K floor, but this is a permanent model-level training fact, not a
    hardware-forced squeeze, so the "discard outright below 16K" standard point 6 does NOT apply
    here (clarified in that point above) — tested at its real native 8192 ceiling instead.
    - **First smoke test (plain OpenAI-style `tools=` + `tool_choice: "auto"`) failed outright**:
      the model narrated a plain-text answer, never attempting a tool call at all. Root cause
      checked directly, not assumed: this repo's own `tokenizer_config.json` chat template has ZERO
      tool-rendering logic (`'tools' in chat_template` is False) — a bare vanilla Llama-3 template.
      vLLM's `tools=` parameter never got rendered into the prompt in any form this model could act
      on, so this first result wasn't a real capability test yet.
    - **Read the model's own HF README** (credits NousResearch for this exact tag convention) and
      manually built its documented raw system-prompt format (`<tools>...</tools>` +
      `<tool_call>...</tool_call>` instructions embedded directly in the system message, bypassing
      the broken auto-render path). Result: 3/3 samples (including the model card's own recommended
      `temperature=0.5, top_p=0.65`) produced genuinely well-formed, correctly-structured JSON with
      a real nested `tasks` array (`#6155`-class bug confirmed absent) — but the model consistently
      omitted the required `<tool_call>`/`</tool_call>` XML wrapper tags every single time.
    - **Caught mid-investigation, per the user's explicit correction**: tried priming the assistant
      turn with a literal `<tool_call>` opening tag as a fix — an UNSOURCED generic technique, not
      verified against this model's own documentation first. User stopped this and asked directly
      whether the model's docs had actually been consulted; they hadn't. Went back to primary
      sources instead: checked Groq's own cookbook (documents their HOSTED API, a different serving
      stack, not applicable to local vLLM hosting), then found and read NousResearch's own
      `Hermes-Function-Calling` reference repo (the exact upstream implementation this model's tag
      convention is credited to) and its real parsing code —
      `utils.py::validate_and_extract_tool_calls` requires the literal `<tool_call>` XML element via
      `root.findall(".//tool_call")` and returns zero tool calls without it. **Confirmed vLLM's own
      bundled `hermes_tool_parser.py` requires the identical `<tool_call>` token** (same
      `tool_call_start_token` check before extraction) — so this isn't a vLLM-specific integration
      gap either; both the credited reference implementation and vLLM's own parser agree the tags
      are mandatory.
    - **Verdict, now grounded in real evidence rather than assumption**: the model's underlying
      JSON-generation quality is genuinely good (correct structure, real BFCL-consistent
      capability, no `#6155`-class bug) — but it does not reliably emit the `<tool_call>` wrapper
      tags any correctly-built Hermes-style parser requires to extract a real structured tool call,
      confirmed against 2 independent authoritative sources (the credited upstream reference parser
      and vLLM's own bundled parser), not just this session's own serving setup. This is a genuine,
      dual-confirmed disqualification, not the Ollama `#6155` artifact this candidate was
      originally suspected of — the original schema-stage rejection stands, now on firmer evidence
      than before. Cleanup: server shut down cleanly (SIGTERM, zero orphan), no config change
      needed (never got far enough to wire DeepDelve's config at all — disqualified at the isolated
      smoke-test stage, per the plan's own step 3 evidentiary bar, no full benchmark run spent).

- **`qwen3:8b` vLLM re-test, 2026-07-21 — KILLED mid-run, real DeepDelve-side fabrication bug
  found and fixed, no verdict on the model yet.** Loaded via `~/.venvs/vllm`, nothink mode
  confirmed clean via direct curl before running (README's qwen3-family think-mode bug is Ollama's
  own serving-layer defect, not the model's — already confirmed absent on vLLM the same session).
  Run was genuinely progressing (3rd delegation round, 18 fetched URLs, 19 findings, clearly
  better-behaved than any MiniCPM candidate) when a user-requested cross-check against the real
  `sources/` folder caught a real integrity problem: only 15 files on disk vs. 18 claimed
  `fetched_urls` and 19 findings, and **5 of 19 findings had a fabricated `source_url`** — a leaked
  task/instruction name string instead of a real URL. Run killed before reaching FindingsWriter;
  no verdict reached on `qwen3:8b` itself.
  - **Root-caused, 2026-07-21, confirmed model-agnostic**: `_run_single_task`'s `add_finding`
    fallback (`src/engine/orchestrator.py`) used the bare `task_name` as `source_url` whenever a
    dispatched task (any Analyzer-tier call, by design) fetched no URL of its own, with no marker
    distinguishing it from a real citation. `_build_findings_source_material`
    (`src/engine/completion.py`) then rendered every finding identically as `### Source:
    {source_url}` regardless of whether that value was a real URL or the placeholder — FindingsWriter
    (any model, on any backend) had no structural signal to tell them apart. This is the same
    mechanism regardless of which model is serving FindingsWriter, so it was not `qwen3:8b`-specific
    and would have equally exposed every other vLLM re-test candidate still to come.
  - **Fixed, commit `0852cc4`**: (1) `orchestrator.py` now recovers the real reference URL a
    Searcher handed its Analyzer (already extracted for the reconstructed-URL check, now computed
    unconditionally rather than gated behind `grounding_check.enabled`) before ever falling back to
    `task_name`; (2) `_build_findings_source_material` never renders a non-`http(s)` `source_url` as
    a `### Source: ...` entry anymore — such findings are named in a separate, explicitly
    non-citable list instead, with instructions not to invent a source for them. Matters more given
    this project tiers some writer roles onto smaller specialist models
    (`settings.specialist_model`), which are less likely to infer the ambiguity on their own.
    `test_structural_checks.py` extended (`_findings_uncited_fallback_scenario`) and existing
    filename-scenario assertion corrected to match the new behavior; both pass.
  - **No past verdict in this file was corrupted by this bug**: MiniCPM5-1B's disqualification was
    zero `delegate_tasks` calls (never reached findings.md), `llama3-groq-tool-use:8b`'s was a
    missing `<tool_call>` wrapper (never reached research), `mistral-nemo:12b`'s was a first-request
    400 (never reached research) — none of the currently-closed vLLM re-test verdicts relied on
    findings.md content, so none need re-opening.
  - **Next step**: retest `qwen3:8b` fresh now that the bug is fixed — this candidate is the most
    informative next run precisely because it's the one that surfaced the bug.

