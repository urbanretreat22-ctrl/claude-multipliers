# Claude Multipliers

A Claude Code plugin marketplace with custom skills that layer on top of [Superpowers](https://github.com/anthropics/claude-plugins-official) and [Context7](https://github.com/anthropics/claude-plugins-official) to push Claude from "fluent chatbot" toward "senior engineer who actually goes deep."

Maintained by [@urbanretreat22-ctrl](https://github.com/urbanretreat22-ctrl).

## What's in here

One plugin, `multipliers`, containing two skills:

- **deepbuild** — A workflow for non-trivial implementation tasks. Forces 8 parallel research agents, an adversarial pre-mortem (predict 15 specific failures), live smoke tests of every dependency, and a failure-branched plan — all before any code is written. Execution becomes mechanical instead of improvisational.
- **deepresearch** — The same shape, but for decisions instead of code. Eight agents map the landscape, a contrarian agent surfaces counter-cases, the model writes 3+ competing hypotheses, weighs evidence honestly, and delivers a one-page memo with explicit kill criteria. The output is a decision, not a hedging essay.

## The three-layer stack

These skills are Layer 3 of a stack:

| Layer | What it is | Where it lives |
|-------|------------|----------------|
| 1 | Default Claude Code | Anthropic CLI |
| 2 | Superpowers + Context7 | Official Anthropic plugin marketplace |
| 3 | This repo (and future skills) | Here |

Layer 2 gives Claude structured workflows and current docs. Layer 3 forces Claude to recon deeply, pre-mortem its own plans, and verify before claiming done.

## Install — the one-liner path

Inside Claude Code, install Layer 2 first:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
```

Then add this marketplace and install:

```
/plugin marketplace add urbanretreat22-ctrl/claude-multipliers
/plugin install multipliers@claude-multipliers
/reload-plugins
```

Done. Both skills are live in the current session and every future session.

## Install — the manual path

If you'd rather not use the plugin marketplace:

```bash
git clone https://github.com/urbanretreat22-ctrl/claude-multipliers.git
cp -r claude-multipliers/plugins/multipliers/skills/deepbuild ~/.claude/skills/
cp -r claude-multipliers/plugins/multipliers/skills/deepresearch ~/.claude/skills/
```

Then in Claude Code: `/reload-plugins`.

## How to use

These skills self-trigger when the user's prompt matches the description in each `SKILL.md` frontmatter. You don't normally invoke them by name — Claude reads the descriptions and picks whichever fits the task.

Examples:

- `"build a scraper for the new data source"` &rarr; triggers **deepbuild**
- `"should we switch our email provider?"` &rarr; triggers **deepresearch**
- `"fix this single typo"` &rarr; neither triggers; default Claude handles it

To force-invoke from inside Claude Code: `/deepbuild`, `/deepresearch`.

## Cost

A full deepbuild run burns ~4–6× the tokens of a default session. On the Claude Max plan it's noise. The skills self-gate on trivial tasks, so you won't pay the premium for small edits.

## The thesis

Claude isn't context-bound — it's discipline-bound. The default failure mode on ambitious tasks is shallow recon, premature coding, and pivot-after-pivot. These skills front-load the discovery so execution is mechanical. The model isn't smarter with this stack loaded — it's forced to act like the smartest version of itself.

## License

MIT — use, fork, modify, ship.
