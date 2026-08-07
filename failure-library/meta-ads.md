# Meta Ads Failure Library

Scar tissue from the client Meta ads work. Read before any Meta optimization decision; seed adversarial pre-mortem from these entries.

---

## [2026-06-10] fin-services-standard-events-blocked

**Symptom:** Any "performance-based" creator/affiliate platform (a creator platform, etc.) that pays out on Meta attribution silently can't work for the client — Purchase/Lead standard events never arrive from the pixel/CAPI for financial-services-categorized domains.

**Cause:** Meta "Core Setup" data-sharing restrictions (live Jan 13, 2025) block domains categorized as financial services from sending standard events (Purchase, Lead) via Pixel/CAPI. Custom events + first-party data only. This is category-level — applies to every fintech, every platform that leans on Meta attribution.

**Source:** deepresearch 2026-06-10 (a creator platform evaluation). WITHIN/Elevar/AdAmigo 2025 writeups; consistent with the client's existing CompReg custom-event staircase.

**Branch logic:** When evaluating ANY third-party growth tool for the client that mentions "attribution" or "performance payouts":
- First question: does it pay out on Meta-reported standard events? If yes → dead on arrival for fintech, skip the demo.
- If it accepts advertiser-supplied conversion data (server-side/GHL export) → viable, evaluate normally.
- If Shopify-checkout-shaped attribution → also dead (the client funnel is GHL → the backend vendor SPA, no injection).

**Tags:** meta, fintech, fps, standard-events, capi, attribution, creator-platforms

---

## [2026-06-10] whitelisted-handles-multiply-fps-review-risk

**Symptom:** Partnership (whitelisted creator) ads are policy-legal for financial services (restricted, not prohibited — no pre-auth needed), but each new creator handle creates a fresh ad-identity review pass.

**Cause:** the client's product ("convert card limit to cash") pattern-matches adjacent to Meta's PROHIBITED payday/cash-advance bucket. Brand ad account currently survives review; every whitelisted handle is a new chance for a classifier false-positive, and repeated rejections poison the shared Business Manager. Fintech is already Meta's most ban-prone restricted category.

**Source:** deepresearch 2026-06-10 (a creator platform evaluation). Meta Branded Content Policies + partnership-ads eligibility pages fetched live; FINRA M1 Finance $850K (2024, uncapped performance pay to unreviewed influencers) and FTC Cleo $17M (2025, overstated cash-advance claims) as the regulatory companion risks.

**Branch logic:** If creator/whitelisted ads come up for the client:
- Default: editor-made UGC-*style* creative from the brand account — feeds Andromeda nearly identically, zero new review surface.
- If real creators wanted: DIY Chime-style — 2-3 hand-picked creators, claims-approved scripts, flat + bonus paid off internal GHL data, whitelisted through the client's own ad account. Never uncapped performance pay without pre-publication claim review (that's the M1 fact pattern).
- Never run the client creative through an unconnected/3rd-party ad account.

**Tags:** meta, partnership-ads, whitelisting, fps, fintech, ftc, finra, compliance

---

## [2026-06-08] andromeda-raised-learning-threshold

**Symptom:** Adsets sitting in LEARNING longer than expected; CPMs creep 15-40% on adsets running <50 conv/wk.

**Cause:** Meta's Andromeda algorithm update (rolled out Oct 2025, refined Feb-Mar 2026) shifted from auction-based to outcome-based prediction. Effective learning threshold rose from 50 → ~80 conversions/7d/adset. Adsets below 50/wk get deprioritized — Meta treats them as risk hedge and inflates CPMs to compensate for low signal confidence.

**Source:** deepresearch run 2026-06-08 (the client Purchase optimization path). Citations: 1ClickReport Apr 2026 Andromeda guide, Digital Applied Mar 8 2026 algo-change post.

**Branch logic:** When evaluating a "should we move to lower-funnel optimization event" decision:
- If event has 80+/wk projected at current spend: safe to switch.
- If 50-80/wk: marginal — expect 2-3 weeks in learning instead of 1, CPMs slightly elevated.
- If <50/wk: do NOT switch. The math says you'll burn budget in permanent learning with inflated CPMs. Either scale budget enough to hit 50+/wk on the lower event, or stay on the higher-volume event and feed lower-funnel signal via CAPI offline events instead.

**Tags:** meta, andromeda, learning-phase, optimization-event, thresholds, capi

---

## [2026-06-08] switching-event-resets-learning

**Symptom:** Working adset performance vanishes after changing optimization event mid-flight; previous winning delivery pattern doesn't return even after weeks.

**Cause:** Meta treats optimization event change as a hard learning reset. The old performance signal does not carry over to the new event target — algorithm starts from zero, and audience pocket that was working for old event may not match new event. This is the "I lost my pixel" syndrome — operators remember the campaign working at $X CPA, can't rebuild it because the new event starves for volume.

**Source:** deepresearch 2026-06-08. Niblin guides, Cometly guides, multiple Reddit r/FacebookAds anecdotes.

**Branch logic:** When a user wants to "switch this adset from Lead optimization to Purchase":
- Default: do NOT switch in place. Duplicate the working adset into a NEW campaign with the new event target. Let original keep running.
- Only graduate spend to the new campaign once it demonstrably exits learning at a CPA that supports unit economics.
- If user insists on switching in place: warn explicitly that previous performance is unlikely to return.

**Tags:** meta, learning-reset, optimization-event, adset-edit

---

## [2026-06-08] multi-goal-adsets-fragment-cbo

**Symptom:** Two adsets with different optimization goals (Lead + CompReg) running in the same CBO campaign — both perform worse than either would alone.

**Cause:** Post-Andromeda, CBO budget allocation logic punishes split optimization goals within one campaign. Adsets compete for budget but Meta's allocator can't compare them on a common metric — it ends up starving one and confusing the other. LeadEnforce 2026: with <200 weekly conversions, prescription is 1-2 adsets total. Splitting "demands its own learning, its own budget, its own path to statistical confidence" — fragmenting thin volume across two goals makes both worse, not better.

**Source:** deepresearch 2026-06-08 (the client campaign <NUMERIC_ID> confirmed in this state: Lead adset $4.35 CPL vs CompReg adset $8.72 CPL on same audience — 2x cost penalty).

**Branch logic:**
- If campaign has <200 conv/wk total AND two adsets with different optimization goals: recommend separating into two campaigns (each with its own budget) OR consolidating to one optimization goal.
- If user wants to keep both: at minimum split into separate campaigns so they don't fight in CBO.

**Tags:** meta, cbo, campaign-structure, learning, andromeda, multi-adset

---

## [2026-06-08] memory-volume-claims-go-stale-fast

**Symptom:** Strategy decision made on cached "5 Purchases/wk" memory claim; reality at decision time was 1 Purchase in 14 days. Recommendation premise was off by 14x.

**Cause:** Meta volume metrics are point-in-time observations. They decay quickly when funnels pivot, tracking breaks, or campaigns change. Memory files written days ago can be substantially wrong about current state.

**Source:** deepresearch 2026-06-08 — `a memory topic file` written 2026-06-02 said "1 Purchase/wk, $1,520 avg." Pulling fresh API data on 2026-06-08 showed 1 Purchase in 14 days, not 7. The pivot to instant-app-access (May 27) likely broke Purchase tracking but it took 12 days to notice because memory was treated as current.

**Branch logic:** For any Meta ads strategic recommendation:
- Pull fresh API counts for last 7d/14d/30d BEFORE building the recommendation. Do not trust memory for volume figures.
- When memory says "X events/wk" and the decision turns on that number, treat it as a hypothesis to verify, not a fact.
- After verifying fresh, if memory was wrong by >2x, update the memory file in the same turn (don't defer).

**Tags:** memory, staleness, verification, decision-making, volume

---

## [2026-06-08] other-events-invisible-to-stats-api

**Symptom:** Custom event (ClearVerified) fires correctly in Events Manager as "Other" category, but doesn't appear in `/{pixel_id}/stats?aggregation=event_total_counts` API response. Dashboard widget shows it as missing.

**Cause:** Meta's `/stats?aggregation=event_total_counts` endpoint only returns ~9 standard event types (PageView, ViewContent, IC, AddPaymentInfo, AddToCart, Lead, CompReg, Schedule, Purchase, Subscribe, StartTrial). Custom events bucketed as "Other" are filtered out at the API layer. The `event=` filter parameter is also ignored on this aggregation.

**Source:** deepresearch 2026-06-05 dashboard fix. See `meta-pixel-stats-api-quirks.md` in memory for full details.

**Branch logic:** When user wants a custom event to be visible/optimizable:
- Set it up as a Custom Conversion in Meta Events Manager (`/{ad_account}/customconversions` endpoint to verify).
- Once it's a Custom Conversion, it's both API-visible AND optimization-eligible.
- Without that step, "Other" events are dead weight: firing, but invisible to API and unselectable as optimization target.

**Tags:** meta, pixel, stats-api, custom-conversion, other, events-manager

---

## [2026-06-08] capi-value-field-bug

**Symptom:** Pixel events firing at expected volume, but `value` field in `/insights` actions response shows total wildly lower than spec (e.g., 204 CompReg events × spec'd $35 = $7,140 expected, actual = $315).

**Cause:** Upstream CAPI workflow (GHL, custom backend) silently sending value field wrong — possibilities include: (a) value sent on only a small subset of events, (b) cents vs dollars unit mismatch, (c) hardcoded $0 default, (d) value parameter dropped from CAPI payload during refactor.

**Source:** deepresearch 2026-06-08 (the client CompReg from the contractor' the backend vendor backend CAPI showed $1.54 avg vs spec'd $35).

**Branch logic:** Before recommending Value Optimization (VO) or Purchase Value Optimization (PVO):
- Pull last 14d of `/insights` with `fields=actions,action_values` and compute avg value per event.
- If avg value is materially different from spec (>30% off), VO is mathematically blocked — algorithm will optimize on wrong value distribution.
- Fix upstream CAPI value field BEFORE switching to VO; otherwise model is trained on garbage.

**Tags:** meta, capi, value-optimization, pvo, upstream-bugs, ghl, audit

---

## [2026-06-08] purchase-event-silently-broken-post-pivot

**Symptom:** Purchase event volume drops to near-zero after funnel pivot (lander change, signup flow change, payment provider change). Volume drop attributed to "lower CVR" when it's actually a tracking break.

**Cause:** Purchase CAPI events fire on a specific downstream trigger (transaction settlement, payment confirmation, etc.). Funnel pivots that change the path to that trigger — or the workflow that fires it — can break the trigger without breaking the pixel page-load events. Top-funnel metrics look normal; only Purchase quietly drops.

**Source:** deepresearch 2026-06-08 (the client instant-app-access pivot May 27 → 1 Purchase fired in next 12 days vs 5/wk baseline).

**Branch logic:** When Purchase volume drops >50% after any funnel/payment/CRM change:
1. Run a test transaction end-to-end and watch Meta Events Manager Test Events panel.
2. If event fires within 60s → real funnel CVR drop, work on funnel.
3. If event doesn't fire → CAPI/workflow broken. Find which workflow was the firing source (GHL action, server-side webhook, etc.) and verify it's still active and pointing at the right pixel.
4. Don't make ad-optimization decisions until this is resolved — every other metric is downstream.

**Tags:** meta, capi, purchase, tracking-break, post-pivot, diagnostic

---

## [2026-06-09] audience-built-but-not-deployed

**Symptom:** Custom Audiences / LALs built in Meta ad account but sitting unused for days/weeks while live adsets continue running on broad/Advantage+ targeting. Highest-ICP audience available is on the floor.

**Cause:** Building an audience in Meta does NOT automatically deploy it to any adset. It must be explicitly attached to a saved audience or adset targeting block. The default workflow ("build audience now, use it later") leaves a multi-day gap where the audience exists but does nothing. No alert fires when an account has unused audiences. Easy unforced error.

**Source:** deepresearch 2026-06-09 (the client Purchase optimization). a sister brand the seed list 1%/3%/5% LALs (audience IDs `<NUMERIC_ID>`, `387880251`, `388860251`) were built Jun 1 from 1,253 funded customers, never attached to any adset by Jun 9. $1,600+ spent on broad Advantage+ in the gap.

**Branch logic:** When building a new Custom Audience or LAL:
- Immediately after build: duplicate the target adset and swap audience block in same session. Don't defer.
- Add the source audience as an EXCLUSION on any adset using the LAL — otherwise you may be re-targeting users who already converted (the client was potentially spending $200/d retargeting a sister brand's already-converted customers).
- Calendar reminder for 48h: pull adset insights and confirm the LAL adset is delivering at projected lift vs the broad adset (control).

**Tags:** meta, custom-audience, lal, deployment, unforced-error, audience-targeting

---

## [2026-06-09] capi-spec-shipped-state-tracking

**Symptom:** CAPI events documented in specs (with template payloads, GHL workflow definitions, all fields specified) sit in "written but never deployed" state indefinitely. Funnel diagnostic remains blind to events that "should be firing."

**Cause:** Writing a CAPI spec is easy; shipping to GHL/the backend vendor/Cloudflare requires (a) a different person with backend access, (b) a 30-min-to-2-hour build, (c) follow-up to confirm it's actually firing. The "spec written → wait → assume shipped" gap can persist for months. Specifically, AddPaymentInfo (spec'd in a memory topic file and v2-plan Phase 3.1), MagicLinkClicked (Cloudflare Worker Phase 2, ~80 LOC), MagicLinkSent (Phase 3, ~15 min in GHL) — all spec'd, none firing.

**Source:** deepresearch 2026-06-09 (the client CAPI tracking audit). Funnel cliff 539 Leads → 149 CompReg → 5 Purchase invisible to Meta in 2 segments because middle events never shipped.

**Branch logic:** When writing a CAPI spec:
- Spec must include a "ship checklist" with owner + deadline.
- Don't write the next spec until prior specs in the same plan are confirmed firing in Meta Events Manager Test Events panel.
- Weekly cron / agent should compare specs-in-flight against /insights actions list and alert on events spec'd but not firing for >7 days.

**Tags:** meta, capi, spec-drift, shipping, instrumentation, blind-funnel

## [2026-06-09] funnel-cvr-conclusion-missed-payment-declines

**Symptom:** Low CompReg→Purchase rate (0.49-3.6%) was diagnosed as "structural activation failure / funnel friction" for weeks. The attribution panel's decline data told a different story: FB Paid had 15 purchase ATTEMPTS in 30d, 13 of which were card declines (87% decline-at-attempt rate). Intent existed; the cards failed.

**Cause:** Funnel analysis stopped at event counts (CompReg → Purchase) without checking the payment-failure ledger between them. A purchase attempt that declines emits no Purchase event, so it's indistinguishable from abandonment in Meta/CAPI data. the client's Airtable Payment Failures table (`tbl<ID>`, fields: amount/date/status/reason/code) held the answer the whole time. Decline mix: 7x insufficient_funds (maxed cards vs $1,500 min load), 2x issuer_decline, 1x do-not-honor, 1x withdrawal-limit-exceeded, 1x expired, 1x invalid.

**Source:** deepresearch 2026-06-09 (the client same-day-purchase audit), the ops dashboard /api/attribution decline pills.

**Branch logic:** Before concluding "funnel CVR is the bottleneck" on any payment product:
- Pull the declines/payment-failures ledger for the same window. attempts = settles + declines.
- If decline rate at attempt >30%: it's a payment/qualification problem, not a UX problem. Fix audience (credit headroom), pre-qualification, and decline recovery first.
- "Withdrawal limit exceeded" / "Card Violation" decline codes on card loads → ask processor about MCC / cash-equivalent treatment by issuers.

**Tags:** meta, funnel-diagnosis, declines, payment-failures, attribution, the client

## [2026-06-16] capi-ingestion-ack-is-not-usability + current-api-facts

**Symptom:** Server-side CAPI POST to a dataset returns `{"events_received":1,"messages":[]}` — looks like success. But on a financial-services-categorized domain, standard events may still be silently dropped from optimization/attribution (see the 2025-01 Core Setup FPS entry above in this file).

**Cause:** `events_received` only confirms the payload was INGESTED and well-formed. It does NOT confirm the event is eligible for ad optimization/attribution. FPS-categorized domains (fintech, payments) have standard events (Lead/Purchase/SubmitApplication) restricted at the category level — custom events + first-party only.

**Source:** deepbuild 2026-06-16, GHL→Meta CAPI relay for a partner's `/apply-highrisk` pixel (dataset <NUMERIC_ID>, website sub.clientdomain.com). Pre-mortem MISSED this because it was synthesized inline instead of reading this failure library first — process lesson: ALWAYS read failures/<domain>.md during Phase 3.

**Branch logic:**
- Before trusting a CAPI standard event for optimization on a fintech domain: check Events Manager for a restriction/flag on the event, and confirm it actually attributes (not just "received").
- If standard event is FPS-blocked: switch to a CUSTOM event name + first-party data, OR confirm the domain is NOT FPS-categorized (the client Processing dataset already shows Lead/IC/VC/PageView "Active" + receiving, which suggests this specific domain may not be FPS-restricted — but VERIFY before relying on SubmitApplication for optimization).

**Current Meta CAPI facts (verified Jun 2026):**
- Graph API **v25.0** latest; **versions < v22.0 are rejected** as of Sept 2025 (though a v21.0 POST still succeeded in testing — don't rely on it).
- **`SubmitApplication`** is the correct STANDARD event for loan/credit/merchant applications (Meta's own definition).
- CRM-originated events: **`action_source: "system_generated"`** (NOT "website" — that forces event_source_url + UA you don't have).
- Hashed PII: lowercase-hex SHA-256 after normalization. Phone = digits only + country code, no `+`. IP/UA/fbc/fbp = PLAINTEXT, never hashed.
- Dedup: `event_id` + `event_name` (case-sensitive) within **48h** window. Same event_id gives idempotency on webhook retries.
- Offline Conversions API discontinued May 2025 — all offline/CRM flows now go through standard CAPI differentiated by action_source.
- Batch limit 1,000 events/request; one malformed event rejects the WHOLE batch (validate first).

**Tags:** meta, capi, conversions-api, fps, events-received, submitapplication, action-source, v25, dedup, ingestion-vs-usability


## [2026-06-16] capi-purchase-requires-currency

**Symptom:** CAPI `Purchase` event rejected with `error_subcode 2804010` / "Missing Currency for Purchase Event" while custom events and `SubmitApplication` from the same relay sent fine.

**Cause:** Value-based standard events (Purchase) REQUIRE a `currency` param in `custom_data` (and should carry `value`). Most other standard/custom events don't. It's per-event-type, not a blanket rule — easy to miss when batch-testing a pipeline where only one stage maps to a value-event.

**Source:** deepbuild 2026-06-16, MP full-pipeline test fire. Caught because we test-fired ALL stages, not just one.

**Branch logic:**
- Any event in {Purchase} (and AddToCart/InitiateCheckout if you send value): set `custom_data.currency` (e.g. "USD") + `value`. Maintain a VALUE_EVENTS set in the relay.
- Parse free-text amounts ('$45,000', '30k') -> float before sending as value.

**Tags:** meta, capi, purchase, currency, value, custom-data, 2804010

## [2026-06-16] custom-conversion-rule-field-is-event_name

**Symptom:** Creating a custom conversion via Marketing API to match a custom event by name kept failing with "A conversion rule is required at creation time" (subcode 1760020), even though the rule JSON looked valid. A URL-based rule (`{"url":{"i_contains":"x"}}`) created fine — proving transport worked.

**Cause:** The rule field for matching an event NAME is **`event_name`**, NOT `event`. `{"event":{"eq":"X"}}` is silently treated as an empty/invalid rule → "rule required". Correct: `{"event_name":{"eq":"MPProcessing"}}`. Bare (no "and" wrapper) is fine. Meta's own doc reference (and AI summaries of it) say "event" — they're wrong/outdated.

**Source:** deepbuild 2026-06-16, creating MP* custom conversions on truly Fashion (act_<ID>) for the CAPI funnel.

**Branch logic:**
- Match event name: `POST /act_{id}/customconversions` with `rule={"event_name":{"eq":"<EventName>"}}`, `event_source_id=<dataset>`, `custom_event_type=OTHER`, `name=...`.
- A System User token with `ads_management` can CREATE custom conversions but a dataset-scoped CAPI token (scope `read_ads_dataset_quality` only) CANNOT.
- ⚠️ The ads_management token could create but NOT delete CCs ("(#10) Application does not have permission") — deletes had to be done in UI. Don't create throwaway/test CCs via API; you may not be able to remove them.

**Tags:** meta, custom-conversions, marketing-api, rule, event_name, customconversions, 1760020

## [2026-07-24] health-wellness-lower-funnel-events-stripped

**Symptom:** For a peptide/RUO/supplement/telehealth advertiser, Purchase and Add to Cart are unavailable as optimization events, delivery falls back to Landing Page Views or Engagement, and in some accounts Pixel/CAPI is restricted outright. Meta-reported revenue for the account is therefore structurally understated and cannot be reconciled against the store's real sales.

**Cause:** Not a tracking break and not an account-level penalty. Meta **stripped lower-funnel optimization events from advertisers categorized as health-and-wellness starting January 2025** (Digiday / Marketing Brew 2024-12-09; corroborated by Jon Loomer). Categorization is applied by Meta, not chosen by the advertiser. Meta additionally now requires the FDA disclaimer in ad copy, not only on the landing page.

**Source:** deepresearch 2026-07-24, pricing the client Studio creative + paid media offer for peptide brands. Survived adversarial verification.

**Branch logic:** Before diagnosing a peptide/supplement account's "broken pixel":
- Check whether Purchase/ATC are even selectable as optimization events. If not, this is the cause. Do NOT burn a debugging cycle on CAPI payloads.
- If stripped: optimize on the highest-signal event still permitted, and treat platform-reported revenue as directional only.
- **Never price a revenue share off Meta-reported revenue in this vertical.** Use an independently auditable base. Where the client processes the merchant's payments, settlement data is that base, and it is a genuine competitive edge because no other agency controls the money flow. See [[the studio arm-ads-offer]].
- Expect the same for CBD, nootropics, GLP-1 and telehealth, not just peptides.

**Tags:** meta, health, wellness, peptide, supplement, optimization-event, purchase, add-to-cart, capi, attribution, 2025, revenue-share

---

## [2026-08-04] purchase-fires-from-a-different-root-domain-so-fbc-never-arrives

**Symptom:** Merchant reports "the pixel doesn't fire the value back." Purchase events DO reach Meta with a correct `cd[value]`, but Ads Manager credits little or no conversion value to campaigns. Decoding the `facebook.com/tr` Purchase payload shows **no `fbc` key at all** and an `fbp` whose timestamp equals the moment the thank-you page loaded.

**Cause:** The post-payment thank-you page was served from a **different registrable domain (eTLD+1)** than the storefront. Meta writes `_fbp` (browser id) and `_fbc` (derived from `?fbclid=`) as first-party cookies scoped to the landing page's eTLD+1. A subdomain of the same root (`checkout.brand.ca`) reads them fine; a vendor domain (`*.cdn.tagada.io`) is a separate cookie jar, so `fbevents.js` mints a brand-new `_fbp` and `_fbc` cannot exist. The event arrives as an unseen anonymous browser with no click id, so Meta has nothing to join to ad exposure.

**Source:** a merchant pixel diagnosis 2026-08-04 (TagadaPay/`sub.clientdomain.com`). Same failure class the live-book memo recorded for **another merchant** ("Meta conversion tracking broken by the checkout domain").

**Branch logic:** On ANY "conversions aren't attributing" report where checkout is on a third-party/vendor platform:
- FIRST decode the actual `facebook.com/tr?ev=Purchase` query string. Do not trust the reported symptom.
- If `cd[value]` is present but `fbc` is absent → suspect a cross-root-domain hop, not a value bug.
- Compare the `fbp` in the payload against the `_fbp` cookie on the storefront. **Different values = the domain is the bug.**
- Fix = move the post-purchase page onto a subdomain of the storefront's root. Verify by asserting the payload `fbp` EQUALS the storefront cookie and `fbc` contains the landing `fbclid`.
- Server-side CAPI sidesteps the whole class; check `cdl=API_unavailable` in the payload to confirm CAPI is absent.

**Tags:** meta, pixel, attribution, fbc, fbp, cookies, etld+1, cross-domain, checkout, tagada, purchase

---

## [2026-08-04] value-present-is-not-attribution-present

**Symptom:** Reported as "value isn't passing back to the pixel." Two engineers can agree on that sentence and mean different systems. Chasing "value" led toward order totals, discounts and the thank-you template — all of which were fine.

**Cause:** Value and attribution are independent. `cd[value]` is a number on the event. Attribution is a **join** between the event's identity signals (`fbc`→click, `fbp`→browser, `ud[em]`→person) and ad exposure. A perfectly-formed event carrying correct value can be 100% unattributable, and it presents to an operator exactly like "the value isn't coming through."

**Source:** a merchant 2026-08-04. Value was correct (`134.37 CAD`, correct per-order) the entire time; only the join was broken.

**Branch logic:** When a measurement complaint arrives:
- Restate it as one of two questions before investigating: "is the event arriving with the right number?" vs "is Meta crediting it to the ad?"
- Answer question 1 first, in one step, by decoding the live payload. It is cheap and it usually eliminates half the search space.
- Only then investigate identity/attribution. Never accept the operator's framing as the diagnosis.
- Corollary when reporting the fix: say plainly which of the two was broken, or the client will read recovered measurement as new revenue.

**Tags:** meta, attribution, diagnosis, symptom-framing, pixel, purchase, value

---

## [2026-08-04] consent-banner-makes-a-fresh-context-pixel-test-false-negative

**Symptom:** Attribution verification in a brand-new cookie-clean browser context reported **FAIL** on a fix that was actually working. `_fbp` was missing from the storefront entirely, so there was no baseline cookie to carry to the thank-you page.

**Cause:** A CMP (here `cookieadmin-pro`) blocks the Meta pixel from writing cookies until the visitor accepts. The master profile had consented long ago, so manual checks looked fine; a genuinely fresh context had not, so the pixel never persisted `_fbp`/`_fbc`. The "fresh context" discipline that makes measurement honest is exactly what introduced the false negative.

**Source:** a merchant 2026-08-04. First run FAIL/FAIL/PASS; after clicking "Accept All" the same script returned PASS/PASS/PASS twice with different cookie values.

**Branch logic:** Any cookie/pixel test in a fresh or incognito context:
- Dismiss the consent gate FIRST (click accept), then wait, THEN read cookies. Assert the baseline cookie exists before proceeding.
- If the baseline cookie is absent, the test is **inconclusive, not failed** — say so rather than reporting a regression.
- Note the business finding too: whatever share of real visitors ignore the banner produce no cookies and stay unattributed regardless of any domain fix.

**Tags:** meta, pixel, consent, cmp, gdpr, testing, false-negative, fresh-context, cookies

## [2026-08-06] research-peptide-ads-survive-review-only-on-supply-chain-claims

**Symptom (inverted — this is what PASSES):** Pulled 225 collated ads from the Meta Ad Library via
`the monorepo/adlib/adlib_client.py` (keywords `peptides`, `BPC-157`): 63 unique creatives, 42 unique body
copies, all currently ACTIVE. Every research-peptide advertiser still running claims **only** things
about the supply chain: HPLC purity, per-batch COA, 6x / third-party testing, cGMP, US manufacture,
lot traceability, fill weight, shipping speed. **Not one active ad describes an effect on a person.**
All print "Research Use Only / Not For Human Consumption" on the vial label AND again in a footer
strip. Zero needles, zero syringes, zero before-and-afters, zero physiques.

**Cause:** An ad still live in the library has already passed review, so the live set is an empirical
policy receipt rather than an interpretation of the written policy. `peptides.md`
`paid-ads-blocked-peptides-meta-google` (2026-06-04) recorded the category as blocked; that is true
for *outcome-claim* framing and false for *research-supply* framing. This entry narrows it.

**Source:** a fictional brand creative build, 2026-08-06. Full analysis: [[peptide-ad-policy-lane-2026-08]].

**Branch logic:**
- Building peptide creative: claim the supply chain, never the body. Disclaimer on the label AND in
  a footer strip on every asset. CTA `Shop now` or `Learn more` (243 of 253 observed CTAs).
- ⚠️ **The trap:** the same keyword search returns hair-regrowth and longevity brands making heavy
  body claims and still running. Those are cosmetics and supplements, a **different policy
  category**. Copying their angle onto a research compound is the fast route to rejection.
- Offers are not the risk: BOGO, % off + code, free bac water, first-order discount are all live
  across the set. The *claim* is the risk.
- Enforce it in code, not in review. `the monorepo/fictional-brand/policy.py` is the reference gate: it runs over
  the RENDERED visible text and over the ad copy, and requires the RUO string on every asset.
- Skipped deliberately in our own set: testimonials and review counts. Competitors use them
  heavily ("1500+ Trustpilot reviews"); a fabricated quote attributed to a person is a different
  class of invention from a placeholder figure.

**Tags:** peptides, policy, research-use-only, ad-library, compliance, creative

## [2026-08-06] vendor-authored-creative-benchmarks-are-not-evidence

**Symptom:** A deepresearch lens surfaced "a single human presence or eye contact raises Meta ad effectiveness by +81%, a visible face by over 100%, and only 31% of campaigns use it" — presented as the largest-scale evidence available and directly contradicting a product-only creative formula. It reads like a decisive finding.

**Cause:** The report is co-branded by **Meta** (selling the inventory), **CreativeX** (selling exactly this diagnosis) and **Kantar** (working for them). Observational correlations across campaigns advertisers self-selected into. No public methodology, no control for spend, targeting, category or budget quality. "Largest-scale" conflates sample size with validity. It also sits in unresolved tension with the peer-reviewed **vampire effect**: brand recognition fell **47.8%** as fixation duration on a human figure rose (Erfgen, Zenker & Sattler 2015, IJRM 32(2):155-163).

**Source:** deepresearch 2026-08-06, the jewellery brand creative emotion research. This claim was the ONLY one of 16 load-bearing findings KILLED by both independent skeptic panels.

**Branch logic:**
- If a creative benchmark cites a % lift: check the author list FIRST. Platform + analytics-vendor + research-agency co-branding = treat as hypothesis, never as evidence.
- If it contradicts a peer-reviewed effect: the peer-reviewed effect wins until the vendor publishes methodology.
- If the underlying idea is still attractive (faces may well help): run it as an explicit A/B, do not adopt it as a rule. But see the entry below on why that A/B may be unreadable.

**Tags:** meta, creative, benchmarks, vendor-research, faces, vampire-effect, evidence-quality

## [2026-08-06] per-creative-ab-tests-at-small-spend-are-reading-noise

**Symptom:** Reaching for in-platform per-creative metrics to decide which of 115 statics to scale.

**Cause:** Lewis & Rao (2015, QJE) — advertising ROI experiments are so underpowered that even at **$2.8M** spend the median ROI confidence interval exceeded **100 percentage points**. Gordon et al. (2019, Marketing Science) — Meta's own in-platform attribution overstates lift versus RCT even with Facebook's full data. At the jewellery brand-scale spend across 100+ creatives, per-creative attribution is noise dressed as a dashboard.

**Source:** deepresearch 2026-08-06, the jewellery brand creative emotion research. Survived both skeptic panels.

**Branch logic:**
- Pick creative winners PRE-FLIGHT on measurable mechanism (saliency, headline surface, feature complexity, thumbnail legibility), not post-hoc on the dashboard.
- Read results at ACCOUNT level with a blunt on/off or geo holdout, never per-creative inside Meta.
- If a per-creative number looks decisive, that is the tell it is noise. Distrust it hardest when it is cleanest.

**Tags:** meta, measurement, attribution, ab-testing, statistical-power, creative-selection

## [2026-08-07] design-from-literature-without-a-competitor-pull-produces-art-not-ads

**Symptom:** Built 115 statics for a men's jewellery brand off deep research (attention
literature, angle taxonomies, emotion mechanisms) plus a hand-built diversity system.
Founder rated them **"a C"** — "every one is a bit off". Every individual research
finding I had acted on was real and correctly applied.

**Cause:** I never looked at what the category actually ships. Pulled live statics for
the three named competitors (Jaxxon, The GLD Shop, Craftd London) via
`adlib/adlib_client.py` and the gap was immediate and structural:

| category standard | mine |
|---|---|
| product worn ON A BODY (Jaxxon ~70%, GLD ~60%, Craftd ~50%) | **2%** |
| offer or price ON the creative (GLD ~90%) | 0%, buried in a footer |
| trust badges (lifetime guarantee, waterproof, best-seller) | none |
| prominent wordmark | 17px mono, near-invisible |
| multi-panel collage / catalogue grid | 0 |
| plain benefit copy ("Swim. Sweat. Shower.") | literary and oblique |

Mine were art posters. Theirs were ads. A creative can be measurably well-composed on
every axis the literature names and still not look like an ad for its category.

⭐⭐ **The competitor pull ALSO overturned a peer-reviewed finding.** The emotion
research warned that human figures cannibalise brand attention (vampire effect, −47.8%
brand recognition, Erfgen/Zenker/Sattler 2015 IJRM). All three profitable competitors
put a neck in frame in the MAJORITY of statics anyway. **When a lab finding and three
brands spending real money disagree, the brands are describing the category and the
study is describing a controlled task.**

**Source:** the jewellery brand creative build, 2026-08-07. Competitor assets in `adlib/comp/`.

**Branch logic:**
- BEFORE designing any creative batch: pull 20-40 live statics from 3 named competitors
  and build a contact sheet. Two hours, free, and it is the baseline the literature
  cannot give you.
- Extract the category's table stakes explicitly (what appears in >50% of their ads),
  then decide per item whether to match or deliberately differ. Do not decide by default.
- Differ where you have a structural advantage. the jewellery brand sells meaning, so mythic scenes
  stay and permanent discount badges do not; matching GLD's 90% offer density would
  trade the only differentiator for parity on their strength.

**Tags:** creative, competitor-research, ad-library, baseline, category-norms, jewellery
