---
name: recon-floor
description: Forces baseline reconnaissance before medium-complexity work — three parallel scouts (codebase patterns, target area's current state, live dependency smoke-test) must return before any implementation begins. Triggers on multi-file feature builds, multi-file bug fixes with unclear cause, wiring up a single new API or service, refactoring within established patterns, or adding a new agent/command/skill to an existing system. The floor tier below deepbuild; hands off upward for multi-system integrations, auth flows, or brand-new infrastructure.
---

# Recon Floor

## The Rule

Before you write any implementation code for a medium-complexity task, three parallel scouts must complete. No exceptions for "I already know this codebase" — recon takes 30 seconds when fanned out, and the failure mode it prevents (writing code that contradicts established patterns, or against a dependency that's actually broken) costs hours.

This skill exists because the cheapest mistakes are the ones you catch BEFORE writing code. The ops dashboard, the outreach target agent, a long-running maintenance daemon — every one of those has a graveyard of past edits that contradicted a pattern already established elsewhere in the file, or fought against a daemon that was already handling the thing. Recon-floor exists so that doesn't keep happening.

## The Tier System

Tradecraft uses three tiers of reconnaissance. Recon-floor is the middle tier.

| Task complexity | Tier | Recon required |
|---|---|---|
| Single-file edits, renames, typo fixes, one-line patches, config tweaks | **Just-do-it** | None — proceed |
| Multi-file feature, multi-file bug, single new API, refactor within patterns, new agent/command in existing pipeline | **Recon-floor** (this skill) | 3 parallel scouts |
| Multi-system integration, auth flow, brand-new infrastructure, cross-stack change | **Deepbuild** (external skill) | Full deepbuild reconnaissance + adversarial pre-mortem |

If the task drifts upward during recon (e.g., you discover you actually need to touch the secrets loader AND add a new daemon AND modify the cron — that's multi-system), hand off to deepbuild. If it drifts downward (e.g., the "feature" turns out to be a one-line change), drop to just-do-it. Tier assignment is dynamic; the scouts often surface the real complexity.

## When This Skill Fires

Any one of these patterns is a trigger. Note the qualifiers — they're there to keep this skill from over-triggering on small tasks.

1. *"Build a [feature/script/component]"* — when the work is non-trivial (spans 2+ files OR requires patterns not already present in the file you're touching)
2. *"Fix the bug in X"* — when the cause is unclear OR the bug spans multiple files
3. *"Wire up [single API/service]"* — even simple integrations need to confirm the dependency works before you write client code
4. *"Refactor [module/file]"* — any refactor large enough to touch the module's public surface or its callers
5. *"Add a [agent/command/skill/cron entry/handler]"* to an existing system

If the task description doesn't fit a trigger, ask: would I be surprised if I had to revise my approach mid-implementation because I didn't know something obvious? If yes, fire this skill anyway.

## The Three Scouts

When triggered, dispatch all three in parallel (single message, three `Explore` agents). They must all return before implementation starts.

### Scout 1 — Codebase Patterns

*"How is this kind of work usually done in this repo? Find 2-3 similar examples already in the codebase."*

The scout searches for analogous existing implementations. If you're adding a new pipeline agent, it finds the 3 most similar existing agents and reports their structure, naming conventions, where their config lives, how they're wired into `go.py`, how they write their `run_summary.json`. If you're adding a your alerting channel command, it finds the existing command handlers in `telegram_bot.py` and reports their patterns. If you're adding a new cron entry, it finds the existing entries and reports the conventions.

The deliverable: 3 concrete examples + a one-paragraph summary of the pattern you should follow.

### Scout 2 — Target Area Current State

*"What's the current state of the file/module/area I'm about to modify? What conventions does it use? What recent commits have touched it?"*

The scout reads the target file in full, scans its imports and consumers, runs `git log -5` on it, and reports: what does this code currently do, who depends on it, what conventions does it follow (error handling style, logging style, naming), are there any TODO comments or recent in-progress edits.

The deliverable: a current-state snapshot so you don't write something that contradicts what's already there or breaks an in-flight change.

### Scout 3 — Live Dependency Smoke-Test

*"Is the external dependency I'm about to use actually working right now? Does the secret load? Does the API respond?"*

If the work touches an external service (API, scraper target, database, daemon, MCP server), the scout actually hits it — runs a minimal probe (`curl`, a Python one-liner, a test command) and reports the result. If it touches a secret, it confirms the secret loads via `your secrets loader`. If it touches Chrome, it confirms the browser daemon is up, or starts it. If no external dependency exists for this task, scout 3 instead does an internal smoke test — confirms the module imports cleanly, confirms the existing tests pass.

The deliverable: a green/red signal on every dependency the new code will rely on. *Discovering the data provider credits are exhausted at the END of writing a 200-line scraper is the failure mode this scout prevents.*

## Composition With parallel-default

These scouts MUST go in parallel — single message, three `Explore` (or `general-purpose`) agents. The `parallel-default` skill enforces this. Sequential scouts defeat the purpose: the whole point is that reconnaissance is cheap when fanned out, and the cost only becomes prohibitive when you plod through it serially.

## Worked Examples

### ✅ Good — adding a new lead source to the waterfall

Task: *"Add a third provider as a fallback lead source after the secondary provider in the waterfall."*

This fires recon-floor (wiring up a single new API + adding to a multi-stage pipeline). Three scouts:

1. **Codebase patterns:** *"How are existing waterfall lead sources structured? Find the data provider, the maps fallback, and the secondary provider implementations and report their interface."* — returns: each implements a `fetch_leads(query, limit)` function, returns a list of dicts with standardized keys, writes its own retry/fallback logic, logs via `the shared logger`.
2. **Target area state:** *"Read `pipeline/source_router.py`. How does the waterfall dispatch work? Where would a new source plug in?"* — returns: the router has an ordered list of source modules, falls through on empty result OR exception. Adding a new source means appending to the list + creating a module that matches the interface.
3. **Dependency smoke-test:** *"Confirm the a third provider API key loads from secrets.env, and run a minimal API probe to confirm the account is active and has credits."* — returns: green (or red with the actual error if the API rejects).

Now implementation is mechanical: follow the data provider's structure, plug into the router's list, done.

### ❌ Bad — skipping recon on a "simple" refactor

Task: *"Refactor `chrome_daemon.py` to extract the port-management logic into a helper."*

You skip recon because "it's just a refactor." You extract the function, run the daemon — it crashes. Turns out the port-management logic was implicitly relying on a global `_active_pages` dict initialized at module load, which now isn't visible to the helper. You spend 40 minutes debugging.

What recon would have caught: Scout 2 (target area state) would have surfaced the module-level state and the `_active_pages` reference in a single read. You'd have known to pass state explicitly into the helper.

### ✅ Good — fixing a multi-file bug

Task: *"The ops dashboard isn't showing fresh data from the ops layer health_state.json after the writer job runs."*

Cause is unclear, spans multiple files (dashboard frontend, dashboard backend, ops layer writer). Recon-floor fires:

1. **Codebase patterns:** *"How does the dashboard normally pick up state file changes? Are there other state files it reads, and how do those work?"* — returns: dashboard polls `health_state.json` every 30s via a Flask endpoint, parses JSON, returns to frontend.
2. **Target area state:** *"Read the dashboard's health endpoint code AND the writer job writer code. How does each handle the file? Atomic writes? Cached reads?"* — returns: the writer job writes atomically (tmp + rename), dashboard does NOT cache — it reads fresh every poll. BUT: dashboard has a server-side ETag check that misses when mtime changes within the same second as a rename.
3. **Dependency smoke-test:** *"Run the dashboard endpoint manually and read the raw health_state.json. Are they actually different right now?"* — returns: yes, file shows updated_at=11:04, dashboard shows updated_at=10:58. ETag bug confirmed.

Recon gave you the exact root cause in one round-trip instead of three turns of "hmm let me check this, then this, then this."

### ❌ Bad — recon-floor over-triggered

Task: *"Change the timeout on the primary model API call from 30s to 45s."*

Single-file edit, no pattern change, no new dependency, no unclear cause. This is just-do-it tier. If you fire recon-floor here, the scouts return obvious information and you've burned three agents on nothing. The qualifier on trigger #1 (*non-trivial, spans 2+ files*) exists exactly to prevent this.

## Red Flags — Rationalizations You Use To Skip This

| Thought | Reality |
|---|---|
| "I already know how this codebase works" | You know how it worked the last time you read it. Recent commits often change the picture. |
| "Three scouts is overkill for this" | If the task fits a trigger, the scouts are cheap and the cost of being wrong is high. |
| "I'll just start coding and adjust if I hit something" | That's the loop recon exists to break. |
| "The dependency is fine, I used it yesterday" | API quotas, credentials, and service status change between yesterday and now. 5-second smoke test. |
| "I can read the file faster than spawning a scout" | Maybe — but the scout reads the file AND its callers AND recent commits, and does it in parallel with the other two scouts. You're not racing one read, you're racing three investigations. |

## Composition With Other Skills

- **`parallel-default` (tradecraft)**: Enforces that the three scouts go in one message, not three.
- **`deepbuild`**: The tier above. If the task complexity exceeds recon-floor's threshold (multi-system, auth, brand-new infra), hand off to deepbuild — don't try to handle it with three scouts.
- **`writing-plans` (superpowers)**: After recon completes, if the work is non-trivial enough to benefit from a written plan, invoke writing-plans. Recon-floor produces the intelligence; writing-plans turns it into a sequence.
- **`reality-check` (tradecraft)**: If a scout returns ambiguous or surprising data, reality-check fires before you proceed on an assumption.
- **`test-driven-development` (superpowers)**: For bug fixes specifically, scout 2 should include the test surface — what tests cover this code, are any of them currently failing or skipped — so TDD can pick up cleanly afterward.

## The Bar

You should never write 100 lines of code and discover the dependency you needed wasn't working. You should never implement a feature only to find out there's already a pattern in the codebase you should have followed. You should never debug for 40 minutes a bug that a 5-second smoke test would have caught. Recon-floor is the cheap insurance against all three.
