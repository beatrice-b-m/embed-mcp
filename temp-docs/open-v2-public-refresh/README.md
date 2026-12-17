# open-v2 public refresh (working document)

Status: profile-wide clean-up (step 1 of the work order) is on branch
`open-v2-public-cleanup`; semantic moves, contradictions, area ports, and the
image layer remain. This document governs only this work; it never overrides the
catalog, the implementation, or `docs/`.

## Purpose

Bring `catalog/open-v2/` up to date with the content refinements made in
`catalog/internal-v2/` and `catalog/semantic/` since open-v2 was last edited
(2026-09-30), so that it can later seed a public-facing repository containing
only public content. The open-v2 catalog should explain how to interpret and use
each feature; it should not carry the derivation and curation backstory that
internal users need.

## Decisions

1. The public V2 release ships the eight open-v2 tables already catalogued
   (`combined`, `exam_level`, `side_level`, `imaging_findings`,
   `pathology_findings`, `patients`, `reports`, `risk`). The catalogued
   versions are development versions; take open-v2 as far as internal-v2
   allows now and finalize against the released tables later.
2. The public V2 release also ships image-metadata tables for 2D, S2D and DBT
   mammograms, ultrasound images, and MRI. It does not ship regions of
   interest: ROI content must not appear in open-v2.
3. Features from `embed-label-pipeline` (improved exam outcomes, pathology
   timelines) wait until their columns are fixed.
4. The work stays in this repository as an open-v2 update. A separate public
   repository comes later; no module-exclusion mechanism is built now.
5. open-v2 cites only public, release-legend, and release-schema sources.
   Claims that currently rest on maintainer confirmation or internal review
   are to be supported by the forthcoming EMBEDv2 documentation or release
   manuscript.
6. Excluded from open-v2: hormone, procedure and cancer history; the cancer
   registry; ROI; internal topology and maintainer contexts; internal
   sources; the Open Data membership feature.
7. Meaning claims that the EMBEDv2 documentation will carry cite the source
   `open-v2.embedv2-documentation` with the evidence kind
   `public_documentation`; its locator is updated when the documentation is
   published.
8. Public text may name MagView. The open data calls the MagView table the
   clinical data table.
9. The date-shift bound is not stated publicly; open-v2 says only that
   absolute dates are shifted.
10. Portable image features move from internal-v2 to semantic now, before
    the image release schema is fixed.

## Work order

1. Profile-wide clean-up: re-citation, legend roles, catalog-voice wording.
   Done on `open-v2-public-cleanup`.
2. Semantic moves, split, and rewording.
3. Resolve the contradictions between profiles.
4. Area-by-area ports.
5. Image-layer groundwork.

Items to verify against the released tables stay listed below until the
tables are final.

## Review areas

Each area is reviewed by one read-only subagent that classifies every relevant
internal-v2 or semantic refinement as: port as-is, port reframed, keep
internal-only, verify against the release, or semantic cleanup.

1. Patient, demographics and administrative fields.
2. Exam and finding representation and linkage (grain, keys, identity,
   reserved finding numbers, linked accessions, joins and join paths).
3. Imaging descriptor vocabularies (mammography, ultrasound, MRI).
4. Assessment and recommendation.
5. Pathology, procedure, severity and outcome capture.
6. Time and availability.
7. Shared semantic layer audit, plus reports and risk wording.
8. Image metadata (no ROI).

## Consolidated findings

### Cross-cutting

- **Non-public citations.** `open-v2.maintainer-clarification-2026-07-29`
  (maintainer record) and `open-v2.catalog-linkage-review` (internal review)
  are cited by every open-v2 context. Structural claims (presence, keys, row
  repetition, co-location) can be re-sourced to `open-v2.release-schema`
  with `cross_table_check`, plus the semantic `hitilab.*` public sources.
  Meaning claims need a citation to the forthcoming EMBEDv2 documentation.
- **Catalog voice in open-v2.** "registered open-v2 bindings", "verified for
  open-v2", "was not read during the registered investigation", "pending
  internal investigation", "Internal raw value 6", MagView reporting-team
  detail. Rewrite as facts about the released data.
- **Vocabulary metadata.** No open-v2 vocabulary sets `legend_role`; all 48
  should be `release_legend`. Several should add `occurrence_specific` null
  meaning.
- **Public sources stranded in internal-v2.** `internal-v2.public-embed-*`,
  `internal-v2.v1-open-dictionary-comparison` and the two DICOM standard
  sources are public but unreachable from open-v2; move or merge into
  semantic where open-v2 needs them.

### Contradictions between profiles

| Subject | internal-v2 | open-v2 |
|---|---|---|
| Pathology report date (`pdate_anon`) | provisional; mapping `ambiguous` | supported; mapping `direct` |
| Linked-study flag meaning | unverified | `reconciled` |
| Breast-imaging episode support | unresolved | supported |
| Procedure identity | patient + procdate + type + bside unique | no unique identity |
| Bilateral side | B and finding-side null project to L and R | side-level: do not decompose bilateral |
| Null side in joins | finding null = bilateral | `combined-anon-side-projection` matches null to null; imaging join does not |
| Report sequence | (not bound) | context says chronological; join hazard says undocumented |
| Supplied severity rollup | code 5 masked by a plain minimum | minimum stated, no code-5 caveat |

### Semantic module (ships with the public repository)

- Move to internal-v2 (no inbound links from semantic or open-v2):
  `pattern.patient-risk-factors-as-of-exam`, `demographics.height`,
  `demographics.weight`, `demographics.live_birth_count` (unless a public
  table carries them).
- Split `pattern.longitudinal-breast-cancer-timeline`: portable core in
  semantic, registry and self-reported-history steps in an internal-v2
  pattern. Generalize the registry caveat in
  `guardrail.timestamps-answer-different-questions`.
- Reword about 25 documents: the 12 `risk.*` features, `imaging.recommendation`,
  `report.sequence`, `report.text`, `imaging.addendum_flag`,
  `imaging.finding_number`, `pathology.diagnosis_code_slot`, `mri.size`,
  10 MRI features ("case-only legend match"), `ultrasound.modifiers`,
  `mri.delayed_kinetics_secondary`, `mri.other_finding`, `exam.left/right_finding_total`,
  `exam.location`, `demographics.race/ethnicity`, the `mammography.*_present`
  legend caveat, and the semantic temporal definitions (clinical time, not
  "the anonymized date").
- Remove profile names from `embed.finding-procedure-recording`,
  `clinical.screening-diagnostic-pathway`, `clinical.patient-pathology-observation`,
  the four `hitilab.*` sources, and the wide-table caveat of
  `guardrail.colocation-not-coavailability`. Drop the ROI mention from
  `clinical.side-image`.
- Reconcile `aggregation.pathology-severity-to-{side,exam}`: `provided` status
  and minimum versus the new caveat recommending a different reduction.
- "the lab" wording in aggregations and patterns becomes "one example".
- `maintainer_confirmed` evidence on about 35 semantic features is honest but
  not public; consider a `public_documentation` evidence kind (model edit).
- Image metadata: about 30 `internal-v2.image.*` features carry portable DICOM
  meaning and could move to semantic as `image.*`, with the DICOM sources and a
  generalized guardrail that missing image metadata is not missing imaging.
  V1c observations stay as internal-v2 mapping notes.

### Port to open-v2 now (reframed, public wording)

- Demographics: self-reported race and ethnicity; recorded missing states
  (Unknown, Not Recorded, Decline to Answer); repeated patient attributes
  need an as-of time; one patient identifier across contributing hospitals;
  support docs for age at exam and birth date.
- Representation: wide row is an association, prefer split tables; finding
  identity (accession, finding number) with cross-side reuse as a data-quality
  error; `-9` trigger and BI-RADS 1 equivalence; exam attributes invariant
  per accession; identity fields on `exam_level_anon` and `patients_anon`
  objects; an (acc, numfind) key; linked accession as a paired same-episode
  exam with a dangling-reference hazard; downgrade episode support.
- Descriptors: the four characteristic flags are rule-derived (mapping
  `derived` on `imaging_findings_anon`, caveat on the aggregates);
  characteristic code sources; finding side B and null are bilateral;
  0/1 flag interpretations.
- Assessment: support docs for `aggregation.assessment-to-side` and
  `-to-exam` (no supplied rollup); X is "No Assessment", not a BI-RADS
  category, and is not recoded.
- Pathology: code 5 is non-breast cancer in V2 unlike the V1 public scheme;
  severity is row-level from the descriptor slots; code-5 masking caveat on
  supplied rollups; biopsy-technique groups as code meaning; null biopsy side
  stays exam- or patient-level evidence; optional guardrail support docs.
- Time: study date is exam occurrence, procedure date is procedure
  occurrence, report date is provisional; exam time is not image acquisition
  time; date shift gives no meaning to undocumented date-like columns.
- Image metadata: open-v2 support docs for `image`, `clinical.exam-image`,
  `clinical.side-image` and the guardrail with `representation_status:
  not_cataloged`.

### Verify against the released tables

Comma-delimited parsing (about 15 descriptor lists, plus `mdelayed` and
`modifers`, which open-v2 calls atomic); case and whitespace normalization;
codes absent from the legend; numeric exceptions and zero fill;
`mdelayed.1` duplicating `mdelayed`; `numfind` `-9` retained and `0` present;
accession 999 and imported exams; severity code 6 and null severity with
descriptors; `proc_flag`/`biopsy_flag` spellings; demographic missing-state
strings; Ashkenazi encoding; risk exceptional values; image-table derived
fields, DBT frame-count attribute, and identifier and date-shift namespace.

### Keep internal-only

Height, weight, live births and their zero-fill; `ethnic`; Open Data
membership; legend-continuity; assessment-X cohort backstory; specimen,
staging, biomarker, margin, nodal, concordance, biopsy site and disposition;
internal-v2 same-table joins; image locators, extraction and derivation flags,
acquisition group, V1c version boundary; all ROI.

## Open questions

Publication policy (maintainer):

- Should public docs describe assessment X beyond "No Assessment", the
  assessment reduction precedences, the biopsy-technique grouping, the
  report-sequence addendum reading, and the risk percentage-point scale and
  variant meanings?
- Will the EMBEDv2 documentation state the meaning claims listed under
  citation gaps (self-report, legal sex, release-version first inclusion,
  identifier across hospitals, `-9`, side-null bilateral, derived flags,
  severity codes and rollups, linked accessions, date meanings, shift)?

Release facts (maintainer):

- Does `side_level_anon` contain B rows, and what do null-side rows mean?
- Which value does `patients_anon` hold when demographics vary?
- How is `combined_anon` built relative to the split tables?
- For patients top-coded at 89, is the birth date adjusted?
- Does `cohort_num` have a public meaning?
- Is code 5 included in the supplied severity minimum, and is the side rollup
  grouped by finding side or biopsy side?
- Is `path_severity` per row or a finding-linked maximum?
- Does the procedure identity tuple hold in the release?
- Will `pathology_findings` gain `biopsite`, `diag_out`, or specimen columns?
- Will any public table carry height, weight or live births?
- Image tables: derived fields shipped, DBT frame-count attribute, S2D versus
  cview, shared identifier and date-shift namespace, coverage rule, and
  whether US and MRI attributes get their own features.

## Change log

- 2026-12-14: created with agreed decisions and the eight review areas.
- 2026-12-14: consolidated the eight area reviews into findings and questions.
- 2026-12-14: recorded decisions 7–10 and the work order; completed step 1.
