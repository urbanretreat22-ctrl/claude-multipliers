---
name: deeplearn
description: Use automatically after every deepbuild or deepresearch run completes — captures what surprised us, what failed, what patterns repeat, and what new failure modes belong in the persistent failure libraries. Also triggers when the user says "what did we learn from that", "capture the learnings", "postmortem this", or "did anything surprising happen". The compounding engine — without it, every deep skill run leaks its learnings; with it, the failure libraries, CLAUDE.md, MEMORY.md, and the skill collection all grow automatically from every run. Skips silently if a run revealed nothing new.
---

# Deeplearn

## Why this exists

Every deepbuild and deepresearch run produces learnings — failures hit, patterns recognized, surprises that contradicted assumptions, recurring task shapes. By default those learnings live only in the transcript and die when the session ends. The deep skills get sharper not at all between runs.

Deeplearn closes the loop. It runs automatically after every deep skill completes, harvests the learnings, and routes them to the right durable storage:

- **Domain failure library** (`~/.claude/skills/failures/<domain>.md`) — so the next deepbuild's adversarial pre-mortem has them pre-known
- **CLAUDE.md / MEMORY.md** — for persistent project facts
- **New skills** — when a pattern has repeated enough to crystallize

After 90 days of consistent use, the failure libraries are scar tissue you can't get anywhere else. Other Claude Code users have generic plugins. You have plugins + libraries built from your specific past mistakes.

## When to use this skill

**Trigger automatically when:**
- A `deepbuild` run completes (after Phase 6 approval, regardless of execution outcome)
- A `deepresearch` run completes (after Phase 7 memo delivered)
- A `recon-floor` run completes if it surfaced anything substantive

**Trigger manually when the user says:**
- "What did we learn from that" / "Capture the learnings" / "Postmortem this"
- "Did anything surprising happen" / "Save this to memory"

**Skip silently when:**
- Run revealed nothing new (no new failures, no new facts, no recurring patterns yet)
- Run was trivial (matched existing playbooks exactly)
- User explicitly says "skip learnings" or "don't capture"

**The bar:** if you can't name something specific to capture, capture nothing. Don't pad with "we successfully shipped the feature" — that's not a learning, that's just success. Learnings are surprises, failures, recurring patterns, and discovered facts.

## The 5-phase capture workflow

### Phase 1 — Harvest

Scan the just-completed run's artifacts for capture-worthy signal:

| Signal type | Where to look |
|---|---|
| New failure modes hit | Run state files, worker logs, branched-plan additions |
| Surprises (broke a prior assumption) | "Surprises" section of the deepresearch terrain doc, Phase 4 smoke test results |
| Project facts | Anything the user confirmed that wasn't in memory: decisions, ownership, blockers |
| Recurring patterns | Compare run shape against the last 3 runs — has this kind of task repeated? |
| Skill candidates | A specific A-to-Z task that completed end-to-end with custom recon |

Produce a structured harvest table:

```
HARVEST
- [failure] meta-ads / "Pixel reverts to BM owner on share — must transfer ownership manually"
- [fact]    vendor  / "Partner confirmed the integration ships Q3 (verbal, Apr 12)"
- [pattern] google-ads / 3rd account setup in 30 days using same wizard flow — crystallize?
- [skill]   none
```

If harvest is empty: print nothing, exit silently.

### Phase 2 — Classify and route

| Item type | Destination | Format |
|---|---|---|
| New failure mode | `~/.claude/skills/failures/<domain>.md` | Append entry: cause, symptom, fix, branch logic |
| New project fact | Topic file in your project memory directory | Update existing file or create new one |
| Major persistent fact | Route through a CLAUDE.md management skill | Skill handles the diff |
| MEMORY.md index entry | Single-line addition (under 200 chars) | Manual edit |
| Recurring pattern (3+ similar runs) | Crystallize a domain skill | Prompt user with "build this skill?" |
| Pattern not yet at 3+ | Note in `~/.claude/skills/patterns/_observed.md` as a watch entry | Append for tracking |

**Domain mapping for failure libraries** — adapt this table to your own stack. The shipped set:

| Domain | File |
|---|---|
| Google Ads | `failures/google-ads.md` |
| Meta Ads / Facebook | `failures/meta-ads.md` |
| CRM / marketing automation | `failures/ghl.md` |
| Lead sourcing / enrichment | `failures/lead-sourcing.md` |
| Chrome / Playwright / browser automation | `failures/browser-automation.md` |
| Stealth / anti-detection | `failures/stealth.md` |
| Postgres / Supabase | `failures/postgres.md` |
| Anthropic SDK / Claude API | `failures/claude-api.md` |
| Claude Code / skills / MCP / hooks | `failures/claude-code.md` |
| Google APIs (Sheets/GSC/Drive/auth) | `failures/google-api.md` |
| Frontend / dashboards / PDF render | `failures/frontend.md` |
| Refactoring / dead-code removal | `failures/refactoring.md` |
| Reddit / community channels | `failures/reddit.md` |
| Anything not fitting | `failures/misc.md` |

Create a new domain file when one accumulates 3+ entries in `misc.md`.

### Phase 3 — Failure library entry format

```markdown
## [YYYY-MM-DD] short-name-in-kebab-case

**Symptom:** What you saw go wrong, in concrete terms.

**Cause:** Root cause, not the surface error.

**Source:** Where this came from — run id or which deep skill surfaced it.

**Branch logic:** What the failure-branched plan should do when this fires next time.
- If happy path: [step]
- If [condition matches]: [fallback step]
- If [worse condition]: [escalation step]

**Tags:** keyword, keyword, keyword (for searchability)
```

Future deepbuild pre-mortems read the relevant file and seed their failure list from past entries.

### Phase 4 — Pattern recognition

After routing the obvious items, check for recurring patterns:

- Compare the current run's task shape against the last 5 runs
- If 3+ runs match a clear shape → flag for skill crystallization

Prompt the user inline:

```
Pattern detected: you've now run end-to-end setup of ad accounts 3x in 30 days.
Each run took ~25 min.

The deepbuild recon for this is now stable enough to crystallize.
Crystallize as a `setup-ad-account` skill? [y/N]
```

Default no. Don't pressure-create skills — only crystallize when the pattern is truly stable. Premature skills become technical debt.

### Phase 5 — Heartbeat runlog + silent finish

**Always write a heartbeat entry** to `~/.claude/skills/failures/_runlog.md`, even when no captures happened. This is the audit trail proving deeplearn fired.

```
YYYY-MM-DD HH:MM | <upstream skill> | captured: N entries / N facts / N patterns | summary
```

Example:
```
2026-06-03 16:45 | deepresearch | captured: 4 entries / 0 facts / 0 patterns | stack additions research
2026-06-03 18:12 | deepbuild | captured: 0 / 0 / 0 | trivial fix, no new ground
```

The runlog is append-only. If it grows past 500 lines, archive to `_runlog_YYYY_Q.md` and start fresh.

**Then, if anything was captured**, print a compact summary:

```
Captured:
- 2 new entries → failures/meta-ads.md, failures/browser-automation.md
- 1 fact      → vendor.md updated
- 1 pattern   → ad-account setup tracked (2/3 occurrences toward crystallization)
```

If nothing was captured beyond the runlog heartbeat, print one line: `deeplearn: no captures (runlog updated)`. This single line is the user's confirmation that the skill fired but the run was genuinely empty — not that it silently no-op'd.

## When deeplearn should refuse to capture

- **Hot takes from a single failed run.** A failure that happened once might be infrastructure flakiness. Failure library gets "happened once" entries; pattern crystallization needs 3+.
- **Speculative facts.** Only capture what was confirmed in the run, not what you inferred. "They might have meant X" — skip. "They confirmed X" — capture.
- **Things already in memory.** Re-check MEMORY.md and topic files before adding. Dedupe is mandatory.
- **Sensitive credentials.** Never write API keys, OAuth tokens, passwords, or secrets-file contents anywhere. If a learning involves a credential, capture only the abstract fact ("OAuth scope X is required for Y") not the value.
- **Negative capability findings from weak evidence.** "Feature X is gone / revoked / closed" written from a UI observation alone is the single most expensive kind of wrong memory — it silently cancels future plans and survives context summaries as fact. Demand a provider-API or server-side check first, and name the falsification test before writing it down.

## Composition with other skills

**Upstream triggers:** `deepresearch` Phase 8 (auto) · `deepbuild` Phase 8 (auto) · `recon-floor` post-run (manual)

**Routes to:** CLAUDE.md management skills, skill-creation skills, direct file appends to `~/.claude/skills/failures/<domain>.md` and project memory files

**Reads from:** run state files, the last 5 runs for pattern detection, existing MEMORY.md and topic files for dedup

## Anti-patterns to avoid

- **Padding.** "We learned that the API works" is not a learning. The bar is *new*, *specific*, *future-useful*.
- **Capturing every failure.** First occurrences may be flakes. Capture on second occurrence unless the cause is unambiguous.
- **Crystallizing too eagerly.** Skills built from 2 runs become technical debt. Wait for 3+ matching runs OR explicit user request.
- **Writing to MEMORY.md directly without route.** Long-form facts go in topic files; MEMORY.md is the index. New entries must be one-line, under ~200 chars.
- **Silent failure of deeplearn itself.** If a route fails, surface that — don't drop learnings on the floor.
- **Capturing personal opinion as fact.** Stick to what the run produced. No editorializing.

## Token budget reality

Deeplearn is cheap. It's a harvest pass over an already-completed run's artifacts, plus a small amount of routing. <1x normal session, often <0.2x. Should never be skipped on cost grounds.

## One-line summary

Auto-fire after every deep skill run → harvest new failures + facts + recurring patterns → route to domain failure libraries, MEMORY.md, CLAUDE.md, skill creation → silent finish unless something was captured. The compounding engine that turns every painful first-time A-to-Z into permanent leverage.
