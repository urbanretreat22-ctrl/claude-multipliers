# Lead Sourcing / Apollo — Failure Library

Scar tissue from Apollo, prospecting, and enrichment work. Read before any lead-sourcing build; seed adversarial pre-mortem from these entries.

---

## [2026-06-18] apollo-internal-api-beats-official-but-cloudflare-gated

**Symptom:** The official Apollo API (`/api_search`) returns search results but **withholds emails/phones**; enrichment is paid-credit-gated (email 1cr, phone 8cr). Trying to get full contact data cheaply hits a wall.

**Cause:** Apollo deliberately splits surfaces. The **in-app internal endpoint `app.apollo.io/api/v1/mixed_people/search`** returns richer data (the data the UI shows) than the documented `/api_search`. But Apollo runs **heavy Cloudflare Turnstile + WAF + Ruby behavioral detection aimed specifically at prospecting/enrichment endpoints** (their own blog brags 98%+ bot block). Free accounts get crushed (~2% challenge solve); only a warm, logged-in **paid** session survives.

**Source:** deepresearch 2026-06-18 (cross-UI automation toolkit). Multiple live GitHub scrapers target `/mixed_people/search`.

**Branch logic (the GHL-pattern applied to Apollo):**
- Harvest the session token from a logged-in **paid** Apollo tab (same pattern as `shared/ghl_funnel_editor.py` / the `session_manager.py` vault) and call `/mixed_people/search` via Playwright `ctx.request` / `browser_fetcher.fetch_api` (Chrome net stack — python `requests` hits Cloudflare).
- Use the official `/api_search` only for credit-free *search* (no contact data); never hammer free-tier enrichment.
- If the internal endpoint starts 403'ing warm paid sessions → Cloudflare tightened; fall back to official API + accept reduced data. Do NOT escalate to brute-force/proxy rotation (account-ban risk).
- Add a scheduled contract probe: Apollo rotates internal response fields — alert on schema drift, don't silently ingest wrong data.

**Tags:** apollo, mixed_people_search, internal-api, cloudflare-turnstile, paid-session, token-harvest, enrichment, prospecting, contract-probe

---

## [2026-07-01] listicle-outbound-links-are-45pct-off-target-not-just-aggregators

**Symptom:** Scraping "best/list of {credit repair, MCA, funding, lenders, processors}" listicles for partner companies, ~45% of outbound links are NOT recruitable companies even after filtering aggregators/affiliate-networks/social. Junk that slips through: VC/PE firms (Accel, Battery, Carlyle, Bessemer), enterprise incumbents (Adyen, Fiserv, Citi, Discover, authorize.net), SaaS/marketing/dev tooling that leaks from blog footers & sidebars (Copyscape, GeneratePress, GetApp, AddToAny, Cloudflare), and `.org` associations/nonprofits/regulators (nmlsconsumeraccess, consumerfinance.gov, BBB, give.org).

**Cause:** Financial listicles are SEO content with heavy internal linking + monetized outbound; the page links to VCs (funding context), tools the author uses, and authority/reg sources. A blocklist of "aggregators + affiliate networks" (the obvious recon prediction) covers maybe half the noise.

**Source:** deepbuild 2026-07-01, partner_pipeline pipeline. First run: 92/200 rows landed off-target.

**Branch logic:**
- Blocklist aggregators/networks/social AND maintain an `OFF_TARGET_DOMAINS` set (VC/PE + enterprise incumbents + SaaS tooling). Drop `.org/.gov/.edu/.mil` TLDs wholesale for a commercial-partner vertical (they're ~always regulators/nonprofits/associations there).
- Don't rely on the blocklist for correctness — it's whack-a-mole. The real fix is a downstream **vertical classifier** (below): bucket every scraped site, quarantine non-matches to a review CSV. Blocklist is only a scrape-budget optimization.
- Log the review bucket count — a high off-target rate means discovery queries are pulling the wrong listicles.

**Tags:** firecrawl, listicle, prospecting, off-target, blocklist, vc-firms, dot-org, vertical-classifier, partner-sourcing

---

## [2026-07-01] contact-forms-are-embeds-invisible-in-markdown

**Symptom:** Detecting "does this company site have a contact form" by grepping scraped markdown for `<form>` yields massive false-negatives in the funding/credit/processing vertical — half the sites show "no form" when they have one.

**Cause:** These businesses run GoHighLevel (leadconnectorhq/msgsndr), Typeform, HubSpot, Jotform, Calendly EMBEDS — iframes/script widgets that Firecrawl's markdown flattens away and that carry no `<form>` tag. (Same GHL-iframe scar as the client funnel work.)

**Source:** deepbuild 2026-07-01, partner_pipeline pipeline (confirmed recon prediction).

**Branch logic:**
- Scrape with the `html` format and grep RAW HTML for embed signatures (leadconnectorhq, msgsndr, typeform, hsforms, jotform, calendly, wufoo, gravityforms, tally, formstack) BEFORE falling back to `<form>`.
- Record `form_type` (native | gohighlevel | typeform | …) not a boolean — the vendor tells you the outreach channel.
- If homepage has neither form nor email, probe `/contact,/contact-us,/apply` slugs (cap ~3) rather than trusting the homepage scrape.

**Tags:** firecrawl, contact-form, embed-detection, gohighlevel, typeform, calendly, raw-html, markdown-flattening

---

## [2026-07-01] self-hosted-firecrawl-search-flakes-empty-but-success + CLI/API facts

**Symptom:** Self-hosted Firecrawl `/v2/search` (localhost:3002) returns `success:true` with an EMPTY `data.web[]` intermittently — the SAME query returns 0 results one call and 10 the next. Discovery silently starves if empty is accepted as "no results."

**Cause:** Documented Firecrawl search-backend flakiness (recon failure mode #9), hit live. Empty-but-success is transient, not a real zero.

**Source:** deepbuild 2026-07-01, partner_pipeline pipeline.

**Branch logic:**
- Retry each search 3× with backoff before accepting empty; most recover on retry 2-3.
- If still empty after retries, some query phrasings genuinely return nothing from the self-host backend — move on, don't block.
- Reference facts (self-host, $0 credits): `FIRECRAWL_API_URL`/`FIRECRAWL_API_KEY` live in `~/.zshrc` pointing at `localhost:3002` (Docker stack at `~/firecrawl`, 5 containers), NOT in `secrets.env`. CLI flag is `--format` (singular), not `--formats`. v2 shapes: `search → data.web[]` ({url,title,description}); `scrape → data.{markdown,html,links,metadata}`. Use `maxAge:0` to bypass the 48h response cache during iteration (stale/blocked pages get served as success otherwise).

**Tags:** firecrawl, self-hosted, search-flake, empty-but-success, retry, cli, v2-api, maxage, localhost-3002

---

## [2026-07-02] seed-icp-from-crm-not-from-guesswork

**Symptom:** First pass at a "find partners like ours" scrape used an ANALYST-GUESSED ICP (national lenders, big processors) and pulled the wrong neighborhood — Elavon, Discover, Fiserv. The user's ACTUAL partners were a sharper, smaller niche (business-credit-stacking / 0% funding consultants: three named niche operators).

**Cause:** Guessing the ICP from the category name instead of reading it off the existing book of business. The real ICP was only visible in the CRM roster.

**Source:** deepbuild 2026-07-02, partner_pipeline GHL-seed pivot.

**Branch logic (do this whenever the user already has partners/customers in a CRM):**
- FIRST pull the existing roster from the CRM and let it define the ICP. GHL: `POST services.leadconnectorhq.com/contacts/search` with `filters:[{field:"tags",operator:"contains",value:"<tag>"}]`, paginate via `searchAfter`. Wallet-affiliate tags live on location `<ID>` (affiliate / platinum affiliate / partner-7figures; 'partner'/'executive-partner' tags exist but were empty).
- The `website` field is usually SPARSE (56/903 here) — derive the company domain from the contact's **non-freemail email domain** instead (filter gmail/yahoo/outlook/icloud/aol/etc). That took usable domains from 56 → 381.
- Use the roster THREE ways: (a) reveal/verify the real ICP vocabulary, (b) build an ICP-fit fingerprint to rank candidates (see icp-fit-scoring entry), (c) EXCLUDE existing partners from the net-new output.

**Tags:** icp, seed-from-crm, ghl, contacts-search, searchAfter, freemail-filter, lookalike, roster

---

## [2026-07-02] niche-operators-are-the-search-results-not-the-listicle-links

**Symptom:** Link-mining source pages for "credit stacking coach" / "funding consultant" pulled each operator's MARTECH STACK (ClickFunnels, SamCart, tawk.to, beehiiv, Kajabi, Calendly) instead of peer companies. Small operator sites link to their tools, not competitors.

**Cause:** Two different discovery topologies. "List of X companies" pages → mine outbound links. But niche small-operator queries → each SEARCH RESULT is itself an operator's own site (they each rank for the term). Link-mining is the wrong channel for the second case.

**Source:** deepbuild 2026-07-02, partner_pipeline.

**Branch logic:**
- Run BOTH channels: (A) treat junk-filtered search-RESULT domains as direct candidates; (B) mine outbound links from listicle sources. For niche operators, channel A dominates.
- Blocklist the funnel/course/hosting/chat toolstack so link-mining doesn't surface it: clickfunnels, samcart, kajabi, kit/convertkit, beehiiv, teachable, thinkific, systeme, gohighlevel, tawk.to, calendly/acuity, whop, skool, stan.store, linktr.ee, substack, discord, etc.

**Tags:** discovery, direct-search-channel, link-mining, martech-blocklist, niche-operators, coaches

---

## [2026-07-02] icp-fit-scoring-sum-bias-and-unpersisted-text

**Symptom:** (a) First ICP-fit scoring pass scored EVERYTHING 0 — silent. (b) Second pass ranked text-dense ISO SEO content-farms at the top instead of the lean funding-consultant/stacking sites that actually match the ICP.

**Cause:** (a) The scraper never persisted raw page text (`raw_scrapes` table empty), so the scorer read nothing. (b) Score was a raw SUM of matched signature weights → content-heavy pages accumulate more matches regardless of fit; and the top-weighted fingerprint terms were generic unigrams ("business","credit","financial") shared by ALL finance sites.

**Source:** deepbuild 2026-07-02, partner_pipeline icp_fit.py.

**Branch logic (building an ICP-fit ranker from a seed roster):**
- Don't rely on scraper-persisted text unless you verified it's actually written — re-fetch homepages in the scorer via plain `requests` (10s timeout, no retries) if unsure. Guard: `if max(scores)==0: abort` so a silent-zero pass can't ship.
- Fingerprint on MULTI-WORD phrases only (bi/tri-grams: "business credit","fund your business","0% interest","business owners") — drop unigrams, they're generic. DF window ~[12%,90%] of roster sites; boost trigrams.
- LENGTH-NORMALIZE the score: `sum(matched weights) / sqrt(distinct phrases on page)` — otherwise SEO content-farms out-sum lean operator sites.
- Build the fingerprint from the REAL roster's live homepages (plain requests, not Firecrawl — see contention entry).

**Tags:** icp-fit, fingerprint, tfidf, ngrams, length-normalization, silent-zero, requests-vs-firecrawl

---

## [2026-07-02] firecrawl-selfhost-contention-and-map-hang

**Symptom:** (a) Two concurrent Firecrawl scrape jobs against the self-host (main run 8 workers + fingerprint build 4 workers) → scrape probes timing out, both jobs crawling slowly. (b) A `ThreadPoolExecutor.map` over 100 partner domains using FirecrawlClient (90s timeout × 3 retries) stalled 15min+ on dead domains.

**Cause:** (a) The self-hosted Firecrawl has ONE playwright service; 12 concurrent scrapes saturate it. (b) `.map` blocks on the slowest task, and Firecrawl's long timeout×retries on dead domains makes stragglers hang the whole batch.

**Source:** deepbuild 2026-07-02, partner_pipeline.

**Branch logic:**
- Serialize heavy Firecrawl jobs against the self-host — don't run two scrape fleets at once. If a second job is needed, use plain `requests` (different stack, doesn't touch playwright).
- For text-only needs (fingerprints, quick homepage text), plain `requests` (10s timeout, NO retries, fail-fast on dead domains) beats Firecrawl — far more robust to a stale domain list.

**Tags:** firecrawl, self-hosted, playwright-contention, threadpool-map-hang, requests-fallback, dead-domains

---

## [2026-07-02] partner-program-detection-must-be-same-domain

**Symptom:** Detecting whether a company runs its own affiliate/partner program grabbed an OUTBOUND link to a DIFFERENT company's portal — attributed `partner.operator-b.example` to operator-a.example.

**Cause:** `find_partner_link` accepted the first anchor whose href matched /partner|/affiliate|/referral, including off-domain outbound links.

**Source:** deepbuild 2026-07-02, partner_pipeline partner-program detection (166/360 operators run their own program — a high-value "partner with us" inroad).

**Branch logic:**
- Only accept partner/affiliate/referral links that are RELATIVE or on the SAME registrable domain as the company. Skip off-domain ones (they're someone else's portal or an ad).
- Record `partner_url` + `partner_form_type` (scrape that page's HTML for the fillable form). It's a stronger outreach signal than a generic contact form.

**Tags:** partner-program, affiliate-detection, same-domain, outbound-link-bug, partner-with-us

## [2026-07-10] wp-json-author-slug-IS-the-owner-email (BIG WIN)

**Symptom (good):** Regex email scrape only found `<email>`; the owner's real personal inbox was hidden.

**Cause/mechanism:** WordPress `/wp-json/wp/v2/users?per_page=100` exposes public authors, and the author SLUG is frequently the owner's email with `@`→"" and `.`→"-" — e.g. slug `saintsmom59gmail-com` == `<email>`. Reconstruct with regex `^(.+?)[-_.]?(gmail|yahoo|outlook|hotmail|proton|icloud|aol)[-_.](com|net)$` and fold into the scored email pool with an owner bonus. Beats Hunter/Apollo for pseudonymous SMB e-com owners who use a personal Gmail/Proton.

**Source:** deepbuild — peptide owner-enrichment (`peptide_owner_enrich.email_from_wp_slug`).

**Branch logic:** On any Woo/WordPress store, always try `/wp-json/wp/v2/users` (graceful on 401/404 = locked down). If a slug decodes to a personal-provider email, treat as a high-priority owner-direct contact.

**Tags:** wordpress, woocommerce, wp-json, author-slug, owner-email, personal-inbox, enrichment, peptide

## [2026-07-10] jsonld-author-lane-pulls-news-bylines-as-fake-owners

**Symptom:** Owner-namer returned "Daniel Gilbert" (cbsnews.com), "Conor Seery" (diabetes.co.uk) — article bylines, not store owners. Named-owner count looked great (39/235) but ~34 were content-site authors that then got purged.

**Cause:** JSON-LD `@type Person` in role `author` is an article byline on news/content/blog sites, indistinguishable from a store founder by the schema alone. Relaxing the pool gate from email-only to email-OR-social widened the leak (content sites have socials but no email).

**Source:** deepbuild — peptide owner-enrichment.

**Branch logic:**
- Trust `founder`/`owner` JSON-LD roles for owner-ID; treat bare `author` as WEAK (needs a commerce-store corroborator).
- The real filter is NON_STORE, but it's unbounded whack-a-mole and the naive 2-label `_regdom` breaks on multi-label eTLDs (`diabetes.co.uk`→`co.uk` never matches the blocklist). Use a real eTLD list (publicsuffix) if precision matters.

**Tags:** jsonld, schema-org, author, byline, non-store, false-positive, etld, regdom, peptide

## [2026-07-10] placeholder-emails-read-as-personal-and-route-owner-direct

**Symptom:** `<email>`, `<email>`, `<email>` (Spanish "<email>") passed email filters and routed as owner-direct "personal inboxes."

**Cause:** Theme/demo placeholder emails have non-role local-parts, so a "personal-vs-role" heuristic scores them as the owner's inbox. `example.com`/`yourdomain` blocklists don't cover the long tail (domain-here, addresshere, institution.edu, ejemplo, test@test, name@domain, @domain.).

**Source:** deepbuild — peptide owner-enrichment.

**Branch logic:** Maintain an explicit placeholder substring blocklist beyond `example.com`; include localized variants (`ejemplo`, `usted`). Screen at BOTH the enricher (EMAIL_JUNK) and the vetted-list (BAD_EMAIL) boundaries.

**Tags:** email, placeholder, demo, theme, personal-vs-role, blocklist, i18n, enrichment

## [2026-07-10] owner-enrichment-ceiling-confirmed-16pct

**Symptom (expected):** Full 235-lead re-enrich named a human owner on only ~16%, near-0% on crypto-only cores. Matches the 13-agent research memo's 15-35% band.

**Cause:** LLM owner-namer only fires when a store actually has an about/team/founder page; pseudonymous crypto-only operators expose none. Enrichment is a SCORING/ROUTING signal, not a gate — don't build a pipeline that assumes owner-ID coverage. The provenance gate (returned quote must appear verbatim in source) + `name_source_type` reject-list successfully blocked hallucinating an endorsing "medically reviewed by Dr. X" as the owner.

**Source:** deepbuild — peptide owner-enrichment; corroborates deepresearch memo (owner-de-anon over-samples the WORST/findable leads; real bottleneck is trust/qualification, per the operator's 123-paid-affiliates→0-processing evidence).

**Branch logic:** Route by `fit_tier` — `findable_tail` (owner-direct channel exists) → cold peer-voice touch; `opaque_bestfit` (hot but only role inbox) → warm affiliate/community intro, NOT a cold brand blast. Gate any DM-sender behind manual validation of owner-confirmed + booked-processing conversations first.

**Tags:** enrichment, ceiling, owner-id, provenance, anti-hallucination, fit-tier, peptide, routing
