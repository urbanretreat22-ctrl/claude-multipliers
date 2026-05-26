---
name: deepbuild
description: Use whenever the user asks for non-trivial implementation work — "build X", "fix Y", "implement Z", "wire up A", "make B work", "set up C" — that touches multiple files, external APIs, browser automation, third-party services, auth flows, data pipelines, scrapers, integrations, or anything where mid-task surprises typically emerge. Forces deep reconnaissance via parallel agents, adversarial pre-mortem, live dependency smoke tests, and failure-branched planning BEFORE writing code, so execution becomes mechanical instead of a cycle of bash-into-wall-then-pivot. Trigger this aggressively — most ambitious tasks benefit from it. Only skip for trivial single-file edits, renames, typo fixes, or one-line bug patches.
---

# Deepbuild

## Why this exists

The default failure mode on ambitious tasks: shallow recon → start coding → hit wall → pivot → hit wall → pivot. Each pivot wastes the user's time and produces brittle work. The cost of bashing into a wall mid-execution is 10x higher than the cost of finding it during research.

Deepbuild front-loads the discovery. The pessimistic question — "what will go wrong?" — gets answered *before* any code is written, by spawning parallel research agents whose only job is to find the trouble. By the time the user sees a plan, the surprises are already cataloged and the plan has explicit branches for them.

The result: execution is mechanical, not improvisational.

## When to use this skill

**Trigger on tasks that involve any of:**
- External APIs (Google Ads, GHL, Instantly, Apollo, Scrap.io, Stripe, OAuth flows)
- Browser automation (Playwright, Patchright, Chrome devtools)
- Third-party services with auth/credentials
- New integrations or data pipelines
- Anything involving scraping, anti-detection, or stealth
- Multi-file refactors that cross subsystem boundaries
- Touching the Jarvis pipeline, Spartan, Alignable, Ops Layer, or cold email stack
- Anything the user explicitly says is "important" or "needs to work"

**Skip for:**
- Single-file edits with clear scope
- Renames, typo fixes, formatting
- Adding a known config value
- Reading a file and answering a question
- Tasks the user explicitly asks you to "just do" or marks as quick

When in doubt, run the skill. The cost of the recon phase on a small task is ~5 minutes. The cost of skipping it on a large task is hours of pivoting.

## The workflow

### Phase 1 — Recon fan-out (parallel agents)

Dispatch all of these in a single message via the `Agent` tool. Use `subagent_type: Explore` for read-only investigation, `general-purpose` where the agent needs to test or run code. Make every prompt **self-contained** — the agent has no conversation context.

Eight standard agents (adapt to the task):

1. **Codebase mapper** — "Find every file, function, and config in this repo that touches [system]. Report file paths with one-line descriptions. Include any related tests, scripts, or cron entries."

2. **Current-docs fetcher** — "Fetch the LATEST official documentation for [API/library/service] via Firecrawl or Context7. Training data is stale — get fresh sources. Report key endpoints, auth requirements, rate limits, gotchas mentioned in changelogs."

3. **Failure-mode hunter** — "Search GitHub issues, Reddit, Stack Overflow, and recent blog posts for known failures of [system]. Specifically look for 'X breaks because…', 'Y stopped working after…', or 'gotcha when…'. Report the top 10 failure modes with sources."

4. **Similar-implementation finder** — "Find 3 working real-world implementations of [the thing we're building]. Open-source repos preferred. Report the approach each takes and any non-obvious decisions they made."

5. **Auth/permission audit** — "Enumerate every credential, API key, OAuth scope, or permission required. Check if they exist in `shared/secrets.env`. Report what's present, what's missing, and what scopes the existing tokens have."

6. **Tool/runtime compatibility** — "What libraries, browsers, Python versions, or system tools does [the planned approach] require? Check current versions installed locally. Flag any mismatch with the target system."

7. **Live-state probe** — "What is the *current* state of the system this will touch? Read any state files, run any relevant status commands, check dashboards. Report what's actually there now (not what should be there)."

8. **History scan** — "Check git log, MEMORY.md, project topic files, and any decision logs for prior attempts at this. Has Cory tried something similar before? What worked, what didn't? Report findings with file/commit references."

Adjust the agent set for the task — e.g., for a UI task, swap in a Chrome devtools agent that probes the live page. For a data task, swap in an agent that profiles the data shape. Eight is the floor for non-trivial work, not the cap.

### Phase 2 — Synthesis

Collapse all agent reports into a single "terrain" document in your response. Two sections, no more:

```
## What we know
- [Concrete finding from agents, with source]
- ...

## What we don't yet know
- [Gap, with how we'd resolve it]
- ...
```

Keep this tight. Five to fifteen bullets per section. If "what we don't know" is empty, you're lying — there's always something. Push harder.

### Phase 3 — Adversarial pre-mortem

Spawn **one more agent**, separately, with `subagent_type: general-purpose`:

> "You are a pessimist. Read this plan and the terrain doc below. Your job is to predict how this will fail. List 15 specific failure modes — not generic 'it might have bugs', but concrete failures like 'GTM Preview mode requires a Chrome extension that Playwright cannot load' or 'the OAuth refresh token expires in 7 days, not 30 as the docs claim'. Force yourself to list 15. The first 5 are obvious. The last 5 are the gold. For each, rate likelihood (low/med/high) and impact (low/med/high)."

Filter the output: discard the obvious ones, keep failures where likelihood × impact = medium or higher. These become the **branches** in the plan.

### Phase 4 — Dependency smoke tests

**This is the most-skipped phase and the most valuable.** Before writing any plan, *actually verify* each dependency works. Run real commands.

Examples:
- API auth: `curl` the simplest endpoint with the real key from `secrets.env`
- Browser automation: spin up Chrome via the daemon, navigate to the target page, take a screenshot, check the result is real
- Database: connect, run `SELECT 1` or list tables
- File system: verify the paths the plan assumes actually exist
- Anti-bot: run a minimal scrape against the real target, check it's not blocked

**If any smoke test fails, return to Phase 1 with the new information.** Do not paper over a broken dependency in the plan.

Report results in your response:

```
## Smoke tests
- ✅ GHL API key authenticates (200 from /contacts/search)
- ✅ Chrome daemon on :9333 reachable
- ⚠️ Apollo credits exhausted — fallback to GMaps required
- ❌ Target page returns 403 on Patchright — needs different stealth tier
```

### Phase 5 — Failure-branched plan

Use the `superpowers:writing-plans` skill's format, but extend each non-trivial step with explicit branches drawn from Phase 3's pre-mortem.

Example step:

```
Step 3: Fire conversion event from checkout success page
├─ Happy path: gtag('event', 'conversion', { ... }) inline
├─ If GTM blocked by consent banner → fall back to server-side via Measurement Protocol
├─ If consent SDK breaks fire order → patch initialization sequence
└─ If client-side fails entirely → enhanced conversions via offline upload (next day)
```

Every branch comes from a real Phase 3 failure mode. If a branch has no source, delete it — don't speculate.

### Phase 6 — Approval gate

Present to the user, in this order:
1. The terrain doc (Phase 2)
2. The top failure modes (Phase 3, filtered)
3. Smoke test results (Phase 4)
4. The failure-branched plan (Phase 5)

End with a single direct question: **"Green light?"** Do not start implementing until the user explicitly approves. If they ask for changes, revise and ask again.

### Phase 7 — Mechanical execution

Once approved, hand off to `superpowers:subagent-driven-development` or `superpowers:executing-plans` (use a worktree for substantive work via `superpowers:using-git-worktrees`). The plan tree is now the map; execution is walking it.

When a Phase 3 failure actually fires in execution, jump to the pre-written branch. Don't improvise — that's what we did the recon to avoid.

If a *new* failure shows up — one Phase 3 missed — pause execution, update the plan with the new branch, then resume. Surprises during execution are data: they tell you the recon had a blind spot worth recording.

## Composition with other skills

Deepbuild orchestrates several existing skills:

- **`superpowers:dispatching-parallel-agents`** — used in Phase 1 to fan out recon
- **`superpowers:brainstorming`** — if the *requirements* are unclear (not just the implementation), invoke this BEFORE deepbuild. Deepbuild assumes you know what to build; brainstorming figures out what to build.
- **`superpowers:writing-plans`** — Phase 5 uses its format
- **`superpowers:using-git-worktrees`** — Phase 7 isolates the work
- **`superpowers:subagent-driven-development`** or **`superpowers:executing-plans`** — Phase 7 execution
- **`superpowers:verification-before-completion`** — required at the end of Phase 7 before claiming done

Do not duplicate what these skills already do. Reference them and stay focused on the recon → pre-mortem → smoke-test → branched-plan layer that's unique to deepbuild.

## Anti-patterns to avoid

- **Recon theater.** Spawning 8 agents that all return generic findings because the prompts were vague. Make each agent prompt specific and concrete.
- **Skipping smoke tests.** Phase 4 is the cheapest insurance you'll ever buy. Never skip it on tasks involving external systems.
- **Polluting the plan with speculative branches.** Only add a branch if Phase 3 surfaced the failure as medium-or-higher risk. Don't pad.
- **Forgetting the approval gate.** Even if the user seems impatient, present the plan and wait. They have context you don't (cost, priority, timing).
- **Reusing this skill on trivial tasks.** A single-file edit doesn't need 8 agents. Read the "When to use" section above.

## Token budget reality

A full deepbuild run for a substantive task burns 4-6x the tokens of a normal session. That's the cost. On a Max 20x plan it's affordable. The output quality justifies it for any task taking more than an hour to execute. For 30-minute tasks, it's overkill — just do them.

## One-line summary

Front-load the surprises. Eight parallel recon agents + adversarial pre-mortem + live smoke tests + branched plan + approval gate → mechanical execution.
