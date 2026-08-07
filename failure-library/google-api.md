# Google API failures & gotchas (Indexing / Sheets / Search Console / service-account auth)

Reusable scar tissue for anything touching Google APIs via `google-api-python-client` + service accounts. Seeded by the GSC-read "eyeball" deepbuild recon, 2026-06-23.

## [2026-06-23] google-features-dormant-on-m4-no-credential-no-library

**Symptom:** Memory + code implied the Google Indexing API "runs in prod" and the SA could be reused. On disk (M4 box): `google-service-account.json` ABSENT everywhere, `google-api-python-client` NOT installed on python 3.9 OR 3.12, zero run evidence (no logs/db). The Recruiting Google features (Indexing, Sheets sync) are effectively DORMANT.

**Cause:** M1→M4 migration casualty — the SA key file wasn't carried over and the client lib never got reinstalled (consistent with the migration runbook's "CLT py3.9 pip broken, targeted installs only" note). The CODE is fine and reusable; the runtime prerequisites are gone. The code's own graceful-ImportError/missing-key skip paths mean it "succeeds" by doing nothing — so nothing screamed.

**Source:** deepbuild GSC-eyeball recon, run <run-id>-eb8, 2026-06-23.

**Branch logic:** Before claiming ANY Google-API feature works on this machine:
- If task assumes a working SA → verify the key file actually exists on disk (`ls Recruiting/config/google-service-account.json`), don't trust memory.
- If it's missing → mint a new SA in the same GCP project + download JSON, OR locate the gitignored one.
- Always confirm the lib: `/opt/homebrew/bin/python3.12 -c 'from googleapiclient.discovery import build; print("ok")'`. 3.9 pip is broken — install on 3.12.
- A "graceful skip" path that no-ops on missing creds is a silent-failure trap — see the heartbeat entry below.

**Tags:** google, service-account, migration, dormant, indexing-api, sheets, credential-missing, m4

## [2026-06-23] gsc-search-analytics-api-build-facts

**Symptom:** N/A — this is a verified reference card, not a failure. Building a GSC Search Analytics reader trips a dozen non-obvious behaviors if you don't know them up front.

**Cause:** The GSC API has several silent/lossy behaviors that return wrong-but-plausible data rather than errors.

**Source:** deepbuild GSC-eyeball recon, 2026-06-23 (live API docs fetched, verified). Full build sheet in memory `a memory topic file`.

**Verified facts / branch logic:**
- **Auth:** copy `sheets_sync._authenticate` (lines 107–121). Add scope `https://www.googleapis.com/auth/webmasters.readonly`, then `build("searchconsole","v1", credentials=creds)`. Service accounts read GSC **without** domain-wide delegation — just add the SA `client_email` as a property user in Search Console.
- **Call:** `service.searchanalytics().query(siteUrl=<PATH param, url-encoded>, body={startDate,endDate,dimensions[],type,rowLimit≤25000,startRow,dataState}).execute()`.
- **SILENT ROW DROP:** combining `page`+`query`+`date` in ONE request makes Google silently drop rows. → make TWO requests (`query`+`date`, then `page`+`date`), store in separate tables, join at the scorer layer.
- **Retroactive edits:** GSC re-adjusts the last ~7 days as data finalizes. → daily cron re-pulls a trailing 3–9 day window with `INSERT OR REPLACE`; older dates `INSERT OR IGNORE`.
- **Freshness lag:** `dataState='final'` omits the last 2–3 days → "yesterday" looks like a fake traffic cliff. Lag the window 3 days. `dataState='all'` includes preliminary data (flagged via `metadata.first_incomplete_date`).
- **Timezone:** all dates are **Pacific Time**, not Arizona, not UTC.
- **Anonymization:** ~47% of low-volume queries are suppressed entirely (not zeroed) → per-query sums NEVER equal page/property totals; biases a rewrite-scorer's position band. Hard structural limit; BigQuery export is the only mitigation (needs property owner).
- **siteUrl format:** `sc-domain:clientdomain.com` (domain property) vs `https://clientdomain.com/` (URL-prefix) are DIFFERENT properties; granting the SA on one does NOT grant the other; mismatch = 403.
- **API enable:** Search Console API must be explicitly enabled in the GCP project — separate from the Indexing and Sheets APIs. Calls 403 until then.
- **Quotas:** non-issue (1,200 QPM/site, 30M QPD). 25K rows/call (paginate `startRow`); ~50K rows/day/site cap.
- **Pagination:** no stable secondary sort → can return DUPLICATE rows; dedupe. Terminate on `rows < rowLimit`, NOT on the first empty page.
- **aggregationType:** leaving it `auto` and adding the `page` dimension silently flips `byProperty`→`byPage`, so position/CTR jump between runs.

**Tags:** gsc, search-console, searchanalytics, webmasters, service-account, anonymization, silent-data-loss, pagination, freshness, pacific-time

## [2026-06-23] cron-graceful-skip-hides-google-job-failure

**Symptom:** A copied graceful-skip auth pattern (from `google_jobs.ping_google`) turns every failure — missing key, 403, quota — into a silent no-op. A broken cron job looks identical to a quiet successful one. The telegram bot heartbeat only watches for a SUCCESS `.log`, so it's structurally blind to the exact failure that matters.

**Cause:** "Graceful degradation" without alerting = silent failure. The heartbeat monitors for overdue success, not for logged failure.

**Source:** deepbuild GSC-eyeball recon, 2026-06-23 (top-rated failure mode, high/high).

**Branch logic:** For ANY cron'd Google-API job:
- Write the heartbeat `.log` on FAILURE too, not just success — with status + error.
- Telegram-alert on 403 / quota / missing-key via `send_telegram()`, don't just `logger.info` and return.
- Use a PID lockfile (tmp + `os.getpid()`), NOT flock — macOS has no `/usr/bin/flock` (this bit the X scheduler before).

**Tags:** cron, silent-failure, graceful-skip, heartbeat, telegram-bot, lockfile, flock, macos, google

## [2026-07-01] gsc-property-setup-needs-two-steps-and-write-scope

**Symptom:** Verified a new domain via siteVerification API (success, owner confirmed), but Search Console searchanalytics.query still 403'd "User does not have sufficient permission", and sites().list() didn't show the property.

**Cause:** GSC property setup is TWO separate API steps: (1) siteVerification.webResource.insert (proves ownership — `siteverification` scope), THEN (2) searchconsole sites().add(siteUrl) to register it as a property. Verification does NOT auto-register the property. AND sites().add() requires the read-WRITE `webmasters` scope — `webmasters.readonly` returns 403 on add(). readonly is fine for the ongoing eyeball reads, but the one-time add() needs write.

**Fix:** ADC login twice if you started readonly: re-auth with `--scopes=...webmasters` (write) for the add(), then readonly suffices forever after. Sequence: getToken(META) → inject meta in <head> → push → WAIT for CDN (Google's verifier hits stale GitHub Pages edges; verify insert 400s "token could not be found" until the bare-URL CDN edge serves the new tag) → insert (verify) → sites().add() → searchanalytics works.

**ADC loopback auth via co-pilot browser (headless-friendly):** run `gcloud auth application-default login --scopes=...` (NOT --no-launch-browser, which forces a broken code-paste flow); it prints a loopback URL (redirect_uri=http://localhost:8085/); open THAT url in the visible co-pilot Chrome (:9444); user signs in + Allow; Google redirects to localhost:8085 which gcloud's server captures automatically — no code to paste. ADC token expires periodically → eyeball dies with "Reauthentication is needed" (Telegram-alerts) → repeat this flow.

**Tags:** gsc, search-console, siteverification, oauth, adc, gcloud, scopes, webmasters, github-pages, cdn

## [2026-08-06] drive-upload-idempotent-by-filename-silently-keeps-the-stale-version

**Symptom:** Re-ran `upload_drive_api.py` after regenerating creatives and rewriting the ad-copy CSV.
It reported `COMPLETE`, and the folder still held the **old** CSV, the old README and four
superseded JPGs. Nothing errored. The success message was true and the content was stale.

**Cause:** The uploader's idempotence is "skip if a file of this name already exists in the folder,"
which is exactly right for resuming an interrupted run and exactly wrong for republishing changed
content. Drive also permits duplicate names, so it is not a constraint the API enforces either way.

**Source:** a fictional brand delivery, 2026-08-06.

**Branch logic:**
- Resuming a partial upload: name-skip is correct, leave it.
- Republishing changed files: **delete the remote copies first** (query
  `'<folder>' in parents and name='<n>'` -> `DELETE /files/<id>`), then upload. Or compare a local
  hash against the remote `md5Checksum` field and re-upload on mismatch.
- Verify by listing the folder through the API afterwards and checking `size`/`modifiedTime`, not by
  trusting the uploader's own COMPLETE line. Never count files by scraping the Drive grid: it
  virtualises and reports only the rendered window.
- Auth reminder: use `gcloud auth print-access-token --account=<acct>` with an account minted by
  `gcloud auth login --enable-gdrive-access`. Passing `--account=` does NOT mutate the active gcloud
  account, unlike running `auth login` itself.

**Tags:** google-drive, upload, idempotence, staleness, verification
