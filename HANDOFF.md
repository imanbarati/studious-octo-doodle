# Agent handoff

## Project
Maintain a source-tracked database of Iranian human-rights designation records and family-relationship research claims.

## Current snapshot
- 28 family-relationship claims, all `source_limited`.
- 33 candidate leads, of which 21 have exact-name matches in `data/designation_records.csv` and 12 are `source_limited`.
- 33 authority-specific designation records: 32 individuals and one organisation.
- 12 source/provenance records.

## Mandatory rules
- Never call every person in this repository an abuser.
- Do not infer wrongdoing from kinship, job title, office, party membership, or association.
- Treat official sanctions/designations as administrative determinations by the named authority, not convictions.
- Keep source-limited claims visible; do not delete them merely because independent evidence is currently unavailable.
- Promote a source-limited record only after attaching a credible independent source, date, and precise supported claim.
- Keep transliteration variants separate until identity is reliably established.
- Preserve the original user-submitted wording as a claim/provenance record; do not silently rewrite it as a fact.

## Files
See README.md and docs/DATA_DICTIONARY.md. All source URLs belong in data/sources.csv and must be cited from relevant rows.
