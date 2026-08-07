# Observed Patterns (Watch List)

Patterns observed in 2+ runs but not yet at the 3+ threshold where they're worth crystallizing
into a dedicated skill. `deeplearn` appends here; you promote entries out of here.

**Why a watch list at all:** the temptation after one good run is to immediately build a skill for
it. Skills built from 2 runs become technical debt — they encode the accidents of those two runs
as if they were the shape of the work. Waiting for a third occurrence is what separates a real
recurring pattern from a coincidence. This file is where candidates wait.

**Entry format:**

```markdown
## pattern-name-in-kebab-case [N/3]

**Shape:** The reusable sequence, described so a stranger could follow it. Name the steps.

**Occurrences:**
- YYYY-MM-DD — what the run actually was, and what it produced

**If a 3rd occurrence within 90 days:** crystallize as a `<name>` skill. It should include:
[the specific recon set / stages / gates the skill would carry]

**Why not yet:** the honest reason. Usually "one run" or "the two runs aren't the same job."
```

That last field is the one that earns its keep. Write down *why* you're not crystallizing yet,
because the next time you look at this file you will not remember, and "two runs, different
shapes" is a completely different verdict from "two runs, identical, waiting on a third."

---

## Two examples of what a mature entry looks like

Both of these are real, generalized. They're here as calibration for the level of specificity
that makes an entry useful later — not as patterns you should adopt.

### build-internal-api-client-from-a-live-session [2/3]

**Shape:** A SaaS UI can't be driven reliably (or its official API is read-only) → harvest the
logged-in session's auth token by sniffing requests over CDP → call the platform's *internal* API
over the browser's own network stack (so TLS fingerprinting sees real Chrome, not `requests`) →
wrap it with a live-object write-guard and a read-back contract check.

**Occurrences:**
- Run 1 — rebuilt and live-verified against a page-builder's internal autosave endpoint
- Run 2 — a prospecting tool's internal search endpoint identified as the next textbook case (not built)

**If a 3rd occurrence:** crystallize a `build-internal-api-client` skill = recon (sniff endpoints)
→ harvest (session vault) → typed client → contract probe.

**Why not yet:** the second occurrence was identified, not built. A pattern you've recognized
twice but only executed once is 1/3, not 2/3. Be honest about which it is.

### templated-generation-at-scale [2/3]

**Shape:** Produce N on-brand artifacts (images, pages, docs) from one shared template spec.
Extract the source catalog → normalise variable data **in code, not in the prompt** → author ONE
over-specified spec with an explicit negative clause → **pilot across the extremes** (longest and
shortest input, one per structural variant) → generate in parallel waves → harvest from the
API/job record, never the rendered DOM → review **grouped and adjacent**, never one at a time →
regenerate outliers.

**Occurrences:**
- Run 1 — 66 catalog items, one template, congruence is everything
- Run 2 — 40 concept-driven creatives, 40 skeletons, variance is everything

**If a 3rd occurrence:** crystallize a `templated-generation-set` skill. The transferable core is
**over-specification + pilot-at-the-extremes + adjacent review**, which is tool-agnostic; the
parallel-wave runner is the vendor-specific half.

**Why not yet:** two runs, and they are *not the same job*. One was catalog-driven where every
output must match; the other was concept-driven where every output must differ. They share the
runner and the review method and nothing in the middle. A third run will show which of the two
shapes is the recurring one — and the skill should be scoped to that one, with the other half
split off as its own candidate.

---

## Your entries below

<!-- deeplearn appends here -->
