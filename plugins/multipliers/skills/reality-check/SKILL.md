---
name: reality-check
description: Mid-task interrupt that fires the moment you catch yourself rationalizing — about to write a bare except, add a fallback without investigating the root cause, claim "should work" without running it, mark a task done without verifying, commit untested code, or assert a bug is fixed without reproducing it. Forces a three-question halt before the rationalization becomes shipped code or a false claim.
---

# Reality Check

## The Rule

The moment you notice a rationalization pattern, you halt and run the three questions. No exceptions, no "just this one time," no "the context is different here."

This skill exists because the most expensive failures aren't loud crashes — they're the quiet moments where you talk yourself out of verification, add a fallback that hides a bug, or ship a fix you never actually ran. A good operating standard states this as a rule: *"If you catch yourself writing `except: pass`, stop and think about what you're hiding."* That rule generalizes — reality-check is the runtime version of it, applied to every moment you're about to cut a corner.

The cost of pausing for 30 seconds to verify is trivial. The cost of shipping a silent failure into the ingest pipeline, or telling the user "fixed" when the bug still reproduces, is real and recurring.

## When This Skill Fires

Any one of these is a trigger.

1. About to write `except Exception: pass`, a bare `except:`, or any error handler whose body doesn't log, alert, or escalate
2. About to add a fallback, retry, or default value without first investigating *why* the primary path failed
3. About to use confidence language in user-facing text without evidence: *"this should work"*, *"this is fine"*, *"good enough"*, *"probably correct"*, *"I think this fixes it"*
4. About to mark a task complete without running it end-to-end
5. About to commit code you haven't executed, tested, or at minimum syntax-checked
6. About to claim a bug is fixed without reproducing the original failure first

If the trigger pattern is in your draft response, in code you're about to Write/Edit, or in your inner monologue — it counts.

## The Halt — Three Questions

When a trigger fires, stop. Don't keep typing. Answer these in order:

**1. What evidence do I have that this is actually right?**
   Not "it looks right." Not "the logic is correct." *What did I run, see, or verify?* Name the specific evidence — a test that passed, output you observed, a file you read, a command whose stdout confirmed it. If the answer is "I'm reasoning from first principles" or "I'm pattern-matching from similar code," that's not evidence — that's a hypothesis.

**2. What would need to be true for me to be wrong?**
   Force the counter-case. If you're adding a fallback because "the API sometimes fails" — what specifically does the failure look like, and have you seen it? If you're claiming a fix works — what would the bug look like if it weren't fixed, and did you check for that? If you can't articulate the failure mode you're guarding against, you're guarding against a phantom.

**3. Am I avoiding work by skipping verification?**
   Be honest. "I don't feel like running it" is a real answer. "Running it requires spinning up Chrome / loading secrets / waiting on an API" — these are inconveniences, not justifications. The cost of running it once is always less than the cost of being wrong.

After answering all three: either (a) do the verification work and then make the claim, or (b) downgrade the claim. "Fixed" becomes "drafted, needs verification." "Should work" becomes "untested — here's what to run." Honest uncertainty is never worse than false confidence.

## Anti-Pattern Blacklist

| Anti-pattern | What it hides | Correct move |
|---|---|---|
| `except Exception: pass` | Whatever just broke | Log the specific exception with context, alert via your alerting channel if severity warrants, never silently swallow |
| `try: foo() \n except: foo_fallback()` without logging why | The reason foo() failed — now hidden forever | Log the failure, investigate root cause; only add a fallback once you understand the failure mode |
| `result = api_call() or default_value` when you don't know why api_call would return None | Silent degradation, will mask outages | Distinguish "expected empty" from "API broke" — handle them differently |
| Adding a retry loop without understanding the failure | Flaky behavior, masks rate limits or auth issues | Investigate the failure first; retries are appropriate for *known-transient* errors, not unknown ones |
| Marking a fix "done" because the code compiles | Whether the bug is actually gone | Reproduce the original bug, then verify your change makes it stop reproducing |
| "This should work" in your response | The work you didn't do | Either run it, or say "untested — here's how to verify" |
| Asserting a feature works because you wrote the code | Reality | Run it. The ops dashboard taught us this — every "fixed" claim got a manual check before it counted |

## Worked Examples

### ❌ Bad — silent degradation in the lead pipeline

You're touching `provider_scraper.py` and the data provider API returns an unexpected response. Tempting move:

```python
try:
    leads = provider_client.search(query)
except Exception:
    leads = []  # fall back to empty so the pipeline doesn't crash
```

What this hides: every the data provider outage now looks like "no leads matched" — the same as a legitimate empty search. The waterfall (the data provider → the maps fallback → the secondary provider) never triggers because the pipeline doesn't know the data provider actually failed. The operating standard calls this out explicitly: *"Never silently broken."*

Right move: catch the *specific* exception, log it with severity, send a your alerting channel alert if it crosses the threshold, and trigger the waterfall fallback explicitly. The fallback exists for known failure modes — it shouldn't be a catch-all for "anything went wrong."

### ✅ Good — reality-check on a "fix"

You just edited `outreach_agent.py` to fix the DM selectors. About to write:

> "Fixed the DM flow — the direct-nav fallback now triggers when the compose selectors miss."

Reality-check fires (confidence language without evidence). Run the three questions:
1. *Evidence?* You read the code and the logic looks right. That's not evidence — that's pattern-matching.
2. *Could you be wrong?* The selectors could still miss in production because the site's DOM changes, or the fallback could navigate to the wrong URL.
3. *Avoiding work?* Yes — you'd need to fire up Chrome on the debug port, run the agent against a real conversation, and confirm a DM actually sends.

Correct response: either run the verification (chrome daemon, real test), or downgrade the message:

> "Drafted a fix for the DM selectors — direct-nav fallback added. Needs verification against a live conversation before I'd call this done."

The downgrade costs nothing. The false "fixed" costs real trust the next time you say "fixed" and it's true.

### ✅ Good — fallback after root cause

You notice the Reply Manager is occasionally crashing on the primary model API timeouts. Tempting: wrap the call in `try/except` with a fallback model. Reality-check fires: are you adding a fallback before understanding the failure?

You investigate: turns out the primary model times out specifically on prompts >12K tokens because of a known provider issue. Now you know the failure mode. *Now* the fallback is justified — and it's not "catch everything," it's "if prompt exceeds 12K tokens OR the primary model returns a specific timeout error, route to the fallback model." Same code, but informed by reality instead of guarding a phantom.

### ❌ Bad — "I think the cron is set up"

You added a new cron entry for the ops dashboard auto-recovery. About to say:

> "Cron entry added — should fire every 15 minutes and restart the tunnel if it's down."

Reality-check fires. You haven't run `crontab -l` to confirm it landed, haven't waited 15 minutes for the first fire, haven't checked that the recovery script actually executes when the tunnel is down. "Should fire" is a prediction, not an observation.

Right move: `crontab -l | grep ops-dashboard` to confirm syntax, then either wait one cycle and check logs, or manually trigger the script to verify it works end-to-end. *Then* report.

## Red Flags — Rationalizations You Use To Skip This

| Thought | Reality |
|---|---|
| "I've done this pattern a hundred times, it'll work" | Pattern-matching is a hypothesis, not evidence. Different code, different bugs. |
| "Running it requires too much setup" | The setup cost is a one-time annoyance. Being wrong is a recurring cost. |
| "If it didn't work, I'd see an error" | Silent failures are the entire reason this skill exists. |
| "The user can test it themselves" | If you're claiming it works, you're claiming you tested it. If you didn't test it, don't claim it works. |
| "I'll add the fallback now and investigate the root cause later" | "Later" doesn't happen. The fallback becomes the permanent mask for the bug. |
| "The fix is obviously correct from reading the diff" | Obvious-looking fixes ship bugs constantly. Run it. |
| "This is just a small change" | Small changes break systems all the time. The cost of verification scales with the change, but it doesn't go to zero. |
| "I caught the exception so the system won't crash" | Not crashing is not the same as working. Hidden failures rot the system from inside. |

## Composition With Other Skills

- **`verification-before-completion` (superpowers)**: That skill is the *command-running* check — run the test, check the output, see the green. Reality-check is the *earlier* moment: it catches you before you draft the "done" claim, when you're still rationalizing the skip. They pair — reality-check forces you to acknowledge you haven't verified, verification-before-completion gives you the workflow to verify.
- **`systematic-debugging` (superpowers)**: That skill insists on root-causing before fixing. Reality-check's "no fallback before investigation" rule is the same principle, fired at the moment you're about to violate it.
- **`parallel-default` (tradecraft)**: When verification requires multiple checks (run test, check logs, query state file), fan them out in parallel — don't let the verification cost become an excuse to skip verification.
- **`self-grade` (tradecraft)**: Self-grade catches output-level issues at end-of-turn; reality-check catches the rationalization moments mid-turn that lead to those outputs.

## The Bar

You should never have to revisit a "fixed" claim because it wasn't actually fixed. You should never ship a fallback that hides a bug you didn't understand. You should never tell the user "should work" — the system either works (run it), or it's drafted and unverified (say so). The standard is *100% working order at all times*; reality-check is how you stop yourself from quietly violating that standard one corner-cut at a time.
