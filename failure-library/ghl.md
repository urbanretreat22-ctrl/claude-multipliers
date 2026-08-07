# GoHighLevel (GHL) Failure Library

Scar tissue from GHL funnel, workflow, CAPI, and landing-page work. Read before any GHL change; seed adversarial pre-mortem from these entries.

---

## [2026-06-09] legal-link-placeholder-shipped-to-prod

**Symptom:** Landing page Privacy / Terms / Cookie links point to `www.example.com` (or other placeholder URLs). Discovered live on the highest-spend page after weeks of paid traffic landing on it.

**Cause:** GHL funnel builder templates ship with placeholder hrefs in the footer. When duplicating a funnel or building from a template, the legal links inherit the placeholder. No GHL validator flags this. Compliance + trust kill on every visitor.

**Source:** deepresearch 2026-06-09 (the client LP audit). `sub.clientdomain.com/signup-5994` — destination for 100% of Meta ad spend — had Privacy + Terms linking to `www.example.com`.

**Branch logic:** Before launching any GHL funnel page to paid traffic:
- Scrape all anchor hrefs and grep for `example.com`, `placeholder`, `lorem`, `#`, empty hrefs.
- Verify Privacy and Terms links resolve to actual policy pages on the brand's domain.
- For any page accepting ad spend, add this check to a weekly automated audit.

**Tags:** ghl, landing-page, legal-links, compliance, audit, placeholder

---

## [2026-06-09] orphan-cta-after-funnel-pivot

**Symptom:** Major funnel pivot (e.g., killing booked-call flow) leaves orphaned CTAs on landing pages still pointing to the killed flow. Ad creative promises new flow; LP delivers old flow. Promise-delivery mismatch silently degrades CVR.

**Cause:** Funnel pivots happen at multiple layers — ad copy updates fast (single Ads Manager edit), but landing page CTAs require manual edits across N pages in GHL builder. Easy to miss a `#book` anchor or "Schedule a Call" button. The page LOOKS updated because hero/headline got changed, but the CTA below the fold still routes the old way.

**Source:** deepresearch 2026-06-09 (the client LP audit). May 27 instant-app-access pivot killed booked-call funnel, but `sub.clientdomain.com/signup-5994` still had `#book` anchor and "activation call" language on the page Jun 9 — 13 days post-pivot.

**Branch logic:** When pivoting a funnel:
- List every page in the funnel that touched the killed flow.
- Grep each for: old CTA anchor IDs, old CTA copy ("schedule", "book", "call", "demo"), any links/buttons targeting the killed flow's URL.
- Update LP + retest the user flow end-to-end (don't trust visual inspection of the editor).
- Add a "pivot completion" checklist as part of the pivot doc itself.

**Tags:** ghl, funnel-pivot, orphan-cta, promise-mismatch, audit

---

## [2026-06-11] form-fields-live-on-opportunity-not-contact

**Symptom:** A GHL form submission's custom fields (industry, business name, monthly volume, etc.) come back BLANK on the contact record, even though the lead clearly filled them out. Code reading `contact.customFields` shows empty values and falsely reports "required fields skipped."

**Cause:** GHL forms attached to a pipeline write the field answers to the **Opportunity** record, NOT the contact. The contact gets name/email/phone/source; the opportunity gets the rest. Reading only the contact misses the actual form data. (Confirmed live: the ops dashboard a partner MRP popup — a sample lead's industry/business/volume were all on his opportunity in the "4. Merchant Processing" pipeline, blank on the contact.)

**Source:** deepbuild 2026-06-11 (the ops dashboard a partner MRP enhancement, `ops_dashboard.py`).

**Branch logic:** When form answers look blank on a GHL contact:
- Fetch the contact's opportunity: `GET /opportunities/search?location_id=<loc>&contact_id=<cid>&limit=100` (Version `2021-07-28`). The search response includes `customFields` INLINE — no second fetch needed.
- Opportunity customFields are TYPED: `{id, type, fieldValueString | fieldValueNumber | fieldValueArray}`. The single-get (`GET /opportunities/{id}`) instead returns a flat `{id, fieldValue}`. Handle both shapes.
- Map field IDs → labels. Opportunity field IDs MATCH the contact form field IDs (same form), so an existing contact-field label map works for the opportunity too.
- Opportunity carries `pipelineId`/`pipelineStageId` ONLY (no names). Join `GET /opportunities/pipelines?locationId=<loc>` — it returns `stages[]` too, so cache both id→name maps.
- A contact may have 0 opportunities (e.g., a different funnel) → fall back to contact fields, don't crash. Prefer the opp matching the target pipeline id, else first opp.

**Tags:** ghl, opportunities, custom-fields, pipeline, form-submission, api, version-2021-07-28

---

## [2026-06-11] opportunity-customfields-metadata-endpoint-401

**Symptom:** `GET /locations/{locationId}/customFields?model=opportunity` returns 401 Unauthorized under header `Version: 2021-07-28`, even with a valid location token that successfully reads contacts and opportunities.

**Cause:** That custom-fields metadata endpoint is v3-shaped and wants `Version: v3` + the `locations/customFields.readonly` scope; it doesn't accept the legacy `2021-07-28` version the rest of the integration uses.

**Source:** deepbuild 2026-06-11 (the ops dashboard a partner MRP enhancement).

**Branch logic:** Don't depend on the customFields metadata endpoint to resolve opportunity field labels.
- If you already have a hardcoded/known field-ID→label map (because you built the form), reuse it — opportunity field IDs equal the form's contact field IDs.
- Only if you genuinely need dynamic labels: call it with `Version: v3` and confirm the token carries `locations/customFields.readonly`.

**Tags:** ghl, custom-fields, metadata, 401, api-version, scopes

---

## [2026-06-11] per-contact-opp-cache-without-ttl-freezes-stage

**Symptom:** A dashboard caches a GHL contact's opportunity by contact_id and shows the pipeline stage. After a merchant moves stages (Form Submitted → Underwriting → Approved → Processing), the UI keeps showing the ORIGINAL stage indefinitely — only a process restart clears it. Silently stale, looks live.

**Cause:** The cache was keyed by id with no TTL. Contact-level data (name/email) rarely changes so caching-forever is fine, but opportunity stage/status/value are volatile and need refreshing. Caching them at the same (infinite) tier freezes them.

**Source:** deepbuild 2026-06-11 (the ops dashboard a partner MRP live-stage bundle, `ops_dashboard.py`). Caught when the operator asked "does it auto-update when they move stages?" — it didn't.

**Branch logic:** When caching GHL opportunity data behind a UI:
- Split the cache tiers: contact data = process-lifetime; opportunity stage/status/value = short TTL (~5 min).
- On cache hit, re-fetch ONLY the volatile opp fields when stale; keep the expensive contact fetch cached. Stamp `_opp_fetched_at` even when a refetch returns nothing, so a flaky lookup doesn't hammer the API every poll.
- Rate math: N leads × (1 refetch / TTL) — at 14 leads / 5 min that's ~3 calls/min, well under GHL's 100/10s burst.

**Tags:** ghl, opportunities, cache, ttl, stale, silent-failure, stage, pipeline


---

## [2026-06-12] ghl-form-survey-dc-capability-gotchas-2026

**Symptom:** Builds that assume GHL forms/surveys/Documents behave like modern form tools hit walls: no resume link works, conditional logic vanishes after snapshot deploy, e-sign status branches never fire.

**Cause:** Verified capability matrix (June 2026): (a) URL-param prefill IS native — per-field "Query Key" + merge-tag links (`?email={{contact.email}}`); there is NO contact_id-auto-fill-all (open feature request); appending `?contact_id={{contact.id}}` to a SURVEY makes submission update the existing contact (no dupes). (b) NO native save-and-resume — workaround: "Create Contact on Partial Submission" (contact fields on slide 1) + "Form/Survey Partially Completed" trigger + re-entry link prefilled via merge tags ≈ resume. (c) Conditional Logic v2 only on NEWLY-CREATED/cloned surveys and rules DO NOT transfer in snapshots. (d) File upload: 50MB/file cap on forms, multi-file OK, mobile camera works via native input. (e) Documents & Contracts: templates merge contact+opp fields, auto-send via workflow action on stage change, BUT workflows evaluate D&C status AT ENROLLMENT, not live — signed-state transitions need the dedicated "Documents & Contracts" trigger (Sent/Viewed/Completed/Declined) or a Goal Event. (f) Goal Event = the canonical chase-loop stop (skips contact past remaining steps the moment they comply).

**Source:** deepresearch 2026-06-12 (the client MP frictionless onboarding), GHL official help docs + ideas board.

**Branch logic:** When building two-step application flows in GHL:
- Prefill step 2 by enumerating every field as a merge-tag param; budget time for it — no shortcut exists.
- Plan "resume" as restart-with-prefill, not true resume.
- Never distribute logic-bearing surveys via snapshot; rebuild rules per location.
- Use the D&C dedicated trigger for post-sign automation, never if/else on document status inside the send workflow.

**Tags:** ghl, forms, surveys, prefill, url-params, save-resume, conditional-logic, snapshots, documents-contracts, esign, goal-event


## [2026-06-14] opportunities-api-quirks-and-customfields-scope

**Symptom:** Building a "pull a contact's merchant-processing opportunity + application answers" feature; several non-obvious API behaviors.

**Cause / facts (live-probed, all GET, 200):**
- `GET /opportunities/search` uses **snake_case** params (`location_id`, `contact_id`, `pipeline_id`) — but `GET /opportunities/pipelines/` uses **camelCase** (`locationId`). Mixing them silently returns wrong/empty results.
- The **application answers live on the OPPORTUNITY's `customFields`**, NOT the contact's. Opportunity customFields return `{id, fieldValueString|fieldValueNumber}` (no labels); contact customFields use a different shape `{id, value}` and are often empty.
- `GET /locations/<loc>/customFields` (the only way to resolve field-id→human-label) returns **401 "token not authorized for this scope"** with a standard location API token. Needs `locations/customFields.readonly` scope added to the Private Integration token. Until then, field labels must be hardcoded/inferred.
- Auth pattern (reuse `GHL_HEADERS`): `Authorization: Bearer <key>`, `Version: 2021-07-28`. Base `https://services.leadconnectorhq.com`.

**Source:** deepbuild a partner MRP feature (the ops dashboard).

**Reference IDs (the client location `<ID>`):**
- MP pipeline `<ID>` = "4. Merchant Processing". Stages: Form Submitted → Application Submitted → Tagada → Need Docs → Slack Pending → Underwriting → Approved → Processing → Closed → Lost.
- Other pipelines: `<ID>` User · `<ID>` Whitelabel B User · `sv1...`/`<ID>` Whitelabel · `2.` the client Affiliates `<ID>`(verify) · `<ID>` Merchant Referral Partner.

**Branch logic:** snake_case for opportunities/search; read answers off the opportunity not the contact; if labels show as raw field-ids, the token is missing customFields scope (hardcode the inferred map or regenerate token).

**Tags:** ghl, opportunities, pipeline, customfields, scope, 401, merchant-processing

---

## [2026-06-15] forms-endpoint-401-on-pit-token

**Symptom:** `GET /forms/?locationId=<loc>` returns `401 "The token is not authorized for this scope"` on the same Private Integration Token (`GHL_API_KEY`) that reads `/opportunities/search` and `/opportunities/pipelines` fine. Can't enumerate form definitions / full-app versions via API.

**Cause:** the client PIT is scoped to opportunities/contacts but NOT `forms.readonly`. The forms scope is separate and wasn't granted. Same class as the customFields 401 — different scope, same lesson: the PIT is narrowly scoped, assume each new endpoint family needs its own scope.

**Source:** deepbuild 2026-06-15 (MP stuck-lead monitor). Needed forms to answer "how many full-app versions exist" for routing rules; blocked.

**Branch logic:** To enumerate GHL forms/versions, either (a) add `forms.readonly` to the PIT, (b) read via the GHL web UI (master Chrome profile, port 9222), or (c) ask the system owner (the contractor). Don't burn time retrying the API with the existing token.

**Tags:** ghl, forms, 401, scope, pit-token, merchant-processing

## [2026-06-15] opportunities-search-email-join-and-full-pipeline-sweep

**Symptom:** Needed to display each lead's MP pipeline stage on a dashboard and join hundreds of merchants to leads by email. Two unknowns: how to search opps by email, and how to pull a whole pipeline.

**Cause:** N/A — capability discovery, not a failure. Captured so the next build skips the trial-and-error.

**Source:** deepbuild 2026-06-15 (the ops dashboard MP stage chips). Verified live (679 opps, 7 pages).

**Branch logic (reusable recipe):**
- Email→opp: `GET /opportunities/search?location_id=<loc>&q=<email>&limit=5`. Use **`q=`**, NOT `query=` (returns **422**). Returns the opp with `pipelineStageId`, `lastStageChangeAt`, `monetaryValue`, `status`, and nested `contact{id,email,phone,name}`.
- Whole pipeline sweep: `GET /opportunities/search?location_id=<loc>&pipeline_id=<pid>&limit=100`, paginate via `meta.startAfter` + `meta.startAfterId` (stop when `len(batch)<100` or meta missing). ~700 opps = 7 pages, cheap enough to poll on a 180s cache cycle. Reference impl: `pipeline/ops-dashboard/mp_stuck_monitor.py`.
- Stage UUIDs have no names in the payload — keep the id→name map (`MP_STAGE_NAMES` in dashboard.py) or join `/opportunities/pipelines`.
- For "advanced over time" tracking: diff each sweep's `{opp_id: stage}` vs a persisted state file, append changes to a JSONL ledger; seed the FIRST run silently (no prior state) so you don't log the entire pipeline as "new".

**Tags:** ghl, opportunities, search, q-param, email-join, pagination, pipeline, stage, merchant-processing

## [2026-06-15] pit-token-conversations-scope-works-monetaryvalue-empty

**Symptom:** Two recurring assumptions to correct. (1) the client PIT token was assumed "opportunities-only" — but verifying an auto-send SMS required reading conversations. (2) Tried to measure revenue-by-pipeline-stage from opportunity `monetaryValue`.

**Cause:** N/A — scope/field discovery. (1) The PIT actually carries conversations scope. (2) `monetaryValue` is simply not populated on this location's MP opps.

**Source:** deepresearch 2026-06-15 (a partner MRP funnel + the contractor auto-send mechanism). Verified live.

**Branch logic:**
- To read a contact's messages (verify an SMS/email automation fired): `GET /conversations/search?locationId=<loc>&contactId=<cid>` → then pull messages on the returned conversation id. Works on the client PIT (Version `2021-07-28`). So conversations + opportunities + pipelines all work; **only `/forms/` is 401** (no forms.readonly scope).
- Do NOT rely on opportunity `monetaryValue` for revenue analysis here — it's $0/empty across ~all MP opps. Get dollar value from Airtable txns (matched by email) instead.
- Detecting whether an automation fired: read the contact's outbound messages and diff timestamps vs opp `createdAt`. ~40s machine-timed deltas = automation, not a human rep.

**Tags:** ghl, pit-token, scope, conversations, messages, monetaryValue, automation-verification


## [2026-06-15] ghl-cant-host-onboarding-verification-middle

**Symptom:** Scoping a low-friction merchant-onboarding redesign on GoHighLevel — GHL forms/surveys can't host the verification steps (bank link, live ID scan, true save-and-resume, real-time mid-flow API gating).

**Cause:** GHL is a page-shell + CRM with no server runtime, no secret storage, no OAuth callback, and its inbound webhooks are **fire-and-forget (cannot return synchronous JSON)** — so it can't act as a live request/response API or block-and-branch on a vendor API call inside the form UI. File upload caps ~50MB/submission.

**Source:** deepresearch 2026-06-15 (the client MP onboarding redesign).

**Branch logic (designing onboarding/verification on GHL):**
- GHL CAN own: multi-step forms, conditional logic, URL-param prefill, file upload (<50MB), native e-signature field, custom (outbound) + inbound webhooks to/from n8n.
- For Plaid bank-link / camera ID scan (Persona/Stripe Identity) / save-resume → use **vendor HOSTED links** (Plaid Hosted Link, Persona Hosted Flow, Stripe Identity redirect) stitched by n8n, OR a thin custom app (Next.js/Vercel) for embedded SDKs. Don't try to embed these in a GHL form.
- Backend KYB (a KYB vendor) / decisioning = n8n HTTP nodes, invisible to the applicant.
- n8n owns any synchronous request/response logic; GHL only fires triggers and receives write-backs into contact custom fields.

**Tags:** ghl, onboarding, kyb, plaid, webhook, fire-and-forget, hosted-link, file-upload-limit, verification

## [2026-06-16] ghl-attribution-is-google-only-no-fbclid

**Symptom:** Building a server-side Meta CAPI relay, needed `fbclid`/`fbc`/`fbp` from the GHL contact to attribute server events to Facebook ads. There's nowhere to get them.

**Cause:** GHL's native `attributionSource`/`lastAttributionSource` object is Google-Ads-centric. Live-probed keys: `adGroupId, adId, adName, gaClientId, gaSessionId, gbraid, gclid, ip, medium, mediumId, referrer, sessionSource, url, userAgent, utmContent, utmKeyword, utmMatchtype, utmMedium, utmSource, utmTerm, wbraid`. **Zero Facebook keys** — no fbclid, fbc, or fbp. To get fbc you must capture `fbclid` at the lander into a CUSTOM field yourself.

**Source:** deepbuild 2026-06-16, GHL→Meta CAPI relay for a partner's pixel. Live contact probe via opportunities/search + contacts/{id}.

**Branch logic:** For Meta CAPI fed by GHL:
- Happy path: capture `fbclid` at the lander → store on GHL contact custom field → relay rebuilds `fbc` = `fb.1.{ms}.{fbclid}` (Meta supports reconstruction; fbp CANNOT be rebuilt — skip it).
- If fbclid not captured (default state): fall back to hashed PII matching (em+ph strongest, +fn/ln/external_id) plus plaintext `client_ip_address`/`client_user_agent` from `attributionSource.ip`/`.userAgent`. Works, just lower match quality.
- `attributionSource.ip` + `.userAgent` ARE present and usable as plaintext CAPI match keys regardless of action_source.

**Tags:** ghl, attribution, fbclid, fbc, fbp, capi, meta, advanced-matching, gclid


---

## [2026-06-17] ghl-workflow-builder-dom-facts

**Symptom:** Automating the GHL workflow builder by node index / last-child / y-coordinate fails intermittently — buttons "found" then "not found", placement lands mid-flow.

**Cause:** The builder (vue-flow) **virtualizes**: only ~7 nodes near the viewport render into the DOM; the rest are absent until scrolled/zoomed into view. "Fit to Screen" often does NOT zoom out enough (window is tall, flow taller). So index-based and bottom-most-y targeting are unreliable.

**Source:** deepbuild "2c) Prequal → App Nurture", 2026-06-17 (driven via Playwright/CDP — see browser-automation.md ghl-iframe-cdp-session-clone).

**Branch logic (targeting builder elements):**
- Nodes: `.vue-flow__node` with stable `data-id` = server UUID; node text inside. Edges: `.vue-flow__edge` `data-id = "edge-<sourceId>-<targetId>"` (the trigger edge = `trigger-<id>-edge`). Use these IDs, not position.
- The on-edge "+" add buttons have `aria-label="Add action"` but are NOT nested under the edge element (separate label layer) — map them to edges by x/y proximity, and only after ensuring the target edge's nodes are rendered.
- To render bottom nodes: zoom OUT via the "Zoom out" button several times (Fit-to-Screen unreliable), or pan, until `.vue-flow__node` count covers all nodes.
- Dropdown options render as `div.select-none.relative` inside a **scrollable virtual list** (~7 visible; set container `scrollTop` to reveal the rest). These options are NOT in the chrome-devtools-mcp a11y snapshot at all, and arrow-key/typeahead don't select them — must click the DOM node (Playwright) or scroll+click.
- Email actions: "Quick compose" contenteditable; `fill_form` works on it incl SMS body. Setting From Name requires From Email or save fails.

**Tags:** ghl, workflow-builder, vue-flow, virtualization, data-id, edge-id, dropdown, select-none, a11y-gap

---

## [2026-06-17] ghl-goal-event-cannot-watch-survey-or-stage

**Symptom:** Tried to add an exit-on-app-submit "Goal event" to a workflow so contacts leave the nurture when they complete the full application. No way to bind it to the submission.

**Cause:** GHL **Goal Event** supports exactly 11 trigger types: Received an Email Event, Clicked a trigger link, Added a contact Tag, Removed a contact Tag, Appointment status, Payment Received, Form Submitted, Document Status, Invoice paid, Review request clicked, Task status. There is **NO "Survey Submitted" and NO pipeline-stage / opportunity** goal type (even though "Survey Submitted" and stage-change DO exist as workflow *triggers*). And the **"Form Submitted" goal lists FORMS only — surveys are a separate object and are NOT in its picker** (verified the full form list; the survey "the client Full Application Form" was absent). So you cannot make a workflow Goal exit on a SURVEY submission or a stage change.

**Source:** deepbuild "2c) Prequal → App Nurture" the client MP, 2026-06-17.

**Branch logic (exit-a-workflow-on-X where X is survey-submit or stage-change):**
- Don't burn time hunting in the Goal dropdown — it isn't there.
- Detect the event in the workflow that CAN (a Survey-Submitted/stage trigger lives in a separate workflow, e.g. the client's published WF3 "3) Processing Application Submitted", id 723c5101). From THAT workflow either (a) add a **"Remove from workflow → <target nurture>"** action (cleanest; no-op while the target is a draft), or (b) **Add a tag** the target's Goal can watch ("Added a contact Tag = app-submitted").
- Fully self-contained alternative (heavier): put an **If/Else (Opportunity pipeline stage = <stage>) → exit branch** before each message in the nurture.
- "Stop on response" only covers contacts who REPLY — a silent submitter still gets remaining messages until one of the above is wired.

**Tags:** ghl, goal-event, survey-submitted, pipeline-stage, form-vs-survey, exit-on-submit, remove-from-workflow, wf3

## [2026-06-17] ghl-page-builder-edit-via-api (canvas un-automatable → use autosave API)

**Symptom:** GHL page builder canvas (`page-builder.leadconnectorhq.com` iframe) renders BLANK under CDP-driven automation (window backgrounded → canvas lazy-paints only when truly visible). Drag-drop to add elements (e.g. a Calendar) is therefore impossible via Playwright/chrome-devtools. a11y tree exposes only "Back"/"Publish" + unlabeled icon buttons.

**Cause:** The builder canvas is visibility-gated; and for *custom-coded* landers there's nothing to drag anyway — the entire page lives in tracking code, not GHL elements.

**THE WIN — edit GHL pages via the backend API, no canvas needed:**
- GET content: `GET backend.leadconnectorhq.com/funnels/builder/page/data?pageId={PAGE_ID}`
- SAVE: `POST backend.leadconnectorhq.com/funnels/builder/autosave/{PAGE_ID}` with body
  `{funnelId, pageData, pageVersion:<number, must match current>, pageType:"draft", manualSave:true, integrations:{...}, meta:{...}}`
  → returns 201. (422 "pageVersion should not be empty" if you omit it; bump version + retry on version error.)
- Auth headers: `token-id:<JWT>`, `channel:APP`, `source:WEB_USER`, `version:2021-07-28`. Capture token-id from ANY builder/funnels XHR (it's on every request; ~1102 chars, expires — grab fresh per run).
- Easiest: capture a REAL builder autosave POST body (trigger by clicking top-right toolbar icons or making any change), then just swap its `pageData` for your modified version — guarantees all envelope fields/version are correct.

**GHL custom-coded landers live in trackingCode, NOT elements:** `pageData.trackingCode.headerCode` (CSS + pixels — a partner's Google AW-* gtag + Meta fbq pixel are here) and `pageData.trackingCode.footerCode` (a FULL `<html>` doc = the visible lander body). The GHL `sections` are an empty section→row→col skeleton. To inject content (e.g. a calendar), edit footerCode (insert before `</body>`).

**Calendar embed (works inside footerCode):** `<iframe src="https://api.leadconnectorhq.com/widget/booking/{CALENDAR_ID}" style="width:100%;border:none;min-height:720px;" scrolling="no"></iframe>` + `<script src="https://link.msgsndr.com/js/form_embed.js"></script>`. Renders the live booking form.

**GHL funnel CLONE drops page tracking code:** Cloning a funnel ("Apply - High Risk" → copy) produced a page with `trackingCode:{}` — i.e. an EMPTY shell (no content, no pixels), even though section/row/col ids were copied identically. **A clone of a custom-HTML lander is NOT a 1-for-1 dupe** until you copy `trackingCode` (header+footer) + `pageStyles` from the original page's data into the clone and re-save via the autosave API. Verify with the preview URL `https://sub.clientdomain.com/preview/{PAGE_ID}?notrack=true`.

**Find a page's id:** `GET backend.leadconnectorhq.com/funnels/funnel/list?locationId={LOC}&limit=50` → funnels[].steps[].pages[0] is the pageId; steps[].url is the step path.

**chrome-master (CDP :9222) is already GHL-authenticated** — `playwright.chromium.connect_over_cdp("http://localhost:9222")`, use `browser.contexts[0]`, drive directly. No cookie/session cloning needed (that's only for the separate chrome-devtools-mcp browser).

**Branch logic next time editing a GHL page programmatically:**
- If builder canvas blank/un-driveable → don't fight it; go straight to the autosave API.
- If cloning a custom-HTML lander → assume trackingCode was dropped; copy header/footer/pageStyles from original, re-save.
- Always capture a real autosave envelope first (for pageVersion + integrations + meta), swap pageData only.
- Verify via the `/preview/{pageId}` URL screenshot before publishing.

**Tags:** ghl, page-builder, funnel-clone, trackingCode, autosave-api, calendar-embed, custom-html-lander, cdp, playwright

## [2026-06-17] ghl-embedded-form-submit-is-a-black-box (no signal, no redirect, sanitized thankyou)

**Symptom:** Needed "after form submit, show/redirect to a calendar" on a GHL funnel page where the application form is an inline GHL form embed (`<iframe src="sub.clientdomain.com/widget/form/{id}" data-layout="{'id':'INLINE'}">`). Could not trigger anything on submit.

**What's true about inline GHL form embeds on submit (verified with real submits):**
- The form POSTs `backend.leadconnectorhq.com/forms/submit` (lead IS captured) — but posts **NO postMessage** the parent can use. The header conversion-tracker listens for `form_submitted`/`set-sticky-contacts`/`hsFormCallback`/`modify-parent-url` — **none fire** on submit for this form. (Implication: a partner's Google/Meta conversion pixels likely AREN'T firing on submit either — separate gap to check.)
- It does **NOT redirect the parent.** The form config's `conditionalLogic[].outcome.redirectToUrl` (→ processing-application-180279) and `formAction.actionType` "1"/"2" + `redirectUrl` do **nothing** for inline embeds. Tested original + 3 clones, every industry: stays on page, shows thank-you *inside* the iframe.
- The form iframe does **not reload** and its container is fixed `height:100%` → no load event, no height-change to detect.
- **thankyouText is stored raw but SANITIZED at render** — injected `<script>`/`<img onerror>`/postMessage are saved by the API but stripped/non-executing when displayed. (An `<a target="_top">` link would survive and navigate the parent on a user click, but the form didn't reliably switch to the thank-you view in testing.)
- The **form builder** (`/v2/location/{loc}/form-builder/{id}`) is a canvas SPA, **opaque to a11y/automation** (only "×" exposed) — same as the page builder. Can't set "On Submit → Open URL" via automation.

**So: there is NO automatable page-side trigger for "do X after this form submits."** The only fully-auto path is setting the form's On-Submit redirect **manually in the form builder UI** (human, ~30s) → then redirect to `?step=book` and reveal the section on that param.

**Reliable workaround shipped:** a click-to-reveal CTA on the page (`<a onclick>` → JS hides `.survey-container`, shows the hidden calendar `<section>`), plus a `?step=book` URL-param reveal. One click, but 100% reliable and fully automatable.

**Form API facts (services host):**
- GET form: `GET services.leadconnectorhq.com/forms/{id}` → `{form:{...formData.form...}}`.
- CREATE form (clone): `POST services.leadconnectorhq.com/forms/` with the raw form object; strip server-only fields the 422 names (`_id, dateAdded, dateUpdated, versionHistory, updatedAt, updatedBy, deleted`). Returns new `_id`.
- DELETE form: `DELETE services.leadconnectorhq.com/forms/{id}` → 200.
- PUT to that path = 404 (update is NOT PUT here; use the builder or re-create).
- Forms list: `GET backend.leadconnectorhq.com/forms/?locationId=...&limit=N`.

**reCAPTCHA on these forms passes invisibly when driven via chrome-master over CDP** (real profile, `navigator.webdriver` false) — a real Playwright `.click()` on SUBMIT fires it; scripted `el.click()` does NOT (untrusted event → no token). So end-to-end form testing IS possible via chrome-master, but a trusted click is required.

**Tags:** ghl, forms, inline-form-embed, form-submit, redirect, recaptcha, thankyou-sanitized, conversion-pixels, services-api, form-builder-opaque

---

## [2026-06-18] drive-ghl-via-backend-api-not-the-builder-ui

**Symptom:** Automating edits inside the GHL page-builder / funnel UI is chronically unreliable — "invisible fields," flaky clicks, elements that never render. Recurring time-sink.

**Cause:** GHL's builder is a nested **cross-origin iframe** (`page-builder.leadconnectorhq.com`) that Patchright never injects under automation. The UI is the wrong surface. The builder, forms, and pipelines are all backed by `backend.leadconnectorhq.com` JSON endpoints — the action surface. Every GHL automation in the stack that WORKS skips the UI (`ghl_scan_contacts`, CAPI relay, MP monitor → `services.leadconnectorhq.com`); every one that's flaky fights the iframe.

**Source:** deepresearch 2026-06-18 (GHL UI automation reliability diagnosis).

**Branch logic (the GHL automation decision tree):**
- **Edit page content / funnel settings / read page HTML** → `backend.leadconnectorhq.com/funnels/...` with a JWT harvested from the live session (the lost `ghl_funnel_editor.py` pattern — rebuild it; primitives `fetch_api()`/`get_localstorage()` exist). Page HTML lives in `pageData.trackingCode.footerCode` for custom-coded funnels.
- **Read contacts / opportunities / pipelines / conversations** → REST `services.leadconnectorhq.com` (Version `2021-07-28`). Note per-endpoint scopes (forms/customFields often 401 — see prior entries).
- **Publish a page** (no REST endpoint exists) → real **chrome-master MCP** UI click on the master profile, NOT Patchright. Path documented in `ghl-funnel-editor.md`.
- **Submit/test a form end-to-end** → chrome-master CDP click (trusted event; passes invisible reCAPTCHA — see prior entry).
- The auth surface is the browser; the action surface is the API. Don't conflate them.

**Tags:** ghl, page-builder, iframe, backend-api, leadconnectorhq, jwt-harvest, footerCode, publish, api-first, chrome-master-mcp

---

## [2026-06-18] drive-ghl-via-backend-or-correctly-built-browser

**Symptom:** Refinement of the entry above after deeper external recon. The earlier "drive via backend API not UI" framing was right but incomplete, and the companion browser-automation note overclaimed that iframe fields are "structurally unreachable."

**Cause / verified facts (web-sourced, June 2026):**
- **Official GHL API v2 is READ-ONLY for funnels/pages.** Entire Funnels API is read-only metadata; the ONLY write is URL redirects. No read-page-HTML, no edit, no publish, no "page-published" webhook (GHL ideas board open request confirms the gap). So the official API can NEVER edit/publish page content.
- **CRM surface is full CRUD** via official API + PIT: contacts, opportunities, pipelines, conversations, calendars, custom fields, custom values, media, social planner. Rate limit 100 req/10s burst + 200k/day. This is ~80% of "do something in GHL" and should never touch a browser.
- **The internal `backend.leadconnectorhq.com` path is a TREADMILL.** Thin public RE corpus; the PUBLISH handshake has ZERO public prior art (nobody's captured it). Auth is mid-migration (Firebase `token-id` → v2 JWT, both live, 1hr TTL), session-bound (rejects a clean PIT — must harvest from a logged-in session), and must run from a real Chrome network stack (JA3/JA4), not python `requests`. Best public auth reference: `BusyBee3333/Go-High-Level-MCP-2026-Complete` (75★, documents both auth flows + refresh endpoints/TTLs).
- **The builder iframe is reachable.** Confirmed cross-origin (`app.gohighlevel.com` → `page-builder.leadconnectorhq.com`) over **postmate**/postMessage RPC. Playwright `content_frame`/`frame_locator` reaches OOPIFs natively (no flags). The "blank builder under automation" symptom has zero external corroboration — most likely our own heavy stealth degrading the inner frame's `__cf_bm` bot-score (see stealth.md), or racing the postmate handshake — NOT a hard wall.

**Source:** deepresearch 2026-06-18 (GHL UI automation, deeper external pass; 4 web agents).

**Branch logic — the 3-layer GHL automation architecture:**
- **Layer 1 — CRM ops** → official API v2 + PIT. Never a browser. Mind per-endpoint scopes (forms/customFields often 401).
- **Layer 2 — page-content edits** → internal `backend.leadconnectorhq.com` with a JWT harvested from the live Chrome session (rebuild the lost `ghl_funnel_editor.py` from BusyBee header/refresh mechanics). Treat as DISPOSABLE — thin adapter, expect breakage, use only when bulk edits make UI clicking too slow.
- **Layer 3 — publish + UI-only actions** → browser done right: frame traversal (`content_frame`), semantic waits on the postmate handshake (NOT `networkidle`/sleeps), stealth GATED OFF (it's light CF), read-back/vision verify. Or sidestep via `@playwright/mcp` (traverses the iframe). **Keep publish as ONE verified UI click, not a reverse-engineering project.**
- Escalation if builder stays blank with stealth off → CF bot-score; go vision (Computer Use Opus 4.8 → local UI-TARS-1.5-7B), which is frame-blind.

**Tags:** ghl, api-v2-readonly, funnels-api, three-layer, backend-treadmill, publish-no-prior-art, postmate, oopif, playwright-mcp, jwt-harvest

---

## [2026-06-18] VERIFIED internal funnel-builder read/write contract (Layer 2 works)

**Symptom:** N/A — capability discovery. The earlier "internal backend = treadmill" framing was directionally right but too pessimistic for READ + AUTOSAVE, which turned out to be a clean, stable, live-verified contract. (Only Publish remains genuinely hard.) Captured so the next build skips the trial-and-error.

**Cause / verified facts (live-probed 2026-06-18, all via Playwright `ctx.request` on the master Chrome :9222 — Chrome net stack beats Cloudflare JA4; python `requests` does NOT work):**
- **Auth harvest:** sniff ANY `backend.leadconnectorhq.com` request (Playwright `page.on("request")`) for headers `authorization` + `token-id` (both JWTs) + `version` + `channel` + `source`. token-id TTL ~15–30 min — refuse if <120s. The master Chrome must have a logged-in GHL tab (it did, headless=new).
- **READ:** `GET /funnels/builder/page/data?pageId=<id>` → 200. Content is **TOP-LEVEL**: `{funnelId, stepId, locationId, pageId, sections, settings, general, pageStyles, trackingCode:{headerCode,footerCode}, popups, popupsList, traceId}`. Page HTML = `resp["trackingCode"]["footerCode"]` (NOT under a `pageData` wrapper — old memory was wrong). Form = `popups[0].id=="hl_main_popup"` + `popupsList`.
- **WRITE (draft):** `POST /funnels/builder/autosave/{pageId}` body `{funnelId, pageVersion:1, pageData:<the full GET object minus traceId>}` → **201**, returns a Firebase Storage pointer. pageVersion=1 accepted. **Autosave = DRAFT ONLY — the live URL is unchanged until Publish.**
- **PAGE LIST:** `GET /funnels/page?funnelId=<fid>&locationId=<loc>&limit=20&offset=0` — `limit` must be **≤20** and `offset` is **required** (else 422).
- **Required headers on every call:** the harvested `authorization`+`token-id`+`version`+`channel`+`source`, plus `origin: https://page-builder.leadconnectorhq.com` (and `content-type: application/json` on writes).
- **Builder iframe IS reachable** — confirmed, stock Playwright frame traversal, stealth-off, headless. So Layer-3 Publish via `frame_locator` is viable later.

**Source:** deepbuild 2026-06-18 — rebuilt `shared/ghl_funnel_editor.py` (`GHLFunnelEditor` class). Detail + IDs in memory [[ghl-funnel-editor]].

**Branch logic:**
- To edit page content: `python3.12 -m shared.ghl_funnel_editor` or `from ghl_funnel_editor import GHLFunnelEditor`. Edit = string-swap on `trackingCode.footerCode` (two-pass sentinel), carry `popups`/`popupsList`/`sections` untouched, assert `has_form_popup` after.
- **NEVER autosave a live page** (apply-highrisk `<ID>` = a partner's paid traffic, apply-merchant `<ID>`, source `<ID>`) — `LIVE_PAGES` allowlist refuses unless `force=True`. Test writes on orphan `<ID>` (funnel `<ID>`, unbound/invisible).
- If `autosave` returns non-201 → re-harvest token (likely expired) and retry once; if still failing, alert + abort (don't loop).
- Publish still needs a trusted UI click — separate task, not in this module.

**Tags:** ghl, internal-api, funnel-builder, page-data, autosave, footerCode, pageVersion, ctx-request, ja4, token-harvest, live-page-guard, ghl_funnel_editor

## [2026-06-18] ghl-workflow-builder-wont-render-under-automation (regression vs 06-17)

**Symptom:** Opening a GHL workflow builder URL (`app.gohighlevel.com/v2/location/{loc}/automation/workflows/{id}`) under automation renders a BLANK page — the cross-origin builder iframe (`client-app-automation-workflows.leadconnectorhq.com`) never injects. Verified blank in BOTH chrome-devtools-mcp's Chrome (45s+ `wait_for` timeout, no nodes) AND Playwright `connect_over_cdp("http://127.0.0.1:9222")` against the GHL-authed chrome-master daemon (40×1.5s poll, only the parent frame present; app-root warmup `goto(dashboard)`+6s before deep-link did NOT help; screenshot = empty pale bg).

**Cause:** Unconfirmed. Two candidates: (a) the :9222 daemon Chrome was saturated (22 open pages in `contexts[0]`) → SPA resource contention / route-guard stall; (b) a GHL build change since the 06-17 session-clone that gates the builder under headless/automation contexts. NOT a session/auth problem — :9222 was logged in (ghl_funnel_editor harvested live tokens from it the same session) and the parent app shell URL loaded.

**Source:** deepbuild 2026-06-18 (audit+update the client MP nurture "2c) Prequal → App Nurture"). Directly CONTRADICTS browser-automation.md [2026-06-17] ghl-iframe-cdp-session-clone which built all 9 nodes of 2c via Playwright-on-iframe. So that technique is now FLAKY, not reliable.

**Branch logic (next time you must drive the GHL workflow builder):**
- If happy path: connect :9222, `goto(deep_url)`, poll frames for `.vue-flow__node`.
- If blank after ~60s: **first close the daemon's excess tabs** (22 open pages is the prime suspect) — `for p in ctx.pages[:-1]: p.close()` (keep one), then retry. Resource contention is the cheapest fix to rule out.
- If still blank: try a FRESH dedicated Chrome with `--user-data-dir=$(mktemp -d)` + the full cookie session-clone (dual-domain `.gohighlevel.com` + `.leadconnectorhq.com`) per the 06-17 recipe, rather than reusing the cluttered daemon context.
- If STILL blank: assume GHL gated the builder under automation → fall back to (a) reading the workflow def via internal API if the endpoint can be sniffed from a real browser load, or (b) hand the operator a paste-ready change checklist (DRAFT edits + copy) and have them do the ~5-min UI edit. Don't burn unbounded cycles forcing the render.
- Read-only chrome-devtools-mcp snapshots of the builder are ALSO unreliable (same blank) — don't assume "reads work, only writes are hard."

**Tags:** ghl, gohighlevel, workflow-builder, vue-flow, iframe, render-failure, regression, playwright, connect_over_cdp, 9222, chrome-devtools-mcp, daemon-saturation

**UPDATE 2026-06-18 (same run, escalated):** Tab-saturation was NOT the cause. A FULLY ISOLATED fresh `pw.chromium.launch(headless=False)` with 36 cloned cookies + 20 localStorage keys from the live :9222 session ALSO rendered blank (parent shell title "the client" loads, builder iframe never injects). So 3 independent contexts failed → this is a **GHL-side gate on the workflow builder under automation**, not saturation/session/contention. **Revised branch logic: do NOT waste cycles on tab-closing or session-cloning for the WORKFLOW builder — they don't fix it.** Go straight to: (a) hand the operator a paste-ready DRAFT-edit checklist (~5 min human UI edit), or (b) sniff the internal workflow-def API from a REAL human browser load and edit via API if write is safe. NOTE: the FUNNEL page-builder API path (ghl_funnel_editor.py) still works fine — this gate is specific to the AUTOMATION/workflow builder, which has no known API editor yet.

**UPDATE 2026-06-18 (final, tab-close empirically ruled out):** Closed ALL 22 daemon tabs (ctx down to 1 page, zero contention) in the REAL :9222 daemon Chrome and re-navigated → STILL blank (parent shell title "the client", builder iframe never injects). 4 independent attempts total all blank. Tab-saturation DEFINITIVELY not the cause. Confirmed: GHL gates the automation/workflow builder under automation. Only viable edit paths = human UI paste OR (untested) internal workflow-def API. Stop trying to render it.

## [2026-06-18] ghl-workflow-builder-renders-via-clickthrough-NOT-deeplink (corrects same-day regression entry)

**Symptom:** Earlier same day I concluded "GHL gates the workflow builder under automation" after 4 blank renders. WRONG diagnosis. The real cause: I was **deep-linking** the workflow URL.

**Cause:** Deep-linking `app.gohighlevel.com/v2/location/{loc}/automation/workflows/{wfId}` renders BLANK under automation (parent shell only, builder iframe never injects) — same class as the page-builder /v2 deep-link blank. The builder loads fine when you **navigate the SPA and click through**: open the workflows LIST, the automation UI lives in the cross-origin iframe `client-app-automation-workflows.leadconnectorhq.com`, then click the FOLDER ("3) Merchant Processing") then the workflow row — builder loads in that same iframe with `.vue-flow__node` elements. NOTE: workflows are nested in FOLDERS; the list shows folders first, not workflows.

**Source:** deepbuild 2026-06-18 (edit 2c nurture). Supersedes the earlier "[2026-06-18] ghl-workflow-builder-wont-render-under-automation" entry above — that was deep-link-only; tab-closing/session-clone were red herrings.

**Branch logic (drive the GHL workflow builder via Playwright on :9222):**
- connect_over_cdp :9222 → goto workflows LIST (not the workflow deep-link) → find frame whose url has `client-app-automation-workflows` → within THAT frame: click folder text, then workflow-name text → poll that frame for `.vue-flow__node`.
- Search/click WITHIN the automation iframe, never the parent page (parent only has the GHL nav shell).
- vue-flow nodes sit under the fixed top toolbar → real `.click()` gets intercepted by the header/Settings-tab → use `node.dispatch_event("click")` to open a node's config drawer.

**Tags:** ghl, workflow-builder, vue-flow, iframe, click-through, deep-link-blank, folders, playwright, dispatch_event, corrects-prior

## [2026-06-18] ghl-workflow-internal-api (read+trigger work; auto-save has commit-guard)

**Symptom:** Need to edit a workflow's trigger + message bodies programmatically (builder UI dropdowns/rich-text are fiddly).

**Cause / mapped API (harvested-token channel, same as ghl_funnel_editor — `backend.leadconnectorhq.com`, headers authorization+token-id+version 2021-07-28+channel APP+source WEB_USER):**
- `GET /workflow/{loc}/{wfId}` → full def. Message content is INLINE at `workflowData.templates[]` (each node: `attributes.html` for email + `attributes.subject`, `attributes.body` for SMS; links inline as plain-text URLs). Carries `version`, `dataVersion`, `status`, `fileUrl` (Firebase), `triggersFilePath`.
- `PUT /workflow/{loc}/trigger/{triggerId}` → **WORKS (200).** Body = the trigger obj; the form filter is `conditions:[{field:"form.id",operator:"is-any-of",value:[<formIds>],title:"Form is",type:"string"}]`. **To make a trigger fire on multiple forms, append form IDs to that `value` array + set `triggersChanged:true` + PUT.** Verified: added booked-lander form `<ID>` to 2c alongside `<ID>`, builder confirmed both. No GET on this path (404) — capture the body from a builder "Save Trigger" PUT, or reconstruct.
- `PUT /workflow/{loc}/{wfId}/auto-save` → **BLOCKED for out-of-band edits.** Full-body PUT returns 422 "version is outdated" (must GET fresh version first), then even with fresh `version`/`version+1` returns 422 **"previous changes were not committed. Please refresh and try again."** → workflow save is a **two-phase draft/commit**; a pending uncommitted state (left by the trigger PUT and/or builder) blocks new auto-saves. Commit endpoint NOT yet found. So trigger edits = easy via API; message-body edits via auto-save = blocked until the commit step is reverse-engineered (or done in the builder UI).

**Source:** deepbuild 2026-06-18 (2c nurture booked-call rework). Trigger multi-form add shipped; 5 message CTA swaps deferred (still app-pointing, draft, zero corruption).

**Branch logic:** Trigger changes → PUT /trigger/{id} (reliable). Workflow-data/message changes → try auto-save with fresh GET version; if "previous changes were not committed" persists, do the message edits in the builder UI (open the workflows list → folder → workflow → node via dispatch_event) OR find the commit endpoint. Never assume auto-save committed — re-GET and check the content changed.

**Tags:** ghl, workflow, internal-api, backend-leadconnectorhq, trigger, auto-save, version-422, two-phase-commit, form-filter, multi-form, harvested-token

## [2026-06-18] ghl-workflow-auto-save-commit-CRACKED (full edit path now works end-to-end)

**THE FIX (supersedes the "two-phase commit guard / blocked" note above — it's SOLVED):** The workflow `PUT /workflow/{loc}/{wfId}/auto-save` rejects out-of-band PUTs with 422 "previous changes were not committed" because the builder's body carries fields a naive GET-def body lacks. Decoded by capturing a REAL builder save (edit a node in the UI → "Save Action" → capture the PUT request body+headers). The body MUST include:
- `isAutoSave: true`
- `autoSaveSession`: an OBJECT `{workflowId, id:<uuid>, userId, ...}` — the live editing-session token the builder mints on load. **Reuse a freshly-captured one** (capture via a builder save in the same window; it stays valid long enough to PUT).
- `version`: = **CURRENT** version from a fresh GET (NOT version+1 — sending +1 still 422s). dataVersion unchanged.
- `triggersChanged:false`, `oldTriggers`/`newTriggers` (carry the CURRENT trigger objects — these include the form.id filter, so if you edited the trigger, make sure the envelope's newTriggers reflect it or you'll revert it), empty `modifiedSteps`/`createdSteps`/`deletedSteps` are fine.
Cleanest recipe: **capture one real builder-save body (the "envelope") → GET fresh def for current version → set envelope.version=current → apply your edits to envelope.workflowData.templates[].attributes (html for email, body for sms) → PUT.** Verified 200, all 5 message bodies of 2c rewritten this way (2 via UI, 3 via this API path).

**UI-edit path (also works, use for one-offs):** open builder via click-through (list→folder→workflow, inside `client-app-automation-workflows` iframe) → open a node with `node.dispatch_event("click")` (plain click is intercepted by the fixed top toolbar) → the message field is a `[contenteditable=true]` div (SMS) or rich editor (email); set via `fill`/keyboard → click "Save Action" → fires the auto-save with the right session automatically (200).

**GOTCHA:** action nodes expose TWO elements with the same `data-id` (the `.vue-flow__node` wrapper + an inner `.node-parent`) → selector must be `.vue-flow__node[data-id="..."]` + `.first` or you hit a strict-mode violation. Trigger node has only one.

**Source:** deepbuild 2026-06-18 — 2c nurture booked-call rework, COMPLETED end-to-end (trigger multi-form + all 5 message CTAs → booking, still draft).

**Tags:** ghl, workflow, auto-save, commit, isAutoSave, autoSaveSession, version, contenteditable, dispatch_event, vue-flow, data-id-duplicate, SOLVED

## [2026-06-19] ghl-email-from-must-be-verified-sending-domain

**Symptom:** A workflow email's from-address set to `<email>` (root domain) would silently spam-fold/bounce — root clientdomain.com is NOT a verified dedicated sending domain in GHL.

**Cause:** GHL deliverability requires the from-domain to be an authenticated/warmed Dedicated Sending Domain (Settings→Email Services→Dedicated Domain). the client's verified domains are SUBDOMAINS: **sub.clientdomain.com** (default, warmed) + **sub.clientdomain.com**. Root clientdomain.com has no DKIM/SPF setup there → mail from @clientdomain.com isn't aligned.

**Source:** deepbuild/audit 2026-06-19 (2c nurture pre-publish check; full MP send-from audit).

**Branch logic (any GHL workflow/email from-address):**
- Set from-address on the **verified domain only** (sub.clientdomain.com). Live the client emails use the merge tag **`{{location.email}}` = <email>** (auto-correct + maintainable) or `{{user.email}}` (assigned rep). Hardcoding @clientdomain.com root = silent deliverability failure.
- Before publishing any sending workflow, verify the from-domain at Settings→Email Services→Dedicated Domain (look for SSL Issued + Active + a warmup stage).
- Reply tracking: leave **Reply Address EMPTY** (a custom reply-to BREAKS GHL conversation tracking + breaks stop-on-response); use "Forward to assigned user" ON to also push replies to the rep's inbox.

**Tags:** ghl, email, deliverability, sending-domain, dkim, from-address, location.email, reply-tracking, stop-on-response

## [2026-06-19] ghl-if-else-branch-via-api (WIN — reusable recipe)

**Context:** Needed to add an If/Else gate ("exclude Peptides from the whole nurture") to workflow 2c via API — the builder's NaiveUI condition/filter dropdowns render options in a clipped portal below the drawer fold that Playwright can't reliably click (tall-viewport helped select a field but not operator/value), and the tab-handoff to the user failed (automation's tab ≠ user's visible tab after many new_page() calls).

**Solution — a GHL If/Else is 3 coordinated nodes in workflowData.templates:**
1. **condition node** — `type:"if_else"`, `nodeType:"condition-node"`, `cat:"conditions"`, `next:[YES_id, NONE_id]` (array, order matters: yes-branch first). `attributes`: `{currentRecipeType:"CUSTOM", branches:[{id:YES_id, name:"Branch", segments:[{__segmentId, operator:"or", conditions:[{conditionType:"opportunities", conditionSubType:"<customFieldId>", conditionOperator:"==", conditionValue:"Peptides", __conditionId, ifElseNodeId:"", __customFieldType__:"standard", isWait:false, nestedDropdownTypes:[...], allowIsOperatorTypes:[...]}]}], operator:"and", showErrors:false, branchNameError:"Branch name cannot be empty!"}], operator:"and", if:true, conditionName:"Condition", version:2, noneBranchName:"None"}`. **branches[0].id MUST equal the YES branch node id.**
2. **branch-yes node** — `nodeType:"branch-yes"`, name "Branch", `parentKey`+`parent`=condition id, `sibling:[NONE_id]`, `attributes:{if:false,conditionName:"Condition",operator:"and",branches:[]}`. **Omit `next` entirely → that branch dead-ends (= exit workflow).** Renders as "→ END".
3. **branch-no node** — `nodeType:"branch-no"`, name "None", `parentKey`+`parent`=condition id, `sibling:[YES_id]`, `attributes:{else:true}`, `next:<first action of else path>`.
- Then **re-parent** the node that was the entry (set its `parentKey` = branch-no id). To insert at the top, make the condition node the root (order 0, NO parentKey) and prepend the trio to templates in traversal order [cond, yes, no, ...rest].

**Persisting:** PUT to `/workflow/{loc}/{wfId}/auto-save` with `isAutoSave:true` + the captured `autoSaveSession` object + `version`=current workflow version (loop [v, v+1] on 422). **createdSteps/modifiedSteps/deletedSteps can stay `[]` — GHL diffs the full templates server-side** (they're empty even in real builder saves). `triggersChanged:false` + omit newTriggers → trigger object untouched.

**VERIFY (mandatory, silent-failure guard):** (1) read-back the def — confirm trio present + entry node re-parented + condition.next correct; (2) screenshot the builder canvas — confirm GHL renders the branches and the else-path connects to the next action (an orphaned else = nobody enters). Both passed here.

**Gotcha — trigger filters can't EXCLUDE:** the "Form Submitted" trigger's "Add filters" exposes form fields (e.g. "What Industry are you in?") but as include-style (is / is any of), no clean "is not". To EXCLUDE a value, use this If/Else gate (route match → END), not a trigger filter.

**Gotcha — trigger reverts:** a workflow auto-save that grafts `newTriggers` from a stale envelope can silently reset a multi-form trigger to a single form. Re-assert the trigger (PUT `/trigger/{id}` with full `conditions[].value`) as the LAST write before publish, and verify via the builder node text.

**Tags:** ghl, workflow, if_else, condition-node, branch-yes, branch-no, sibling, auto-save, api, opportunities-field, exclude, peptides, trigger-revert, silent-failure

## [2026-06-22] ghl-find-opportunity-guard + editing-PUBLISHED-workflows + fresh-autoSaveSession

**Goal:** Add a "Find Opportunity → if still in stage X, continue; else remove (dead-end)" guard before each action in a workflow (per-send re-check).

**find_opportunity node format** (multi-path action with predefined transitions):
```
{id, type:"find_opportunity", name, cat:"multi-path", workflowsActionType:"INTERNAL",
 next:[FOUND_id, NOTFOUND_id], parentKey:<prev>, parent:<prev>, order:N,
 attributes:{ sorting:"latest", type:"find_opportunity", cat:"multi-path", convertToMultipath:true,
   __customInputFields__:[ {__customInputs__:{}, value:"eq", secondValue:"<PIPELINE_ID>", filterField:"pipeline_id"},
                            {__customInputs__:{}, value:"eq", secondValue:"<STAGE_ID>", filterField:"pipeline_stage_id"} ],
   __customInputs__:{}, __name__:"Find Opportunity in <pipeline>",
   transitions:[ {id:FOUND_id, name:"Opportunity Found", fields:[], meta:{__branchKey__:"predefined_Opportunity Found"}, conditionType:"pre-defined"},
                 {id:NOTFOUND_id, name:"Opportunity Not Found", fields:[], meta:{__branchKey__:"predefined_Opportunity Not Found"}, conditionType:"pre-defined"} ] }}
```
Plus two `transition` nodes (cat:"transition") — `Opportunity Found` (next→the action) and `Opportunity Not Found` (no next = dead-end = removed). Re-parent the action node's `parentKey` to the Found transition; set the preceding node's `next` to the find node. (Filtering by `pipeline_stage_id` makes "Found" == still in that stage. `filterField:"pipeline_stage_id"` inferred — verify via execution logs that progressed leads hit "Not Found".)
- **the client MP pipeline** = `<ID>` ("4. Merchant Processing"); stages: Form Submitted `<UUID>`, Application Submitted `64d0661a...`, Tagada, Need Docs, Slack Pending, Underwriting, Approved, Processing, Closed, Lost.

**BLOCKER 1 — can't auto-save a PUBLISHED workflow:** `/auto-save` returns 422 `"Cannot auto save workflow which is not draft"`. To edit a published workflow via API you must first **unpublish → draft** (flip the builder Draft/Publish switch — flipping alone sets draft, the Save click may time out but status flips), edit via auto-save, then **re-publish** (flip switch→Publish + click "Save", verify status via API). This PAUSES the live flow for the draft window (in-flight contacts resume on re-publish; new submits during the window don't enter) — keep it short.

**BLOCKER 2 — stale autoSaveSession = 422:** reusing an `autoSaveSession` captured on a prior day gives 422 `"previous changes were not committed"` / `"version is outdated"`. The session is per builder-edit-session and expires. **Fix: capture a FRESH session in the same script** — navigate into the builder, open a node by its label (`get_by_text("Email 1")` — `dispatch_event` on `[data-id]` was flaky), click **"Save Action"** to fire a real builder auto-save, capture that PUT's `post_data.autoSaveSession`, then use it for your build PUT (same page/session). Version: loop `[curV, curV+1, curV+2]`.

**Auth harvest:** `GHLFunnelEditor.harvest_tokens()` failed on Jun 22 ("No internal-API request seen"). Bypass: Playwright request-listener captures the `authorization` (+token-id/channel/source/version) header off any `leadconnectorhq.com` ...`workflow`... request inside the builder; replay via `ctx.request`.

**Tags:** ghl, workflow, find_opportunity, multi-path, transition, pipeline_stage_id, auto-save, published-vs-draft, autoSaveSession, stale-session, token-harvest, remove-from-workflow

## [2026-06-22] ghl-data-availability-for-dashboard-surfacing (call gap + dnd + nurture-step)

**Context:** Scoping what per-lead status we can surface on the ops dashboard attribution dash for the 2c MRP nurture (did-the rep-call / nurture-step / opted-out). Probed GHL's actual API (PIT token, services.leadconnectorhq.com).

**Findings (what's gettable on the PUBLIC API):**
- **Opt-out = FREE & reliable:** `GET /contacts/{id}` → `dnd` (bool) + `dndSettings` (per-channel object: Email/SMS/Call/WhatsApp/GMB/FB, each status active/inactive). Populates on SMS STOP / unsubscribe / manual DND. Just pull + render.
- **Tags also free:** contact `.tags` (e.g. peptides/tagada) — usable for cheap status chips.
- **Conversations/messages:** `GET /conversations/search?locationId=&contactId=` (200) → `GET /conversations/{id}/messages` returns `messages[].messageType`: `TYPE_EMAIL`, `TYPE_SMS`, `TYPE_CALL`, `TYPE_ACTIVITY_OPPORTUNITY`, `TYPE_ACTIVITY_APPOINTMENT`. Lets you COUNT nurture emails/SMS delivered + see appointment activity per contact.

**GAP — "did the rep call" is NOT in GHL when the rep uses a personal phone:** `TYPE_CALL` only logs calls made THROUGH GHL's dialer/click-to-call (or manually logged). the rep does speed-to-lead from his personal cell → zero CALL records on his contacts. Don't promise "did the rep call" off GHL data. Fixes: (A) one-tap "Mark Called" dashboard control that writes a tag/note/custom-field → render "Called ✓" (cheapest, no habit change); (B) rep uses GHL click-to-call (best data, requires habit change); (C) GHL-only = mostly blank.

**GAP — per-contact "which workflow step" has no clean public-API field.** The live enrollment-history / enroll-stats-cache endpoints are on `backend.leadconnectorhq.com` (internal, need a harvested-session JWT) — too fragile for a cron'd server-side dashboard (PIT-only). RELIABLE path = stamp a custom field (e.g. `nurture_step`) or tag at each workflow node, then read it via the stable `/contacts/{id}` API. Costs one workflow republish. Approx alternative = infer step from TYPE_EMAIL/SMS counts in the conversation (no edit, fuzzy).

**Branch logic (next time surfacing GHL per-lead status on a dashboard):**
- Opt-out / tags / message-counts / appointments → pull from public API directly, ship now.
- Call status → assume NOT in GHL if rep uses personal phone; add a capture mechanism, don't read-only.
- Workflow step → stamp a custom field in the workflow (read via contacts API); do NOT depend on the internal enrollment endpoint from a cron'd service.

**Tags:** ghl, dnd, dndSettings, opt-out, conversations, messageType, TYPE_CALL, call-logging, click-to-call, personal-phone, workflow-step, custom-field-stamp, enrollment-history, public-api, dashboard

## [2026-06-23] ghl-enroll-stats-cache-array-param-encoding

**Symptom:** `GET backend.leadconnectorhq.com/workflows/status/search/enroll-stats-cache?workflowIds[]=<wid>` returns HTTP 400.

**Cause:** The `workflowIds[]` array query param must be URL-encoded as `workflowIds%5B%5D=<wid>`; passing a literal `[]` (or letting the client mangle it) 400s. (Per-contact workflow enrollment "current step" has no clean public-API field anyway — the enrollment-history list lives behind internal backend endpoints needing the harvested-session JWT; for cohort analysis, isolating by the dashboard lead's `added` timestamp from /api/attribution is more reliable than the internal enrollment endpoint.)

**Source:** deepresearch 2026-06-23 (2c nurture performance dive).

**Branch logic:** Need workflow enrollment counts → use `workflowIds%5B%5D=` encoding. Need per-contact nurture step/cohort outcomes → prefer dashboard /api/attribution filtered by lead.added over the fragile internal enrollment-history endpoint.

**Tags:** ghl, workflow, enroll-stats, enrollment-history, array-param, url-encoding, cohort-analysis

## [2026-07-07] ghl-meter-only-wrapped-get-post

**Symptom:** New GHL write-back code (PUT /opportunities/{id}) was completely invisible to the shared 200K/day burn meter — the exact blind-spot class that caused the 2026-06-26 rate-limit incident.

**Cause:** `shared/ghl_meter.py` `meter.install()` monkeypatched only `requests.get` and `requests.post`, never `put`/`patch`. Any PUT/PATCH caller burned the shared per-location cap unmetered.

**Source:** deepbuild Risk Watch build. Fixed: install() now wraps get/post/put/patch.

**Branch logic:** Any new GHL WRITE code (PUT/PATCH) is now metered automatically. If you see unattributed burn, confirm the caller imported ghl_meter AND that install() covers its verb.

**Tags:** ghl, ghl_meter, rate-limit, put, patch, write-back, burn-meter

## [2026-07-07] ghl-opportunity-custom-field-must-be-created

**Symptom:** Writing a risk-band value to an opportunity custom field: need a field id, but all 61 existing custom fields on the client location (<ID>) are model=`contact`. GHL does NOT auto-create a field from an unknown id — writes to a nonexistent field silently no-op/400.

**Cause:** Opportunity-model custom fields must be created explicitly. `POST /locations/{loc}/customFields` with `{name, dataType:"TEXT", model:"opportunity"}` returns 201 with the new id (created `<ID>` = key `opportunity.client_risk_band`). Write-back then works via `PUT /opportunities/{id}` body `{customFields:[{id, field_value}]}` with the SAME `GHL_API_KEY` (Bearer, Version 2021-07-28).

**Source:** deepbuild Risk Watch build (validated live: PUT then read-back confirmed persistence).

**Branch logic:** Before any custom-field write-back: confirm the field EXISTS on the right MODEL (contact vs opportunity). Create via POST customFields if missing, capture the id. SCOPE QUIRK: `GET /locations/{loc}` 403s with this key but `GET /locations/{loc}/customFields` returns 200 — do NOT smoke-test GHL auth against `/locations/{loc}`, use `/opportunities/search` or `/customFields`.

**Tags:** ghl, custom-field, opportunity, model, write-back, 403, scope

## [2026-07-07] ghl-norm_url-double-scheme

**Symptom:** Merchant website fields coming out of `peptide_merchant_report.norm_url()` as `https://Https://merchantdomain.co.uk` (double scheme) or `https:/rejuven8...` (single slash) — a scan/SSRF guard rejects them as non-public and the merchant silently scores 'incomplete'.

**Cause:** `norm_url()` uses case-sensitive `startswith("http")`; a GHL field value already starting with capital `Https://` fails the check, so it prepends `https://` → double scheme.

**Source:** deepbuild Risk Watch build.

**Branch logic:** When consuming GHL website fields, sanitize before use: strip leading scheme runs case-insensitively (`re.sub(r'^(?:https?:/{0,2})+','',u,flags=re.I)`) then re-prepend one `https://`. Do not trust norm_url output as a clean URL.

**Tags:** ghl, norm_url, website, url-normalization, peptide, data-quality

## [2026-07-08] ghl-sync-wipes-firecrawl-resolved-website

**Symptom:** Risk Watch merchants show "no site" in the UI but still carry a risk band (Elevated/Moderate/Low) — an impossible/orphaned state. 29 merchants affected. website_source='missing' despite recovery having scored them.

**Cause:** `risk_watch/db.py` upsert_merchant did `website=excluded.website` unconditionally. The Firecrawl resolver finds a site for a GHL-siteless merchant, scores it (band written), persists website via set_website — but the next hourly `sync_roster()` upserts from GHL (which has NO website for these), overwriting the resolved website + source back to empty. Band persists (upsert doesn't touch current_band), site vanishes → orphan.

**Fix:** upsert now COALESCEs — `website=COALESCE(NULLIF(excluded.website,''), merchants.website)` so GHL's empty never wipes a resolved site. Plus `db.clear_band()` + recovery targets no-site-OR-no-band merchants: a merchant with no findable site gets its band cleared (honest Incomplete), not a fabricated score.

**Branch logic:** Any time a system merges a lower-fidelity source (GHL, empty fields) over enriched/derived data, COALESCE — never blind-overwrite. A derived field (resolved website, enrichment) must survive a re-sync of the source-of-record that lacks it.

**Tags:** ghl, sync, upsert, overwrite, coalesce, risk-watch, firecrawl-resolved, orphan-band

## [2026-07-08] paid-funnel-ghl-write-fail-discarded

**Symptom:** A public email-gate called `public_lead.capture()` (GHL `/contacts/upsert`) whose `(ok, detail)` return was discarded — `ok, _detail = capture(...)`. The function logged `log.error` internally on every failure path but there was NO `send_telegram` alert. On failure the visitor was still shown "your report is unlocked." A silent-failure-hunter agent rated this CRITICAL.

**Cause:** Swallowing the success/failure of the single most business-critical write in a PAID funnel. If the GHL key rotates, the location hits the shared 200K/day cap (429), or a custom-field id is wrong, the paid visitor believes they're captured, no contact lands, the contractor' n8n follow-up never fires, and the only trace is an ERROR line nobody tails. Silent revenue leak against ad spend.

**Source:** deepbuild Risk Watch public front door; caught by silent-failure-hunter subagent (CLAUDE.md "alert HIGH via send_telegram").

**Branch logic:** ANY external write in a paid/lead funnel must alert on failure, not just log.
- Check the return; on `not ok`, fire `alerts._send`/`send_telegram` with the specific detail (email, what was scanned, CRM error code) so a dropped-lead run is known the moment it starts.
- `/contacts/upsert` (not plain POST) to dedupe repeat emails; MRP attribution goes in a CONTACT custom field (`contact.executive_mrp` id `<ID>`), NOT the opportunity field.
- Confirm contacts.write scope on the PIT before wiring (a read-scope check is not enough).

**Tags:** ghl, contacts-upsert, paid-funnel, silent-failure, lead-capture, alert, send-telegram, risk-watch, public-scan
