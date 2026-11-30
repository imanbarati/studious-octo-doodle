# Data dictionary

## data/people.csv
- `person_id`: stable person/entity index identifier.
- `name_en`, `name_fa`: English and Persian-script names.
- `record_categories`: semicolon-separated links to roles in the other tables; this is an index, not an allegation.

## data/family_relationship_claims.csv
- `relationship_id`: stable claim identifier.
- `person_name_en`, `person_name_fa`: name as entered in English/Persian script.
- `related_person_name_en`, `related_person_name_fa`: person to whom the relationship is attributed.
- `relationship_type`: relationship asserted by the original submitter.
- `role_or_position_claimed_in_user_message`: role description transcribed from the submitted list; not independently checked.
- `verification_status`: `source_limited` for every submitted kinship assertion in this snapshot.
- `source_id`: provenance record in data/sources.csv.

## data/candidate_leads.csv
- `lead_id`: stable candidate identifier.
- `name_en`, `name_fa`: candidate spelling.
- `lead_category`: `candidate_for_source_review`.
- `lead_status`: `official_designation_record_present` only when an exact English-name match exists in the designation register; otherwise `source_limited`.
- `evidence_note`: explains the status and cautions against over-interpretation.
- `source_id`: provenance-only conversational draft source.

## data/designation_records.csv
- `record_id`: authority-specific record identifier.
- `subject_type`: individual or entity.
- `subject_name_en`, `subject_name_fa`: subject spelling in the record.
- `authority`, `date_announced`: issuing authority and announcement/determination date.
- `source_id`: one or more source identifiers in data/sources.csv.
- `record_note`: concise classification caveat.

## data/sources.csv
- `source_id`: stable source identifier referenced from the tables.
- `title`, `publisher`, `publication_or_capture_date`, `source_type`: source metadata.
- `coverage_note`: what the source is used for and what it does not establish.
- `url`: canonical publisher URL where available.
