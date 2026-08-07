# Deeplearn Runlog

Append-only heartbeat. `deeplearn` writes one line here on **every** invocation — including the
ones where it captured nothing.

That last part is the whole point. Without a heartbeat you cannot tell "the skill ran and found
nothing" apart from "the skill never ran." Those look identical from the outside, and the second
one is what actually happens: procedural end-of-task work is the first thing a model trims under
output pressure. An empty `failures/` directory after weeks of runs is the symptom; this file is
the instrument that detects it.

## Format

```
YYYY-MM-DD HH:MM | <upstream skill> | captured: N entries / N facts / N patterns | one-line summary
```

## Examples

```
2026-06-03 16:45 | deepresearch | captured: 4 entries / 0 facts / 0 patterns | stack additions research
2026-06-03 18:12 | deepbuild | captured: 0 / 0 / 0 | trivial config fix, no new ground
2026-06-11 09:02 | deepbuild | captured: 2 entries / 1 fact / 0 patterns | dashboard panel; hit the template-escaping trap again
```

## Housekeeping

Append-only. Past ~500 lines, archive to `_runlog_YYYY_Q.md` and start a fresh file.

Worth doing occasionally: skim the last 30 lines and count how many read `captured: 0 / 0 / 0`.
A long unbroken run of zeros usually means one of two things — the work genuinely repeated
existing playbooks (good, and a signal a skill may be ready to crystallize), or the harvest bar
has drifted too high and real learnings are being discarded as "nothing new" (bad, and invisible
without this file).

---

<!-- entries below -->
