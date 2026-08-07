---
name: building-in-an-unfamiliar-platform
description: Use when you are handed a build, setup, or configuration task on a platform, CMS, framework, SaaS admin, or tool you do not already know well, and need to onboard yourself and ship fast. Triggers on "build a site on WordPress / Webflow / Shopify / Wix / [tool]", "set this up in [platform I haven't named before]", "configure X in this admin", "I've never used this before", "get me started on [platform]", "migrate this to [platform]", or any build where the platform is unfamiliar and you would otherwise guess your way through the UI. Forces a skill-driven sequence (frame, learn live, recon the instance, find the machine interface, build, verify, bank the lesson) instead of clicking blind. Pairs with driving-unknown-uis.
---

# Building in a Platform You Have Never Seen

## The core idea

Method gets you moving; skills tell you how. You do not need to know the platform. You need to know which skill knows it, and the order to reach for them. On an unfamiliar platform the failure mode is guessing from stale memory. The fix is: never rely on memory, find the machine interface under the UI, and lean on the skill that already mapped the terrain.

**Process skills set the approach; implementation skills execute. Process runs first, always.** A great frontend built on the wrong scope is still a rebuild.

## The sequence (run it in order)

Do NOT jump to building. Each step gates the next.

### 1. Frame it — before you touch anything
Invoke **brainstorming**, then **writing-plans**. Nail scope: what does "done" mean, what pages/features/data, who maintains it after you, what already exists. Ten minutes here saves a rebuild.

### 2. Learn the platform, live — replace memory with truth
You have not verified this platform's current version, so do not guess its APIs. Use **context7** to pull current, version-correct docs, and **firecrawl** (scrape/search) for the official guide and examples. If a dedicated platform skill exists (shopify-dev, supabase, vercel, etc.), use it. Never write platform-specific code from memory on a platform you have not confirmed.

### 3. Recon THIS specific instance — every install differs
Invoke **deepbuild** / **recon-floor**. Smoke-test what you actually have before building: what version, what theme/config, what plugins or extensions, what auth, and critically **is there an API or CLI**. Write the answers down. Do not assume the generic docs match the instance in front of you.

### 4. Find the machine interface — skip the UI where you can
Most platforms expose a REST/GraphQL API and/or a CLI. This is the control ladder from the **driving-unknown-uis** skill: find the request or command underneath the screen and drive that. It is faster, structured, repeatable, resumable, and survives UI redesigns. Only fall to browser-driving for what genuinely has no API.

### 5. Build it well
Invoke **frontend-design** for interface quality (avoid generic output), **dataviz** for charts, the relevant **domain skill** for platform specifics, and the design/asset tools for imagery. Create content and config through the API/CLI you found in step 4, not by hand-clicking.

### 6. Drive the UI only for the rest
For steps with no API (visual customizers, some plugin settings, builder canvases), use **chrome-devtools-mcp** or **playwright** to drive a real, logged-in browser. Attach to a warm session so the auth is already real. (See driving-unknown-uis for the full ladder and gotchas.)

### 7. Verify and harden — evidence before claims
Invoke **verify** / **run** and **verification-before-completion**: load the real result in a fresh context, mobile emulated, and exercise it (pages render, forms submit, flows complete). Run a11y and performance checks. Then **security-review** the surface: auth, exposed endpoints, credentials, third-party plugins. A rendered page is not a working, safe product.

### 8. Compound the win
Invoke **deeplearn**. Capture what was weird about THIS platform and instance so the next job on it starts ahead.

## The orchestration test

A new task on a platform you do not know? Walk this, top to bottom. Each "no" is the skill you invoke before continuing:

1. Scope clear? No -> **brainstorming** + **writing-plans**.
2. Know the platform's current interface? No -> **context7** + **firecrawl**.
3. Reconned this instance? No -> **deepbuild** / **recon-floor**.
4. Is there an API or CLI underneath? Yes -> script it (skip the UI). No -> drive a real browser.
5. About to call it done? -> **verify** + **security-review**, then **deeplearn**.

## Red flags: STOP if you catch yourself

| Thought | Reality |
|---------|---------|
| "I'll just start clicking around the admin" | Frame and recon first. Find the API. |
| "I know how this platform's API works" | You have not verified the version. Pull live docs via context7. |
| "The docs say X, so this install is X" | Instances differ. Recon the actual one. |
| "I'll build the pages by hand in the UI" | If there's a REST API or CLI, script it instead. |
| "It renders, so it's done" | Exercise it in a fresh context, then security-review. |

## Worked example

See `references/wordpress-cookbook.md` for this sequence applied end to end to "build a site on WordPress, sight unseen," including the REST API and WP-CLI commands that let you build without clicking.

## The whole skill in one sentence

Do not rely on memory for a platform you have not verified: pull the live docs, find the interface under the UI, lean on the skill that already knows the gotchas, and prove it works before you call it done.
