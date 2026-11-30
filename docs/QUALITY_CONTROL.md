# Quality control

## Snapshot counts (30 November 2026)
- People index: 89 people/entities
- Family relationship claims: 28
- Candidate leads: 33
- Candidate leads with exact-name designation-table matches: 21
- Candidate leads marked source_limited: 12
- Designation records: 33 (32 individuals, one entity)
- Source/provenance rows: 12

## Checks
- Every family relationship claim is marked `source_limited`.
- Candidate leads without an exact English-name match are marked `source_limited`.
- A name match does not establish identity where transliteration is ambiguous. In particular, Mehdi Rasekhi is not merged with UK-listed Mehdi Rasakhi.
- Government designations are attributed to the issuing authority and not described as court convictions.
- The FARAJA entry is an organisation, not a person.
- The Ali Larijani OFAC record is kept distinct from the IRAN-HR program code: the cited January 2026 action entry is recorded as IRAN-EO13876.
- The Hossein Taeb row distinguishes the State Department Section 221 determination from the OFAC SDN entry.

## Known limitations
- Relationship claims and candidate leads are preserved from user/conversation provenance; they do not have independent primary-source support in this snapshot.
- The dataset is a research index, not a live sanctions-screening system. Re-check official lists before reliance.
- Name transliteration, date formatting, and government list status may change; maintain source URLs and update dates.
