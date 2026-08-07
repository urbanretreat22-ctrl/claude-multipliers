# Stealth / Anti-Detection — Failure Library

Persistent scar tissue from runs touching anti-detection, stealth browsers, fingerprinting, CAPTCHA, and bot detection systems. Used by deepbuild Phase 3 adversarial pre-mortem to seed failure-mode lists.

---

## [2026-06-09] puppeteer-extra-stealth-deprecated-feb-2026

**Symptom:** Scripts using `puppeteer-extra-plugin-stealth` start getting blocked on Cloudflare and DataDome targets that worked in 2024-2025. GitHub issues go unanswered.

**Cause:** Maintainers stopped updating the plugin in February 2026 after Cloudflare deployed significant detection updates. Last meaningful release was 2022; the 4-year gap accumulated unaddressable counter-detection at every major anti-bot vendor.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Practitioner-voice agent citing scrapfly.io 2026 Turnstile bypass guide.

**Branch logic:**
- If touching legacy puppeteer-extra-stealth code: migrate to nodriver (best for hard CF gates), SeleniumBase CDP Mode (for DataDome), or Patchright (general SaaS) — in that order of detection-resistance per May 2026 benchmark.
- For new browser-automation code in 2026+: never start with puppeteer-extra-stealth.
- If anyone is recommending puppeteer-extra: surface that the plugin is dead.

**Tags:** puppeteer-extra, stealth-plugin, deprecated, migration, nodriver

---

## [2026-06-09] persistent-profile-plus-rotating-ip-now-correlates

**Symptom:** A long-warmed persistent profile that worked reliably starts triggering CAPTCHAs and "suspicious activity" reviews on accounts that never challenged before. Adding rotating residential proxies makes the problem worse, not better.

**Cause:** 2026 bot detection moved from "validate this session" to "correlate this fingerprint across networks." When the same browser fingerprint appears across many different IPs, the fingerprint stability itself becomes the detection signal (per browserless.io 2026 anti-detection guide). The 2025 advice of "persistent profile + rotating IP for safety" inverted in 2026.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Practitioner-voice agent.

**Branch logic:**
- Persistent profile + stable IP: fine (current the monorepo master profile pattern — keep).
- Persistent profile + rotating residential IPs: now correlates *worse* than fresh profile + stable IP. If IP rotation is required for capacity, use fresh fingerprinted profiles instead.
- Fresh profile + rotating IPs: best for one-off scrapes that don't need session continuity.
- Multiple persistent profiles inside one Chrome: ensure each has a distinct fingerprint (BrowserForge / Apify fingerprint-suite), not just distinct cookies.

**Tags:** persistent-profile, fingerprint, correlation, ip-rotation, detection-2026, residential-proxy

---

## [2026-06-09] behavioral-biometrics-is-theater-for-saas-targets

**Symptom:** Adding humanizer libraries (ghost-cursor, shy-mouse-playwright, AuthenticCursor variants) to flows targeting GHL/Apollo/a sending tool/Meta UI/another SaaS/X yields zero measurable improvement in success rate. Time invested in behavioral realism gives no ROI.

**Cause:** These SaaS targets gate on (1) auth-session validity, (2) IP reputation, (3) rate/cadence anomalies, (4) device-fingerprint stability — NOT mouse curves or typing cadence. Behavioral biometric detectors (DataDome behavioral, Akamai Bot Manager, Kasada, BioCatch, Sardine) live on Cloudflare-Pro storefronts, banking apps, ticketing sites — not on the authenticated app surfaces of mainstream SaaS.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Behavioral-biometrics-frontier agent.

**Branch logic:**
- If target is mainstream SaaS UI (the daily the monorepo targets): skip behavioral layer entirely. Defense-in-depth theater.
- If target is Cloudflare Pro interactive Turnstile, DataDome JS challenge, GeeTest slider, Kasada-protected store: add `shy-mouse-playwright` (last commit 2026-02-11, explicit Patchright support) or Camoufox's built-in cursor sim.
- Bigger lever for current the monorepo targets: add jitter on click *timing* and dwell time (5-line wrapper, not a framework).
- AuthenticCursor (matt-nann): dead since 2023-06. Skip.

**Tags:** behavioral-biometrics, humanizer, ghost-cursor, theater, roi, click-timing

---

## [2026-06-09] ja4-replaced-ja3-as-canonical-tls-fingerprint

**Symptom:** Stealth setups tuned against JA3 fingerprinting (older curl_cffi profiles, custom TLS configurations from 2023-2024) start getting flagged at Cloudflare, AWS WAF, Akamai, and VirusTotal in 2025-2026.

**Cause:** JA4+ shipped across Cloudflare, AWS WAF, Akamai, and VirusTotal as the canonical TLS fingerprint by 2025. Captures HTTP/2 + ALPN handshake details JA3 misses. Python's `requests` and `httpx` have distinctive JA4 signatures that don't match real Chrome.

**Source:** deepresearch on browser automation frontier additions, 2026-06-09. Frontier-scout + practitioner-voice agents.

**Branch logic:**
- For HTTP-only scraping (no browser): always use curl_cffi with a current impersonation profile (chrome131+, safari18+, firefox133+). Plain `requests`/`httpx` is now visibly bot-shaped.
- For browser automation: real Chrome handles JA4 correctly — don't touch this layer.
- For hybrid (browser harvests token → HTTP replays): replay through curl_cffi, not `requests`, or the JA4 mismatch will trigger blocks even with a valid token.
- If a HTTP-replay flow worked in 2024 and breaks in 2026: this is the most likely cause.

**Tags:** ja4, ja3, tls-fingerprint, curl_cffi, http-replay, http2, alpn

---

## [2026-06-17] stealth-browser-broken-on-arm-mac

**Symptom:** `shared/stealth_browser.py` StealthFetcher fails to scrape even trivial cooperative pages (e.g. Wikipedia) on this M-series Mac. All 4 tiers fail: Tier 1 curl_cffi → "Impersonating safari18_2 is not supported"; Tier 3 SeleniumBase UC → "[Errno 86] Bad CPU type in executable: .../seleniumbase/drivers/uc_driver"; Tier 2 nodriver + Tier 4 Camoufox → false "Blocked after wait (captcha=True)" on pages that have no captcha.

**Cause:** Three independent breakages. (a) SeleniumBase auto-downloads an **x86_64** chromedriver/uc_driver (`chromedriver-mac-x64.zip`) on an **arm64** host → "Bad CPU type". (b) The pinned curl_cffi impersonation profile (`safari18_2`) isn't supported by the installed curl_cffi build. (c) nodriver/Camoufox block-heuristics over-trigger `captcha=True` on clean content.

**Source:** Verifying the rebuilt `scrape_markdown.py`, 2026-06-17 (`--no-jina` forced-local path).

**Branch logic:** When local scraping fails across all stealth tiers on this box:
- Default to **Jina Reader tier-0** (`r.jina.ai`, free/off-box) — it doesn't touch the broken local stack. `scrape_markdown.scrape()` does this by default (`use_jina=True`).
- Do NOT trust `--no-jina` / forced-local scraping here until stealth_browser is fixed.
- Real fix (separate task): force an arm64 chromedriver for SeleniumBase, bump curl_cffi + pick a supported impersonate profile (chrome131+/safari18+), and relax the nodriver/Camoufox captcha heuristic.

**Tags:** arm64, apple-silicon, uc_driver, bad-cpu-type, seleniumbase, curl_cffi, impersonate, false-captcha, stealth_browser

---

## [2026-06-18] stealth-self-sabotages-light-cf-first-party-saas-uis

**Symptom:** Automating a logged-in first-party SaaS UI (GHL builder) under full stealth, the inner cross-origin iframe renders blank / assets throttled while the parent app loads fine. Looks like "the builder never injects."

**Cause:** Heavy stealth is the wrong tool for light-Cloudflare first-party UIs you're already authenticated into. GHL is **light CF** — `__cf_bm` scoring cookie on both `app.gohighlevel.com` and `page-builder.leadconnectorhq.com`, but a bare `curl` (no UA) gets HTTP 200, no Turnstile/challenge. `__cf_bm` is set **per-origin**, so the cross-origin builder iframe needs its OWN clean bot-score. An over-aggressive automation fingerprint (or our `stealth_patches.py` patches — `HTMLIFrameElement.contentWindow` Proxy, define-property swallow) can degrade the inner frame's score → soft-throttled assets → "parent renders, builder iframe blank." The stealth meant to avoid detection is *causing* the symptom.

**Source:** deepresearch 2026-06-18 (GHL UI automation, deeper external pass). Live header probes + GHL postmate dev docs.

**Branch logic:** **Gate stealth OFF logged-in first-party SaaS UIs** (GHL/Apollo/a sending tool/Meta UI) — they don't fingerprint mouse curves, and the iframe/define-property patches are pure downside. Reserve heavy stealth for genuinely hostile targets (Cloudflare Pro interactive Turnstile, DataDome, Kasada, banking). For GHL: real Chrome + persistent profile + CDP-attach + manual first login (let the browser earn `__cf_bm`/`cf_clearance`); Patchright's webdriver patch is fine, the JS-injection stealth is not. If a builder iframe is blank, FIRST retry with stealth disabled before assuming a hard block.

**Tags:** ghl, light-cloudflare, __cf_bm, per-origin-cookie, self-sabotage, stealth-gating, first-party-saas, iframe-blank, stealth_patches

## [2026-07-31] plain-playwright-403s-only-on-WRITE-so-the-lane-looks-healthy

**Symptom:** `shared/chrome_session.py` (the master Chrome automation layer, CDP :9222) is documented in memory as "Patchright anti-detection." It is not — it imports `playwright.sync_api`, and patchright appears nowhere in `shared/` or `chrome_daemon.py`. On DataDome/Cloudflare-protected targets this browser logs in fine, loads every page fine, and reads the internal API fine — then the **job-submit POST 403s**.

**Cause:** Two compounding failures. (1) Plain Playwright's CDP `Runtime.enable` leak is fingerprinted; the bot verdict is applied at the *write* endpoint, not the read path, so the failure is late and looks like an app bug rather than a detection block. (2) A memory file asserted a security-relevant property of the code that had drifted from disk — nobody re-read the import line.

**Source:** manual-learn 2026-07-31, Higgsfield free-gen. Second instance of the memory-vs-disk drift class (cf. browser-automation.md `documented-stack-modules-missing-from-disk`, 2026-06-18).

**Branch logic:**
- **Reads over CDP-attached Chrome are fine; submits are not.** Split the lane deliberately: recon/auth/API-reads on the master profile, any state-changing POST through a patchright + real-Chrome runner on a separate profile.
- Before trusting *any* memory claim that a runner is stealth-hardened, `grep -n "patchright" <file>` — it is one command and the failure it prevents is silent.
- A 403 confined to write endpoints while GETs succeed is a **detection signature**, not a broken token. Don't rotate credentials in response (cf. `the capi relay`'s "a 401 ≠ dead key" rule).
- Symmetric risk worth weighing: pointing a stealth runner at the 6GB master profile mingles a DataDome-flagged fingerprint with every business login in the jar (GHL, Gmail, Tagada). Prefer a dedicated profile; clone the session in rather than sharing the jar.

**Tags:** playwright, patchright, runtime-enable, datadome, cloudflare, 403-on-write, read-write-asymmetry, memory-drift, cdp, profile-isolation
