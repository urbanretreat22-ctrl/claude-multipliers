# Reddit — Failure Library

Scar tissue for Reddit outreach/lead-gen/automation. Read before any deepbuild touching Reddit posting, DMs, monitoring, or account warming.

## [2026-06-10] cold-dm-at-volume-is-fastest-ban-path

**Symptom:** New or even aged/high-karma accounts get shadowbanned fast when DMing strangers. Documented: shadowban after ~15 DMs on a 1yr-old 20K-karma account; even 2 DMs/hour triggered it. One operator: 600 targeted DMs → 1,000+ clicks → zero sales.

**Cause:** Reddit tracks message velocity + repetition; "sending large amounts of unsolicited messages" is explicitly prohibited spam policy. Karma does NOT buy DM immunity. Reddit auto-detects ~96% of content manipulation (their own H1-2024 transparency report); wiped ~70% of automated posting accounts in 2025.

**Source:** deepresearch 2026-06-10 (the client high-risk merchant Reddit channel).

**Branch logic:**
- Happy path: warmed account, value-first public comments, links ONLY in DM after the user opts in, ≤3 DMs/day each hand-written referencing their specific post.
- If goal is "many signups/week via outreach": reframe — organic Reddit ceiling is ~1–3 qualified DMs/week/account. Volume fantasy is structurally impossible organically; either accept the trickle or use paid Reddit ads / SEO instead.
- If tempted to scale via multi-account farm: DON'T for fintech/payments — Reddit links accounts by IP/fingerprint/cookie/behavioral patterns; a linked-account purge torches the whole warm-up investment. One strong warmed account > account count.

**Tags:** reddit, shadowban, cold-dm, outreach, rate-limit, ban-evasion, multi-account

## [2026-06-10] new-account-or-public-link-equals-instant-flag

**Symptom:** Fresh accounts posting links/promo get auto-removed and flagged from day one; affiliate/referral links and URL shorteners auto-removed; "DM me for the link" posts read as lead-gen and get nuked.

**Cause:** Account-age + posting-frequency is the most reliable shadowban signal. Subs run AutoMod karma/age gates (commonly 100 comment karma + 30-day age; 500+ for finance subs). Spam filter flags when >10% of activity is the same domain/product.

**Source:** deepresearch 2026-06-10.

**Branch logic:**
- Happy path: 30-day minimum account warm-up (residential IP, no VPN, verified email, real avatar/bio) → lurk+upvote days 1–3 → genuine comments to ~100 comment karma → soft promo only after day 14, kept ≤5–10% of activity.
- Never put referral/affiliate links in posts or comments. Profile bio + DM-after-consent only.
- Run an r/ShadowBan check weekly (and before any campaign).

**Tags:** reddit, warmup, account-age, automod, karma-gate, links, self-promo-ratio

## [2026-06-10] gummysearch-dead-tooling-shift

**Symptom:** Plans referencing GummySearch for Reddit pain-point/lead discovery will fail — it shut down Nov 30 2025 (lost Reddit commercial API license; full data deletion Dec 1 2026).

**Cause:** Reddit's 2023 API repricing killed third-party lead-tool economics.

**Source:** deepresearch 2026-06-10.

**Branch logic:**
- Monitoring stack now: **F5Bot** (free) + **Reddit Pro Trends** (free, official) → upgrade **Syften** ($20/mo) for Boolean precision → **Prems** ($49/mo) only if you need GummySearch-style buyer-intent scoring.
- Automate DISCOVERY + DRAFTING only. Never automate posting or DM-sending at volume — the surviving "automation" tools (ReplyGuy etc.) deliberately draft-and-let-human-post for this reason.

**Tags:** reddit, tooling, gummysearch, f5bot, syften, monitoring, automation
