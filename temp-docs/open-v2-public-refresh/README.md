# open-v2 public refresh (working document)

Status: area map agreed; eight read-only area reviews dispatched. No catalog
edits yet. This document governs only this work; it never overrides the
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

## Open questions

- How should claims that need the forthcoming public documentation be cited
  until it exists (for example a placeholder public source)?
- Which semantic patterns that depend on internal-only data move to
  internal-v2, and which are generalized?

## Change log

- 2026-12-14: created with agreed decisions and the eight review areas.
