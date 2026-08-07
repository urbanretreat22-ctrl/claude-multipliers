# Postgres / Supabase — Failure Library

## [2026-07-10] empty-string-instead-of-null-breaks-counts-and-groupby

**Symptom:** `count(*) filter (where owner_name is not null)` returned 47 when only 5 rows had a real name; a "shared fingerprint" `GROUP BY` reported "38 stores share fingerprint ''" (garbage cluster).

**Cause:** The Python row-mapper emitted `""` (empty string) for un-enriched text columns instead of `None`. In SQL, `'' IS NOT NULL` is TRUE and empty strings are a real GROUP BY key, so every blank row counted as populated / clustered together.

**Source:** deepbuild — peptide owner-enrichment (`coldemail/supabase_leads.py` `_row`).

**Branch logic:** When a mapper feeds nullable text columns that later drive `COUNT(... IS NOT NULL)` / `GROUP BY` / clustering:
- Coerce empty/whitespace strings to `None` at the DB boundary: `if isinstance(v, str) and not v.strip(): return None`
- Do it in the mapper, not the caller — one choke point can't drift.
- After a bulk sync, sanity-check the coverage counts against the source file's real non-empty count BEFORE trusting them.

**Tags:** postgres, supabase, null, empty-string, count-filter, group-by, clustering, enrichment

## [2026-07-10] fragile-positional-tuple-upsert-drifts

**Symptom:** Adding columns to a psycopg2 `execute_values` upsert required editing 3-4 places in lockstep (the `_row` tuple, the `insert (...)` column list, the `on conflict do update set` clause); easy to land values in the wrong column.

**Cause:** Hand-maintained positional tuple + hand-written column lists that must stay aligned by eye.

**Source:** deepbuild — peptide owner-enrichment (memo pre-flagged it as a real defect).

**Branch logic:** Make the upsert column-list-driven from ONE ordered `UPSERT_COLS` list:
- `insert` list, the `%s` values, the `excluded.` set-clause, and `_row()`'s tuple are all generated from that one list.
- Adding a column = one edit. Assert `UPSERT.count('excluded.') == len(UPSERT_COLS)-1` in a smoke test.

**Tags:** postgres, psycopg2, execute_values, upsert, on-conflict, maintainability, column-drift
