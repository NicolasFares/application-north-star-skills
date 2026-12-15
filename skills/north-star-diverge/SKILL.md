---
name: north-star-diverge
description: "Record a deliberate divergence from a north-star rule (backend R1-R14, frontend R1-R17) in the repo's divergence ledger (docs/architecture/north-star.md); creates the page, and the adoption ADR, from templates if they don't exist. Use when a change knowingly breaks a spec rule, or when asked to record/document an architecture divergence."
license: Apache-2.0
disable-model-invocation: true
metadata:
  version: "1.0.0"
---

# North-star diverge

Write the divergence down — the ledger entry is the alternative to a lint exemption, and the
lint config stays clean.

1. **Find the ledger**: `docs/architecture/north-star.md`.
   - Not there, but an older adoption ADR (`docs/adr/*north-star*`) holds the mapping and
     ledger: create the page from `references/north-star-page.md`, copy the mapping and
     ledger into it, and say you did. Leave the accepted ADR unedited; the page is now the
     source, and its header names the ADR.
   - Neither exists: create the page from `references/north-star-page.md`, filling the
     mapping from the repo, and the adoption ADR from `references/adoption-adr.md`; say you
     did.
2. **Ask/derive the three parts** — refuse to write a vague entry:
   - the **rule ID** diverged from;
   - **why the departure is right for this repo** (one honest paragraph, not "for now");
   - the **revisit trigger** — the concrete event that would reopen the decision.
3. **Append** under `## Divergence ledger` with the next letter:
   `- **(x) R# — one-line summary.** Why. Revisit when <trigger>.`
4. If the divergence needed a lint policy change (e.g. a reviewed cross-feature boundary
   policy), point at it from the entry — the two must reference each other.

One entry per divergence; an entry that already covers this case means no new entry — cite
the existing letter instead.
