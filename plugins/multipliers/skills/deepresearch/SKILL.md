---
name: deepresearch
description: Use whenever the user is trying to understand, decide, or evaluate — not build. Triggers on phrases like "what's the actual…", "should we…", "is X worth it", "why does Y…", "what do we know about…", "is this a good idea", "help me think about…", "research…", "analyze…", "compare…", or any prompt where the deliverable is a decision or thesis rather than code. Forces staged, budget-scaled multi-source recon (decompose → fan lenses across facets → dedup → adversarially verify → synthesize), competing-hypothesis framing, evidence weighting, and a one-page recommendation memo — instead of a generic LLM-style 5-paragraph essay that hedges everything. Trigger aggressively on any non-trivial strategic, market, technical-decision, or evaluation question. Only skip for trivial factual lookups ("what year did X happen") or questions the user can answer in one search.
---

# Deepresearch

## Why this exists

The default failure mode on research questions: a 5-paragraph essay that lists considerations, hedges every claim, and ends with "it depends." That's useless. The user wanted a *decision*, not a balanced overview of the literature.

Deepresearch produces a memo, not an essay. It drives a **staged research workflow** — decompose the question into facets, fan a set of research lenses across every facet, dedup the findings, adversarially verify the survivors, then synthesize. It forces competing hypotheses (so you don't anchor on the obvious answer), weights the evidence honestly, and ends with a recommendation the user can act on — plus the kill criteria that would change the recommendation later.

It's the opposite of deepbuild. Deepbuild ends in code. Deepresearch ends in a one-page memo and a decision.

## The shape

The recon engine is a **`Workflow`-driven staged fan-out**: run a small set of research lenses once, dedup, then a **single batched skeptic refutes the load-bearing findings**, then synthesize. The difference vs a flat inline run is the *staging + a verify pass*, not headcount — a handful of lenses with a refute step beats 8 flat agents with no verification. Default is ~7 agents; only the explicit word "go deep" raises it to ~24, hard-capped.

An early version of this skill hit **148 agents / 6.7M tokens on ONE question** by multiplying `facets × lenses` and refuting every finding 1:1. That's the anti-pattern the tier table below exists to kill.

**Why this may call `Workflow`:** the `Workflow` tool requires explicit user opt-in. *A user-invoked skill whose instructions tell you to call `Workflow` is itself valid opt-in* (per the tool's own rules). Phase 2 below is that instruction.

## When to use this skill

**Trigger on questions that involve any of:**
- Strategic decisions ("should we pivot…", "should we hire…", "should we drop…")
- Market or competitive analysis ("what are people doing for X", "is the TAM real")
- Technical tradeoff calls ("Postgres vs managed service for this", "which model for routing")
- Evaluating a tool, library, vendor, or partner
- Pricing, positioning, or GTM questions
- Anything where the user says "what do you think", "help me figure out", or "is this worth it"
- Post-mortems and "why did X happen" questions

**Skip for:**
- Trivial factual lookups answerable in one search
- Questions where the user clearly wants execution, not a memo (use `deepbuild` instead)
- Brainstorming new features (use `superpowers:brainstorming` first — that's about generating possibilities, not evaluating them)
- Quick clarifying questions during an active build

**Boundary with `brainstorming`:** brainstorming generates options when you don't know what to build. Deepresearch evaluates options when you have candidates and need to pick.

**Boundary with `deepbuild`:** if the user says "do X," it's deepbuild. If they say "should we do X," it's deepresearch.

## The workflow

### Phase 0 — Memory + library scan

Before fanning out, read what's already known. This scopes the question and prevents the workflow from re-deriving things already decided.

1. Scan `MEMORY.md` and topic files in your project memory directory for any entry touching the topic.
2. Read the relevant domain failure library if one exists: `~/.claude/skills/failures/<domain>.md`. Past scar tissue is decision-relevant.
3. If memory already says "decided X on date Y" and the question is asking about X, surface that immediately and ask if this is a re-evaluation or new context — don't burn a workflow to re-derive an existing decision.

Output: a 2–4 line "what we already know going in" block. This becomes the `knownTerrain` arg passed into the workflow so the fan-out agents don't re-discover it.

### Phase 1 — Question sharpening

Most research prompts are vaguer than they look. Before fanning out, restate the question in three forms and confirm which is the real one:

```
You asked: "Should we pivot cold email to LinkedIn DMs?"

I'm reading this three ways:
1. Literal: Is LinkedIn DM a better channel than email for our current ICPs?
2. Decision: Should we *shut down* cold email and *replace* it with LinkedIn DM?
3. Deeper: Is the cold email pipeline structurally broken, or just under-optimized?

Which is the real question? (Or is it some mix — call out what I'm missing.)
```

This 30-second step prevents 80% of research waste. If the user has zero ambiguity in the prompt, skip this phase and proceed.

### Phase 2 — Staged recon fan-out (the `Workflow` call)

Launch a `Workflow` that runs four stages: **decompose → discover (lens × facet) → verify → synthesize.** Pass the sharpened question and the Phase 0 known-terrain in as `args`. The workflow returns structured, deduped, verified findings plus a synthesis draft; *you* (the main loop) then write the hypotheses and memo (Phases 3–6) — keep that judgment in the conversation where the user can see it.

**Fan-out is SMALL by default and bounded always.** Discovery runs the lens set **once**; verification is a **single batched skeptic** (two for deep) over only the load-bearing findings — never one agent per finding.

| Signal | Discovery | Verify | ~Total agents |
|---|---|---|---|
| Default decision question | ~5 lenses, NO facet split | 1 batched skeptic over the top ~8 findings | **~7** |
| Explicit "go deep" / "be exhaustive" / high stakes | 4 facets × 5 lenses ≈ 20 | 2 batched skeptics over the top ~16 | **~24** |

Hard rules: **never** spawn one agent per finding; **never** auto-escalate on token budget (deep tier is opt-in by *word* only); cap total at ~25 unless the user explicitly asks for a bigger sweep. If discovery returns 100 findings you still verify only the strongest ~8–16, in a batch.

**Reference script** (adapt the lenses to the question — these are the research-tuned set, distinct from deepbuild's build-tuned set):

```js
export const meta = {
  name: 'deepresearch-recon',
  description: 'Lean staged research: discover (lenses, once) → dedup → ONE batched skeptic over the load-bearing findings → synthesize',
  phases: [{ title: 'Discover' }, { title: 'Verify' }, { title: 'Synthesize' }],
}

// args = { question, knownTerrain, tier }  (tier: 'default' | 'exhaustive')
// Defensive: in some harness paths `args` arrives as a JSON STRING, not an object —
// then `args.question` is undefined and every lens researches the literal "undefined".
// Parse if it's a string, and GUARD before fanning out (a null topic once burned 98 agents).
const A = (typeof args === 'string') ? JSON.parse(args || '{}') : (args || {})
const Q = A.question
const KNOWN = A.knownTerrain || '(none supplied)'
const DEEP = A.tier === 'exhaustive'   // EXPLICIT word only — NEVER auto-escalate on budget
if (!Q || String(Q).trim().length < 10 || String(Q).includes('undefined')) {
  throw new Error('deepresearch: no valid question bound in args — aborting BEFORE fan-out. Pass args as {question, knownTerrain, tier} or embed Q as a constant.')
}

// 5 core lenses. Deep gets breadth from FACETS, not from more lenses. Swap a lens per
// question type (technical → benchmarks; market → TAM; library → Context7 current-state).
const LENSES = [
  { key:'current-state', p:(q,f)=>`Map the current landscape of "${q}" over the last 12 months (web search + fetch). What changed, who's winning, what broke. Cite sources WITH DATES.${f}` },
  { key:'contrarian',    p:(q,f)=>`Strongest argument AGAINST the obvious answer to "${q}". Hunt skeptics, critics, public failures — the best counter-case, not balance. Top 5 with sources.${f}` },
  { key:'numbers',       p:(q,f)=>`Every quantifiable stat relevant to "${q}": market size, conversion, CAC, churn, margins. Primary sources only. Flag made-up/unsourced stats.${f}` },
  { key:'practitioner',  p:(q,f)=>`Reddit, X, HN, forums, podcasts — what people ACTUALLY DOING "${q}" say. Filter vendor marketing. Top 5 operator themes with links.${f}` },
  { key:'failure-cases', p:(q,f)=>`Where has "${q}" failed publicly? Postmortems, shutdowns, lawsuits, public regrets. Top 5 with what went wrong and what we'd do differently.${f}` },
]

const FINDING = { type:'object', properties:{ findings:{ type:'array', items:{ type:'object', properties:{
  claim:{type:'string'}, evidence:{type:'string'}, source:{type:'string'},
  strength:{type:'string', enum:['strong','moderate','weak']}
}, required:['claim','source','strength'] } } }, required:['findings'] }

// Discover: DEFAULT runs the 5 lenses once on Q (≈5 agents, NO facet multiply).
// DEEP splits Q into 4 facets first, then lens × facet (≈20). That's the only multiply, and only on the explicit word.
phase('Discover')
let facetSuffixes = ['']
if (DEEP) {
  const fc = await agent(`Break "${Q}" into 4 distinct, non-overlapping sub-questions. Already known (don't re-ask): ${KNOWN}`,
    { phase:'Discover', schema:{ type:'object', properties:{ facets:{type:'array', items:{type:'string'}} }, required:['facets'] } })
  facetSuffixes = (fc.facets || []).slice(0, 4).map(f => `\n\nFocus ONLY on this facet: "${f}"`)
}
const raw = (await parallel(
  facetSuffixes.flatMap(fx => LENSES.map(lens => () =>
    agent(`${lens.p(Q, fx)}\n\nAssume already-established (don't re-verify): ${KNOWN}`,
      { label: lens.key, phase:'Discover', schema:FINDING })
  ))
)).filter(Boolean).flatMap(r => r.findings)

// Dedup (plain code, 0 agents).
const seen = new Set()
const deduped = raw.filter(f => { const k = f.claim.slice(0,70).toLowerCase(); if (seen.has(k)) return false; seen.add(k); return true })

// Shortlist the LOAD-BEARING findings to verify — strongest first, capped. NOT one agent per finding.
const rank = { strong:0, moderate:1, weak:2 }
const TOPN = DEEP ? 16 : 8
const toCheck = [...deduped].sort((a,b)=>(rank[a.strength]??3)-(rank[b.strength]??3)).slice(0, TOPN)

// Verify: ONE batched skeptic (two for deep) refutes the whole shortlist in a single call.
phase('Verify')
const PANEL = DEEP ? 2 : 1
const VLIST = { type:'object', properties:{ verdicts:{ type:'array', items:{ type:'object', properties:{
  idx:{type:'integer'}, holds:{type:'boolean'}, why:{type:'string'}
}, required:['idx','holds'] } } }, required:['verdicts'] }
const panels = (await parallel(Array.from({length: PANEL}, (_, p) => () =>
  agent(`You are a skeptic. For EACH numbered claim, decide if it holds. Set holds=false ONLY if the source is weak/vendor-authored/anecdotal or you can independently see it's wrong — do NOT reject a well-sourced claim just to seem critical. One verdict per idx.\n\n` +
    toCheck.map((f,i)=>`[${i}] (${f.strength}) ${f.claim}\n    src: ${f.source}`).join('\n'),
    { label:`verify-panel-${p}`, phase:'Verify', schema:VLIST })
))).filter(Boolean)

// Merge. KEY RULE: a finding is killed ONLY if a panel ACTIVELY voted holds=false.
// If verify errored / returned nothing (e.g. session limit), nothing is killed — findings
// stay UNVERIFIED, never falsely "refuted". A token limit must not masquerade as refutation.
const kill = {}
panels.forEach(pl => (pl.verdicts||[]).forEach(v => { if (v.holds === false) kill[v.idx] = (kill[v.idx]||0)+1 }))
const killedIdx = new Set(Object.keys(kill).filter(i => kill[i] > PANEL/2).map(Number))
const killedClaims = new Set([...killedIdx].map(i => toCheck[i].claim))
const survivors = deduped.filter(f => !killedClaims.has(f.claim))
const killed = [...killedIdx].map(i => ({ ...toCheck[i], why: (panels.flatMap(p=>p.verdicts||[]).find(v=>v.idx===i)||{}).why }))

// Synthesize — resilient: if it throws, the main loop still has `survivors` to hand-synthesize.
phase('Synthesize')
let synth = null
try {
  synth = await agent(
    `Synthesize these findings into a terrain brief for "${Q}". Return (1) "known" — what we now know, each w/ source; (2) "gaps" — unknowns + cheapest way to learn them; (3) "surprises" — findings that contradict the obvious answer.\n` +
    JSON.stringify(survivors.slice(0, 40), null, 2),
    { phase:'Synthesize', schema:{ type:'object', properties:{
      known:{type:'array', items:{type:'string'}}, gaps:{type:'array', items:{type:'string'}}, surprises:{type:'array', items:{type:'string'}}
    }, required:['known','gaps','surprises'] } })
} catch (e) { log(`synth failed (${e.message}) — returning survivors for hand-synthesis in the main loop`) }

return { synth, survivors, killed, counts: { raw: raw.length, deduped: deduped.length, checked: toCheck.length, killed: killed.length } }
```

Read the returned `synth` + `survivors` + `killed`. The `killed` list (claims that didn't survive refutation) is decision-relevant — it's the stuff a lazy take would have cited. Carry it into the "Why not" section if any of it was the obvious-but-wrong answer.

If `Workflow` is unavailable, fall back to the inline-`Agent` path: dispatch the lens set once in a single message, then dedup and synthesize by hand. Note in your response that you ran the degraded path.

### Phase 3 — Synthesis: known terrain

```
## What we now know
- [Concrete finding from the workflow, with source]

## What we don't yet know (and how we'd learn)
- [Gap] — could be resolved by [specific action]

## Surprises
- [Anything that contradicted the obvious answer — incl. obvious-but-refuted claims from `killed`]
```

The "Surprises" section is the most valuable part — it forces honest reporting of evidence that broke your prior.

### Phase 4 — Competing hypotheses

Force yourself to write 3-5 *mutually exclusive* theses the surviving evidence could support. Do not pick a winner yet.

```
## Hypothesis A: [One sentence]
Evidence for: [bullets]
Evidence against: [bullets]
What it would mean: [one sentence]

## Hypothesis B: [Different one sentence]
...
```

If you can only think of 2 hypotheses, you haven't pushed hard enough — the second one is usually a strawman. Push for at least 3 real, defensible alternatives.

### Phase 5 — Evidence weighting

For each hypothesis, score the *verified* evidence honestly:

```
| Hypothesis | Strong evidence | Moderate | Weak/anecdotal | Contradictory |
|------------|----------------|----------|----------------|---------------|
| A          | 3              | 2        | 1              | 1             |
```

Use the `strength` field the findings carry, and discount anything that landed in `killed`. Then — non-negotiable — name **what would change your mind**. "I would shift away from this if I saw ___." If you can't name a falsifier, the hypothesis is religion, not analysis.

### Phase 6 — Recommendation memo

This is the deliverable. One page. Format exactly:

```markdown
# [Question]

## TL;DR
[One sentence. The recommendation, with confidence level: high / medium / low.]

## The recommendation
[2-3 sentences. What to do, when, by whom.]

## Why (top 3)
1. [Reason with verified evidence]
2. [Reason with verified evidence]
3. [Reason with verified evidence]

## Why not (strongest counter)
[The single best argument against this recommendation. Be honest — if it's strong, say so.]

## What would change this
[Kill criteria. Specific signals that would invalidate the recommendation.]

## Next move
[One concrete action the user can take in the next 24-48 hours to act on this or test it cheaply.]
```

No "in conclusion," no padding, no hedging beyond the explicit confidence level. If the recommendation is "we don't have enough data yet," say so and propose the cheapest experiment to get data.

### Phase 7 — Decision delivery

> Memo below. Terrain doc and competing hypotheses are above for reference. Ran [N] discovery agents across [F] facets, [D] survived adversarial verification. The memo stands on its own — read it first, drill in if it doesn't match your gut.

Then the memo. Then stop. Do not ask "is this what you wanted?" — let the memo speak.

### Phase 8 — Learning capture (MANDATORY skill invocation)

**This phase is not optional.** After the memo is delivered, you MUST invoke the `deeplearn` skill via the Skill tool.

```
Skill(skill="deeplearn", args="<short summary of what this deepresearch run covered + biggest surprise + any claim that died in verification>")
```

If you skip Phase 8 because you think nothing was captured, you've broken the compounding engine. Run deeplearn; let deeplearn decide.

## Composition with other skills

- **`Workflow` tool** — Phase 2 staged fan-out engine. The skill instructions are the opt-in.
- **`superpowers:dispatching-parallel-agents`** — the conceptual model; the `Workflow` script is the deterministic implementation.
- **`superpowers:brainstorming`** — invoke BEFORE deepresearch if the user is exploring possibilities rather than evaluating known options
- **`deepbuild`** — common chain: `/deepresearch should we X?` → memo says yes → `/deepbuild build X`
- **Firecrawl skills** — discovery-stage agents use these for fresh web sources
- **Context7** — for library/framework/SDK questions, route the current-state lens through Context7 instead (training data is stale on docs)
- **`deeplearn`** — runs automatically after deepresearch

If during research it becomes clear the question is actually a *build* question in disguise, stop and hand off to deepbuild.

## Anti-patterns to avoid

- **The 5-paragraph essay.** If the output looks like a college paper, you've failed. Memos beat essays.
- **Hedging the recommendation.** "It depends on many factors" is a non-answer. Pick a side. State confidence. Name kill criteria.
- **Skipping competing hypotheses.** Going straight from recon to recommendation guarantees anchoring on the obvious answer.
- **Citing claims that died in verification.** If a finding landed in `killed`, it does not get to anchor the recommendation.
- **Scaling for show.** 200 agents on a narrow yes/no question is theater.
- **Citing "experts say."** Either name the expert and source, or don't cite. "Industry consensus" is a tell that you didn't find a real source.
- **Triggering on build tasks.** If the user said "build" or "implement" or "set up," use deepbuild instead.

## Token budget reality

A default run is moderate; an exhaustive run can be large. The `Workflow` engine respects `budget.total` if the user set a `+Nk` directive. For trivial questions, don't trigger this skill — just answer directly.

## One-line summary

Memory + failure-library scan → question sharpening → lean `Workflow` fan-out (~7 agents default: 5 lenses once → dedup → ONE batched skeptic over the top ~8 findings → synth; ~24 only on the explicit word "go deep") → terrain doc with surprises → 3+ competing hypotheses → evidence weighting with falsifiers → one-page memo with kill criteria → mandatory deeplearn capture. The deliverable is a decision, not an essay. NEVER 148 agents.
