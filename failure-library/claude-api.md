# Claude API / Anthropic SDK — Failure Library

Persistent scar tissue from runs touching the Anthropic SDK, Claude API billing, model routing, prompt caching, and agent SDK usage.

---

## [2026-06-09] sdk-credit-policy-split-interactive-vs-programmatic-2026-06-15

**Symptom:** N/A yet — captured prospectively. Without preparation, programmatic Claude agent runs that worked on subscription auth (Pro $20, Max $100/$200, Team) will start failing or unexpectedly billing to API after June 15, 2026.

**Cause:** Anthropic announced 2026-05-13 (effective 2026-06-15) that subscription Claude usage is now carved into "interactive" (chat at claude.ai or Claude Code interactive) vs "programmatic" (Agent SDK, headless agent runs). Programmatic runs deduct from a monthly SDK credit pool: Pro $20, Max $100/$200, Team $20-100/seat. Going over forces API billing or hard stop, depending on configuration.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Frontier-scout agent (Anthropic gist + opensourceforu coverage of related Stainless acquisition).

**Branch logic:**
- Before June 15, 2026: audit every the monorepo agent that calls Claude. Determine if it's running on subscription auth or API key. If subscription, decide explicitly whether to (a) keep on subscription within the $20-200/mo credit, (b) move to API billing, or (c) route to Gemini/Mistral fallback.
- If a the lead pipeline agent suddenly returns auth/billing errors after June 15: this is the most likely cause. Check the credit pool balance first.
- For high-volume programmatic agents (the ops dashboard, Outreach Command, multi-ICP the lead pipeline runs): default to API billing, not subscription. Subscription credit pool will get burned in days.
- For low-volume interactive-ish agents (the telegram bot, daily summaries): subscription credit pool is fine.

**Tags:** anthropic-sdk, billing, credit-pool, programmatic-vs-interactive, 2026-06-15-deadline, agent-sdk

---

## [2026-06-09] anthropic-acquired-stainless-may-2026

**Symptom:** N/A — opportunity / risk note, not a failure yet.

**Cause:** Anthropic acquired Stainless in May 2026 — the SDK pipeline vendor used across OpenAI, Gemini, Llama, and most of the OpenAPI ecosystem. Likely upstream consolidation of SDK shapes coming. Could affect: typed clients we generate, vendor SDK versioning cadence, model-routing layer that depends on OpenAI-compatible interfaces.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Frontier-scout agent.

**Branch logic:**
- If building a typed service-client generator from OpenAPI specs: watch for Stainless tooling changes; favor the pattern Anthropic blesses going forward.
- If using OpenAI-compatible interface to route between Claude/Gemini/Mistral: monitor whether OpenAI's SDK schema diverges or unifies. If it diverges, the router needs versioned adapters.
- If a downstream vendor SDK suddenly changes shape: check if it's Stainless-generated and whether the upstream migration moved.

**Tags:** anthropic, stainless, sdk-consolidation, openapi, monitoring
