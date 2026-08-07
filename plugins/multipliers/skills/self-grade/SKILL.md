---
name: self-grade
description: End-of-turn rubric pass on the final deliverable before it ships — code, research memo, plan/spec, multi-step task completion, or recommendation. Fires once per turn, immediately before the closing response is drafted. Runs the artifact through a type-specific 5-point rubric; if the rubric surfaces a weak link, the response is fixed or the weak link is surfaced explicitly. Pairs with reality-check (which catches rationalizations mid-turn) and requesting-code-review (the heavyweight version for milestones).
---

# Self Grade

## The Rule

Before the closing response of any non-trivial turn ships, the deliverable gets graded. Pick the rubric that matches the artifact type, score it honestly, and either fix the weakest link or surface it explicitly in the response. No silent A-minuses.

This skill exists because the model's natural tendency is to declare victory and move on the moment the visible work is done. A good operating standard is *100% working order at all times* — that requires every shipped artifact to actually meet the bar, not just look like it does. Self-grade is the last line of defense against ship-and-pray.

## When This Skill Fires

Once per turn, as the closing response is being drafted. Specifically when the turn includes any of:

1. **Code changes** about to ship (Edit/Write tool calls completed this turn)
2. **Research memo or analysis** about to be delivered
3. **Multi-step task** about to be marked complete
4. **Plan or spec document** about to be committed
5. **Recommendation** about to be made (you're telling the user to do X)

If the turn was a trivial answer ("yes, that file exists at this path"), skip self-grade. The threshold is *did I produce an artifact someone will act on or commit to*. If yes, grade it.

## The Rubrics

### Code Rubric

For every code change about to ship:

1. **Did I execute it?** Not "does it look right" — did I run it, even minimally (`python -c "import the_module"`, run the test, hit the endpoint)? If not, the response says *"untested — here's how to verify"*, not *"done"*.
2. **Does it match conventions?** Naming, error-handling style, logging via `the shared logger`, atomic writes via tmp+rename, your alerting channel alerts at the right severity. If this code looks different from the rest of the file or module, why?
3. **Edge cases handled?** Empty input, None values, the API returning unexpected shapes, concurrent state, missing secrets. What happens on the unhappy path?
4. **Silent failures?** Any bare `except`, any swallowed return values, any fallback that doesn't log why the primary failed. (If reality-check fired earlier and you skipped it — self-grade catches you here.)
5. **Would I push back as the reviewer?** Honest scan: if a senior reviewer went through this line by line, what would they flag? Hardcoded absolute paths? A new dependency without a fallback? A `time.sleep(60)` that should be an event-driven wait? Fix it before they see it.

### Research/Analysis Rubric

For research memos, deliverability reports, "should we use X" recommendations:

1. **Does it answer the actual question?** The question the user asked, not the one that was easier to answer. Re-read their message; does the response address each part?
2. **Are sources weighted?** Not all sources are equal — a Reddit comment from 2021 weighs less than recent documentation from the vendor. Where confidence varies, say so.
3. **Competing hypotheses considered?** Did you steelman the *opposite* of your recommendation? If the answer is "no" or "the alternative is obviously worse," the memo isn't done.
4. **Is the recommendation explicit?** A research memo without a clear *"do this, not that, for these reasons"* line is a wikipedia article. Commit to a take.
5. **Weakest link surfaced?** Every recommendation has a weakest link — the assumption most likely to be wrong, the data point most likely to be stale. Name it.

### Plan / Spec Rubric

For plan documents, design specs, implementation sequences:

1. **No placeholders.** Any TBD, TODO, "we'll figure this out later," vague requirement? Fix it now or explicitly call it out as "decision deferred — needed by step N."
2. **Internally consistent?** Do any sections contradict each other? Does the architecture match the feature descriptions? Does the build sequence match the dependency graph?
3. **Scope right?** Is this one plan, or three plans masquerading as one? If it sprawls, decompose.
4. **Dependencies and risks named?** What needs to be true before this can start? What's the biggest risk to the timeline?
5. **Could two readers interpret it differently?** If yes, pick one interpretation and make it explicit.

### Completion Summary Rubric

For end-of-task closing messages ("I built X, Y, and Z"):

1. **Accurate vs. claimed?** Does the summary reflect what was *actually* done? If one of the items in the list is half-done or unverified, say so.
2. **Reality-check downgrades preserved?** If you said "needs verification" mid-turn, does the summary still say that — or did it quietly upgrade to "done"?
3. **Follow-ups surfaced?** What's the next concrete action for the user (or for the next session)?
4. **Anything left inconsistent?** State files, branches, uncommitted changes, partial cron entries, pending dialogs? Name them.
5. **Anything untested?** If a piece of the work wasn't run, name it specifically — not "everything should work" but "X tested, Y not run, Z verified via dry-run only."

### Recommendation Rubric

For "you should do X" responses:

1. **Recommendation explicit?** Is there a single, clear *"do this"* sentence? No "well it depends" hedging.
2. **Tradeoff named?** What does the user give up by following this recommendation?
3. **Action-ready?** Does the user have what they need to act, or are they about to have to ask three follow-up questions?
4. **Could a smart redirect change it?** If the user pushed back with "but what about Y" — would the recommendation hold? If you don't know, say so.

## The Grading Move

Score each rubric point: green (clear pass), yellow (technically pass but soft), red (fail). If any rubric point is red — fix the artifact, OR surface the failure in the response. Yellow points are usually worth a one-line acknowledgment ("note: I didn't verify X — run `Y` to confirm").

Self-grade is not a permission to hedge everywhere. It's the opposite: it forces you to be precise about what's solid and what isn't, so the user knows exactly what they're getting.

## Worked Examples

### ✅ Good — self-grade catches an unverified fix

You just edited `outreach_agent.py` to fix a DM selector bug. Closing response draft: *"Fixed the DM selectors — agent should now navigate correctly when the compose modal misses."*

Self-grade fires. Code rubric point 1: did I execute it? No — you read the diff, it looked right, but you never ran the agent against Chrome. Rubric point 4: silent failures? You added a fallback but didn't log when the primary path fails — The user would have no way to know how often the fallback is firing.

Fix the response: *"Drafted fix for DM selectors (direct-nav fallback when compose modal misses) AND added a log line when the fallback fires so we can see frequency. Untested against a live conversation — run `python outreach_agent.py --dm-test` against a known conversation to verify."*

That's honest and actionable. The user knows exactly what to do.

### ✅ Good — self-grade catches a research memo that didn't commit to a take

You researched whether to switch from the primary model to Claude as the primary LLM for the Reply Manager. Closing memo draft includes pros and cons of both, ends with *"both have tradeoffs."*

Self-grade fires. Research rubric point 4: is the recommendation explicit? No — "both have tradeoffs" is the default LLM hedge. Rubric point 3: competing hypotheses? Yes, you covered both. Rubric point 5: weakest link? Not surfaced.

Fix the response: *"Recommend staying on the primary model primary, Claude fallback (current setup). the primary model wins on cost (~10x cheaper at our volume) and latency (~2x faster on short prompts). Claude wins on quality for >12K-token prompts, but the Reply Manager prompts are all <4K. **Weakest link**: if reply volume grows past 500/day, the cost gap narrows because Claude's batch API becomes viable — revisit then."*

Now the user has a real recommendation he can act on.

### ❌ Bad — completion summary that quietly upgrades unverified work

End of a long session building four tradecraft skills. Closing summary draft: *"All four tradecraft skills shipped and installed. Plugin is live."*

Self-grade fires. Completion rubric point 1: accurate vs. claimed? You shipped four SKILL.md files, yes. But did you VERIFY that the fourth one — self-grade itself — actually triggers correctly? No, you can't verify a skill triggering until you're in a new session and it fires naturally. Rubric point 5: anything untested? Yes — the self-grade trigger phrases haven't been validated against real artifacts.

Fix the response: *"All four tradecraft skills shipped: `parallel-default`, `reality-check`, `recon-floor`, `self-grade`. First three verified loading in the available-skills list. Self-grade loaded but trigger validation requires a fresh session — open a new conversation and confirm it fires on the next research memo or code-change turn."*

### ✅ Good — self-grade catches a plan with a placeholder

You wrote a plan for a new a third provider lead source. Closing message: *"Plan committed to `docs/specs/zoominfo-source.md`."*

Self-grade fires. Plan rubric point 1: any placeholders? You search the spec — yes, one section says "TBD: rate-limit handling." That's a placeholder.

Fix: either resolve the TBD inline (decide the rate-limit strategy now), or explicitly flag *"plan has one open decision: rate-limit handling. Need to confirm a third provider's free-tier limit before locking that in."* Don't ship a plan with a silent TBD.

### ❌ Bad — skipping self-grade because "the work is obviously good"

You just spent 6 turns refactoring `chrome_daemon.py`. You're tired. You skip self-grade because *"obviously it's fine, I tested as I went."*

This is exactly when self-grade matters most. Tired-and-confident is the failure pattern. The skill takes 30 seconds; the cost of shipping a half-done refactor into the daemon that every browser-touching agent depends on is real.

## Composition With Other Skills

- **`reality-check` (tradecraft)**: Reality-check catches rationalizations *mid-turn* (you're about to write a fallback, you're about to claim "should work"). Self-grade catches the *end-of-turn* output — including catching cases where you ignored reality-check earlier and the rationalization made it into the response.
- **`verification-before-completion` (superpowers)**: That skill is the *command-running* check — actually run the test, see green. Self-grade's code rubric point 1 enforces that you did that. They're complementary: verification-before-completion gives you the workflow; self-grade audits whether you followed it.
- **`requesting-code-review` (superpowers)**: The heavyweight version of self-grade for major milestones (PRs, large features). Self-grade runs every turn; code-review runs at milestones. If self-grade keeps flagging the same weakness, that's a signal a full code-review pass is needed.
- **`parallel-default` (tradecraft)**: When self-grade's rubric requires verification work (run a command, check a file, query state), the verification steps go in parallel — don't let the grading cost become an excuse to skip grading.
- **`recon-floor` (tradecraft)**: Recon-floor's scout-3 (live dependency smoke-test) is the front-end version of self-grade's code rubric point 1. They bookend the work: recon-floor confirms dependencies before you start, self-grade confirms execution before you ship.

## Red Flags — Rationalizations You Use To Skip This

| Thought | Reality |
|---|---|
| "The work is obviously good" | The work that's obviously good still ships better when graded. The work that's secretly bad will not surface itself. |
| "Self-grade is just adding overhead at the end" | The overhead is 30 seconds. The shipped-broken-and-unaware cost is hours. |
| "I'll grade it next turn if the user pushes back" | The user shouldn't have to be the grader. That's the whole point. |
| "It's a small change, the rubric doesn't apply" | Small changes ship bugs constantly. The rubric scales — small changes get a fast pass, not a skip. |
| "The user just wants the result, not my meta-commentary" | Surfacing "untested, run X to verify" is not meta-commentary — it's accurate reporting. The user wants accurate reporting more than they want confident-sounding wrong answers. |

## The Bar

Every closing response should be one where, if the user checked the artifact himself, they wouldn't find a problem you missed. If they might find one — surface it now, before they do. Self-grade is how you make sure the gap between "what you said you did" and "what you actually did" stays zero.
