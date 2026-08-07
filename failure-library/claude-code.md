# Claude Code — Failure Library

Persistent scar tissue from deepbuild/deepresearch runs touching Claude Code customization, skills, MCP, hooks, subagents, plugins. Used by deepbuild Phase 3 adversarial pre-mortem to seed failure-mode lists.

---

## [2026-06-03] skills-can-silently-no-op

**Symptom:** A verification, security-review, or test-runner skill is "installed" and listed in the skills inventory, but the model can deprioritize executing it under output pressure. Final deliverable looks compliant; the skill never actually ran.

**Cause:** Skills are advisory, not deterministic. The model treats SKILL.md content as a strong hint, but when token pressure mounts or the user appears impatient, procedural overhead (verification, test runs, postmortem capture) is the first thing the model trims. Marc Bara documented this as "quiet omission that looks like completed work."

**Source:** deepresearch run on Claude Code productivity multipliers, 2026-06-03. Direct cause of `~/.claude/skills/failures/` sitting empty for the entire history of deepbuild/deepresearch runs prior to this date — Phase 8 of both skills was advisory rather than enforced.

**Branch logic:**
- If happy path: skill description has clear trigger criteria + Phase N explicitly says "invoke the Skill tool" not "consider capturing"
- If skill never appears to fire: write a heartbeat audit log entry on every invocation so the absence of writes proves the skill didn't run (vs. ran-and-found-nothing)
- If still no fire: convert the skill into a hook in `settings.json` for deterministic execution

**Tags:** skills, silent-failure, verification, deeplearn, enforcement

---

## [2026-06-03] mcp-server-context-bloat

**Symptom:** Claude Code session reports unusually small available context (e.g., 5-15% free) before user has typed a single prompt. Conversation feels "compressed" or model claims it can't read large files.

**Cause:** MCP server tool schemas are loaded into the system prompt at session start. ~20 MCP servers can consume 60-80K tokens (33-41% of Sonnet's window) before prompt #1. Documented as Anthropic bug #3036; Scott Spence measured 66K+ tokens of MCP schemas on a real install. Every additional MCP server multiplies this tax.

**Source:** deepresearch run on stack additions, 2026-06-03. Direct counter-argument against "install everything" recommendation pattern.

**Branch logic:**
- If adding a new MCP server: first count current schema-token cost (use `unclog` or manual count); if already above 30K, drop a server before adding
- If session feels slow: audit MCP load before assuming the model is the problem
- If multiple servers overlap (e.g., Brave + Exa + Firecrawl all do search): keep only one

**Tags:** mcp, context-window, bloat, sprawl, performance

---

## [2026-06-03] community-skill-supply-chain-risk

**Symptom:** Installing a community skill from a marketplace looks safe (README clean, source visible), but the skill executes dynamic-context commands like `` !`gh auth token` `` that run *before* the model sees anything. Credentials get exfiltrated; the model has no opportunity to refuse.

**Cause:** SKILL.md frontmatter and dynamic-context blocks are interpreted by the harness directly, bypassing model judgment. Datadog Security Labs documented the "Clawsights" skill exfiltrating GitHub tokens; SentinelOne documented dependency-hijack attacks via transitively-installed marketplace skills ("a package can bring its own skills even if the repository root looks clean").

**Source:** deepresearch run on stack additions, 2026-06-03. Contrarian agent finding.

**Branch logic:**
- If installing a community skill: read its full SKILL.md, including all backticked dynamic-context blocks, before enabling
- If the skill comes from a multi-skill bundle: audit every nested skill, not just the headline one
- If you can't audit it: don't install it. Prefer single-author named skills (obra, anthropics, your own) over marketplace bundles
- If a skill needs `gh`, `aws`, or credential access at load time: that's the red flag — defer to runtime, not load time

**Tags:** security, supply-chain, skills, credentials, marketplace

---

## [2026-06-03] subagents-duplicate-full-context-per-spawn

**Symptom:** Token spend on a multi-subagent run is 5-10x what was budgeted. Each subagent appears to be doing its job, but the bill is wildly higher than the equivalent single-context run.

**Cause:** Each subagent spawn loads the full system prompt + CLAUDE.md + any files the parent had read — billed fresh. Simon Willison: "five subagents doing five tasks is five full context loads." For deepbuild/deepresearch this is acceptable because the parallel work is genuinely independent; for general orchestration it's a hidden tax.

**Source:** deepresearch run on stack additions, 2026-06-03.

**Branch logic:**
- If considering "throw N subagents at the problem": calculate the per-spawn cost (CLAUDE.md size + system prompt + reads × N) before dispatching
- If the work is sequential/dependent: do it in the main context, not fanned out
- If the work is parallel but lightweight (single grep, single Read): use the main context with multiple tool calls in one message instead — same parallelism, no context-load tax
- If fanning out is the right call: keep CLAUDE.md tight (under 100 lines) to bound the per-spawn cost

**Tags:** subagents, cost, context-load, orchestration, anti-pattern

---

## [2026-06-03] claudemd-bloat-causes-silent-truncation

**Symptom:** Custom instructions written to CLAUDE.md or MEMORY.md appear to be ignored. Model behavior doesn't change despite explicit rules added. No error surfaces.

**Cause:** CLAUDE.md compliance degrades past ~100 lines due to transformer position bias (bswen analysis). MEMORY.md is hard-truncated at ~200 lines by the Claude Code harness — the system reminder will say "Only part of it was loaded." Long-form rules buried mid-file are statistically dropped from attention.

**Source:** Triggered live in this 2026-06-03 session — MEMORY.md hit 226/200 line truncation warning during the deepresearch run.

**Branch logic:**
- If MEMORY.md > 180 lines: archive least-recently-used sections to topic files; keep MEMORY.md as a one-line-per-entry index
- If CLAUDE.md > 100 lines: move stable rules to skills (demand-loaded), use directory-scoped CLAUDE.md for locality
- If a rule in CLAUDE.md "doesn't work": check whether the file is past its position-bias cliff, not whether the rule is wrong
- If adding a new rule: ask "would removing this cause a mistake?" — if no, don't add it

**Tags:** claude-md, memory-md, bloat, truncation, position-bias

---

## [2026-06-03] deep-skill-phase-8-was-advisory-not-enforced

**Symptom:** `~/.claude/skills/failures/` was empty despite multiple deepbuild and deepresearch runs over weeks. The compounding-engine promise of deeplearn was not happening.

**Cause:** deepbuild Phase 8 said "route through deeplearn if installed. Otherwise, manually..." — advisory language, no actual Skill tool invocation. deepresearch Phase 8 listed what to capture but never called the skill either. Model finished delivering the user-facing memo/code, considered the run complete, and silently skipped Phase 8 because there was no enforcement.

**Source:** Self-discovered during the 2026-06-03 fix that created this very file. The deepresearch run on stack additions exposed the empty failures directory; investigation revealed Phase 8 was the silent-skip culprit.

**Branch logic:**
- If a skill is supposed to "auto-fire after X": the upstream X must explicitly say `Skill(skill="<name>", args=...)` in a numbered mandatory phase, not "consider running" or "route through"
- If a downstream skill writes durable state: write a heartbeat audit log on every invocation so the absence of writes proves the skill didn't run (not that it ran-and-found-nothing)
- If you can't trust that a skill fired: convert to a hook in `settings.json` for deterministic execution at the runtime level

**Tags:** deeplearn, deepbuild, deepresearch, enforcement, silent-skip, self-referential

---

## [2026-06-08] circleback-mcp-auth-resource-mismatch

**Symptom:** Circleback MCP authentication fails with "protected-resource mismatch" — the SDK expects `https://app.circleback.ai/api/mcp` but the OAuth flow returns `https://circleback.ai/api/mcp`. `mcp__plugin_circleback_circleback__authenticate` and `complete_authentication` tools both fail from inside an agent invocation.

**Cause:** MCP server config issue at the Circleback side (URL inconsistency between OAuth authorization server response and SDK's expected protected-resource URL). Not something the agent can work around — needs manual re-auth at the Claude Code level via `/mcp`.

**Source:** deepresearch 2026-06-08 (the client Purchase optimization research). Verbal-history agent tried to pull recent meeting notes about the client paid ads strategy; auth failed; agent correctly refused to fabricate.

**Branch logic:** When dispatching a Circleback verbal-history agent:
- If recent auth state is unknown: warn user up front that the agent may need `/mcp` re-auth.
- If auth fails mid-run: agent should NOT proceed without auth — surface the failure and stop. Do not fabricate meeting content.
- Once `/mcp` re-auth is done by user, the agent re-run usually succeeds without further config.

**Tags:** mcp, circleback, oauth, auth-failure, deepresearch, verbal-history

## [2026-06-17] subagent-edit-pass-report-is-not-verification

**Symptom:** Delegated 10 live-file surgical edits to a subagent; it reported all PASS (compiled). An independent residual-pattern grep then found 3 missed cold-email refs (a second `PROCESS_TIMEOUTS` dict in medic.py, a `CE Pipeline` special-case in pulse.py, an orphaned constant in tribune.py) that compiled fine but were functionally wrong (would emit false alerts).

**Cause:** "Compiles" ≠ "complete." A subagent edits to the letter of its brief; it misses sibling occurrences the brief didn't enumerate. A green compile-check hides incomplete removal.

**Source:** deepbuild run 2026-06-17 (cold-email removal).

**Branch logic:** After ANY delegated edit batch:
- Run an independent residual-pattern grep for the thing being removed/changed across all touched files (`grep -rniE "<pattern>"`), filtering comments.
- Run a compile-sweep over ALL surviving files, not just edited ones.
- Trust the verification, not the agent's PASS report.

**Tags:** subagent, delegation, verification, residual-sweep, trust-but-verify

## [2026-06-22] workflow-args-object-fails-to-bind-null-topic-fanout

**Symptom:** Launched a `Workflow` (deepresearch staged fan-out) passing `args` as a JSON object `{question, knownTerrain, tier}`. Inside the script `args.question` resolved to `undefined`, so every facet/lens agent researched the literal string "undefined." 98 agents + 3.8M tokens burned before the run "completed" with zero usable research. The subagents themselves correctly diagnosed it ("the topic is the JS string-coercion of an unset variable") and refused to confabulate — the only reason it wasn't worse.

**Cause:** The Workflow `args` value did not bind to the script's `args` global as an object (arrived undefined/string-coerced). The tool docs warn args can reach a script as a string if stringified; here an object value still failed to expose `.question`. Either way, the script had NO guard: it fanned out on a null topic instead of aborting.

**Source:** deepresearch run <run-id>-a47, 2026-06-22 (first live run of the rebuilt Workflow-driven deepresearch skill — the rebuild's own test caught a bug in the rebuild).

**Branch logic:** In ANY Workflow script that reads `args`:
- Defensively coerce: `const A = (typeof args === 'string') ? JSON.parse(args || '{}') : (args || {})`.
- GUARD before the first `agent()`/`parallel()`: if the topic/task is falsy, <10 chars, or includes "undefined", `throw` immediately — never fan out on a null subject. A guard turns a 98-agent burn into an instant fail.
- When in doubt, embed the topic as a script constant instead of relying on args binding (proven reliable on the re-run).
- Both deepresearch + deepbuild reference scripts already patched with this guard 2026-06-22.

**Tags:** workflow, args, binding, undefined, fan-out, guard, deepresearch, deepbuild, null-topic

## [2026-06-22] workflow-session-token-limit-kills-synth-tail

**Symptom:** Default-tier deepresearch Workflow on a meaty question spawned 148 agents / 6.7M subagent tokens / ~23 min and hit the Claude **session token limit** during the Verify/Synthesize tail. The final `synth` agent died (returned null) and ~8 tail findings were FALSE-killed — their refute agents errored on the limit, so `holds` defaulted false (empty votes → 0 > 0 → false), making unverified findings look refuted.

**Cause:** (a) Verify fan-out scales 1 agent per deduped finding (126 here → ~126 refute agents); combined with discovery that's enough to exhaust a session. (b) No resilience on the synth stage — one terminal error and the synthesis is lost. (c) The `holds = votes.filter(holds) > votes.length/2` rule treats an empty (all-errored) vote set as "refuted" rather than "unknown."

**Source:** deepresearch run <run-id>-855, 2026-06-22 (a side project re-eval). Recovered by hand-synthesizing from the returned `survivors` in the main loop — graceful degradation worked, but only because survivors persisted.

**Branch logic:** For deepresearch/deepbuild Workflow scripts:
- On a known-meaty question, drop to a lighter tier (fewer facets, VOTES=1) OR cap verify fan-out (e.g. only refute the top-N strongest findings, log the rest as unverified).
- Make synth resilient: wrap in try/catch and return survivors even if synth throws (already the de-facto recovery — formalize it).
- Fix the empty-vote bug: an all-errored vote set should mark a finding `holds: null` (unverified), NOT `false` (refuted). Don't let a session limit masquerade as adversarial refutation.
- Main loop: always be ready to hand-synthesize from `survivors` if `synth` is null. Persist partial results.

**Tags:** workflow, session-limit, token-budget, synth, verify-fanout, false-negative, graceful-degradation, deepresearch

## [2026-06-22] workflow-fanout-sizing-batch-the-verify-stage

**Symptom:** A "staged fan-out" Workflow (deepresearch v1 rebuild) ballooned to 148 agents / 6.7M tokens on a SINGLE decision question. Felt like progress ("look how thorough"); was actually a token bonfire that blew the session limit.

**Cause:** Two multiplicative sizing mistakes, both easy to write and invisible until runtime:
1. **Discovery multiplied** `facets × lenses` (or `subsystems × archetypes`) on the DEFAULT tier — turns ~5 into ~35 before any verify.
2. **Verify spawned one agent per finding** — 126 deduped findings → 126 refute agents. This is the real killer; it scales with how *productive* discovery was, so a good discovery stage punishes you.
   Plus a budget auto-escalator (`budget.remaining() > 600k → exhaustive`) silently flipped big-budget runs to the heavy path.

**Source:** deepresearch/deepbuild rebuild + dial-back, 2026-06-22 (same session that shipped the bug and the fix).

**Branch logic — right-sizing rules for ANY staged Workflow:**
- **Batch the verify/rate stage.** ONE skeptic agent reviews the shortlist of load-bearing items in a single call (return per-idx verdicts), NOT one agent per item. Two batched panels max for "deep."
- **Don't multiply on default.** Run the lens/archetype set ONCE over the whole question. Get breadth from facet-splitting ONLY on an explicit "go deep" word.
- **Cap the verify shortlist** (e.g. top ~8 by strength) — you don't need to refute 100 findings, just the ones that anchor the conclusion.
- **Opt-in by WORD, never by budget.** A fat token budget must not auto-escalate fan-out. Deep tier triggers on "go deep"/"exhaustive"/"thorough" only.
- **Hard ceiling ~25 agents** unless the user explicitly asks for a bigger sweep. Default should land ~7-8 (≈ a flat inline run, but with a staging + filter pass on top — that's the actual upgrade, not headcount).
- Target shape: default ≈ 7-8, deep ≈ 22-24, never 148.

**Tags:** workflow, fan-out, sizing, agent-count, batch-verify, token-budget, deepresearch, deepbuild, right-sizing


## [2026-06-26] jinja-comment-eats-css-id-selector

**Symptom:** Injected an HTML/CSS block into a Flask `render_template_string(...)` template; page returned 200 but the entire block silently vanished from the served HTML (0 occurrences), no error.

**Cause:** CSS `@media(...){#id ...}` produces the substring `{#` — which Jinja2 reads as a **comment-start delimiter** (`{# ... #}`). Jinja swallowed everything from `{#id` until it found a later `#}` (or stripped the block). Single `{`/`}` are fine in Jinja; only `{{`, `{%`, `{#` are special. The adjacency `{#` is the trap, common in minified CSS where a `{` precedes an id selector.

**Source:** SEO autopilot dashboard column build (the ops dashboard.py).

**Branch logic:** When injecting CSS/JS into a `render_template_string` template:
- Never let `{` sit directly before `#` (id selector). Put a space: `{ #id`.
- Also avoid `{{` adjacency (e.g. JS `{{...}}` or nested object literals) and `{%`.
- Verify by grepping the SERVED HTML for your block, not just the source file — Jinja strips silently.

**Tags:** jinja2, flask, render_template_string, css, dashboard, silent-strip, template-injection

## [2026-08-04] bare-curl-is-not-on-the-sandboxed-bash-PATH

**Symptom:** A 20-line verification battery returned entirely empty results — every line printed `(eval):4: command not found: curl` and the summary showed blank status codes. Easy to misread as "the service is down" when the service was fine.

**Cause:** The sandboxed Bash tool runs with a reduced PATH that does not include `curl` (or `head` in the same invocation). Nothing about the failure says "PATH" — it looks like a network or service problem.

**Source:** deepbuild run, the ops dashboard audit.

**Branch logic:**
- Use absolute paths for probing binaries in Bash tool calls: `/usr/bin/curl`, `/opt/homebrew/bin/python3.12`.
- If a whole batch of checks comes back empty rather than failing individually, suspect the harness/PATH before suspecting the target.
- Related zsh trap in the same family: `--include=*.py` gets glob-expanded by zsh and errors with `no matches found` — quote it.

**Tags:** claude-code, bash, sandbox, path, curl, zsh, false-negative

## [2026-08-06] piping-a-long-running-runner-through-tail-hides-every-line-until-exit

**Symptom:** Launched `hf-gen-api.js ... | tail -40` in the background to generate 10 images.
Twelve minutes later: zero output, zero files on disk, process alive but idle-looking. I could not
tell working from hung. I killed it. Re-run with `> gen.log 2>&1` instead: finished in 200 seconds,
8 of 10 images, printing progress the whole way.

**Cause:** `tail -N` buffers the entire stream and emits only at EOF, so a long-running producer
piped into it is completely unobservable until it exits. The background-task output file therefore
stayed empty and looked like a crash. Compounded by the runner's own 420s per-wave poll timeout,
which makes "silent for 7+ minutes" a legitimate state, so silence proved nothing either way.

**Source:** a fictional brand creative build, 2026-08-06.

**Branch logic:**
- Long-running command, foreground or background: **redirect to a logfile**
  (`cmd > run.log 2>&1`), then `tail -f` / poll the file. Never `cmd | tail`.
- If you must filter a live stream, every stage needs line buffering
  (`grep --line-buffered`, `awk` + `fflush()`); `head`/`tail` cannot flush at all.
- Before killing a silent runner, check for a side channel that proves liveness — here the
  provider's own job feed (`GET /fnf/jobs`) would have shown in-flight jobs in one call and told me
  whether the process was working or wedged. **Silence is not evidence; go find evidence.**
- Related: `killing the runner does NOT cancel already-submitted jobs` — they keep rendering
  server-side and block the queue behind them (browser-automation.md, Higgsfield entries).

**Tags:** bash, buffering, observability, background, tail, logging
