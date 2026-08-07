# Frontend / Dashboard Failure Library

Scar tissue from the ops dashboard/Ops dashboard UI work (inline HTML/CSS/JS served from Python via `render_template_string`). Read before editing any `DASHBOARD_HTML` / `*_HTML` string; seed adversarial pre-mortem from these.

---

## [2026-06-14] python-template-js-escaping-trap

**Symptom:** Editing the inline JS inside a Python `"""..."""` template (e.g. `DASHBOARD_HTML` in `pipeline/ops_dashboard.py`) produced `Uncaught SyntaxError: Unexpected identifier` and `Invalid regular expression: missing /` in the browser — the entire inline `<script>` died, so EVERY dashboard panel hung on "Loading..." forever. `py_compile` passed clean (it only checks Python, not the embedded JS).

**Cause:** Python collapses backslash escapes inside the template string *before* the JS ever reaches the browser:
- `\'` written in source → becomes `'` in the rendered JS → closes the JS string literal early. (`onclick="f(\'' + x + '\')"` → `onclick="f('' + x + '')"` = broken.)
- `\\` written in source → becomes `\` in the rendered JS → breaks regex char-classes. (`.replace(/['"\\]/g,'')` → `/['"\]/g` where `\]` escapes the bracket so the class never closes.)

**Source:** deepbuild a partner MRP feature, dashboard.py. Two separate JS syntax errors, both invisible to `py_compile`, caught only via `chrome-devtools list_console_messages`.

**Branch logic — when embedding JS in a Python template:**
- To pass a string ARG into an inline `onclick`, use the **`&quot;` idiom** (the established working pattern in dashboard.py — see `filterLander`/`filterAttrSource`): `onclick="myFn(&quot;' + id + '&quot;)"`. The browser decodes `&quot;`→`"` at HTML-parse time. Never use `\'`.
- To get a literal backslash into rendered JS (e.g. a regex matching `\`), write `\\\\` in the Python source (4 backslashes → Python emits `\\` → JS regex sees `\\`). Better: avoid backslashes in embedded regexes entirely (e.g. strip only `/["']/g`).
- Alternative working idiom already in the file: `\\x27` in source → `\x27` in JS → `'`.
- **ALWAYS verify embedded-JS edits in the browser console**, not just `py_compile`. `py_compile` + HTTP 200 is NOT sufficient — a 200 with a dead `<script>` renders an all-"Loading" page. Check `list_console_messages` for SyntaxError.

**Tags:** dashboard, inline-js, python-template, escaping, render_template_string, onclick, ops-dashboard

---

## [2026-06-14] dashboard-launchagent-crashloops-on-syntax-error

**Symptom:** `pipeline/ops_dashboard.py` runs as a KeepAlive LaunchAgent (`com.ops-dashboard.dashboard`). A Python syntax error → instant crash-loop (KeepAlive restarts it every few seconds), dashboard goes dark.

**Cause:** KeepAlive + RunAtLoad means no tolerance for a broken module.

**Source:** deepbuild a partner MRP feature (M4 migration).

**Branch logic — editing any LaunchAgent-run service:**
- ALWAYS `python3.12 -m py_compile <file>` BEFORE restarting. Abort restart on failure; restore from the timestamped backup you took first.
- Restart via `launchctl kickstart -k gui/$(id -u)/com.ops-dashboard.dashboard`, then poll `curl -s -o /dev/null -w '%{http_code}' localhost:5555` until 200.
- The attribution panel serves from a 3-min background cache (`_api_cache`) that's COLD right after restart — first page load may show "Loading..."; warm it by curling `/api/attribution` a couple times before judging the UI broken.

**Tags:** launchagent, keepalive, ops-dashboard, dashboard, restart, py_compile

---

## [2026-06-14] attribution-classifier-best-touchpoint-hides-landing

**Symptom:** Leads that landed on a specific page (`/apply-highrisk`) were mis-bucketed (as Facebook Paid) because the classifier only inspected ONE "best" touchpoint.

**Cause:** `_classify_source` in dashboard.py picks `max(attrs, key=_rank)` where paid signals rank highest. A lead whose highest-ranked touchpoint is a later paid click loses the earlier landing-page URL, so a URL-based rule checking only `best.pageUrl` silently misses it.

**Source:** deepbuild a partner MRP feature. The all-touchpoints fix caught 25 leads vs 23 with the naive best-only check.

**Branch logic:** When a bucket rule keys off a landing URL/param, scan ALL `attrs` (`any("apply-highrisk" in (a.get("pageUrl") or "").lower() for a in attrs)`), and place the new branch BEFORE the paid block so it wins over the paid ranking.

**Tags:** attribution, classifier, ops-dashboard, dashboard, utm, touchpoint

## [2026-06-22] dashboard-panel-shares-hidden-data-feed

**Symptom:** Wanted to fully remove the FB Groups panel (frontend + backend) from the ops dashboard.py. The visible card reads `/api/fb-campaign`, so removing that route looked safe — but FB data ALSO feeds `/api/data` (`fb_groups`/`fb_member_count`, ~lines 717-719) and the unified activity log. Ripping the backend would have silently broken an unrelated panel.

**Cause:** In a 354KB single-file Flask dashboard, one data source fans out to multiple consumers via different routes. The route a card calls is NOT the full coupling surface. Grepping only the card's own route undercounts dependencies.

**Source:** deepbuild — JV Pipeline panel build (replaced FB Groups), Jun 22 2026.

**Branch logic:** When removing a dashboard panel/feature that touches shared state:
- Default: remove ONLY the frontend (card HTML + its JS block). Leave backend routes dormant — harmless, reversible.
- Before deleting any backend route/data-builder: grep every consumer of its underlying JSON/state file AND check `/api/data` (the omnibus payload) + any unified activity-log aggregator.
- Only delete backend if zero other consumers. Otherwise leave it and note "dormant."

**Tags:** ops_dashboard, flask, shared-state, api-data, panel-removal, coupling

## [2026-07-24] pdf-spec-bar-label-wrap-breaks-card-baseline

**Symptom:** In the client PDF engine's stacked package cards (`studio-build-packages` / `studio-ads-offer`), one card's 4-cell spec bar rendered visibly taller than the other two. Cause looked like a padding bug; it was not.

**Cause:** A single spec label was two words too long ("Performance fee") and **wrapped to a second line** inside its flex cell. The cell grew, the row grew, that card's value text dropped below the baseline shared by the sibling cards. Flex cells are equal-width, so the failure is triggered purely by label character count and only in the one card that has the long label.

**Source:** deepresearch/build 2026-07-24, rebuilding the Creative and Paid Media packet on the packages design system.

**Branch logic:**
- Keep spec-bar labels to **one line at the rendered width** (roughly <= 14 chars at 7.5px/0.11em across a 4-cell bar). Prefer "Fee" over "Performance fee".
- Use the **same axis labels across every card** in a stack. Identical axes are what make the cards scan as one table, and it removes the whole failure class.
- Cap the bar at 4 cells; at 5+ the values wrap too.
- Rasterize and LOOK (`pdftoppm -png -r 110`). This defect is invisible in `pdftotext` because the text extracts fine, it is just in the wrong place.

**Tags:** pdf, puppeteer, the client-pdf-generator, flexbox, spec-bar, baseline, alignment, wrap

## [2026-07-27] pdf-grid-cell-count-drives-copy-not-the-reverse

**Symptom:** A five-item scope list ("Creative strategy, creative creation, ad management, testing, scaling") was requested for a single cell in a 4-cell PDF detail bar. Every attempt to fit it either wrapped (breaking the row's shared baseline) or required gutting the client's words.

**Cause:** Flex cells in these bar/ribbon components are equal-width by default, so the LONGEST value sets the constraint for all of them. A value that needs ~3x the width of its siblings cannot live in that component at all. Three separate instances of this bug appeared in one document: the card spec bar ("Performance fee" label), the detail bar ("Creative, media, scaling"), and the tranche ladder ("on everything above $100,000").

**Source:** the client studio-ads-offer packet, v5-v7.

**Branch logic:** When content will not fit a grid cell:
- If it is 1.5x too long: add an optional per-cell `flex` weight so that one cell can be wider (`details[].flex`). Cheapest fix, keeps the component.
- If it is 3x too long or is a LIST: **give it its own full-width ribbon**, do not shrink the copy. A 5-item scope ribbon under the price card reads better than a crammed cell anyway, because scope is what a buyer scans first.
- Never solve it by letting one cell wrap. Adjacent cells stay single-line and the row baseline visibly breaks.
- Same rule for bullet text: budget ~62 characters per line, and a bullet that wraps to a single orphan word ("why", "numbers") reads as sloppy. Shorten it.

**Tags:** pdf, puppeteer, the client-pdf-generator, flexbox, grid, wrap, baseline, detail-bar, ribbon

## [2026-08-04] python-ate-the-backslash-and-killed-the-whole-script-block

**Symptom:** Every panel on the ops dashboard sat on "Loading..." forever while the page shell, header and CSS rendered perfectly. Looked exactly like an auth lapse or a dead backend. It was neither: server-side every endpoint returned 200 in milliseconds (`/api/idea` 3ms, `/api/attribution` 725KB in 50ms) and the viewer's IP was trusted.

**Cause:** Inline JS lives inside `DASHBOARD_HTML = """..."""`, a plain (non-raw) triple-quoted **Python** string. I wrote a JS `confirm('...\n\n...')`. Python consumed the single-backslash `\n` and emitted **real newlines**, splitting the JS string literal across three physical lines → `SyntaxError` → the ENTIRE `<script>` block fails to parse → every `load*()` function is undefined → nothing fetches. Then I did it AGAIN in the code comment I added to explain the bug, because that comment also contained a raw `\n`.

**Source:** deepbuild follow-up, the ops dashboard CAPI toggle hardening. Reported by the operator as "why is all of ops-dashboard dash not showing data".

**Branch logic:** Editing inline JS embedded in a Python string:
- Any backslash escape intended for the BROWSER must be doubled (`\\n`), **including inside comments**.
- Never trust "it compiles" — `python -m py_compile` passes happily; the damage is in the emitted string.
- Verify by extracting the served blocks and parsing them for real:
  `curl localhost:5555/ | extract <script> blocks | node --check` — this catches it in one shot.
- Then DOM-probe (`typeof loadX`, count visible "Loading" strings), never screenshot.
- Sibling trap already documented for this file: inline `onclick=` quote escaping (DON'T BREAK #1). Same root class — the outer language mangles what the inner language needs.

**Tags:** python, javascript, escaping, inline-html, syntax-error, flask, render_template_string, silent-breakage

## [2026-08-06] white-type-over-a-half-bright-image-reads-as-clipping-not-contrast

**Symptom:** A creative's arc headline ("VERIFIED BEFORE IT SHIPS", SVG `textPath`) appeared cut off
at both frame edges. I shrank the font, tightened the arc radius and pulled the path inward. It
still looked cut off. The body line beneath it also appeared to start mid-sentence.

**Cause:** Not clipping at all. The generated plate came back **half bright white, half dark**, and
white type over the white half simply disappeared, leaving the visible fragment in the dark half
looking like a truncation. Two rounds of geometry fixes chased the wrong problem.

**Source:** a fictional brand `28_neon`, 2026-08-06.

**Branch logic:**
- If type looks clipped, check the ground under the *missing* part before touching geometry.
  Sample the plate's luminance where the type sits.
- Legibility over an **arbitrary image** is not solvable by tuning a value. Fix the ground: either
  regenerate the plate with the contrast the layout assumes ("pure deep black edge to edge, no
  bright areas anywhere, dark overall exposure"), or put the type in a solid bar/scrim. Same
  conclusion as the jewellery brand `mix-blend-mode:difference` headline.
- For SVG `textPath`, do not hand-pick a font size to make it fit. Set
  `textLength="<~85% of path length>" lengthAdjust="spacingAndGlyphs"` and it fits by construction.
  Path length for an arc is `pi * r`; hand-tuned sizes are correct for exactly one string.
- General: an overflow probe that walks bounding boxes will NOT catch this, because the element is
  in-bounds and simply invisible. It reported a benign SVG false positive instead.

**Tags:** svg, textpath, contrast, legibility, generative, creative, overflow

## [2026-08-06] generated-backgrounds-add-feature-complexity-which-is-the-kind-that-hurts

**Symptom:** Built 15 statics on AI-generated "epic" mythic backgrounds because a richer scene should stop the scroll. Assumed interesting background = better ad.

**Cause:** Two kinds of visual complexity have OPPOSITE effects (Pieters, Wedel & Batra 2010, J. Marketing 74(5):48-60, 249 eye-tracked ads). **FEATURE complexity** — dense edges, colour variance, luminance variance, texture noise — hurts attention to the brand and attitude toward the ad. **DESIGN complexity** — elaborate but *structured* composition — helps attention to both the pictorial and the whole ad. A generated "cinematic" scene adds exactly the harmful kind. The correct spec is **design-complex, feature-simple**: put the idea in the STRUCTURE (one shaft of light, one silhouette, one repeating rhythm), never in surface detail.

**Source:** deepresearch 2026-08-06. Measured on our own 15 scenes and 5 were outliers, so this is not theoretical.

**Branch logic:**
- Score every generated plate before compositing. ~20 lines of numpy, no OpenCV needed:
  edge density (`abs(diff)` over both axes, threshold ~0.08) + luminance SD + coarse colour count (RGB//24, unique rows). Z-sum the three.
- If z-score > 1.0: flatten (blur/darken the field, reduce colour count) or regenerate with a simpler prompt.
- Protect a dead zone of ~1.5 pendant-widths around the product regardless of the global score — figure-ground contrast is the thing being defended.
- Prompt for structure not texture: "two tonal masses", "one shaft of light", "empty centre" beats "intricate, detailed, ornate".

**Tags:** creative, generative, backgrounds, complexity, eye-tracking, attention, compositing

## [2026-08-06] hero-scale-is-not-an-attention-lever-headline-surface-is

**Symptom:** Spent four rounds tuning product scale in ad statics (speck -> monument -> hero band -> fixed 47% of frame width) on the assumption that a bigger, better-placed product earns the stop.

**Cause:** Pieters & Wedel 2004 (J. Marketing 68(2):36-50 — 1,363 print ads, 3,600+ consumers, infrared eye-tracking): **the pictorial captures attention INDEPENDENT of its surface size**, while the text element captures in direct proportion to surface, and **only increments in TEXT surface produce a net gain in attention to the ad as a whole**. Mayer et al. 2024 (Social Media + Society 10(2), live FB newsfeed, N=201) found mobile shifts attention further toward text than desktop. So the pixels spent enlarging the product buy nothing; the same pixels spent on the headline buy attention.

**Source:** deepresearch 2026-08-06. Measured our own set at **5.2% mean headline surface** (range 0-12%); the founder's two hand-picked winners were the feature-simplest scene and the highest-headline-surface layout in the set — he was selecting on both variables without naming them.

**Branch logic:**
- Measure headline surface as % of canvas before shipping a batch: Playwright, sum `getBoundingClientRect()` area over the headline selectors, divide by canvas area.
- If mean < ~8%: grow type at the direct expense of hero scale, then re-check the product still reads at 64px greyscale.
- Proof at the real exposure condition: 120px and 64px GREYSCALE contact sheet. 85% of placements get under 2.5s. If the subject is unidentifiable and the type unreadable at 64px grey, full-size beauty is irrelevant.

**Tags:** creative, typography, attention, eye-tracking, scale, thumbnail, static-ads

## [2026-08-07] a-stacking-fix-on-a-shared-wrapper-broke-every-absolutely-positioned-skeleton

**Symptom:** Added a full-bleed background layer behind all 33 layout skeletons. Ten
unrelated creatives immediately started throwing copy off-canvas — footers, marks and
sub-copy escaping by 52-350px across formats that shared no code.

**Cause:** To control paint order I wrote
`.creative > *:not(.bgscene):not(.bgveil){position:relative;z-index:1}`.
That **overrode `position:absolute` on every child of every skeleton at once**, and the
entire layout system is built on absolute coordinates. The z-index was also unnecessary:
the backdrop is FIRST in the DOM and absolutely positioned, so later absolute siblings
already paint on top of it.

**Source:** the jewellery brand 50-creative rebuild, 2026-08-07. Caught by the overflow gate in one
run; would have been invisible in a per-creative visual review.

**Branch logic:**
- To layer a backdrop behind absolutely-positioned children: put it first in the DOM and
  add NOTHING else. No z-index, no position override on siblings.
- If paint order genuinely needs forcing, set z-index on the BACKDROP only, never a rule
  that touches `position` on a wildcard sibling selector.
- ⚠️ A CSS rule using `> *` inside a shared wrapper touches every component at once.
  Treat wildcard descendant rules in a shared document shell as a schema migration.

**Tags:** css, stacking-context, position, absolute, backdrop, shared-wrapper, gates
