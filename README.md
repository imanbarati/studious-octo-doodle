# Iran Public Accountability & Family-Relationship Research Database

A research dataset covering Iranian government human-rights designations and user-submitted family-relationship claims. Snapshot: **30 November 2026**.

> **This is not a list of proven human-rights abusers.** The dataset separates (1) official government designation records, (2) candidate names retained for further source review, and (3) family-relationship assertions supplied by the user. Inclusion in any table is not, by itself, proof of wrongdoing.

## Data files

| File | Contents |
|---|---|
| `data/people.csv` | Searchable index of **89** unique people and entities across the tables. |
| `data/family_relationship_claims.csv` | All **28** family-relationship claims from the user's original list. Every relationship is labelled `source_limited`. |
| `data/candidate_leads.csv` | All **33** names from the earlier candidate roster. **21** have exact-name matches in the designation register; **12** remain `source_limited`. |
| `data/designation_records.csv` | **33** authority-specific records: 32 individual records and one organisational record. Multiple authorities can list the same person. |
| `data/sources.csv` | Official source URLs and provenance notes. |
| `VALIDATION.json` | Snapshot counts and known limitations. |

## Status vocabulary

- `official_designation_record_present`: an exact English-name match exists in the designation table. This means an authority published a designation or related official determination; it is not a criminal conviction and does not prove every allegation.
- `source_limited`: the name or claim is retained, but this snapshot does not contain independent source material sufficient to substantiate it. This label is not an accusation.
- `candidate_for_source_review`: a research lead, not a finding.

## Evidence and identity rules

1. Never infer abuse from family relationship, public office, political affiliation, or association.
2. Keep the issuing authority, date, exact designation/program, and the authority's own stated rationale attached to each designation record.
3. Distinguish sanctions from immigration restrictions, court judgments, and criminal convictions.
4. Do not merge transliteration variants without a reliable identity link. For example, `Mehdi Rasekhi` is not silently merged with `Mehdi Rasakhi`.
5. Do not upgrade a `source_limited` record without adding a credible independent source and documenting the basis.
6. Re-check live sanctions-list status before relying on it; list status can change.

## Scope and limitations

The 28 family claims are transcribed from the user's message and are **not independently verified** here. The 33 candidate leads originate in a prior conversational draft; the source register records that provenance but it does not substantiate those names. Designation rows are transcribed from the linked official government publications and should be checked against the primary source before consequential use.

This project is for public-interest research and source tracking. It is not legal advice, a sanctions-screening service, or a determination of individual guilt.
