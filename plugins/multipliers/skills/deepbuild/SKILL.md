---
name: deepbuild
description: Use whenever the user asks for non-trivial implementation work — "build X", "fix Y", "implement Z", "wire up A", "make B work", "set up C" — that touches multiple files, external APIs, browser automation, third-party services, auth flows, data pipelines, scrapers, integrations, or anything where mid-task surprises typically emerge. Forces staged, budget-scaled reconnaissance (decompose → fan recon archetypes across subsystems → dedup → adversarial pre-mortem) via a Workflow, then live dependency smoke tests and failure-branched planning BEFORE writing code, so execution becomes mechanical instead of a cycle of bash-into-wall-then-pivot. Trigger this aggressively — most ambitious tasks benefit from it. Only skip for trivial single-file edits, renames, typo fixes, or one-line bug patches.
---

# Deepbuild

## Why this exists

The default failure mode on ambitious tasks: shallow recon → start coding → hit wall → pivot → hit wall → pivot. Each pivot wastes the user's time and produces brittle work. The cost of bashing into a wall mid-execution is 10x higher than the cost of finding it during research.

Deepbuild front-loads the discovery. The pessimistic question — "what will go wrong?" — gets answered *before* any code is written, by a staged research workflow whose only job is to find the trouble. By the time the user sees a plan, the surprises are already cataloged and the plan has explicit branches for them.

The result: execution is mechanical, not improvisational.

## The shape

Recon and pre-mortem are not a flat handful of inline `Agent` calls. They run through a **`Workflow`-driven staged fan-out**: run the recon archetypes once over the task, dedup, then a **batched pre-mortem stage where one pessimist predicts failure modes and one rater filters them against the failure library**. Default is ~8 agents, capped ~25 even on an explicit "go deep" — the structure (staging + a filter pass), not headcount, is what beats a flat 8.

An early version of this skill blew up to **148 agents** by multiplying `subsystems × archetypes` and rating every failure mode one-agent-each. Both are now banned (see the tier table). The win is "a handful of recon agents whose predictions get filtered" beating "eight that hand you an unfiltered wishlist," NOT a bigger number.

**What stays inline (deliberately):** smoke tests (Phase 4) and sensitive-domain gates (Phase 4.5) touch *real local systems* — your credentials, your browser, live APIs, the database. Those need judgment and real access; they do **not** go into a background workflow. The boundary is: *research and prediction* → workflow; *touching real things* → inline.

**Why this may call `Workflow`:** the `Workflow` tool requires explicit user opt-in. *A user-invoked skill whose instructions tell you to call `Workflow` is itself valid opt-in* (per the tool's own rules). Phase 1 below is that instruction.

## When to use this skill

**Trigger on tasks that involve any of:**
- External APIs (ad platforms, CRMs, enrichment tools, payment providers, OAuth flows)
- Browser automation (Playwright, Patchright, Chrome DevTools)
- Third-party services with auth/credentials
- New integrations or data pipelines
- Anything involving scraping, anti-detection, or stealth
- Multi-file refactors that cross subsystem boundaries
- Touching a long-running pipeline, dashboard, daemon, or relay you didn't write today
- Anything the user explicitly says is "important" or "needs to work"

**Skip for:**
- Single-file edits with clear scope
- Renames, typo fixes, formatting
- Adding a known config value
- Reading a file and answering a question
- Tasks the user explicitly asks you to "just do" or marks as quick

When in doubt, run the skill. The cost of the recon phase on a small task is minutes. The cost of skipping it on a large task is hours of pivoting.

## The workflow

### Phase 0 — Task weight classification

Before any recon, classify the task. A full deepbuild run scales tokens hard; for medium tasks it's overkill.

| Signal | Tier | Action |
|---|---|---|
| Single-file, clear scope, no external API | trivial | Skip skill, just do it |
| 2–4 files, established pattern, one known service | medium | Hand off to **`recon-floor`** (3 parallel scouts, lighter) |
| Multi-system, external APIs, browser automation, auth flows, new infra | heavy | Proceed with full deepbuild |

If recon-floor is the right tier, say so and hand off — don't run full deepbuild reflexively.

### Phase 1 — Staged recon + pre-mortem (the `Workflow` call)

Launch a `Workflow` that runs four stages: **decompose → recon (archetype × subsystem) → dedup → adversarial pre-mortem.** It returns the terrain doc *and* the filtered failure modes in one orchestration. *You* (the main loop) then run the smoke tests, gates, plan, and approval (Phases 2–6) — those stay in the conversation.

**Fan-out is SMALL by default and bounded always.** Do NOT multiply `subsystems × archetypes`, and do NOT rate failure modes one-agent-each. Default recon runs the archetype set **once** on the whole task; the pre-mortem is one pessimist + **one batched rater**.

| Signal | Recon | Pre-mortem | ~Total agents |
|---|---|---|---|
| Default heavy task | ~6 archetypes, NO subsystem split | 1 pessimist + 1 batched rater | **~8** |
| Explicit "go deep" / sprawling multi-system | 3 subsystems × 6 archetypes ≈ 18 | 1 pessimist + 2 batched raters | **~22** |

Hard rules: **never** rate failure modes one-agent-each; **never** auto-escalate on token budget (deep tier is opt-in by *word* only — "go deep"/"important"/"sprawling", not "I have budget"); cap total at ~25 unless the user explicitly asks for a wider sweep.

**Preserve specialized subagents** — pass `agentType` so recon archetypes run on the right specialist, not the generic worker.

**Reference script** (adapt archetypes to the task — these are the build-tuned set):

```js
export const meta = {
  name: 'deepbuild-recon',
  description: 'Lean build recon: archetype recon (once) → dedup → 1 pessimist + 1 batched rater',
  phases: [{ title: 'Recon' }, { title: 'Premortem' }],
}

// args = { task, knownState, tier }  (tier: 'default' | 'deep')
// Defensive: in some harness paths `args` arrives as a JSON STRING — then `args.task` is
// undefined and the fan-out recons the literal "undefined". Parse if string, GUARD before spawning.
const A = (typeof args === 'string') ? JSON.parse(args || '{}') : (args || {})
const T = A.task
const KNOWN = A.knownState || '(none supplied)'
const DEEP = A.tier === 'deep'   // EXPLICIT word only — NEVER auto-escalate on budget
if (!T || String(T).trim().length < 10 || String(T).includes('undefined')) {
  throw new Error('deepbuild: no valid task bound in args — aborting BEFORE fan-out. Pass args as {task, knownState, tier} or embed T as a constant.')
}

// Recon archetypes. `at` = specialized agentType. 2nd arg is a focus suffix (empty default; a subsystem for deep).
const ARCHETYPES = [
  { key:'codebase-map',  at:'Explore',          p:(t,s)=>`Find every file, function, config, test, cron entry in this repo touching ${t}.${s} Trace execution paths, map layers, document deps. File paths + one-line descriptions.` },
  { key:'docs-fetch',    at:'general-purpose',  p:(t,s)=>`Fetch the LATEST official docs for the external API/library/service behind ${t}.${s} Context7 for SDK syntax, web fetch for service/changelog pages. Endpoints, auth, rate limits, changelog gotchas.` },
  { key:'failure-hunt',  at:'general-purpose',  p:(t,s)=>`Search GitHub issues, Reddit, SO, recent blogs for known failures relevant to ${t}.${s} Also read ~/.claude/skills/failures/<domain>.md if it exists. Top 10 failure modes with sources.` },
  { key:'similar-impl',  at:'general-purpose',  p:(t,s)=>`Find 3 working real-world implementations of ${t}.${s} Open-source preferred. Each approach, its tradeoffs, non-obvious decisions.` },
  { key:'auth-audit',    at:'general-purpose',  p:(t,s)=>`Enumerate every credential, API key, OAuth scope, permission ${t} needs.${s} Check the project's secrets file / env loader. Present / missing / scopes held.` },
  { key:'live-state',    at:'general-purpose',  p:(t,s)=>`Current state of the system ${t} will touch.${s} Read state files, run summaries, status commands, any local dashboard. What's actually there NOW.` },
  // deep-only swap-ins per task:
  { key:'runtime-compat',at:'Explore',          p:(t,s)=>`Libraries/browsers/language versions/system tools ${t} requires.${s} Check installed versions on THIS machine. Flag mismatches.` },
  { key:'history-scan',  at:'Explore',          p:(t,s)=>`git log + project memory/topic files for prior attempts at ${t}.${s} What worked, what didn't. File/commit refs.` },
]
const USE = ARCHETYPES.slice(0, 6)   // 6 core; deep gets breadth from subsystems, NOT more archetypes

const FINDING = { type:'object', properties:{ findings:{ type:'array', items:{ type:'object', properties:{
  fact:{type:'string'}, detail:{type:'string'}, source:{type:'string'},
  kind:{type:'string', enum:['known','gap','risk']}
}, required:['fact','kind'] } } }, required:['findings'] }

// Recon: DEFAULT runs the 6 archetypes once on T (≈6). DEEP splits T into 3 subsystems first (≈18).
phase('Recon')
let subSuffixes = ['']
if (DEEP) {
  const dc = await agent(`Break this build task into 3 distinct subsystems / integration boundaries needing separate recon. Task: "${T}". Already known: ${KNOWN}`,
    { phase:'Recon', schema:{ type:'object', properties:{ subsystems:{type:'array', items:{type:'string'}} }, required:['subsystems'] } })
  subSuffixes = (dc.subsystems || []).slice(0, 3).map(s => ` Focus on subsystem: "${s}".`)
}
const raw = (await parallel(
  subSuffixes.flatMap(sx => USE.map(a => () =>
    agent(`${a.p(T, sx)}\n\nAlready known (don't re-derive): ${KNOWN}`, { label:a.key, phase:'Recon', schema:FINDING, agentType:a.at })
  ))
)).filter(Boolean).flatMap(r => r.findings)

const seen = new Set()
const terrain = raw.filter(f => { const k = f.fact.slice(0,70).toLowerCase(); if (seen.has(k)) return false; seen.add(k); return true })
log(`${raw.length} raw → ${terrain.length} deduped findings`)

// Pre-mortem: 1 pessimist predicts 15 modes → ONE batched rater (two for deep) filters them.
phase('Premortem')
const pm = await agent(
  `You are a pessimist. Given this task + terrain, predict HOW IT WILL FAIL. List 15 specific, concrete failure modes (not "might have bugs" but "OAuth refresh token expires in 7 days not 30"). First 5 obvious; last 5 gold. Also read ~/.claude/skills/failures/<domain>.md as material.\nTask: "${T}"\nTerrain:\n${JSON.stringify(terrain.slice(0,40), null, 2)}`,
  { phase:'Premortem', schema:{ type:'object', properties:{ modes:{ type:'array', items:{ type:'object', properties:{
    mode:{type:'string'}, why:{type:'string'} }, required:['mode'] } } }, required:['modes'] } }
)
const modes = pm.modes || []

const RLIST = { type:'object', properties:{ ratings:{ type:'array', items:{ type:'object', properties:{
  idx:{type:'integer'}, likelihood:{type:'string', enum:['low','med','high']}, impact:{type:'string', enum:['low','med','high']}, keep:{type:'boolean'}
}, required:['idx','keep'] } } }, required:['ratings'] }
const PANEL = DEEP ? 2 : 1
const panels = (await parallel(Array.from({length:PANEL}, (_, p) => () =>
  agent(`Rate EACH numbered predicted failure for the task "${T}". keep=true only if likelihood×impact is medium+ (real, not speculative padding). One rating per idx.\n\n` +
    modes.map((m,i)=>`[${i}] ${m.mode}${m.why?` — ${m.why}`:''}`).join('\n'),
    { label:`rate-panel-${p}`, phase:'Premortem', schema:RLIST })
))).filter(Boolean)

// Merge. CONSERVATIVE: if rating errored/missing, KEEP the mode (a real failure dropped from the
// plan is worse than one extra branch). Drop only if a panel ACTIVELY voted keep=false.
const byIdx = {}
panels.forEach(pl => (pl.ratings||[]).forEach(r => { (byIdx[r.idx] = byIdx[r.idx] || []).push(r) }))
const branches = []; const dropped = []
modes.forEach((m, i) => {
  const vs = byIdx[i] || []
  const drop = vs.length > 0 && vs.filter(r => r.keep === false).length > vs.length/2
  if (drop) dropped.push(m.mode)
  else branches.push({ ...m, likelihood:(vs[0]||{}).likelihood, impact:(vs[0]||{}).impact, rated: vs.length>0 })
})

return {
  terrain: { known: terrain.filter(f=>f.kind==='known'), gaps: terrain.filter(f=>f.kind==='gap'), risks: terrain.filter(f=>f.kind==='risk') },
  branches, dropped,
  counts: { raw: raw.length, deduped: terrain.length, modesPredicted: modes.length, branchesKept: branches.length },
}
```

Read the returned `terrain` + `branches`. The `branches` (failure modes that survived the rating filter) become the explicit branches in the Phase 5 plan — one-to-one. The `dropped` list is the speculative noise you correctly did NOT pad the plan with.

If `Workflow` is unavailable (rare — headless/restricted), fall back to the inline path: dispatch the archetype set once in a single `Agent` message, then run one inline pessimist agent for the pre-mortem. Note in your response that you ran the degraded path.

### Phase 2 — Synthesis

Collapse the workflow's `terrain` into a tight terrain doc in your response. Two sections, no more:

```
## What we know
- [Concrete finding from the workflow, with source]
- ...

## What we don't yet know
- [Gap, with how we'd resolve it]
- ...
```

Keep it tight — five to fifteen bullets per section. If "what we don't know" is empty, you're lying. Push harder.

### Phase 3 — Domain detection (for execution routing)

Classify each likely plan step by domain so Phase 7 can route to specialized workers:

| Domain | Specialized plugin/skill |
|---|---|
| Frontend / UI | `frontend-design` |
| Database / Postgres | `supabase`, `supabase-postgres-best-practices` |
| Browser automation | `playwright`, `chrome-devtools-mcp` |
| Anthropic SDK / Claude features | `claude-api` |
| External web data | `firecrawl:*` skills |
| Library/SDK current docs | `context7` |

Tag each likely plan step with its domain. (The adversarial pre-mortem already ran inside the Phase 1 workflow — its surviving `branches` feed Phase 5.)

### Phase 4 — Dependency smoke tests (INLINE — stays here)

**This is the most-skipped phase and the most valuable, and it does NOT belong in a background workflow** — it touches real credentials, the browser, live APIs. Run real commands here, in the main loop, with judgment:

| Check | Tool |
|---|---|
| App boots / feature still works locally | `/run` (built-in skill) |
| API auth | `curl` the simplest endpoint with the real key |
| Browser automation | launch/attach Chrome, navigate, screenshot |
| Page load performance | `chrome-devtools-mcp:debug-optimize-lcp` for LCP-sensitive flows |
| Accessibility / a11y | `chrome-devtools-mcp:a11y-debugging` if the work touches UI semantics |
| Database | connect, run `SELECT 1`, list tables |
| File system | verify the paths the plan assumes actually exist |
| Anti-bot | minimal scrape against the real target, check it's not blocked |

**If any smoke test fails, return to Phase 1 with the new information** (re-run the workflow with updated `knownState`). Do not paper over a broken dependency in the plan.

Report results in your response:

```
## Smoke tests
- ✅ CRM API key authenticates (200 from /contacts/search)
- ✅ Chrome reachable, can navigate to the target
- ⚠️ Enrichment credits exhausted — fallback required
- ❌ Target page returns 403 on the default stealth tier — needs escalation
```

### Phase 4.5 — Sensitive-domain gates (INLINE)

Before approval, run mandatory gates based on what the plan touches.

| Plan touches | Mandatory gate |
|---|---|
| Auth / OAuth / credentials / secrets / payments | `/security-review` over the plan before approval |
| Error handling, try/except, retry logic, fallbacks | A silent-failure review pass on the plan |
| External-API calls without explicit fallback | Block until plan adds a fallback path |
| New file writes | Block until plan uses atomic write (tmp + rename) |

A gate failure halts the approval flow. Fix the plan, re-run the gate, then proceed.

### Phase 5 — Failure-branched plan

Use the `superpowers:writing-plans` format, but extend each non-trivial step with explicit branches drawn from the workflow's surviving `branches`.

Example step:

```
Step 3: Fire conversion event from checkout success page
├─ Happy path: gtag('event', 'conversion', { ... }) inline
├─ If tag manager blocked by consent banner → fall back to server-side
├─ If consent SDK breaks fire order → patch initialization sequence
└─ If client-side fails entirely → offline conversion upload (next day)
```

Every branch comes from a real surviving failure mode. If a branch has no source in `branches`, delete it — don't speculate. (The `dropped` list is exactly what you must NOT add.)

### Phase 6 — Approval gate

Present to the user, in this order:
1. The terrain doc (Phase 2)
2. The surviving failure modes (Phase 1 workflow `branches`, with likelihood/impact)
3. Smoke test results (Phase 4)
4. Sensitive-domain gate results (Phase 4.5)
5. The failure-branched plan (Phase 5) with per-step domain tags
6. Fan-out stats (e.g. "ran 8 recon agents, 15 failure modes predicted → 7 survived rating")

End with a single direct question: **"Green light?"** Do not start implementing until the user explicitly approves. If they ask for changes, revise and ask again.

### Phase 7 — Mechanical execution

Once approved, execution depends on plan shape:

| Plan shape | Hand off to |
|---|---|
| Multiple independent steps, parallelizable | `superpowers:subagent-driven-development` + `superpowers:using-git-worktrees` |
| Single sequential chain | `superpowers:executing-plans` in a worktree |
| Mixed but small (3–8 steps total) | `superpowers:subagent-driven-development` |

The plan tree is the map; execution is walking it. When a surviving failure mode actually fires, jump to the pre-written branch — don't improvise; that's what the recon was for.

If a *new* failure shows up — one the workflow missed — pause, update the plan with the new branch, then resume. Surprises during execution are data: they tell you the recon had a blind spot worth recording. `deeplearn` captures these post-run.

### Phase 8 — Learning capture (MANDATORY skill invocation)

**This phase is not optional.** After execution completes (or after Phase 6 approval if execution was deferred), you MUST invoke the `deeplearn` skill via the Skill tool. Do not skip.

```
Skill(skill="deeplearn", args="<short summary of what this deepbuild run covered + key surprises hit + any failure mode the workflow missed>")
```

A failure mode that fired in execution but was on the `dropped` list (you rated it out, it happened anyway) is the single most valuable thing to capture — it means the rating filter was wrong. Flag it explicitly to deeplearn. If you skip Phase 8 because you think nothing was captured, you've broken the compounding engine. Run deeplearn; let deeplearn decide.

## Composition with other skills

**Phase 0 — weight classification:** `recon-floor` for medium tasks (downgrade target)

**Phase 1 — staged recon + pre-mortem:**
- `Workflow` tool — the staged fan-out engine; the skill instructions are the opt-in
- `Context7` for library/SDK/framework docs; `firecrawl:*` for fresh web sources / changelogs / forums
- `superpowers:dispatching-parallel-agents` — the conceptual model the workflow implements deterministically
- Reads `~/.claude/skills/failures/<domain>.md` (built up by `deeplearn`) inside the pre-mortem stage

**Phase 4 — smoke tests (inline):** `/run`, `chrome-devtools-mcp:*`, `playwright`, database MCP tools

**Phase 4.5 — gates (inline):** `/security-review` for auth/payments/credentials

**Phase 5 — plan writing:** `superpowers:writing-plans` format

**Phase 7 — execution:** `superpowers:subagent-driven-development`, `superpowers:executing-plans`, `superpowers:using-git-worktrees`, `superpowers:verification-before-completion`

**Phase 8 — learning:** `deeplearn` runs automatically

**Upstream:**
- `superpowers:brainstorming` — if requirements are unclear, invoke BEFORE deepbuild
- `deepresearch` — if the question is "should we" not "how do we"

Do not duplicate what these skills already do. Reference them and stay focused on the staged-recon → adversarial-pre-mortem → smoke-test → branched-plan layer that's unique to deepbuild.

## Anti-patterns to avoid

- **Recon theater.** Spawning agents with vague prompts that all return generic findings. Make every archetype prompt specific and concrete, scoped to a real subsystem.
- **Putting smoke tests in the workflow.** Phase 4 stays inline — it touches real creds and live systems. A background workflow has no business `curl`-ing your API key or driving Chrome.
- **Skipping smoke tests.** Phase 4 is the cheapest insurance you'll ever buy. Never skip it on tasks involving external systems.
- **Padding the plan with `dropped` branches.** Only add a branch if it survived the rating filter.
- **Scaling for show.** 200 recon agents on a single-API wiring task is theater. Match width to the task surface (the tier table), not to impress.
- **Forgetting the approval gate.** Even if the user seems impatient, present the plan and wait. They have context you don't (cost, priority, timing).
- **Reusing this skill on trivial tasks.** A single-file edit doesn't need a workflow.

## Token budget reality

A full deepbuild run scales tokens hard — a default heavy run is moderate; a deep run on a sprawling system is large. That's the cost, and the output quality justifies it for any task taking more than an hour to execute. The `Workflow` engine respects `budget.total` if the user set a `+Nk` directive. For 30-minute tasks, it's overkill — just do them.

## One-line summary

Classify weight → lean `Workflow` fan-out (~8 agents default: 6 archetypes once → dedup → 1 pessimist + 1 batched rater; ~22 only on the explicit word "go deep") → inline live smoke tests → inline sensitive-domain gates → domain-tagged branched plan from surviving failure modes → approval → subagent-driven execution → mandatory deeplearn. Recon/prediction = workflow; touching real things = inline. NEVER 148 agents.
