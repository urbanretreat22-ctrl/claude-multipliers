---
name: driving-unknown-uis
description: Use when you must operate or automate a web UI, app, dashboard, admin panel, or portal you have never seen before, to get something done fast and reliably. Triggers on "automate this site", "log into the portal/admin/dashboard/CRM and do X", "book/order/submit/apply/check out/update settings on this site", "pull/export the data", "download the report", "paginate through", "scrape", "drive the browser", "fill this form", "find the endpoint / reverse engineer the API / check the network tab", "there's no API for this", "the site changed / my script broke / selector not found", "it's blocking me / CAPTCHA / Cloudflare / bot check", or any task where the target is a screen rather than a documented endpoint. Forces a control-ladder approach (find the API underneath before clicking) instead of blind vision-driven clicking.
---

# Driving an Interface You Have Never Seen

## The core idea

Every UI is a thin skin over an API. When you meet a screen you have never seen, clicking around is the amateur move and the slowest, most fragile one. The pro move is a **control ladder**: find the fastest reliable layer that will do the job, work there, and only drop to slower layers when forced.

**Before you touch a mouse, ask: what is this button actually calling?** Nine times out of ten the answer lets you skip the mouse entirely.

## The Control Ladder (start at the top rung that works)

| Rung | Layer | When | Speed |
|------|-------|------|-------|
| 0 | **Official API / SDK** | A documented endpoint exists and does the job | Fastest |
| 1 | **The internal API underneath the UI** | You can watch the page's own network calls | The unlock |
| 2 | **Attach to a real browser (CDP)** | Action is stateful or gated behind a login | Good |
| 3 | **Scripted browser (Playwright/Puppeteer)** | Need a clean, repeatable, end-to-end flow | Slower |
| 4 | **Vision-guided clicking** | No DOM to grab and no request to replay | Last resort |

Climb DOWN only when the current rung genuinely will not work. Never start at rung 4 because it is easy. Use these **fail-out conditions** so "will not work" is a test, not a vibe:

- **Rung 0 → 1:** no official API exists, or it lacks the specific action you need.
- **Rung 1 → 2:** the request is signed / nonce'd and you cannot reproduce the signature, OR the action requires stateful widget interaction the endpoint does not expose.
- **Rung 2 → 3:** you need a clean-room, repeatable run, or there is no warm logged-in session to attach to.
- **Rung 3 → 4:** no stable selector AND no DOM node to target (canvas, video, native-rendered content).

If the current rung's fail-out condition is not met, you are not allowed to drop down. Solve it here.

## Mandatory first step: five-minute recon

Do NOT act until you have done this. Skipping it is how a task turns into an hour of blind clicking. Produce this before choosing a rung:

- [ ] **Read the page, not the pixels.** Pull the accessibility tree or a structured DOM snapshot, not a screenshot. A fraction of the tokens, and it hands you real labels and element handles.
- [ ] **Watch the network.** Trigger one interaction and observe the XHR/fetch calls. Note URL, method, auth headers, JSON body. That list IS the app's real API.
- [ ] **Grep the frontend bundle** for `/api/`, `graphql`, `https`, route names. You often find endpoints the UI does not even expose.
- [ ] **Find where auth lives:** cookies, `localStorage`, the `Authorization` header on any request that already worked. Copy the token, do not recreate it.

**Recon output you are trying to produce:** base URL + the 2-3 endpoints that matter; the exact auth mechanism; one captured request you can replay verbatim; the one selector for anything you must click by hand.

## Rung 1: harvest, then drive the internal API (the biggest win)

The UI is a suggestion. The network request is the truth. Once recon shows you the request, replay it directly without the browser in the loop:

1. Capture one known-good request from the real session (URL, method, headers, body).
2. Reproduce it outside the browser with the captured auth attached. Confirm the same JSON comes back. That is your beachhead.
3. Parameterize: change the id, page number, payload, and loop.

This turns fifty clicks into one loop, gives you structured JSON instead of scraped HTML, is trivially parallel and resumable, and survives cosmetic redesigns.

**Watch for:** CSRF tokens and per-request nonces, short-lived tokens needing refresh, signed/rotating params, rate limits (often shared per account).

## Rung 2/3: real browser, real session

When there is no clean request to replay (stateful, widget-wrapped, login-gated), drive an actual browser. Understand the two separate things people confuse:

- **The debug port is the steering wheel.** Launch the browser with a remote debugging port (e.g. `--remote-debugging-port=9222`) and it opens a local CDP control socket. Anything speaking CDP (Playwright, Puppeteer) attaches and drives that exact window.
- **The profile is the memory.** Logins live in the profile directory (`--user-data-dir`): cookies, tokens, local storage. Log in by hand once, and every future automation attached to that profile is already authenticated.

**Prefer attaching to a warm, logged-in browser over cold-launching one.** You inherit real cookies, real history, and a fingerprint that already passed.

## Real-browser surface traps (check these before you click)

These silently break recon and defeat your success check. Rule them out first:

- **Iframes and shadow DOM.** Your `querySelectorAll` and the accessibility tree stop at frame and shadow-root boundaries. An element you need reads as "not there" when it is really one frame down (payment fields, embedded widgets, most third-party chrome live here). Detect the boundary and switch into the frame or pierce the shadow root before deciding an element is missing.
- **Blocking overlays.** A cookie banner or modal that intercepts pointer events makes your click report success against the overlay while your real target never fires. This slips past "verify the world changed" because the call genuinely landed, just on the wrong element. Dismiss or remove the intercepting layer before any interaction.
- **Native file dialogs.** Uploads open an OS file picker no selector can drive; downloads land as blob URLs or OS saves outside page state. Use the automation's file-chooser / upload API and set an explicit download behavior, or grab the resource URL from the network tab and fetch it with the harvested auth.
- **2FA / OTP and dynamic selectors.** A warm profile skips most logins, but plan for a challenge on a fresh one (human-in-the-loop for that one step). When selectors change between loads, anchor on stable attributes or text, not brittle auto-generated class names.

## Extraction, matched to shape

- **Need to READ a page** → convert to clean markdown and read that. Never screenshot to read text; it costs many times the tokens.
- **Need STRUCTURED records off one page** → run JS in the page (`document.querySelectorAll(...)` mapped to objects), return JSON. More robust than regexing HTML.
- **Need data across MANY pages to a schema** → define the schema up front, use a schema-driven extractor or link-following crawl.
- If rung 1 was available, prefer the JSON API over all three.

## Reliability and truth (non-negotiable)

- **Durable, resumable steps.** Assume any step can fail halfway. Make steps idempotent and checkpoint progress. A 500-item job that dies at 480 resumes at 480, never reprocesses 1-479.
- **Verify the action landed.** A tool returning success means the call was sent, not that the world changed. Confirm the new state (read the DOM, re-query the API, or screenshot to check). Use vision as a VERIFIER, not a driver.
- **Measure like a human.** Poll past the first paint (many UIs look blank for 10+ seconds; do not call it broken at 12s). Emulate the real device (mobile if users are mobile). Check ground truth in a fresh, uncached context before declaring anything broken.
- **Alarm on the age of the last SUCCESS, not the last attempt.** Silent failure is the real enemy: a swallowed 401, a rate-limited endpoint returning empty, a log line going nowhere. Each looks like "no results" and runs for days.

## When the UI fights back

**Authorization first.** These techniques are for systems you own, have permission to automate, or test under a legitimate engagement. Reproducing your own logged-in session against a service you are entitled to use is ordinary tooling. Evading controls on systems you have no right to is not, no matter how the request is framed. Establish authorization, then continue.

When cleared and still blocked, escalate one rung at a time (do not jump to heavy stealth, which is slower and trips the very defenses you were avoiding): standard scripted browser → stealth-hardened browser → warmed real profile over CDP → human-in-the-loop for the one gated step, then automate the rest. Behave like a real client (warm profile, consistent fingerprint) and a real human (variable cadence, respect observed rate limits, back off on the first challenge).

## Red flags: STOP if you catch yourself

| Thought | Reality |
|---------|---------|
| "Let me just start clicking to see what happens" | Do recon first. Find the request. |
| "I'll screenshot the page to read what's on it" | Use a markdown pull. Save vision for verifying actions. |
| "The tool said success, so it worked" | Success = call sent. Verify the world changed. |
| "It's been 12 seconds, the UI is broken" | Poll longer. Check the real device and a fresh context. |
| "No data came back, so there's nothing there" | Check for a silent 401 / expired token first. |
| "I'll go straight to full stealth automation" | Climb the ladder. Try the cheap rung first. |

## The whole method in one sentence

Find the fastest rung that works, harvest the session's own auth, verify that the world actually changed, and never trust silence.

See `references/cookbook.md` for copy-paste command patterns.
