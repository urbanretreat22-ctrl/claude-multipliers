# Claude Multipliers

Custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that layer on top of [Superpowers](https://github.com/anthropics/claude-plugins-official) and [Context7](https://github.com/anthropics/claude-plugins-official) to push Claude from "fluent chatbot" toward "senior engineer who actually goes deep."

Maintained by [@urbanretreat22-ctrl](https://github.com/urbanretreat22-ctrl).

## What's in here

- **`skills/deepbuild/`** — A workflow for non-trivial implementation tasks. Forces 8 parallel research agents, an adversarial pre-mortem, live smoke tests of every dependency, and a failure-branched plan, all before any code is written. Execution becomes mechanical instead of improvisational.
- **`skills/deepresearch/`** — The same shape, but for decisions instead of code. Eight agents map the landscape, a contrarian agent surfaces counter-cases, the model writes 3+ competing hypotheses, weighs evidence honestly, and delivers a one-page memo with explicit kill criteria. The output is a decision, not a hedging essay.

## The three-layer stack

These skills are Layer 3 of a stack:

| Layer | What it is | Where it lives |
|-------|------------|----------------|
| 1 | Default Claude Code | Anthropic CLI |
| 2 | Superpowers + Context7 | Official Anthropic plugin marketplace |
| 3 | These skills (and more) | This repo |

Layer 2 gives Claude structured workflows and current docs. Layer 3 forces Claude to recon deeply, pre-mortem its own plans, and verify before claiming done.

## Install

Inside Claude Code, install Layer 2:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/reload-plugins
```

Then add Layer 3 (the skills in this repo):

```bash
cd ~/.claude/skills
git clone https://github.com/urbanretreat22-ctrl/claude-multipliers.git
# Or copy specific skills:
# cp -r ~/Downloads/claude-multipliers/skills/deepbuild ~/.claude/skills/
# cp -r ~/Downloads/claude-multipliers/skills/deepresearch ~/.claude/skills/
```

In Claude Code, run `/reload-plugins`. Claude will auto-discover the new skills.

## How to use

These skills self-trigger when the user's prompt matches the description in each `SKILL.md` frontmatter. You don't normally invoke them by name — Claude reads the descriptions and invokes whichever fits the task.

Examples:

- `"build a scraper for the new data source"` &rarr; triggers **deepbuild**
- `"should we switch our email provider?"` &rarr; triggers **deepresearch**
- `"what's the fastest way to fix this single typo"` &rarr; neither triggers; default Claude handles it

To force-invoke from inside Claude Code: `/deepbuild`, `/deepresearch`.

## Cost

A full deepbuild run burns ~4–6× the tokens of a default session. On the Claude Max plan it's noise. The skills self-gate on trivial tasks, so you won't pay the premium for small edits.

## The thesis

Claude isn't context-bound — it's discipline-bound. The default failure mode on ambitious tasks is shallow recon, premature coding, and pivot-after-pivot. These skills front-load the discovery so execution is mechanical. The model isn't smarter with this stack loaded — it's forced to act like the smartest version of itself.

## License

MIT — use, fork, modify, ship.
