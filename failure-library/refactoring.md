# the lead pipeline / cold email — failure library

## [2026-06-12] agent-common-send-telegram-needs-shared-on-pythonpath

**Symptom:** `from shared.agent_common import send_telegram` imports fine with `PYTHONPATH=<the monorepo root>`, but calling `send_telegram()` raises `ModuleNotFoundError: No module named 'load_secrets'`.

**Cause:** `shared/agent_common.py` line ~315 does a bare `from load_secrets import get_secret` inside the function — it assumes `shared/` itself is on sys.path, not just the monorepo root.

**Source:** deepbuild 2026-06-12, stack_guardian.sh Telegram alert wiring.

**Branch logic:**
- Any external caller (shell script, cron, plist) using `shared.agent_common` must set `PYTHONPATH="$monorepo:$monorepo/shared"` (both).
- Test the alert path by actually sending one (per CLAUDE.md: check alerts fire, not that the code exists).

**Tags:** lead-pipeline, shared, pythonpath, telegram, imports

## [2026-06-17] dead-system-removal-is-not-just-deletion

**Symptom:** "Rip out the dead cold-email system" looked like `rm go.py lead-pipeline.py Sub_Agents/`. Reality: footprint was ~4x the surface — a second FastAPI dashboard (`pipeline/dashboard/`), 10 cold-email-only `shared/` modules, and live wiring threaded through 6 running services (the telegram bot bot, the ops dashboard, ops_layer constellation, cron_notify, alignable_agent, Recruiting).

**Cause:** A long-lived subsystem grows tendrils into live code. "Operationally dead" (no cron, services canceled) ≠ "safe to delete." The live the telegram bot bot's `/run` command still fired `go.py` as a subprocess; the dashboard + ops_layer read Sub_Agents *data files*; `shared/lead_db.py` was imported by `shared/agent_common.py` (imported by EVERYTHING) — deleting it would cascade-break the ops dashboard+Recruiting+the telegram bot.

**Source:** deepbuild run 2026-06-17 (cold-email removal, 607 files / 141K lines).

**Branch logic:** When asked to delete a "dead" subsystem:
- FIRST: 3 parallel code-explorer tracers for the COMPLETE footprint (repo-wide grep, not just the obvious dir) + classify each ref as delete / edit-live-wiring / shared-keep.
- Before deleting any `shared/` module: grep importers across ALL surviving live dirs; if a KEEP module imports it, keep it (cascade risk) — cost of keeping an unused small module ≈ 0.
- Order: edit live wiring first → delete dead code → blank (not delete) state files that live readers still touch (`overwatch_state.json` → `{}`).
- Smoke-test boot-safety BEFORE editing; compile after EVERY edit; restart + verify each live service after.
- git checkpoint commit before the mass delete.

**Tags:** deletion, dead-code, refactor, load-bearing, cascade, shared-modules, footprint

## [2026-06-17] stale-top-level-claude-md-during-deletion

**Symptom:** Repo's own `CLAUDE.md` described cold-email as the PRIMARY system ("targets 100% working order") while MEMORY.md said it was dead — made dead weight look load-bearing and nearly caused over-caution / wrong calls.

**Cause:** Top-level docs aren't updated when a system dies. During deletion work they actively mislead.

**Source:** deepbuild run 2026-06-17.

**Branch logic:** When MEMORY.md and a repo's CLAUDE.md disagree about what's live, trust the code (grep importers/cron/launchd), not either doc — then fix the stale doc as part of the work.

**Tags:** claude-md, stale-docs, contradiction, ground-truth
