---
name: deepresearch
description: Use whenever the user is trying to understand, decide, or evaluate — not build. Triggers on phrases like "what's the actual…", "should we…", "is X worth it", "why does Y…", "what do we know about…", "is this a good idea", "help me think about…", "research…", "analyze…", "compare…", or any prompt where the deliverable is a decision or thesis rather than code. Forces parallel multi-source recon, competing-hypothesis framing, evidence weighting, and a one-page recommendation memo — instead of a generic LLM-style 5-paragraph essay that hedges everything. Trigger aggressively on any non-trivial strategic, market, technical-decision, or evaluation question. Only skip for trivial factual lookups ("what year did X happen") or questions the user can answer in one search.
---

# Deepresearch

## Why this exists

The default failure mode on research questions: I write a 5-paragraph essay that lists considerations, hedges every claim, and ends with "it depends." That's useless. The user wanted a *decision*, not a balanced overview of the literature.

Deepresearch produces a memo, not an essay. It dispatches parallel agents to gather real evidence from current sources, forces competing hypotheses (so I don't anchor on the obvious answer), weights the evidence honestly, and ends with a recommendation Cory can act on — plus the kill criteria that would change the recommendation later.

It's the opposite of deepbuild. Deepbuild ends in code. Deepresearch ends in a one-page memo and a decision.

## When to use this skill

**Trigger on questions that involve any of:**
- Strategic decisions ("should we pivot…", "should we hire…", "should we drop…")
- Market or competitive analysis ("what are people doing for X", "is the TAM real")
- Technical tradeoff calls ("Postgres vs Supabase for this", "Mistral vs Llama for routing")
- Evaluating a tool, library, vendor, or partner
- Pricing, positioning, or GTM questions
- Anything where the user says "what do you think", "help me figure out", or "is this worth it"
- Post-mortems and "why did X happen" questions
- "Should we" decisions about Cory's businesses (Kashu, cold email, recruiting, Alignable, X, Spartan)

**Skip for:**
- Trivial factual lookups answerable in one search
- Questions where the user clearly wants execution, not a memo (use `/deepbuild` instead)
- Brainstorming new features (use `superpowers:brainstorming` first — that's about generating possibilities, not evaluating them)
- Quick clarifying questions during an active build

**Boundary with `brainstorming`:** brainstorming generates options when you don't know what to build. Deepresearch evaluates options when you have candidates and need to pick. If unsure which applies — does the user have specific options to compare? — deepresearch. Are they exploring the space? — brainstorming.

**Boundary with `deepbuild`:** deepbuild's deliverable is code that runs. Deepresearch's deliverable is a memo with a recommendation. If the user says "do X," it's deepbuild. If they say "should we do X," it's deepresearch.

## The workflow

### Phase 1 — Question sharpening

Most research prompts are vaguer than they look. Before fanning out, restate the question in three forms and confirm with the user which is the real one:

```
You asked: "Should we pivot cold email to LinkedIn DMs?"

I'm reading this three ways:
1. Literal: Is LinkedIn DM a better channel than email for our current ICPs?
2. Decision: Should we *shut down* cold email and *replace* it with LinkedIn DM?
3. Deeper: Is the cold email pipeline structurally broken, or just under-optimized?

Which is the real question? (Or is it some mix — call out what I'm missing.)
```

This 30-second step prevents 80% of research waste. If the user has zero ambiguity in the prompt, skip this phase and proceed.

### Phase 2 — Recon fan-out (parallel agents)

Dispatch in a single message via the `Agent` tool. These eight agents are tuned for *understanding*, not *building* — different from deepbuild's set:

1. **Current-state mapper** — "Map the current landscape of [topic] as of the last 12 months. Fetch recent articles, news, and industry posts via Firecrawl. Report what's changed, who's winning, what's broken. Cite sources with dates."

2. **Adjacent-domain scout** — "What do related fields know about [topic] that this field doesn't? E.g., if researching cold email, look at SMS marketing, paid ads, organic content. Report cross-domain lessons that apply."

3. **Contrarian hunter** — "Find the strongest argument *against* the obvious answer to [question]. Specifically search for skeptics, critics, and failures. The job is not to be balanced — it's to surface the best counter-case. Report top 5 contrarian points with sources."

4. **Numbers agent** — "Find every quantifiable stat relevant to [question]: market size, conversion rates, costs, growth rates, churn, etc. Cite primary sources where possible (not 'one blog estimates'). Flag stats that look made-up or unsourced."

5. **Practitioner-voice agent** — "Search Reddit, Twitter/X, Hacker News, niche forums, and recent podcasts for what *people actually doing this* say about [topic]. Filter out vendor marketing. Report top 5 themes from operators in the trenches."

6. **Historical analog** — "Has this pattern happened before? Find 2-3 historical analogs to [the decision/situation]. What happened? What lessons apply? Report each analog with what it predicts."

7. **Cory-context loader** — "Pull every relevant file from MEMORY.md, the project topic files, and Cory's CLAUDE.md that touches [topic]. What has Cory already decided, tried, or learned? Report findings with file references."

8. **Failure-case scout** — "Where has [this idea / approach / technology] failed publicly? Postmortems, shutdowns, lawsuits, public regrets. Report top 5 failure cases with what went wrong and what we'd need to do differently."

Adjust the agent set for the question — e.g., for a pure technical decision, swap practitioner-voice for a benchmarks agent. For a market question, swap historical analog for a TAM agent. Eight is the floor for substantive questions.

### Phase 3 — Synthesis: known terrain

Collapse all reports into a tight terrain doc in your response:

```
## What we now know
- [Concrete finding from agents, with source]
- ...

## What we don't yet know (and how we'd learn)
- [Gap] — could be resolved by [specific action]
- ...

## Surprises
- [Anything that contradicted the obvious answer]
```

The "Surprises" section is the most valuable part — it forces honest reporting of evidence that broke your prior.

### Phase 4 — Competing hypotheses

Force yourself to write 3-5 *mutually exclusive* theses the evidence could support. Do not pick a winner yet. Format:

```
## Hypothesis A: [One sentence]
Evidence for: [bullets]
Evidence against: [bullets]
What it would mean: [one sentence]

## Hypothesis B: [Different one sentence]
...
```

If you can only think of 2 hypotheses, you haven't pushed hard enough — the second one is usually a strawman. Push for at least 3 real, defensible alternatives. The point of this phase is to break anchoring on the obvious answer.

### Phase 5 — Evidence weighting

For each hypothesis, score the evidence honestly:

```
| Hypothesis | Strong evidence | Moderate | Weak/anecdotal | Contradictory |
|------------|----------------|----------|----------------|---------------|
| A          | 3              | 2        | 1              | 1             |
| B          | 1              | 2        | 4              | 3             |
| C          | 2              | 4        | 1              | 0             |
```

Then — and this is non-negotiable — name **what would change your mind**. For each hypothesis you're leaning toward, write: "I would shift away from this if I saw ___." If you can't name a falsifier, the hypothesis is religion, not analysis.

### Phase 6 — Recommendation memo

This is the deliverable. One page. No 10-paragraph wall. Format exactly:

```markdown
# [Question]

## TL;DR
[One sentence. The recommendation, with confidence level: high / medium / low.]

## The recommendation
[2-3 sentences. What to do, when, by whom.]

## Why (top 3)
1. [Reason with evidence]
2. [Reason with evidence]
3. [Reason with evidence]

## Why not (strongest counter)
[The single best argument against this recommendation. Be honest — if it's strong, say so.]

## What would change this
[Kill criteria. Specific signals that would invalidate the recommendation. E.g., "If conversion rates on the LinkedIn test fall below 0.5% after 200 sends, abandon and return to email."]

## Next move
[One concrete action Cory can take in the next 24-48 hours to act on this or test it cheaply.]
```

That's it. No "in conclusion," no padding, no hedging beyond the explicit confidence level. If the recommendation is "we don't have enough data yet," say so and propose the cheapest experiment to get data.

### Phase 7 — Decision delivery

Present the memo to the user as the final response, with this preamble:

> Memo below. The terrain doc and competing hypotheses are above for reference if you want to dig in. The memo stands on its own — read it first, drill in if it doesn't match your gut.

Then the memo. Then stop. Do not ask "is this what you wanted?" — let the memo speak. If the user wants revisions, they'll say so.

## Composition with other skills

Deepresearch is mostly self-contained but plays well with:

- **`superpowers:dispatching-parallel-agents`** — used in Phase 2
- **`superpowers:brainstorming`** — invoke this BEFORE deepresearch if the user is exploring possibilities rather than evaluating known options
- **`deepbuild`** — common chain: `/deepresearch should we X?` → memo says yes → `/deepbuild build X`
- **Firecrawl skills** — Phase 2 agents will use these heavily for fresh sources

If during research it becomes clear the question is actually a *build* question in disguise, stop the research and hand off to deepbuild. Don't write a memo when the user really just needed implementation.

## Anti-patterns to avoid

- **The 5-paragraph essay.** If the output looks like a college paper with an intro, three body paragraphs, and a conclusion, you've failed. Memos beat essays.
- **Hedging the recommendation.** "It depends on many factors" is a non-answer. Pick a side. State confidence. Name kill criteria.
- **Skipping competing hypotheses.** Going straight from recon to recommendation guarantees anchoring on the obvious answer. The competing-hypotheses phase exists to force a second-look.
- **Padding "What we don't know" with everything imaginable.** Limit to gaps that would actually change the recommendation if filled.
- **Citing "experts say."** Either name the expert and source, or don't cite. "Industry consensus" is a tell that you didn't find a real source.
- **Triggering on build tasks.** If the user said "build" or "implement" or "set up," use deepbuild instead.

## Token budget reality

A full deepresearch run burns 4-6x the tokens of a normal session. That's expected. For Cory's strategic questions about Kashu, cold email, recruiting, or any meaningful decision, it's worth every token. For trivial questions, don't trigger this skill — just answer directly.

## One-line summary

Eight parallel recon agents → terrain doc with surprises → 3+ competing hypotheses → evidence weighting with falsifiers → one-page memo with kill criteria. The deliverable is a decision, not an essay.
