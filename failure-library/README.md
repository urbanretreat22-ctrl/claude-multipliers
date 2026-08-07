# The Failure Library

Fourteen files of scar tissue. Every entry is a real thing that went wrong, what actually caused
it, and what to do when it happens again.

This is the part of the stack you can't download from anyone else, or rather, you couldn't until
now. What follows is roughly ten months of a working operator's mistakes, sanitized. It's a head
start, not a substitute: the point of `deeplearn` is that your own library overtakes this one.

## What it's for

Two skills read these files at runtime:

- **`deepbuild`**, during its adversarial pre-mortem, reads `failures/<domain>.md` for whatever
  domain the task touches and seeds its failure predictions from real past entries instead of
  imagining generic ones.
- **`deepresearch`**, in Phase 0, reads the relevant domain file before fanning out, because past
  scar tissue is decision-relevant.

And one skill writes to them: **`deeplearn`** appends new entries after every run.

That loop is the whole idea. A generic plugin makes the model act better. A failure library makes
it act better *about your specific stack*, and the gap widens every week you use it.

## Install

These are read by path, so they need to live at `~/.claude/skills/failures/`:

```bash
mkdir -p ~/.claude/skills/failures
cp failure-library/*.md ~/.claude/skills/failures/
```

If you already have a `failures/` directory, merge rather than overwrite, your own entries are
worth more than these.

## The files

| File | What's in it |
|---|---|
| `browser-automation.md` | Chrome/CDP/Playwright/Patchright. Profile lockouts, protocol mismatches, iframe traversal, session cloning, hydration races, harvesting media from the API rather than the DOM. The biggest file, and the one that pays back fastest. |
| `claude-code.md` | Skills, MCP, hooks, subagents, Workflow sizing. Includes the 148-agent blowup and why `cmd \| tail` makes a long-running job unobservable. |
| `misc.md` | The catch-all, and the best browsing. Evidence ranking, auth-rotation races, SSRF that survives a preflight, templated-generation drift, market-sizing skepticism, why a fresh browser context isn't consented. |
| `frontend.md` | Embedded JS in server templates, PDF/flexbox layout, generative-image legibility, and a CSS wildcard rule that broke 33 layouts at once. |
| `ghl.md` | A CRM/funnel platform, treated as the worked example of the three-layer pattern: official API where it's complete, internal API where it isn't, browser only for what neither can do. The specific endpoints are one vendor's; **the layering decision is universal.** |
| `meta-ads.md` | Learning phases, category-level event restrictions, cross-domain cookie attribution, and why per-creative A/B at small spend is reading noise. |
| `google-ads.md` | Offline conversions, bidding thresholds, audience minimums, and one entry on how a folklore belief survives because SEO blogs keep restating it. |
| `google-api.md` | Service accounts, Search Console's silent data drops, Drive uploads that report success while keeping the stale file. |
| `stealth.md` | Anti-detection reality in 2026: what's dead, what correlates, and the counter-intuitive one, heavy stealth actively *hurts* on light-Cloudflare first-party apps you're already logged into. |
| `lead-sourcing.md` | Prospecting, enrichment, ICP-fit scoring, and why a blocklist is whack-a-mole where a classifier isn't. |
| `postgres.md` | Empty string vs NULL, and positional-tuple upserts that drift. Short, but both bite silently. |
| `claude-api.md` | SDK billing model, credit pools, programmatic vs interactive. |
| `reddit.md` | Rate limits, shadowban triggers, and an honest ceiling on what organic outreach can do there. |
| `refactoring.md` | Deleting a "dead" subsystem, which is never just `rm`. Import cascades, live wiring, and docs that lie about what's load-bearing. |

## How to read an entry

Every entry has the same four parts, and the third is the one people skip:

- **Symptom**, what you actually observe. Written so you can pattern-match from the outside.
- **Cause**, the root cause, not the surface error. Frequently the interesting part, because
  the symptom and the cause are often in different systems.
- **Source**, where it came from. Provenance matters: an entry sourced to a live probe is worth
  more than one sourced to a doc.
- **Branch logic**, what to *do* next time. This is the payload. If you read only one field per
  entry, read this one.

## Recurring themes worth knowing before you start

Reading 400KB of failures, a handful of shapes keep reappearing across totally unrelated domains.
They're the closest thing here to general laws:

1. **Silent success is the dominant failure mode.** Uploads that skip, caches that serve stale
   reads, batch endpoints that partially succeed at HTTP 200, gates that no-op, clicks that
   resolve against an unhydrated element. Almost nothing in this library announced itself. Assert
   on the *end state*, never on the operation's own report.

2. **Rank your evidence before concluding.** Provider API > server-side state > persisted artifact
   > rendered DOM > marketing copy on the page. More than one entry here exists because a
   confident conclusion was drawn from the bottom of that list while the top was one call away.

3. **A measurement complaint is not a diagnosis.** "The value isn't passing through" and "it isn't
   being attributed" are different systems that present identically to whoever reports the bug.
   Decode the actual payload before you accept the framing.

4. **Cheap-to-test constraints must be tested before they shape a design.** Concurrency, rate
   limits, page-size caps. One inherited "the service allows one job at a time" capped a pipeline
   at 1/30th of real throughput for weeks. The cost of measuring is minutes.

5. **Two identical "successful" no-ops mean you're being filtered out, not failing.** Stop
   repeating the action. Diff the object against a sibling that works and look for a
   type/kind/classification field.

6. **The thing that makes a test honest is often the thing that makes it lie.** A genuinely fresh
   browser context hasn't accepted the cookie banner, so the baseline cookie is missing and the
   test reports FAIL on a fix that works. When the baseline is absent, the result is
   *inconclusive*, not failed.

## Contributing to your own copy

Don't hand-edit these during a run. Let `deeplearn` write them, it dedupes against what's already
there, formats consistently, and stamps a heartbeat to `_runlog.md` so you can prove it fired.
Hand-editing is for pruning entries that turned out to be wrong, which you should also do.

An entry earns its place if it's **new, specific, and future-useful**. "The API works" is none of
those.
