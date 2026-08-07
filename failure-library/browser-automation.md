# Browser Automation — Failure Library

Persistent scar tissue from deepbuild/deepresearch runs touching Chrome, Patchright/Playwright, CDP, MCP browser servers, persistent profiles, and the monorepo browser stack. Used by deepbuild Phase 3 adversarial pre-mortem to seed failure-mode lists.

---

## [2026-06-09] chrome-136-default-profile-remote-debug-lockout

**Symptom:** Chrome 136+ silently refuses to honor `--remote-debugging-port` or `--remote-debugging-pipe` against the default Chrome user-data-dir. CDP attaches fail with no useful error; `connect_over_cdp()` times out or returns an empty contexts list. The MCP bridge appears to launch Chrome successfully but nothing can attach.

**Cause:** Chrome 136 added a default-profile remote-debug lockout as anti-malware hardening (Selenium docs document the change). Chrome 146 added a native settings toggle to opt out. The fix is to always launch with `--user-data-dir=<dedicated-path>`, never let it fall back to the user's default Chrome profile.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Frontier-scout agent surfaced via Selenium docs.

**Branch logic:**
- If launching Chrome for CDP: ALWAYS pass `--user-data-dir=<dedicated-path>` (e.g., `~/.config/master_chrome_profile/`). Never omit, never point at the default Chrome dir.
- If attach fails silently on Chrome 136+: first check whether `--user-data-dir` was specified and is dedicated. That's the most likely cause before any other debugging.
- If the operator upgraded Chrome and CDP suddenly broke: this is the most likely cause.

**Tags:** chrome, cdp, user-data-dir, version-upgrade, silent-break, mcp-bridge

---

## [2026-06-09] patchright-degraded-on-cloudflare-2026

**Symptom:** Patchright sessions that worked against Cloudflare Bot Manager Pro / Turnstile gates in late 2025 now return 403/challenge pages or get stuck in solve loops. Same site, same code, same proxy. Patches at the source level don't fix it.

**Cause:** Cloudflare added protocol-handshake fingerprinting in 2025 that detects the Playwright middleware in the CDP chain itself — not anything Chrome reports. Patchright is a Playwright fork; the patches address the JS surface, not the middleware-vs-raw-CDP fingerprint. Per Ian L. Paterson's May 2026 benchmark (7 tools × 31 hard targets × 3 runs = 651 verdicts, residential IP): nodriver passed 31/31 with 0 hard blocks; Patchright had 3 hard blocks; Camoufox had 3. browser-use issue #1582 documents the exact regression (thirdweb, whatnot, canadianinsider).

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Frontier-scout + practitioner-voice agents.

**Branch logic:**
- If target is a happy-path SaaS (Apollo, GHL, a sending tool, another SaaS, X): Patchright still works fine. No change.
- If target is Cloudflare Bot Manager Pro / Turnstile / DataDome / Kasada: drop to nodriver (raw WebSocket-to-DevTools, no Playwright middleware in chain). nodriver is the May 2026 benchmark winner on these gates.
- If neither nodriver nor Patchright work: escalate to Camoufox (Firefox + Juggler, off the CDP stack entirely).
- Maintain a "hard-target list" in `stealth_browser.py` that auto-routes to nodriver instead of Patchright as Tier 2.5.

**Tags:** patchright, nodriver, cloudflare, turnstile, protocol-fingerprint, ja4, stealth, benchmark

---

## [2026-06-09] dbsc-dpop-token-binding-kills-api-first

**Symptom:** Bearer tokens harvested from Chrome (via CDP `Network.requestWillBeSent`) work for ~30 minutes when replayed from a Python `requests` session, then start returning 401 even though the JWT exp is still hours away. Or: harvested token works immediately but only from the original Chrome instance — any HTTP client gets 401.

**Cause:** Two converging standards are actively killing token replay across 2025-2026:
1. **Chrome DBSC (Device Bound Session Credentials)** went GA on Windows April 10, 2026. Chrome generates a TPM-bound public/private keypair per session; the private key never leaves the secure enclave. Servers can require periodic short-lived proof signatures tied to the device. Google Workspace started enforcing May 25, 2026. macOS Secure Enclave support shipping next.
2. **DPoP (RFC 9449)** shipped in Spring Security 6.5 (May 2025), Keycloak 26.4 (Sept 2025), Auth0 GA Enterprise (March 2026). FAPI 2.0 mandates it for financial APIs since Feb 2025. Token without the matching private key is useless.

A harvested token replayed from Python can't produce the TPM signature (DBSC) or the proof-of-possession header (DPoP), even when the JWT itself is valid.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Contrarian-hunter agent.

**Branch logic:**
- For services still on classic OAuth bearer tokens (a sending tool V2, Apollo paid plan API, GHL post-V2 OAuth-not-DBSC): token vault still works — ship it.
- For services in Google/Microsoft orbit, anything Cloudflare-fronted, anything consumer-facing inside a major auth ecosystem: API-first thesis has a 12-30 month half-life. Architecture bet should pivot toward warm-browser-pool-with-API-surface as the durable layer (the pattern Skyvern/Browserless/Scrapfly converged on).
- If a target suddenly returns 401 within minutes of a valid token capture: check whether the service has shipped DBSC/DPoP enforcement before debugging the vault.
- Watch for DBSC announcements from Apollo / GHL / a sending tool / Meta. First one to enforce flips the architecture priority and triggers the warm-browser-pool rebuild.

**Tags:** api-first, token-vault, dbsc, dpop, token-binding, architecture-half-life, oauth, sender-constraining

---

## [2026-06-09] chrome-devtools-mcp-v1.2-features-misframed-as-cli

**Symptom:** Easy to assume from third-party summaries that chrome-devtools-mcp v1.2.0 ships two CLI-level capabilities that would let you delete a custom bridge script: `--autoConnect` for profile discovery and "Custom HTTP Header emulation" for token injection. Both framings are misleading; trying to use them as advertised wastes time.

**Cause:** Verified directly against `npx chrome-devtools-mcp@latest --help` and end-to-end testing on 2026-06-09:
1. **`--autoConnect` only discovers chrome-devtools-mcp's OWN managed profile** at `~/.cache/chrome-devtools-mcp/chrome-profile$CHANNEL_SUFFIX`. It does NOT walk custom user-data-dirs like a master profile at `~/.config/master_chrome_profile/` or `pipeline/config/master_chrome_profile/`. For setups where Chrome runs against a hand-managed profile, `--autoConnect` finds nothing useful. Also requires `chrome://inspect/#remote-debugging` to be open in the running Chrome.
2. **`extraHttpHeaders` is NOT a CLI flag.** The only header-related CLI flag is `--wsHeaders`, which only authenticates the MCP-to-Chrome WebSocket connection (not browser requests) and ONLY works with `--wsEndpoint`. The real "Custom HTTP Header emulation" feature is a **runtime parameter on the `emulate` MCP tool** added in v1.1.0: Claude calls `mcp__chrome-master__emulate({extraHttpHeaders: '{"Authorization":"Bearer ..."}'})` and headers ride every browser request from that page until cleared.

**Source:** deepbuild execution 2026-06-09 (browser automation stack upgrades #14 + #39 + #40). Original deepresearch claims earlier the same day overstated CLI surface; the execution verified actual mechanism end-to-end via httpbin echo.

**Branch logic:**
- If considering retiring a custom Chrome launch / MCP bridge script via `--autoConnect`: don't, unless you're moving your profile to `~/.cache/chrome-devtools-mcp/chrome-profile`. Keep the bridge.
- If injecting auth tokens into MCP-driven browser requests: do NOT add a CLI flag to the bridge. Instead, call the `emulate` MCP tool with `extraHttpHeaders` parameter at runtime; pair with `token_vault.auth_header(service)` on the Python side.
- `extraHttpHeaders` persists across navigations until cleared with `extraHttpHeaders=""`. Always clear after use to avoid leaking auth tokens into unrelated requests.
- `--autoConnect` + `categoryExtensions` interop requires Chrome 149+ per `--help`. Older Chrome breaks silently.

**Tags:** mcp, chrome-devtools-mcp, autoConnect, extraHttpHeaders, emulate-tool, vault, runtime-vs-cli, framing-error

---

## [2026-06-09] browser-bind-is-playwright-protocol-not-cdp

**Symptom:** Calling `pw.chromium.connect_over_cdp(endpoint)` against an endpoint returned by `browser.bind()` fails with `Protocol error (Browser.getVersion): undefined`. The WebSocket connects and then immediately disconnects (code=1005). Looks like a CDP version mismatch or stealth detection; it's neither.

**Cause:** `browser.bind()` (added in Playwright 1.59, available in Patchright 1.59+) exposes a **Playwright protocol** endpoint, not a raw Chrome DevTools Protocol endpoint. The two protocols are different wire formats over the same WebSocket transport. `connect_over_cdp` speaks CDP; the bind endpoint speaks Playwright protocol. Must use `pw.chromium.connect(endpoint)` instead — that's the Playwright-protocol client method.

Additional gotchas verified on Patchright 1.60.1:
- `bind()` return value is a **dict** (TypedDict-like) with key `endpoint`, NOT an object with `.wsEndpoint` attribute. Use `result['endpoint']` not `result.wsEndpoint`.
- Endpoint format: `ws://[::1]:<port>/<random-uuid-path>`. The UUID is the auth — endpoints can't be discovered by port-scanning alone.
- Signature: `browser.bind(title: str, *, workspace_dir=None, host=None, port=None)`.
- If you don't pass `port`, an ephemeral port is chosen; pass explicit port to avoid collision with existing Chrome on :9222 / on-demand session on :9333.

**Source:** deepbuild execution 2026-06-09 (POC verifying browser.bind() works against Patchright 1.60). First attempt with `connect_over_cdp` failed with the misleading "Browser.getVersion: undefined" error; switching to `connect()` worked immediately and verified shared state (page URL visible across processes).

**Branch logic:**
- If using `browser.bind()` to share a Chrome instance: consumer code MUST use `pw.chromium.connect(endpoint)`, never `connect_over_cdp`.
- If extracting the endpoint: `result['endpoint']` not `result.wsEndpoint` or `result.endpoint` attribute access — it's a dict.
- If "Browser.getVersion: undefined" appears post-WebSocket-connect on any Playwright/Patchright code: check whether the endpoint came from `bind()` (Playwright protocol) vs `/json/version` discovery (CDP). Wrong protocol client is the most likely cause.
- bind() does NOT help legacy agents using `connect_over_cdp("http://localhost:9222")` — they'd need rewriting to `connect()`. Useful primarily for new code or sharing one launched browser across multiple Playwright clients.

**Tags:** playwright, patchright, browser.bind, connect_over_cdp, playwright-protocol, cdp, version-156-1.59, foot-gun

---

## [2026-06-09] mcp-tool-calls-burn-4x-tokens-vs-cli

**Symptom:** Long browser-automation flows run via MCP tool calls consume far more tokens than the same work driven by a CLI/code path. Sessions hit context limits faster than expected. Cost auditor shows MCP-heavy agents disproportionately expensive.

**Cause:** Each MCP tool call round-trips a full tool result through the model's context. Microsoft measured 114K tokens for an MCP-driven Playwright flow vs 27K tokens for the same flow as CLI code — ~4× token blowup. Anthropic's 2026 "Claude Code Advanced Patterns" canonized the fix: have Claude write code that calls MCP tools (one round-trip) instead of calling each tool individually (N round-trips).

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. MCP-ecosystem agent (Anthropic resource PDF + TrueFoundry analysis).

**Branch logic:**
- For flows ≤ 5 actions: MCP tool calls are fine.
- For flows > 5 actions: have Claude write a Patchright/CDP script that runs in one go and reports results back. The code-execution-over-MCP-tools pattern is the default for any non-trivial browser flow in 2026.
- If a flow hits context limit unexpectedly: audit whether it's MCP-tool-call heavy. Refactor to code execution.
- When designing new agents: default to "write code that uses MCP" over "call MCP tools directly."

**Tags:** mcp, tokens, code-execution, anthropic-patterns, cost, context-limit

---

## [2026-06-11] innertext-applies-css-uppercase-breaks-regex-assertions

**Symptom:** Verifying rendered UI via `browser_evaluate` returning `element.innerText`, a case-sensitive regex like `/Industry/` fails even though the label "Industry" is visibly on screen. Tests report fields missing that are actually present.

**Cause:** Chrome's `innerText` (unlike `textContent`) reflects *rendered* text, which includes CSS `text-transform`. A label styled `text-transform:uppercase` comes back as "INDUSTRY", so a case-sensitive match on the source casing fails. Values without the transform (e.g. a pipeline name) still match, which makes the failure look like a real data bug rather than a test artifact.

**Source:** deepbuild 2026-06-11 (the ops dashboard a partner MRP popup verification, Playwright MCP).

**Branch logic:** When asserting on rendered text from `innerText`:
- Use case-insensitive regex (`/industry/i`) for any label that might be CSS-uppercased.
- Or assert on `textContent` (ignores text-transform) when you need exact source casing.
- A mixed result (values match, labels don't) is the tell that it's a casing artifact, not missing data — don't chase it as a bug.

**Tags:** playwright, mcp, innertext, text-transform, css, verification, false-negative

## [2026-06-15] ghl-survey-fileupload-and-typeahead-automation

**Symptom:** Automating a multi-page GHL survey (the client full app) with chrome-devtools-mcp hit two walls: (a) the file-upload dropzones never appeared in the accessibility snapshot (only StaticText labels), so there was no `<input type=file>` uid to target; (b) `upload_file` rejected the test file path.

**Cause:** (a) GHL uses react-dropzone — the real `<input>` is `display:none` and the dropzone is a div without an a11y role, so it's absent from take_snapshot. (b) chrome-devtools-mcp `upload_file` only accepts paths within the configured workspace roots; `/tmp/...` is denied ("not within any of the configured workspace roots").

**Source:** Live test, a partner MRP full-application walkthrough, 2026-06-15.

**Branch logic (reusable recipe for GHL forms/surveys):**
- File upload: target `upload_file` at the **inner helper-text StaticText uid** that sits inside the dropzone (e.g. the "PNG, GIF, PDF…" hint) — it resolves to the hidden file input and the upload registers. Confirmed working across all 6 fields.
- Put the upload file **inside the workspace root** (e.g. the repo dir), NOT `/tmp`. Generate a labeled placeholder (PIL PNG with "TEST — DO NOT…" text); one file can be reused for every upload slot.
- Upload **bottom-up** when multiple slots are stacked — each successful upload inserts elements and shifts the uids *below* it, so doing the lowest field first keeps the upper uids stable across calls.
- Typeahead/searchable dropdowns (GHL combobox, value ends `-searchbox`): commit a selection with `fill(searchbox, "<query>")` then `press_key ArrowDown` + `press_key Enter`. Plain fill alone does NOT commit the underlying value. ArrowDown+Enter with no query selects the first option (fine for test data).
- Cross-origin iframe (sub.clientdomain.com inside sub.clientdomain.com): can't reach form internals via parent `evaluate_script`; to enumerate dropdown options, open the widget URL standalone in its own tab (same-origin) and read the rendered option nodes.

**Tags:** chrome-devtools-mcp, ghl, file-upload, react-dropzone, upload_file, workspace-root, typeahead, combobox, iframe, survey


## [2026-06-17] ghl-workflow-builder-automation-gotchas

**Symptom:** Building a GHL workflow node-by-node via chrome-devtools-mcp: a Wait action kept inserting BEFORE the existing first action (Email 1) instead of after it; the wait-unit dropdown read "loading" in the a11y snapshot so I couldn't verify it; action-picker snapshots blew past token limits (~60K each); evaluate_script couldn't reach the builder.

**Cause:** GHL's workflow builder is a cross-origin iframe (client-app-automation-workflows.leadconnectorhq.com inside app.gohighlevel.com), NOT a separate list_pages target → parent evaluate_script can't reach it. The on-edge "+" buttons are hover-rendered and not reliably targetable. **CORRECTED MODEL (proven 2026-06-17 by building all 9 nodes via automation):** there are TWO kinds of "Add action" button and they insert in DIFFERENT places — (1) the **in-node "Add action"** (a child button INSIDE a node's a11y subtree) inserts the new action **ABOVE that node** (prepend); (2) the **standalone "Add action"** (sibling of the nodes in the tree, the lower one near END) **appends after**. My original note ("all insert at the TOP") was WRONG — only the in-node-of-the-first-node case looks like "top." The a11y tree also renders some dropdown values as "loading" even when set, and tree ORDER ≠ visual/flow order (trust the `Edge from X to Y` definitions + screenshots, not the order nodes appear in the snapshot).

**Source:** deepbuild/live-build 2026-06-17 (the client MP "2c) Prequal → App Nurture" workflow).

**Branch logic (automating the GHL workflow builder):**
- VERIFY field/dropdown state with **take_screenshot**, not the a11y snapshot — values that read "loading" are often actually set (the Wait unit WAS "minutes").
- **RELIABLE LINEAR BUILD (proven, reverse order):** delete any seed node so the chain is empty, then build the sequence **bottom-up** (last chronological action first). Each new node: click the **CURRENT TOP node's in-node "Add action"** → it prepends ABOVE → becomes the new top. Repeat. After all adds, top→bottom = correct chronological order. Verify each step with the `Edge from X to Y` lines (X=upper id) — NOT snapshot order. This built a 10-node trigger→...→END flow cleanly start to finish.
- **fill_form works on everything in one call** incl. the Quick-compose contenteditable email body and the SMS message body (pass the contenteditable's uid + plain text with `\n`). Massively cuts round-trips vs per-field fills. Use **"Quick compose"** (avoid the rich drag builder). Setting "From Name" REQUIRES a "From Email" or Save fails.
- Wait nodes: click **"For a set period of time"** → fill name + period → click the **Unit** field (the generic showing "loading"/the current unit) → option list (seconds/minutes/hours/days) renders as a sibling generic → click it → screenshot-verify (a11y hides the value) → Save.
- Delete a node: open it → panel **"Delete"** → confirm **"Delete"** in the modal. (Settings toggles like **Stop on response** live in the Settings tab, not the builder.)
- Action-picker snapshots are ~300 lines / ~7K tokens each and renumber every open; the action you want is usually in **"Recent actions"** at the top once used once. Search box exists but you still need a snapshot for its uid.
- COST/FEASIBILITY (revised): a ~10-node build via automation IS doable and reliable with the reverse method, but burns heavy tokens (~6 picker snapshots + per-node config snapshots). Still consider handing a human the copy+spec when token budget matters; automation is the move when you must do it yourself end-to-end.

**Tags:** ghl, gohighlevel, workflow-builder, chrome-devtools-mcp, iframe, node-insertion, a11y-snapshot, screenshot-verify, automation-limit

---

## [2026-06-17] ghl-iframe-cdp-session-clone

**Symptom:** Needed to click a dropdown option inside GHL's workflow-builder. chrome-devtools-mcp couldn't: the builder is a cross-origin iframe so `evaluate_script` (main-frame only) can't reach it; the dropdown options aren't in the a11y tree so `click(uid)` has no target; there's no coordinate-click; arrow-key/typeahead on the open dropdown do nothing. Playwright couldn't attach to the chrome-devtools-mcp Chrome either — it launches with `--remote-debugging-pipe`, not a port, so `connect_over_cdp` has no ws endpoint.

**Cause:** Two stacked walls — (1) cross-origin iframe + non-semantic dropdown = chrome-devtools-mcp blind to the target; (2) the logged-in Chrome is pipe-debugged = unattachable by Playwright.

**Source:** deepbuild "2c) Prequal → App Nurture" the client MP, 2026-06-17.

**Branch logic (clicking un-a11y options in a cross-origin iframe app):**
- First try: `take_snapshot(verbose:true)`, then keyboard, then the iframe's own search box. If options still absent → escalate.
- THE WIN — session-clone into an attachable Chrome and drive with Playwright:
  1. On the same-origin top frame (e.g. app.gohighlevel.com), `evaluate_script` → read `document.cookie` (works because GHL auth cookies access-token-v1/v2, refresh-token-v1/v2, custom-firebase-token are NOT httpOnly) + all `localStorage` (incl `refreshedToken`). Save to a **workspace** path (evaluate_script filePath rejects /tmp), token file, delete after.
  2. Find an attachable Chrome: `curl :9222/json/version`; the chrome-master daemon (port 9222) is attachable (chrome-devtools-mcp's own Chrome is pipe-only). It won't be logged into the target app — that's fine, you transfer the session.
  3. Playwright (python3.12, installed): `connect_over_cdp("http://127.0.0.1:9222")`; `ctx.add_cookies(...)` duplicating each cookie for BOTH parent + iframe domains (`.gohighlevel.com` AND `.leadconnectorhq.com`); `goto(app_root)`; `page.evaluate` set localStorage; `goto(deep_url)`. Builder loads logged-in (GHL is multi-device tolerant → no 2FA, doesn't kick the original session).
  4. Now Playwright drives the cross-origin iframe natively: `fr = next(f for f in page.frames if "<iframe-host>" in f.url)`; `fr.get_by_text(...)`, `fr.evaluate(...)`, scroll virtual lists, click options.
- DON'T: navigate the top frame straight to the iframe URL — GHL's builder SPA needs parent framing and stays blank (10 divs, stuck spinner).
- ALWAYS `rm` the session-token file after (it holds live bearer tokens).

**Tags:** ghl, gohighlevel, cdp, session-clone, cookies, httponly, playwright, connect_over_cdp, cross-origin-iframe, remote-debugging-pipe, chrome-devtools-mcp-limits, 9222

---

## [2026-06-17] chrome-headless-print-to-pdf-subprocess-deadlock

**Symptom:** `subprocess.run([chrome, "--headless", "--print-to-pdf=out.pdf", ...], capture_output=True, timeout=N)` hangs the full N seconds and raises `TimeoutExpired` — **even though the PDF was written correctly within ~1 second**. The same Chrome command run directly from the shell finishes a sending tool.

**Cause:** Two stacked issues. (1) Chrome spawns child processes (crashpad_handler, GPU/network helpers) that **inherit the stdout/stderr pipes** opened by `capture_output=True`. `communicate()` blocks until *all* pipe writers close, not until the main process exits — so it waits for the detached children, hitting the timeout. (2) On Chrome 149 the legacy `--headless` (old) mode hangs on its own; only `--headless=new` reliably renders and exits.

**Source:** deepbuild 2026-06-17, peptide-merchant PDF for a partner. First two runs timed out at 120s/90s; the PDF was already in ~/Downloads each time.

**Branch logic:**
- Happy path: `Popen(cmd, stdout=DEVNULL, stderr=DEVNULL)` (no inherited pipes) + `--headless=new`, then **poll for the output file** (`while not out.exists() or size<1KB: sleep`) and `p.terminate()` once it appears. Don't rely on clean process exit.
- Use a unique `--user-data-dir=$(mktemp -d)` so it never collides with the master-profile Chrome (port 9333/9222) already running.
- If you must capture logs: redirect to files, not pipes.
- macOS has no `timeout` binary — don't reach for it; poll in-code instead.

**Tags:** chrome, headless, print-to-pdf, subprocess, communicate, deadlock, pipe-inherit, headless-new, chrome-149, pdf-generation, macos

---

## [2026-06-18] no-frame-traversal-makes-iframe-ui-fields-invisible

**Symptom:** Driving a complex SaaS UI (GHL page-builder) via the browser stack, fields and buttons "don't exist" / never appear / clicks silently no-op. The recurring "invisible fields" complaint.

**Cause:** The target UI renders inside a nested **cross-origin iframe** (GHL: `page-builder.leadconnectorhq.com`). Top-level `page.click()`/`page.fill()` cannot reach into a cross-origin frame — you must traverse via `frame_locator()`/`content_frame`. **Repo-wide search for `frame_locator`, `content_frame`, `child_frames` = ZERO hits.** The stack has no iframe traversal at all, so every element inside any builder/embed iframe is unreachable **by this stack as written**. **CORRECTION (2026-06-18 deeper pass): this is NOT architectural impossibility.** Current Playwright `content_frame`/`frame_locator` reaches into cross-origin out-of-process iframes (OOPIFs) transparently — no `--disable-web-security`, no flags (that lore is dead). The gap is that our code never traverses frames + races the postmate handshake with fixed sleeps, not that it can't be done. See `drive-ghl-via-backend-or-correctly-built-browser` (ghl.md) and the MCP-iframe entry below. Compounded by: (a) Patchright never injects the GHL builder iframe under automation (0 iframes after 45s, verified 2026-06-01); (b) `stealth_patches.py:138` installs an `HTMLIFrameElement.contentWindow` Proxy that can break a React builder's own iframe introspection — self-inflicted blanking with no instrumentation to detect it.

**Source:** deepresearch 2026-06-18 (GHL UI automation reliability diagnosis). Cross-checked `ghl-funnel-editor.md:49`.

**Branch logic:** Before automating any in-UI action on a SaaS builder:
- Default to the backend API, not the UI (see ghl.md API-first entry). Most "edit in the UI" tasks are a `backend.*` JSON call with a harvested JWT.
- If the UI is unavoidable: first detect iframes (`page.frames`, count + origins). If the target lives in a cross-origin frame, use `frame_locator()` / `content_frame` — top-level locators will always report "invisible."
- For GHL builder specifically: Patchright won't inject the iframe; route through the real **chrome-master MCP / chrome-devtools-mcp** on the master profile (proven to drive it).
- **Gate stealth JS OFF logged-in first-party SaaS UIs** (GHL/Apollo/a sending tool/Meta) — they don't fingerprint mouse curves, and the iframe-proxy/define-property patches are pure downside that can break rendering.

**Tags:** iframe, cross-origin, frame-locator, content-frame, ghl, page-builder, invisible-fields, patchright, stealth-self-sabotage, chrome-master-mcp

---

## [2026-06-18] no-post-action-verification-silent-fill-noop

**Symptom:** A scripted fill/click reports success but the form value never changed; multi-step flows drift because an early step silently no-op'd.

**Cause:** `chrome_session.py` interaction path is fixed `wait_for_timeout(3000/4000/5000)` sleeps then fire-and-forget. `browser_fetcher.click_and_wait()` returns `True` whenever `.click()` didn't throw — it never reads back whether the action took effect. No condition-waits (`wait_for_selector`/`expect(...).to_be_visible()`) in the shared interaction layer, no read-back, no vision check. A sleep that fires before the lazy React tree mounts = "element never appeared"; a dropped fill = false success.

**Source:** deepresearch 2026-06-18 (GHL UI automation reliability diagnosis).

**Branch logic:** Any write action (click/fill/submit) needs: (1) a condition-wait for the element BEFORE acting, not a fixed sleep; (2) a post-action read-back (re-query the value) or vision verify; (3) treat "didn't throw" as NECESSARY not SUFFICIENT for success. The 70-100% reliability zone is the dangerous one — operators stop checking.

**Tags:** verification, read-back, fixed-sleep, condition-wait, click_and_wait, silent-failure, chrome_session

---

## [2026-06-18] documented-stack-modules-missing-from-disk

**Symptom:** Planned a GHL automation fix assuming `ghl_funnel_editor.py`, `vision_verify`, `durable_step`, `token_vault`, `cdp_token_harvester`, and `resilient_click/fill/guarded_goto/wait_for_text` exist (memory + CLAUDE.md + MEMORY.md all describe them as shipped). **All MISSING on disk; git has no record they ever existed.** Only `chrome_session.py` (login/SSO convenience, fixed sleeps, no verify) and `stealth_browser.py` (a content fetcher — 4-tier not 5, no `HARD_TARGET_DOMAINS`) are real.

**Cause:** Likely working-tree-only files lost in the M1→M4 migration (repo the monorepo→personal-backup), or never persisted past the session that "built" them. Memory recorded them as shipped without a git-tracked artifact.

**Source:** deepresearch 2026-06-18. Verified via existence check + `git log --diff-filter=D`.

**Branch logic:** Before planning against any "shipped" browser/GHL module from memory, **verify it exists on disk first** (`ls`/grep for the def). Treat `browser-stack-direction-2026.md`'s "what shipped" list as aspirational until confirmed. The winning primitives that DO exist and are underused: `browser_fetcher.fetch_api()` (authenticated fetch from inside the session), `get_localstorage()` (JWT harvest), `evaluate_stealth()` (raw CDP eval).

**Tags:** phantom-modules, migration-loss, memory-drift, token_vault, vision_verify, durable_step, ghl_funnel_editor, verify-before-plan

---

## [2026-06-18] playwright-mcp-traverses-oopif-iframes-chrome-devtools-mcp-does-not

**Symptom:** Need to snapshot/click elements inside a cross-origin iframe SPA (GHL builder). Which installed MCP browser server actually exposes the inner frame's elements?

**Cause / fact (web-verified):** `@playwright/mcp` builds its AI snapshot **frame-by-frame** and stitches frames with frame-prefixed refs (`[ref=f1s1e2]`, re-enters via `internal:control=enter-frame`) — iframe stitching merged in PR #49, 2025-03-27. So `browser_snapshot` surfaces the cross-origin builder canvas's inner buttons with clickable refs. **chrome-devtools-mcp serializes Puppeteer's single AX-tree snapshot, which does NOT walk OOPIFs** — its iframe fix (#186) covers same-process frames only; cross-origin is **open issue #703 (filed 2025-12-22, no PR).**

**Source:** deepresearch 2026-06-18 (GHL UI automation, deeper external pass).

**Branch logic:** For any cross-origin iframe UI work (GHL builder especially): route through **`@playwright/mcp`** (`browser_snapshot`/`browser_click`), NOT chrome-devtools-mcp. Keep chrome-devtools-mcp for its strength — network/console/perf debugging (e.g. capturing the Tier-0 save XHR). A 2-min live diff (`browser_snapshot` vs `take_snapshot` on a real builder, grep inner canvas elements) settles it empirically before baking into a playbook.

**Tags:** mcp, playwright-mcp, chrome-devtools-mcp, oopif, cross-origin, iframe, snapshot, frame-stitching, ghl-builder

---

## [2026-06-18] networkidle-discouraged-use-semantic-waits

**Symptom:** Flaky automation on SPAs — waits fire too early (element not mounted) or never settle (WebSocket/long-poll keeps the network busy).

**Cause:** Fixed `wait_for_timeout` AND `networkidle` are both wrong for SPAs. Playwright's own docs mark `networkidle` **DISCOURAGED** ("rely on web assertions to assess readiness instead"); there's a Biome lint rule `noPlaywrightNetworkidle`. It never settles under persistent sockets and fires too early for slow APIs.

**Source:** deepresearch 2026-06-18 (iframe-SPA automation frontier).

**Branch logic:** Wait on **application-visible state**: `expect(locator).toBeVisible()` (auto-retry), `locator.waitFor({state})`, or `page.waitForFunction(() => window.__READY__)` for conditions no locator expresses. Use `'load'`/`'domcontentloaded'` for navigation only. Inside lazy iframes: `frameLocator()` auto-waits the frame, then assert a known inner element. For opaque widgets with no nameable target: debounced MutationObserver via `waitForFunction`, timeout-capped. Verify writes with read-back (`toHaveValue`) or vision; wrap action+verify in `expect.toPass({intervals:[1000,2000,5000]})` with idempotency (retried submit double-creates).

**Tags:** networkidle, semantic-wait, expect-locator, lazy-render, mutation-observer, verification, idempotency, toPass

---

## [2026-07-03] populate-and-format-google-sheet-via-corys-logged-in-chrome

**Symptom:** Needed to put 360 rows into a Google Sheet under `<email>` and format it. Two dead ends: (1) chrome-devtools-mcp / playwright-mcp launch their OWN fresh profile — NOT logged into Google (drive.google.com bounced to the marketing page); (2) logging INTO Google through an `--enable-automation` browser trips "this browser may not be secure."

**Cause:** Automation-launched Chrome profiles are clean + flagged. Google blocks login on flagged browsers. The fix is to NOT log in at all — attach to the operator's REAL, already-authenticated Chrome.

**Source:** deepbuild 2026-07-03, partner_pipeline Google Sheets delivery.

**Branch logic (durable recipe for "do X in my Google account via browser"):**
- Find the operator's real logged-in Chrome: probe CDP ports (`curl -s localhost:<port>/json/version`; this session it was **9444** — port varies per session, don't hardcode). Confirm login by listing tabs (`/json`) and looking for a `mail.google.com … <email>` tab.
- Attach with Playwright: `chromium.connect_over_cdp("http://localhost:<port>")`, use `b.contexts[0]` (his session/cookies), `ctx.new_page()`. Do NOT launch a new browser.
- If chrome-devtools-mcp errors "browser already running for …/chrome-profile", it's an orphan holding the profile lock — `pkill -f "chrome-devtools-mcp/chrome-profile"` OR just bypass it and use connect_over_cdp to his real Chrome.
- Create a sheet: `pg.goto("https://sheets.new")`, wait until URL contains `/spreadsheets/d/`.
- **Load data (fast + reliable):** build TSV (tab-sep, strip tabs/newlines from fields) → `subprocess.run(["pbcopy"], input=tsv.encode())` → select A1 via the Name box (`#t-name-box`, Ctrl+A, type "A1", Enter) → `pg.keyboard.press("Meta+v")`. Sheets parses TSV into the grid in ONE paste. (pbcopy + Meta+V works where JS clipboard paste into the canvas grid does not.)
- **Formatting — the grid is a CANVAS** (no DOM for cells/headers, so DOM queries for "column A"/select-all-corner return nothing). But menus, context-menus, and dialogs ARE DOM.
  - Bold header: Name box → "A1:K1" → Enter → click `#bold`.
  - Freeze row 1: click `#docs-view-menu` → `get_by_role("menuitem", name=/Freeze/)` .hover() → `get_by_role("menuitem", name="1 row")`.click().
  - Auto-fit columns: select columns by CLICKING THE HEADER STRIP on the canvas (y≈155 CSS at default zoom): click col-A header, Shift+click col-K header (`keyboard.down("Shift")` around `mouse.click`; note `mouse.click` has NO `modifiers` kwarg), then RIGHT-click the header strip → DOM menu `get_by_text(/Resize column/)` → dialog "Fit to data" → OK. Resize lives ONLY on the header right-click, not the cell right-click.
  - Map screenshot px → CSS px: screenshot is dpr×CSS (dpr=2). Header row ≈ y 155 CSS.

**Tags:** google-sheets, cdp, connect_over_cdp, logged-in-profile, automation-login-block, canvas-grid, pbcopy-paste, tsv, name-box, autofit, freeze, coordinate-click

## [2026-07-06] chrome-headless-screenshot-deadlocks-like-print-to-pdf

**Symptom:** `Google Chrome --headless=new --screenshot=out.png file://...` hung and timed out (2min), same as `--print-to-pdf` does when you wait on process exit / communicate().

**Cause:** Chrome child processes inherit pipes; waiting on clean exit / communicate() deadlocks. Applies to BOTH --screenshot and --print-to-pdf headless output modes.

**Source:** deepbuild run (compliance scorecard renderer) — build_compliance_scorecard.py.

**Branch logic:** Reuse build_peptide_pdf.py's pattern for ALL headless-Chrome file output:
- Popen(cmd, stdout=DEVNULL, stderr=DEVNULL) — do NOT communicate().
- Poll for the OUTPUT FILE to exist with size > 1000 bytes (deadline ~60-90s), small settle sleep, then p.terminate(). Don't rely on exit code.
- For many artifacts: render ONE combined doc (page-break-after per item) in a SINGLE Chrome call instead of N cold-starts (70 cold-starts was the recon-flagged perf risk; one call rendered a 127-page PDF fine).

**Tags:** chrome, headless, screenshot, print-to-pdf, deadlock, subprocess, popen, pdf-render, poll-terminate

## [2026-07-31] react-control-renders-before-hydration-clicks-silently-noop

**Symptom:** Higgsfield's free-gen "Unlimited" toggle (`[role="switch"]`) was present in the DOM with `aria-checked="false"` and would not flip. Six clicks at 1.2s intervals all no-op'd; the zero-spend gate refused and reported `Unlimited not ON`. I concluded the account had lost its unlimited entitlement. **Wrong** — the account was `plan_type: ultimate`, `has_unlim: true` the entire time. Settling ~4-5s before the first click flipped it first try, and `Generate 2` became `Unlimited` (free).

**Cause:** The element renders in the initial paint but React attaches its handler seconds later. Clicks in that dead window hit a real, visible, "stable" element and do nothing. Playwright's actionability checks (visible/enabled/stable) **all pass** during the dead window — they verify layout, not whether a listener exists. So the retry loop burned every attempt before the control was live.

**Source:** manual-learn 2026-07-31, first end-to-end free Higgsfield generation. the operator called it: "sometimes you just need to refresh the window and at the bottom it will populate."

**Branch logic:**
- Never size a retry loop in fixed short intervals against a hydrating SPA. Settle **4s+** before the first click, then re-check state after each attempt with a 3s gap.
- Use `click({force: true})` — a promo modal's backdrop can also intercept, and force skips the interception check that otherwise eats the attempt.
- Add a **reload pass**: if N attempts fail, `reload()` + settle + retry. Cheap, and it clears half-hydrated states.
- **Assert on the state change, not the click.** `click()` resolving is not evidence; re-read `aria-checked` / the button label.
- If a control still won't engage, **check the read-only API for entitlement before concluding the feature is gone** (see misc.md `wrote-unverified-diagnosis-to-memory-as-fact`). DOM state is the weakest evidence available.
- Related: this is the same class as `feedback_measure_like_a_human` (poll past the lazy-load fallback) and `no-post-action-verification-silent-fill-noop` (2026-06-18) — third instance of "the action appeared to succeed and changed nothing."

**Tags:** react, hydration, spa, role-switch, aria-checked, silent-noop, force-click, actionability, playwright, patchright, higgsfield, settle-before-click

## [2026-07-31] clone-a-live-session-across-profiles-via-cdp-instead-of-re-logging-in

**Symptom:** The patchright profile's Clerk session had lapsed (`__client_uat` = `'0'`), so the generator refused with `SESSION EXPIRED — run hf-login.js`, which needs a human to type creds and paste an emailed code. Meanwhile a *different* Chrome profile on the same machine was already logged into the same account.

**Cause:** Sessions are per-profile cookie jars, and the profiles were treated as unrelated. They aren't — the session is transplantable.

**Source:** manual-learn 2026-07-31, Higgsfield free-gen on an the monorepo-owned profile.

**Branch logic (recipe for "profile A is logged in, profile B needs to be"):**
- Read cookies from the logged-in browser over CDP: `connect_over_cdp(...)` → `context.cookies([urls])`. **Playwright/patchright returns DECRYPTED values**, so you never touch Chrome's keychain-encrypted `Cookies` SQLite or its OS-specific encryption (per-browser keychain on macOS, per-profile on Linux, app-bound on modern Windows — the DB-copy approach is not portable, this is).
- Inject into the destination: `launchPersistentContext(destProfile, ...)` → `context.addCookies(cookies)` → navigate → verify **server-side**, not by cookie presence.
- **Skip fingerprint-bound cookies:** `datadome`, `cf_clearance`, `__cf_bm`, `_cfuvid`. They were issued to the source browser's fingerprint; presenting a mismatched token to a differently-fingerprinted profile is worse than arriving with none and letting the edge reissue.
- **Cloning the client token does NOT evict the source session** — you're duplicating one client, not creating a second sign-in that a single-session config would kick out. Confirmed: both profiles stayed live.
- Always **restart-test**: close the context, relaunch, re-check server-side. An in-memory session is not a persisted one; Chrome flushes cookies to disk periodically.
- Verify with the auth provider, e.g. Clerk: `GET clerk.<host>/v1/client` → count `sessions[].status === 'active'`. Cookie presence proves nothing (`__client_uat` always exists; `'0'` = anonymous).

**Tags:** cdp, cookie-transplant, session-clone, clerk, profile-migration, addCookies, decrypted-cookies, keychain, datadome, cf_clearance, restart-test, avoid-hand-login

## [2026-07-31] transient-ui-state-resets-before-submit-and-masks-the-true-cost

**Symptom:** Set Higgsfield's batch pill to `4/4` early in the flow (right after aspect/resolution). The pill read `4/4`, the zero-spend gate read `Unlimited`, the job submitted, came back **free** — and the server record said `batch_size: 1` with exactly one image. It looked like batching worked and was free. It was neither. Moving the batch set to immediately before submit revealed the truth: the button flips to **`Generate 8`** (8 credits). Batch >1 is metered; the "free" result had come from the batch silently resetting to 1.

**Cause:** Not all controls in a settings row have the same persistence. Aspect and resolution persisted across page loads (`already 3:4`, `already 2K`); batch reset to `1/4` every load and got clobbered again between being set and being submitted. A stale read of one control while another had reset produced a coherent, entirely wrong picture — including a *false confirmation* that the expensive option was free.

**Source:** manual-learn 2026-07-31, Higgsfield batch-throughput test.

**Branch logic:**
- **Set cost-affecting controls LAST, immediately before the gate/submit**, and re-run the cost check afterward. Anything that changes price must be in its final state when the price is read.
- **Verify the control's value at submit time, not at set time.** Log it right before the click.
- Treat "it came back free" as evidence about *what was actually submitted*, not about what you configured. Reconcile against server-side params (`batch_size`, resolution) — if the job's params don't match your intent, your settings didn't land, and any cost conclusion from that run is void.
- Distinguish persistent vs transient controls empirically on first contact: reload the page and re-read each one. Assume nothing carries over.
- General: a run that succeeds *cheaply* deserves the same scrutiny as one that fails. A silent downgrade is the failure mode that never announces itself.

**Tags:** transient-state, form-reset, cost-gate, batch, submit-time-verification, false-confirmation, silent-downgrade, higgsfield, server-side-params

## [2026-07-31] patchright-isolated-world-hides-window-globals

**Symptom:** `page.evaluate(() => window.Clerk.session.getToken())` threw `Cannot read properties of undefined (reading 'session')` under patchright, at 5s, 10s, 20s and 30s after load. The identical call works over plain-Playwright CDP against the same site. `document.cookie`, `location.href` and `document.title` all read correctly from the same evaluate, so it looked like a load-timing or dead-session problem. It was neither.

**Cause:** Patchright evaluates in an **isolated execution world** — that is precisely how it avoids the `Runtime.enable` leak that gets plain Playwright fingerprinted. The isolated world shares the DOM and the cookie jar but has its own `window`, so page-authored globals (`window.Clerk`, app stores, SDK handles) are invisible. The stealth property and the scripting capability are the same trade.

**Source:** manual-learn 2026-07-31, building an API-driven Higgsfield generator.

**Branch logic:**
- Expect **DOM yes / page globals no** under patchright. If you need a value a page global exposes, find its persisted form instead: a cookie, `localStorage`, a `<script type="application/json">` blob, or an API you can call directly.
- Auth specifically: Clerk's `__session` cookie **is** the session JWT. `ctx.cookies([url])` returns it decrypted; send it as `Authorization: Bearer <value>`. (Cookie-only auth returned 401 here — the header was required.) Re-read per call; Clerk rotates it about every 60s, so caching breaks long runs.
- Don't "fix" this by switching to plain Playwright for the scripted part — that reintroduces the fingerprint and the write-path 403s (see stealth.md `plain-playwright-403s-only-on-WRITE`).
- Diagnostic that separates the two causes in one shot: read `document.cookie` and `window.<global>` in the SAME evaluate. Cookie present + global undefined = isolated world, not a dead session.

**Tags:** patchright, isolated-world, execution-context, window-globals, clerk, __session, bearer, playwright-differences, stealth-tradeoff

## [2026-07-31] ui-scraped-images-were-thumbnails-not-renders

**Symptom:** A generation pipeline "succeeded" for weeks, saving `.png` files. Three of the first four outputs were actually **WebP at 1920×2571, ~130 KB**, renamed `.png`. The real render is a **true PNG at 1792×2400, ~6 MB** — 45× larger.

**Cause:** The harvester diffed `<img>` src attributes on the page and downloaded whatever new URL appeared. But the app's history rail only ever renders CDN **thumbnail** URLs (`images.higgs.ai/?output=webp&url=..._min`). The full-resolution asset URL is never present in the DOM, so DOM-scraping was **structurally incapable** of ever retrieving it. Nothing errored, because a valid image did download.

**Source:** manual-learn 2026-07-31, Higgsfield. Surfaced by a parallel recon agent comparing file sizes.

**Branch logic:**
- When harvesting media from a web app, get the URL from the **API/job record**, not from the rendered DOM. Galleries serve derivatives (thumbnails, WebP, watermarked, resized) by design.
- **Verify the artifact, not the filename.** Check magic bytes and pixel dimensions against what was requested — a `.png` extension proves nothing. `file`/`sips -g pixelWidth` on one sample would have caught this immediately.
- Treat a suspiciously small output as a failure signal. Requested 1792×2400 and got a 130 KB file = wrong asset, even though it opens fine and looks correct at a glance.
- General shape: this is a **silent downgrade** — the pipeline reports success while delivering a degraded artifact. Same family as `transient-ui-state-resets-before-submit`. Add an assertion on the output's properties, not just its existence.

**Tags:** media-harvest, thumbnails, webp, dom-scraping, cdn-derivatives, silent-downgrade, verify-artifact, magic-bytes, image-dimensions

## [2026-07-31] untested-doctrine-capped-throughput-at-1-30th

**Symptom:** An image pipeline was built around "the service allows one concurrent job." Every design decision followed from it: strictly serial submission, one-at-a-time polling, and a quoted estimate of ~2.5 hours for 30 images. Measured directly: the server runs **~3 jobs simultaneously** (a 4th queues ~3s). Real throughput was 8 images in **91 seconds**. The estimate was wrong by roughly 30×.

**Cause:** The claim originated in a vendor-adjacent doc (`docs/technical-reference.md`), was copied into memory, and became load-bearing without anyone submitting two jobs at once to check. It was never even framed as an assumption — downstream reasoning treated it as a property of the service. A recon agent later tried to *derive* render latency from gaps between submit timestamps, which silently assumed the same unverified concurrency=1 and produced a circular result.

**Source:** manual-learn 2026-07-31, Higgsfield free-generation throughput work.

**Branch logic:**
- **Cheap-to-test constraints must be tested before they shape a design.** Concurrency, rate limits, batch limits and page-size caps are usually one experiment away. The cost of measuring is minutes; the cost of assuming is the entire architecture.
- Watch for **circular inference**: deriving quantity A from observations that presuppose constraint B, when B is the thing in question. If a derivation's premise is the untested claim, the derivation cannot corroborate it.
- The measurement pattern that settles it in one run: fire N requests, poll all ids on a **single timer**, record the wall-clock of every status transition per item. Overlapping non-terminal states = real parallelism. Don't infer from completion order or filename timestamps (the latter are minted from `created_at`, not completion).
- Inherited performance constants deserve the same suspicion as inherited "✅ it's live" status claims. Tag them with how they were established — measured, documented, or assumed.

**Tags:** untested-assumption, concurrency, throughput, doctrine, circular-inference, benchmarking, status-transition-timing, load-bearing-claim

## [2026-07-31] burst-submits-trip-turnstile-which-mimics-a-ban

**Symptom:** After paced submits worked fine, firing 12 back-to-back made **every** subsequent submit return 403 — including a single submit from a freshly launched browser minutes later. Reads (wallet, user, assets) kept working normally. It presented exactly like a fingerprint ban on the write path.

**Cause:** Not a ban and not a rate limit (which would be 429). The response body said so outright: `{"detail":{"error_type":"turnstile_required","message":"Please confirm you are human to continue"}}` — Cloudflare Turnstile. The burst crossed a behavioral threshold and the server began demanding a human-verification token on writes. Because the requirement is sticky and survives new browser sessions, "back off and retry" never clears it, which is what makes it look permanent.

**Source:** manual-learn 2026-07-31, Higgsfield parallel-wave benchmarking.

**Branch logic:**
- **Read the 403 body before diagnosing.** Ban, rate limit, and challenge-required all present as read-ok/write-403. The body distinguishes them; the status code does not.
- **A challenge is cleared by satisfying it, not by waiting.** Run one operation through the real UI, which renders and passes the challenge natively, then resume the automated path. Verified: one UI generation restored API submits immediately.
- Find the safe burst width empirically and stay under it (here: 4 verified safe twice, 12 tripped). Make the automation detect the challenge error, halt, and print the clear-it instructions rather than hammering.
- **CORRECTION 2026-08-01 — the trigger is CUMULATIVE VOLUME, not burst width.** A 66-image production run at the "safe" width of 4 ran clean for **12 waves / ~49 submits / ~18 minutes**, then tripped on wave 13. My original "bursts trip it, waves of 4 are safe" was generalized from one observation and was wrong in the same way the concurrency doctrine was. Budget a rolling window (~50 submits / ~20 min here), and for any run larger than that, **plan for one mid-run challenge-clear instead of being surprised by it**. Two data points from opposite ends (12-at-once, and 49-over-18-min) beat one.
- Make the run resumable (skip artifacts already on disk) so hitting the gate costs only the remaining items.
- On a **shared** account, treat repeatedly tripping human-verification as a real cost to the other user, not just a nuisance to you.

**Tags:** turnstile, cloudflare, 403, challenge-required, burst, rate-limiting, read-write-asymmetry, misdiagnosis, shared-account, resumable

---

## [2026-08-04] getresponsebody-dies-the-moment-you-navigate-away

**Symptom:** `Network.getResponseBody` returned `{'code': -32000, 'message': 'No resource with given identifier found'}` for tRPC responses that had definitely been received — the `Network.responseReceived` event was sitting right there in the captured event list.

**Cause:** Response bodies live in the renderer's per-navigation resource cache. Once the tab navigates (or the app client-side routes and the resource is evicted), the body is gone even though the CDP event you recorded still holds a valid-looking `requestId`. Collecting events during a run and fetching bodies afterwards is the trap: it works when you're quick and fails silently later.

**Source:** a merchant / TagadaPay CRM recon 2026-08-04, harvesting `funnels.getById` and `integrations.list` payloads off `app.tagadapay.com/api/crm/trpc/`.

**Branch logic:** When harvesting response bodies over raw CDP:
- Call `Network.getResponseBody` on the SAME live tab, BEFORE any further navigation. Do not batch it to the end of a multi-page sweep.
- One page load = one body-harvest pass. If you need several pages, open a fresh tab per page rather than reusing one and navigating.
- Wrap each call in try/except and treat a miss as "re-navigate and retry," never as "the endpoint returned nothing" — the silent-empty misread is the expensive part.
- Better still when the app is authenticated: skip body harvesting and re-issue the API call yourself from inside the page with the app's own token (see `window.Clerk.session.getToken()` pattern in failures/misc.md).

**Tags:** cdp, chrome-devtools-protocol, getresponsebody, network, harvesting, trpc, silent-empty

## [2026-08-06] higgsfield-returns-a-plain-429-inside-a-wave-distinct-from-turnstile

**Symptom:** On a 10-image run at `WAVE=4`, two individual submits returned **429** while their
wave-mates went through free and rendered normally. Not the sticky
`403 turnstile_required` documented in `burst-submits-trip-turnstile-which-mimics-a-ban`.

**Cause:** A per-moment concurrency/rate ceiling, hit by the 4th and 8th submit fired back to back.
It is transient and non-sticky: nothing is blocked afterwards, and the run continues.

**Source:** a fictional brand creative build, 2026-08-06 (10 + 30 + 8 + 1 plate runs, all `cost:null`,
wallet 120000 unchanged throughout).

**Branch logic:**
- Distinguish by status and body, they need opposite responses:
  - `429` -> transient. Just re-run the same command; `hf-gen-api.js` skips completed images and
    picks up only the misses. Dropping to `WAVE=2` cleared both cases first try.
  - `403 turnstile_required` -> sticky challenge, survives fresh browsers. Clear it by running ONE
    generation through the UI, then resume.
- Measured throughput on this build: waves of 4 at ~65-75s per wave, so 30 plates ran in 670s across
  8 waves with zero turnstile hits. That is comfortably inside the ~50-submits-per-20-min ceiling.
- A wave that times out locally is NOT cancelled server-side: `28_neon` reported `in_progress` at a
  200s `HF_TIMEOUT`, kept rendering, and completed in 63s on the very next run.

**Tags:** higgsfield, rate-limit, 429, turnstile, retry, waves

## [2026-08-07] higgsfield-429-clears-by-waiting-403-turnstile-does-not

**Symptom:** 50-plate generation run died with every submit failing a sending tool:
`DONE 0/46 in 1s, failed: 3`. Looked identical to the known Turnstile wall.

**Cause:** It was a plain **429 rate limit**, not Turnstile. The discriminator: reads
kept returning **200** (`/fnf/user` gave full plan JSON, `has_unlim: true`) and the
wallet was untouched. A 403 `turnstile_required` also lets reads through, but its
response body names itself. **Check the status code and the body before choosing a fix,
because the two failures need opposite responses.**

- **429** clears by BACKING OFF. Retry loop at `WAVE=2 WAVE_GAP=25` with 90s between
  attempts got all 50 plates at ~1.7 min each. Widening the wave makes it worse.
- **403 turnstile_required** does NOT clear by waiting. It needs ONE generation run
  through the UI to pass the challenge natively.

⚠️ Account is shared with a teammate, so cumulative volume across both users counts toward
the ceiling. 50 fresh plates is the largest single run attempted and the first to hit it.
⭐ Plate generation is the pipeline BOTTLENECK, not rendering or compositing:
50 plates ≈ 85 min throttled vs ~5 min to render 50 creatives.

**Branch logic:**
- On a failed HF wave: print the status code. 429 -> patient retry loop, never a wider wave.
  403 -> read the body; if `turnstile_required`, run one UI generation to clear.
- The runner is idempotent (skips existing), so a wrapper loop is always safe.

**Tags:** higgsfield, rate-limit, 429, turnstile, generation, throughput, shared-account
