# Claude Multipliers

Nine Claude Code skills and a 400KB failure library, built to push Claude from "fluent chatbot"
toward "senior engineer who actually goes deep."

Everything here is installable in about a minute. Start with **[the field manual PDF](manual/The-Whole-Stack.pdf)**.
It explains what each piece does, why it exists, and what breaks without it.

Maintained by [@urbanretreat22-ctrl](https://github.com/urbanretreat22-ctrl). MIT.

---

## The thesis

Claude isn't context-bound. It's **discipline-bound**.

The default failure mode on ambitious work isn't that the model lacks knowledge, it's that it
starts coding before it understands the terrain, declares victory before verifying, and forgets
everything it learned the moment the session ends. Those are three separate leaks, and they need
three separate patches.

That's what this repo is:

| Leak | Patch |
|---|---|
| Starts before it understands | **deepbuild / deepresearch / recon-floor.** Front-load the discovery so execution is mechanical |
| Declares victory before verifying | **reality-check / self-grade.** Catch the rationalization before it becomes a false claim |
| Forgets what it learned | **deeplearn + the failure library.** Every run leaves a permanent deposit |

The skills don't make the model smarter. They force it to act like the smartest version of itself,
every time, instead of only when it feels like it.

---

## Install

**Layer 2 first** (this repo assumes it; the deep skills hand work off to these):

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
```

**Then this marketplace:**

```
/plugin marketplace add urbanretreat22-ctrl/claude-multipliers
/plugin install multipliers@claude-multipliers
/reload-plugins
```

**Then the failure library** (read by path at runtime, so it doesn't ship inside the plugin):

```bash
git clone https://github.com/urbanretreat22-ctrl/claude-multipliers.git
mkdir -p ~/.claude/skills/failures ~/.claude/skills/patterns
cp claude-multipliers/failure-library/*.md ~/.claude/skills/failures/
cp claude-multipliers/patterns/_observed.md ~/.claude/skills/patterns/
```

That's it. The skills self-trigger on matching prompts; you don't normally invoke them by name.

<details>
<summary>Manual install, if you'd rather not use the plugin marketplace</summary>

```bash
git clone https://github.com/urbanretreat22-ctrl/claude-multipliers.git
cp -r claude-multipliers/plugins/multipliers/skills/* ~/.claude/skills/
mkdir -p ~/.claude/skills/failures ~/.claude/skills/patterns
cp claude-multipliers/failure-library/*.md ~/.claude/skills/failures/
cp claude-multipliers/patterns/_observed.md ~/.claude/skills/patterns/
```

Then `/reload-plugins` inside Claude Code.
</details>

---

## What's in here

### The three deep skills

**`deepbuild`**, for non-trivial implementation. Classifies task weight, then runs a staged
`Workflow`: ~6 recon archetypes over the task → dedup → one pessimist predicts 15 concrete failure
modes → one batched rater filters them. Then, *inline* (because it touches real credentials and
live systems), it smoke-tests every dependency, runs security gates on sensitive paths, and writes
a plan where every step has explicit branches drawn from surviving failure modes. Approval gate,
then mechanical execution.

**`deepresearch`**, same shape, for decisions instead of code. Five research lenses (current
state, contrarian, numbers, practitioner, failure cases) → dedup → **one batched skeptic tries to
refute the load-bearing findings** → synthesis. Then competing hypotheses, honest evidence
weighting, and a one-page memo with a recommendation, the strongest counter-argument, and explicit
kill criteria. The output is a decision, not a hedging essay.

**`deeplearn`**, the compounding engine. Fires automatically after every deep-skill run, harvests
what surprised us, and routes it to the failure library, project memory, or a new skill. Writes a
heartbeat to `_runlog.md` even when it captures nothing, so you can prove it ran.

### Four tradecraft reflexes

Smaller, always-on, and they fire many times per session rather than once per task.

- **`parallel-default`.** Audits every planned tool sequence for independence. 2+ independent ops go in one message; 3+ independent investigations fan out to agents.
- **`recon-floor`.** The tier below deepbuild. Three parallel scouts (codebase patterns, target-area state, live dependency smoke-test) before any medium-sized change.
- **`reality-check`.** A mid-task interrupt that fires the moment you catch yourself rationalizing: a bare `except`, a fallback added without finding the root cause, a "should work" you never ran.
- **`self-grade`.** An end-of-turn rubric pass on the deliverable before it ships. Fires once, right before the closing response.

### Two field manuals

- **`driving-unknown-uis`.** The control ladder for any UI you've never seen: official API → harvest and replay the internal API underneath → attach to a real logged-in browser → scripted browser → vision, last resort. Per-rung fail-out conditions, surface traps, reliability rules. Ships with a cookbook.
- **`building-in-an-unfamiliar-platform`.** The orchestration for shipping on a platform you don't know: frame → learn live → recon the instance → find the machine interface → build → verify → bank the lesson. Worked end to end on "build a site on WordPress, sight unseen."

### The failure library

Fourteen domain files. Every entry is a real thing that went wrong: symptom, root cause,
provenance, and the branch logic for next time. `deepbuild` seeds its pre-mortem from these;
`deepresearch` reads them in Phase 0; `deeplearn` writes to them.

Browser automation, Claude Code itself, CRM/funnel platforms, Meta and Google ads, Google APIs,
stealth and anti-detection, lead sourcing, Postgres, frontend, refactoring, and a large `misc.md`
that's the best browsing in the repo. See [`failure-library/README.md`](failure-library/README.md)
for the map and the recurring themes.

**This is the part you can't get anywhere else, and it's also the part that's supposed to become
obsolete.** It's a head start on someone else's ten months of mistakes. The point of `deeplearn`
is that your own entries overtake these.

---

## How they fit together

```
                        ┌──────────────────┐
   "should we…?"  ─────▶│   deepresearch   │────┐
                        └──────────────────┘    │
                                                │   ┌───────────┐
                        ┌──────────────────┐    ├──▶│ deeplearn │──┐
   "build X"      ─────▶│    deepbuild     │────┤   └───────────┘  │
                        └──────────────────┘    │                  │
                                 │              │                  ▼
                        (medium) ▼              │        ┌───────────────────┐
                        ┌──────────────────┐    │        │  failure library  │
                        │   recon-floor    │────┘        │  patterns watch   │
                        └──────────────────┘             └───────────────────┘
                                                                   │
   parallel-default ─┐                                             │
   reality-check    ─┼── fire continuously, every turn      seeds the next
   self-grade       ─┘                                      pre-mortem ◀─────┘
```

The loop is the point. Each run deposits into the library; the library sharpens the next run's
pre-mortem; the sharper pre-mortem catches failures earlier. Skip `deeplearn` and you get nine
good skills that never improve.

---

## Cost

A full deepbuild run burns roughly **4-6× the tokens** of a default session. A deep-tier
deepresearch is comparable. On a Max plan that's noise; on metered API billing, know what you're
turning on.

Both skills self-gate on trivial tasks, a typo fix won't trigger a workflow. The tradecraft four
are nearly free. `deeplearn` is under 0.2× a normal session and should never be skipped on cost.

**Guardrails learned the expensive way, now baked into both skills:** never spawn one agent per
finding, never multiply `facets × lenses` on the default tier, never auto-escalate fan-out because
the token budget is large. Escalation is opt-in by *word* ("go deep", "exhaustive"), never by
budget. Hard ceiling ~25 agents. An early version of deepresearch hit **148 agents and 6.7M tokens
on a single question** by violating exactly those three rules; the tier tables exist to make that
unrepeatable.

---

## What this is not

- **Not a replacement for Superpowers.** It layers on top and hands work back to it: `writing-plans`, `subagent-driven-development`, `using-git-worktrees`, `verification-before-completion`.
- **Not vendor-neutral in the failure library.** Some entries name specific platforms because that's where the lesson lives. The *layering decision* in `ghl.md`, official API where it's complete, internal API where it isn't, browser only for what neither can do, generalizes to any SaaS; the endpoint paths don't.
- **Not sanitized of opinion.** These skills take positions: memos beat essays, evidence beats assertion, a compressed score distribution means your scanner has a false-positive floor. Disagree and fork; it's MIT.

---

## License

MIT. Use, fork, modify, ship.
