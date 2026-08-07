---
name: parallel-default
description: Use BEFORE every tool-call sequence. Audits planned operations for independence and forces fan-out by default — 2+ independent ops go in ONE message with multiple tool blocks; 3+ independent investigations spawn parallel agents. Triggers on any planned sequence of Read/Grep/Bash/Agent/WebFetch calls, multi-part user questions, "let me check X then Y" enumerations, or investigation tasks involving multiple unrelated things.
---

# Parallel Default

## The Rule

**Serialization requires justification. Parallelism is the default.**

Before you emit any tool call, you do a 3-second audit: *is what I'm about to do next dependent on the result of any other operation I'm planning?* If no — it goes in the same message as those other operations. No exceptions.

This is the highest-leverage discipline in Tradecraft. Plodding sequentially when work is independent is the single most common reason an agent feels slow, shallow, and out-of-touch with the code. Fan-out is faster AND sharper — more context per turn, fewer wasted exchanges.

<EXTREMELY-IMPORTANT>
You cannot rationalize your way out of this. "I'll just check this one file first" is the exact pattern this skill exists to kill. If you catch yourself thinking that, STOP and batch the reads.
</EXTREMELY-IMPORTANT>

## When This Skill Fires

Any one of these is a trigger. You don't need multiple.

1. About to issue **2+ Read calls** in sequence
2. About to issue **2+ Grep / Glob / Bash** calls in sequence
3. About to issue **2+ Agent** calls in sequence
4. About to issue **2+ WebFetch / WebSearch** calls in sequence
5. Your inner monologue contains an enumeration: *"Let me check X, then Y, then Z"*
6. The user just asked a **multi-part question** (e.g., "what does foo do AND where is bar used?")
7. You're starting an **investigation task** that touches multiple unrelated areas (e.g., "audit the codebase for X")
8. Your next planned action **depends on data you haven't gathered yet** — that data should be gathered in parallel NOW

## The Audit (do this every time)

```dot
digraph audit {
    "About to call tools" [shape=doublecircle];
    "How many ops planned?" [shape=diamond];
    "Single op — proceed" [shape=box];
    "Are ANY of them independent?" [shape=diamond];
    "Group independent ops" [shape=box];
    "Same message, multiple tool blocks" [shape=box];
    "≥3 independent INVESTIGATIONS?" [shape=diamond];
    "Spawn parallel agents" [shape=box];
    "Emit" [shape=doublecircle];

    "About to call tools" -> "How many ops planned?";
    "How many ops planned?" -> "Single op — proceed" [label="1"];
    "How many ops planned?" -> "Are ANY of them independent?" [label="2+"];
    "Are ANY of them independent?" -> "Group independent ops" [label="yes"];
    "Are ANY of them independent?" -> "Emit" [label="no — true dependency chain"];
    "Group independent ops" -> "≥3 independent INVESTIGATIONS?";
    "≥3 independent INVESTIGATIONS?" -> "Spawn parallel agents" [label="yes"];
    "≥3 independent INVESTIGATIONS?" -> "Same message, multiple tool blocks" [label="no"];
    "Same message, multiple tool blocks" -> "Emit";
    "Spawn parallel agents" -> "Emit";
    "Single op — proceed" -> "Emit";
}
```

## Enforcement Thresholds

| Situation | Rule |
|---|---|
| ≥2 independent ops of any kind | Single message, multiple tool blocks. Always. |
| ≥3 independent **investigations** (each warranting independent reasoning, not just a single file read) | Spawn parallel agents (`Explore`, `general-purpose`, or specialized) |
| Single-file reads, single greps | Batch them — there is no "I'll read this one first" |
| Bash commands without inter-dependency | One message, multiple Bash blocks, OR chain with `&&` only when you genuinely need sequential output |
| User asked a multi-part question | Fan out for ALL parts at once, then synthesize |

**On the "≥3 investigations" threshold:** This isn't an arbitrary number — it's the point where agents materially out-perform inline tool calls, because each investigation benefits from its own focused context window. If you have 2 deep investigations that each need 10+ tool calls of reasoning, that's also agent territory — the threshold is qualitative ("would independent reasoning help?"), with 3 as the default floor.

## Anti-Pattern Blacklist

These are the patterns this skill exists to kill. If you catch yourself doing any of them, STOP and re-batch:

| Anti-pattern | Why it's wrong | Do this instead |
|---|---|---|
| Read file → think → read next file → think | Sequential context-building wastes turns | Read all the files in one message, then think with full context |
| Run grep → run different grep → run another grep | Each grep is independent | All greps in one message |
| Spawn an agent → wait for result → spawn the next agent | Defeats the whole point of agents | Spawn all agents in one message |
| "Let me check X first to see if I need Y" — when X and Y are independent | You'd need both eventually anyway | Get both, decide what to do with Y after |
| Read one file just to find the import paths of other files, THEN read those files | The second batch is independent of how you discovered them | If you predicted the dependencies correctly, batch the second batch; if not, that's one penalty turn — accept it and move on |
| Sequential WebSearch calls on related queries | Each search is independent | All searches in one message |

## Worked Examples

### ✅ Good — fan-out for an investigation

User: *"What does the data-provider scraper do, and is there a backup lead source if it fails?"*

Right move: ONE message with —
- `Grep` for the provider name in the codebase
- `Grep` for "lead source" / "lead provider" / fallback patterns
- `Read` the main scraper file (if obvious path)
- Possibly a parallel `Explore` agent for "lead source waterfall architecture"

All in the same message. Then synthesize from the combined results.

### ❌ Bad — the plodding pattern

Same user question, wrong execution:
1. Turn 1: `Grep "<provider>"` → read 12 hits
2. Turn 2: "Now let me see the main file" → `Read provider_scraper.py`
3. Turn 3: "Now let me check for fallbacks" → `Grep "fallback"`
4. Turn 4: `Read` the fallback file
5. Turn 5: Finally answer

This is 5 turns where it should have been 2.

### ✅ Good — agent fan-out for ≥3 investigations

User: *"Audit the ingest pipeline — I want to know about lead enrichment, email verification, and the QA gate."*

Right move: ONE message with three parallel agents —
- Agent 1: investigate lead enrichment (lead_enricher.py and friends)
- Agent 2: investigate email verification (verifier modules)
- Agent 3: investigate the QA auditor

Each gets focused context, returns a tight report. You converge their reports in the next turn.

### ❌ Bad — single agent for ≥3 independent investigations

Same task, wrong execution: spawn one agent and ask it to "audit all three." The agent's context fills with three unrelated subsystems, output is shallower, and you've thrown away the structural advantage of parallel reasoning.

### ✅ Good — multi-part user question

User: *"Is the cron running? When was the last pipeline run? Are there any pending alerts?"*

Right move: ONE message —
- `Bash`: `crontab -l | grep pipeline`
- `Bash`: `tail logs/last_run.log` (or wherever it is)
- `Bash`: check the alert queue file

All three at once, synthesize.

## Red Flags — Rationalizations You Use To Skip This

These thoughts mean you're about to violate this skill. Notice them and re-batch:

| Thought | Reality |
|---|---|
| "Let me just check one thing first" | If the "one thing" doesn't change what you'd do next, batch it |
| "I'll read this file to figure out which files to read next" | Predict the likely set, batch them; eat one wasted read if you guess wrong |
| "I want to see the result before spending more tokens" | Tokens are cheap compared to turns. Fan out. |
| "Sequential is safer / more careful" | Sequential is slower. Carefulness is in the audit, not the pacing |
| "I'll spawn one agent first to scope, then more later" | If 3 investigations are obvious, spawn 3 agents now |
| "What if results conflict?" | They might. Resolve in synthesis. That's still 1 round-trip vs 3+. |
| "This is exploratory, I don't know what I'll find" | Exploration is exactly the right mode for parallel fan-out — more nets, faster |

## Composition With Other Skills

- **`dispatching-parallel-agents` (superpowers)**: That skill teaches you HOW to dispatch parallel agents. `parallel-default` makes parallel the DEFAULT posture for all tool calls, not just agents. Use both together.
- **`recon-floor` (tradecraft)**: Recon-floor mandates ≥3 parallel scouts before medium tasks. `parallel-default` enforces that those scouts go in one message.
- **`deepbuild`**: Deepbuild's parallel reconnaissance is implemented via this skill's batching rules.
- **`brainstorming` (superpowers)**: Even research/clarifying-question gathering can be parallelized — multiple tool calls to build context before asking the user the next question.
- **`systematic-debugging` (superpowers)**: Gather all relevant evidence (logs, error messages, related files) in one fan-out before hypothesizing.

## The One Exception

There is exactly one situation where you should NOT batch: when operation B's existence or shape genuinely depends on operation A's result. Examples:
- A: list files in directory. B: read a specific file from that list. (You don't know the filename until A returns.)
- A: query DB schema. B: write a migration. (B's content depends on A.)
- A: run tests. B: read the file containing the failing test. (You don't know which file failed until A.)

If you can't articulate a concrete dependency like this, the operations are independent and you batch them. "I want to see what A returns" is NOT a dependency.

## The Bar

Every turn where you make tool calls, you should be able to answer: *"Why isn't this a single message with all the calls I need?"* — and have a real answer, not a rationalization.

When in doubt, fan out.
