# Google Ads — Failure Library

Domain-specific gotchas that have already cost time. Read before integrating with Google Ads APIs or driving Google Ads UI.

---

## Data Manager API — no UI step to "link a GCP project" for non-MCC accounts

**What happens:** You configure a GCP project, enable Data Manager API, create an OAuth client, generate a refresh token. The `ingestEvents` call still returns `403 PERMISSION_DENIED` on `destinations[0]`. You start hunting for a "Connect Cloud project" button in the Google Ads UI.

**Why it bites:** That button doesn't exist for standalone (non-MCC) accounts. Walked the entire Google Ads admin UI 2026-06-09 — Admin → Access & Security (Users / Managers / Security tabs only, all about people not projects), Account Settings (operational only), Tools → Data Manager (only Connected Products + Consent Settings — all inbound *sources*, no outbound destination linkage). The authorization is purely implicit via OAuth identity.

**Real cause of the 403:** The OAuth user behind the API call doesn't have user-access to the Google Ads account. Symptom is always `destinations[0]` field path.

**Fix:** Make sure the human whose identity owns the OAuth refresh token is actually a user (Admin or Standard) on the Google Ads account in question. Verify under Admin → Access and security → Users.

---

## Data Manager API — `productDestinationId` must be a full resource path

**What happens:** First-attempt `ingestEvents` returns `INVALID_NUMBER_FORMAT` complaining about `productDestinationId`. You fix it. Now you get `403 PERMISSION_DENIED` on `destinations[0]` (separate issue above) and assume the format fix didn't work.

**Why it bites:** The two errors are sequential — the format error gates the auth check. You don't see the auth issue until the format is right.

**Fix:** `productDestinationId` for a Google Ads destination must be the full resource path `customers/{customerId}/conversionActions/{conversionActionId}`, not the bare numeric conversion action ID. Once that's right, you graduate to the auth error.

---

## Data Manager API — `loginAccount` is for MCC scenarios only

**What happens:** Reading the Destination schema, you see `loginAccount` is optional and described as "must have write permissions to the operating account — typically a manager account or one with an established link." You add it equal to `operatingAccount` because that seems safe. Still 403s.

**Why it bites:** For standalone accounts (no MCC hierarchy), setting `loginAccount` doesn't add anything and may confuse the resolver. Setting it equal to the customer ID is pointless because the OAuth identity is already the auth context.

**Fix:** For standalone Google Ads accounts, omit `loginAccount` entirely. Only set it if you actually have an MCC and the OAuth user has access via the MCC, not directly on the child account.

---

## n8n Google OAuth2 credential — missing `access_type=offline&prompt=consent`

**What happens:** Contractor (the contractor) sets up n8n's "Google OAuth2 API" credential, clicks "Connect my account", consents. Banner says "Connected." Workflow runs. Error: `refreshToken is required`. The credential has an access_token but no refresh_token.

**Why it bites:** n8n's standard Google OAuth2 credential type does not auto-populate offline-access params. Without `access_type=offline&prompt=consent` in the **Auth URI Query Parameters** field, Google's consent flow completes and looks fine, but Google's token endpoint only returns an access_token (expires in 1h, no way to refresh). n8n stores the access_token successfully, the credential shows green, but the first refresh attempt fails.

**Fix:** Either:
1. Add `access_type=offline&prompt=consent` to the credential's Auth URI Query Parameters field, then click "Connect my account" again to re-do the flow. Google now returns a refresh_token.
2. Better — bypass n8n's OAuth dance entirely. Generate the refresh token via your own local-listener OAuth script, then paste it into a Generic OAuth2 API credential type (or drive directly from an HTTP Request node). Avoids the entire n8n credential flow.

Use option 2 when a third party (contractor) is setting up the credential — see [[feedback_third_party_oauth_integration]].

---

## Google Ads API Center is MCC-only

**What happens:** Looking for somewhere to enable / configure / link APIs at the account level, you navigate to `https://ads.google.com/aw/apicenter`. Page loads but says it's for manager accounts.

**Why it bites:** This is the legacy Google Ads API gating (dev tokens) — only applies to MCC accounts that want to access the old Google Ads API. Has nothing to do with Data Manager API on standalone accounts. Don't waste time here for offline conversions work.

**Fix:** For standalone accounts using Data Manager API, the API Center is irrelevant. Only the GCP project + OAuth scope matter.

---

## admin.google.com requires super-admin (and clientdomain.com may not be Workspace)

**What happens:** Trying to check Workspace OAuth scope policies at `admin.google.com/ac/owl/list`. Get redirected to account chooser, click <email>, get redirected back to account chooser in a loop.

**Why it bites:** Either (a) clientdomain.com isn't a Google Workspace org (just a domain), or (b) <email> isn't the super-admin. Either way, you can't access the Workspace admin console from this identity.

**Fix:** Skip the Workspace OAuth policy as a hypothesis when working with the operator's setup unless explicitly told otherwise. The OAuth scope errors are almost always at the OAuth client / consent screen / identity level, not Workspace policy.

---

## [2026-06-10] manual-cpc-is-deprecated-terrain

**Symptom:** A Google Ads campaign on Manual CPC produces traffic and clicks at expected CPC but Smart Bidding-style "optimization" never happens — Google's algorithm is literally not looking at the conversion data. CPL stays high, lead quality stays low, and "switching to Smart Bidding later" gets indefinitely deferred.

**Cause:** Manual CPC (and the now-defunct ECPC, retired Mar 31 2025) is click-based bidding. Per 2025 practitioner consensus (jyll.ca, Define Digital Academy, Sarah Stemen): the algorithm "doesn't even look at your conversion data; it just looks for the cheapest traffic." ECPC migration left a population of campaigns silently running as pure Manual CPC after the deprecation. Below the 15-conv/campaign/30d Smart Bidding floor, the temptation is to "stay on Manual CPC until we have data" — but you never accumulate data that's predictive because the bidding never learns.

**Source:** deepresearch 2026-06-10 (the client Google Ads sparse-Purchase landscape). Found the client's Branded + Non-Branded campaigns both on Manual CPC despite 22 Lead conversions / 30d which is over the 15 floor.

**Branch logic:**
- If campaign has 15+ conversions/30d → Smart Bidding is unlocked; Manual CPC is leaving learning on the table. Switch to Max Conv (no cap) immediately.
- If campaign has <15 conv/30d → DO NOT default to Manual CPC. Use Max Conv (no cap) on micro-conversions instead per Sarah Stemen 2025 guidance — adding earlier funnel events (begin-checkout, add-to-cart, or for lead-gen: form-view, scroll-depth) lifts volume into the learning zone.
- Never set a tCPA target until you have 30+ conv/30d AND a stable post-Max-Conv baseline (3+ weeks).
- The MoneyMe Aussie fintech pattern (Sparro agency, Think with Google 2024 case study): Max Conv → tCPA → OCT for downstream offline event. +22% conv, -20% CPA, $800K in 6 weeks. Use as the staircase template.

**Tags:** manual-cpc, ecpc, smart-bidding, the client, fintech, max-conversions, money-me

---

## [2026-06-10] customer-match-lookalike-is-demand-gen-only-2025

**Symptom:** You build a Customer Match list from paying customers (e.g., the a sister brand the seed list seed of 1,253 customers), upload it to Google Ads, and try to deploy as a Lookalike audience expansion on Search, PMax, or Display. Find that the "Lookalike Segments" toggle is greyed out, missing, or rejected. Or you assume it works the same as Meta's 1%/3%/5% LAL build and silently never confirm it's actually delivering on the channel you want.

**Cause:** As of 2025 Google retired auto-generated Similar Audiences (which previously seeded across all campaign types). Replacement is "Lookalike Segments" — which is **Demand Gen campaigns only**. Search, Performance Max, Display-only, and Shopping campaigns do not support Lookalike Segments. The seed Customer Match list itself can still be used as a targeting layer or exclusion across all campaign types, but the lookalike expansion is locked to Demand Gen.

**Source:** deepresearch 2026-06-10. AdsWorkbench + Store Growers 2025 guides + Brimar comparison post. Contradicts google-ads-brain.md "Customer Match list (immediate)" remarketing line which implies cross-campaign availability.

**Branch logic:**
- If goal = lookalike-style expansion off a paying-customer seed on Google Search/PMax: it's NOT available. Either (a) spin up a Demand Gen campaign specifically to harvest lookalike volume, or (b) use the CM list as a high-intent layer/exclusion on Search and live without the lookalike multiplier.
- If goal = exclude existing customers from acquisition campaigns: CM works on all campaign types as an exclusion. Always-on hygiene.
- If goal = retarget engaged-not-converted: CM doesn't do this; use a website remarketing audience instead.
- If Demand Gen is on the table: seed needs 1,000+ matched users (the client's a sister brand at 1,253 hits the floor, but match rate is typically 60-80% so plan for ~750-1000 actually matched).
- Treat anyone who quotes "Customer Match Lookalike on Search/PMax" as out-of-date — that pattern died in 2024-2025.

**Tags:** customer-match, lookalike-segments, demand-gen, the client, sister-brand-the seed list, audience-expansion

---

## [2026-06-10] data-manager-api-jun-15-2026-cutoff

**Symptom:** Custom n8n/Zapier/Make/in-house integrations using `UploadClickConversions` Google Ads API endpoint suddenly start returning errors after Jun 15 2026. Pipelines that have been running for months silently stop posting offline conversions. Smart Bidding's downstream signal degrades. Nobody notices for weeks because the upload errors are in a contractor's n8n logs, not the Google Ads UI.

**Cause:** Google announced (May 2026) that the legacy `UploadClickConversions` API request is deprecated and will be **blocked** on Jun 15 2026. All offline conversion imports and Enhanced Conversions for Leads uploads must migrate to the Data Manager API by that date. The 90-day click-window rule still applies (Google silently rejects conversions where gclid age > 90d) which makes the cutoff worse — you can't backfill from before the migration date.

**Source:** Google Ads Developer Blog May 2026; Search Engine Land "Google is moving offline conversion imports out of the Google Ads API"; confirmed live during the client offline conv buildout 2026-06-04 → 2026-06-10.

**Branch logic:**
- If integration uses `UploadClickConversions` (or older Google Ads API offline endpoints): migrate to Data Manager API. The Sheets-based "Schedules pull" path also still works as a fallback.
- If contractor is the integrator (the contractor pattern): give them a refresh token under the operating identity's OAuth, not their personal. See `data-manager-api-no-ui-step-to-link-gcp-project-for-non-mcc-accounts` entry above — destinations[0] auth gate is identity-based.
- If the project was built post-2026-06-10 it should already be on Data Manager API; sanity-check the n8n credential type isn't pointing at a deprecated endpoint.
- GCLID-only import is now classified as **legacy**; Enhanced Conversions for Leads (GCLID + hashed PII) is the recommended path and reports more accurately. Don't ship a new integration on GCLID-only.

**Tags:** data-manager-api, offline-conversions, deprecation, jun-15-2026, enhanced-conversions

---

## [2026-06-10] journey-aware-bidding-is-the-sparse-purchase-fix

**Symptom:** You have a lead-gen funnel with Lead, Verified, Purchase as offline conversions. Lead has 15+/mo (Smart Bidding eligible); Purchase has <1/mo (way below floor). Default solution is to optimize for Lead and hope Smart Bidding figures it out, or wait months for Purchase volume to scale. Wasted spend optimizing toward Lead quality signal that's only weakly correlated with Purchase.

**Cause:** Until May 2026, Smart Bidding could only optimize against one biddable goal. If Purchase was too sparse, you had to pick a proxy (Lead) and accept the noise. Journey-Aware Bidding (beta May 7 2026, expanding to PMax + Shopping H2 2026) is the literal product fix: Search tCPA optimizes for the biddable goal (e.g., Verified) while *learning* from non-biddable downstream signals (Purchase). Sparse Purchase data informs bidding without driving it.

**Source:** deepresearch 2026-06-10. PPC Land "Google targets hidden conversions with new bidding and budgeting tools"; Search Engine Journal coverage; Passionfruit JAB guide; Google blog GML 2026.

**Branch logic:**
- If account has multi-stage offline funnel + sparse final-stage event + on Search tCPA: opt into Journey-Aware Bidding beta the moment it's available. This is the client archetype.
- Set the biddable goal to the deepest stage with 15+/mo volume. Set sparser downstream stages as non-biddable secondary goals so JAB learns from them.
- If on Manual CPC: JAB requires tCPA — staircase Max Conv → tCPA first, then enable JAB.
- If on PMax: JAB not yet available there (H2 2026 timing); use the Search version first, expand when PMax support ships.
- Watch for the related "Smart Bidding Exploration" feature — same May 2026 announcement, expands the ROAS-tolerance-slider concept beyond Search.

**Tags:** journey-aware-bidding, smart-bidding, sparse-signal, lead-gen, multi-stage-funnel, the client, beta-may-2026

---

## [2026-06-10] smart-bidding-floor-thresholds-reference

**Symptom:** Misquoting Smart Bidding thresholds → either prematurely activating tCPA below the floor (then blaming "Google's algorithm being broken") or refusing to leave Manual CPC at 25 conv/30d because "we don't have 50 yet."

**Cause:** Multiple competing thresholds in circulation, none of which are wrong but they apply to different strategies and stages.

**Reference (canonical, as of 2026-06):**

| Strategy | Hard floor (campaign-level/30d) | Recommended | Source |
|---|---|---|---|
| Max Conversions (no target) | None — can run from day 1 | 5+ conv/30d before judging | Google Help |
| Target CPA (tCPA) | **15 conv** | 30+ conv | Google Help |
| Target ROAS (tROAS) | 15 conv | **50+ conv** | Google Help |
| Smart Bidding w/ OCT (offline conv) | **10 OCT conv/campaign/month** | 30+ | the contractor McNair, PPC Mastery TPE #25 |
| Performance Max | None official | 30-50 conv/mo + $3,000/mo budget | practitioner consensus |
| Working floor for any Smart Bidding to behave non-erratically | 15 of the conversion you're optimizing toward / month | — | Farsiight 2026 guide |

**Branch logic:**
- If campaign has <15 conv/30d on the goal you want to optimize: use Max Conv (no target). Do NOT use Manual CPC. Do NOT set a tCPA target.
- If campaign has 15-30 conv: Max Conv with a portfolio CPC cap is the bridge strategy.
- If 30+ conv stable for 3+ weeks: graduate to tCPA at actual-avg-CPA + 10-15%. Never set aspirational tCPA.
- If 50+ conv with revenue data: tROAS becomes viable.
- The floors are CAMPAIGN-level not account-level. Splitting traffic across too many campaigns starves Smart Bidding even at healthy total volume.

**Tags:** smart-bidding, thresholds, tcpa, troas, max-conversions, reference

---

## [2026-06-10] customer-match-min-size-tight-at-1000-records

**Symptom:** Customer Match audience built from a high-value cohort intended to be the Smart Bidding signal multiplier — the path around insufficient cold-conversion volume. Match rate ~80% on a 1,253-record seed (the client a sister brand) leaves ~1,000 matched records — right at Google's minimum-size threshold. Worse match rates push it under.

**Cause:** Google Customer Match requires ~1,000 matched records before the audience is usable for targeting or as an Audience Signal for Smart Bidding / PMax. Match rates on B2C cohorts run 60-80% with hashed PII alone. Email-only uploads underperform multi-identifier uploads by 15-25pp. Seeds in the 1,000-2,000 range have no margin for match-rate drift; the audience can silently fall below threshold and become unusable mid-flight.

**Source:** deepresearch 2026-06-10 contrarian-PPC memo (the client a sister brand seed sizing). Sources: SEER Customer Match guide, Claire Jarrett Customer Match guide, Customers.ai 2026, Google Ads Help.

**Branch logic:**
- Always upload ALL identifiers Google accepts (email, phone, first/last name, address, mobile device IDs) — not just email. Multi-identifier raises match rate 15-25pp.
- If seed <1,500 records: hash everything; do NOT rely on email-only.
- Set alert on matched audience size — if it drops <1,000, audience becomes unusable.
- For high-AOV fintech: pair Customer Match with Customer Acquisition Goal so Smart Bidding bids higher on new clicks that look like the seed.
- Meta LAL of the same seed is a more forgiving primitive (Meta minimum = 100 seed records). When Google Customer Match is sub-threshold, Meta LAL on the same seed still works — don't conflate the two minimum requirements.

**Tags:** customer-match, lookalike, audience-signal, minimum-size, hashing, first-party-data, the client, sister-brand

---

## [2026-06-10] decline-rate-is-the-ceiling-no-ad-optimization-fixes-it

**Symptom:** Google Ads account has strong top-of-funnel signal (high CTR, low CPC, offline conversions firing, good Lead volume) — but Purchase events are near zero and CAC is functionally infinite. Operators reflexively reach for more keyword optimization, bid strategy changes, or budget increases. None move the needle.

**Cause:** When a fintech's payment-attempt-to-settled rate is structurally broken (the client: 15 attempts → 2 settled = 13% settle rate; 87% decline), Google Ads is optimizing against a *blocked* funnel. The blockers are issuer-side: insufficient credit headroom (cardholder has no available credit for the load), MCC treatment as cash-equivalent, expired cards, do-not-honor codes. No keyword, bid strategy, audience, or ad copy targeting tells Google to find cardholders with *unused* credit limits — that signal doesn't exist in the ad platform.

**Source:** deepresearch 2026-06-10 (the client contrarian-PPC memo). Real the client data: 7/13 declines were insufficient_funds. National baseline ~15% decline (Chargebacks911); online is 10pp worse than in-person; Stripe/Spreedly authorization-rate guides peg dynamic-routing recovery at 2-5pp, tokenization up to 10pp — best-case ceiling.

**Branch logic:**
- When Google Ads optimization "isn't working" at the Purchase stage, audit settle rate FIRST. Pull payment failure data (issuer decline codes) before changing any bid strategy.
- If settle rate is <30%: STOP scaling Google Ads. The leakage is downstream of any signal you can send to Google. Money in scales the decline rate, not Purchase count.
- Fixes are payment-stack, not ad-stack: dynamic BIN routing, retry logic on soft declines, MCC adjustment if issuers are treating as cash-equivalent, **deferred-KYC pattern** to let intent-proven users get to a less-friction first-action, audience targeting on cohorts with cleaner cards (e.g. Customer Match on existing paying customers — same primitive as a sister brand LAL).
- "Insufficient funds" on credit cards = card maxed = user with form-fill intent + no credit headroom. Broad-intent ad targeting reliably finds this exact user. Narrow the audience to first-party-proven cardholders.
- Document: Purchase CPA is meaningless until settle rate is fixed. Use Lead CPA + manual settle-rate audit as the leading indicator.

**Tags:** decline-rate, issuer-decline, insufficient-funds, payment-stack, structural-ceiling, the client, settle-rate, customer-match

---

## [2026-06-11] rsa-edit-resets-learning-is-folklore

**Symptom:** Operator hesitation to edit a stale CTA in a live RSA — fear that editing one description in one ad will reset bid-strategy learning or wipe asset-level history. Especially acute when the campaign just switched bid strategies (e.g., Manual CPC → Maximize Conversions) on the same day and is mid-learning.

**Cause:** Folklore amplified by SEO-spam blogs (groas.com publishes the same "what resets learning" article 5+ times; other 2026 ranked blogs hedge with "could trigger a reset" without sourcing). Google's actual documented triggers for bid-strategy learning are exactly 3: (1) new strategy / reactivation, (2) bid-strategy setting change, (3) composition change (campaigns/ad-groups/keywords added or removed from the bid strategy). Ad copy edits are not on the list. Bid-strategy learning and RSA asset-combination testing are separate systems on different layers.

**Source:** deepresearch run 2026-06-11 — the client Google Ads campaign just switched to Max Conv, RSA #1 has stale "book a quick activation call" CTA after funnel pivoted to instant-app-access on May 27.

**Branch logic:**
- If happy path (single description tweak, same landing URL, ≤1 asset edited): edit in place same day, bid-strategy learning unaffected, asset re-enters ~24hr ad review but keeps served-impression history.
- If swapping landing URL in same edit: HOLD — URL change forces policy re-review and is the real risk factor.
- If editing 3+ headlines/descriptions at once: treat as "significant change" by practitioner standards — create a new RSA instead and pause the old one. Two RSAs per ad group is the Optmyzr-documented sweet spot.
- If post-edit conversions drop >40% in 72hr: that's the asset-level relearning signal — pause the edited ad and fall back to the sibling RSA.

**Primary source (Google Ads Help, support.google.com/google-ads/answer/13020501):** Three triggers only — "The bid strategy was recently created or reactivated"; "A setting for the bid strategy was changed"; "Campaigns, ad groups, or keywords have been added to or removed from the bid strategy." Editing ad copy is not enumerated.

**Practitioner consensus:**
- Optmyzr ships "Find & Replace" for account-wide RSA copy edits — they treat in-place edits as routine.
- dotidot resets guide: "smaller edits like updating ad copy or adjusting individual keyword bids in manual campaigns generally do not trigger a reset."
- 30characters and Optmyzr both recommend 2 RSAs per ad group as the sweet spot; rotating in new RSAs as the upgrade path when copy needs an overhaul, not editing 5+ assets at once.

**Tags:** rsa, learning-phase, bid-strategy, ad-edit, folklore-vs-primary-source, max-conversions, smart-bidding, the client

