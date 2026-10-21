# Dated image OCR geometry recovery

**Status:** local bounded recovery feature; OCA-2-R remains In Progress.

## What changed

The raster-image preparation path now preserves Tesseract hOCR word boxes. A geometry helper only proposes numeric values when it finds one unambiguous `MEASUREMENT` / dated `CURRENT` / dated `PRIOR` header, the measurement label lies left of the result columns, and exactly one supported numeric value plus its exact unit lies within the current-column bounds. Role/date pairs must be close and vertically aligned. Current/prior header regions cannot overlap. The label, value, and unit must align vertically within one OCR row. Text/range-only cells, binary fields, duplicates, unsupported or OCR-damaged units, and ambiguous geometry are excluded.

Recovered candidates still pass the normal parser's field, evidence, unit, bounds, date, and timepoint checks. The workbench retains the image verification warning and requires explicit user confirmation. Where a dated current/prior hOCR header is recognized, flat text-only recovery is disabled for that image; rows without precise cell geometry remain unresolved.

## Synthetic replay evidence

Six synthetic 3000 × 2500 JPEGs (45 MP total) were run through the local Tesseract/hOCR preparation and integrated parser after the header-spacing and row-alignment guards were added. The path accepted 16 current-dated values from five result images, with zero geometry mismatches. Multiple expected numeric rows were not recovered; a sixth image held history/status text but no dated measurement table and remained unaccounted. The local replay does not exercise MiniMax, the published endpoint, or PDF rendering.

A follow-up compared five Tesseract preprocessing variants for the current HbA1c row. Sharpening caused the current `5.1%` to be read as `51%`; the same resized source without sharpening read `5.1%`. The raster primary OCR pass now preserves source-resized pixels, while optional verification crops remain sharpened. A fresh replay of all six fixtures through real Tesseract and the integrated geometry/parser path accepted 20 exact current-dated candidates across five measurement images, with zero geometry mismatches. It still abstains on BMI and FFMI because their `kg/m²` units were read as `kg/m?`, eGFR because its squared unit was damaged, and WBC because its exponent unit was read incorrectly. The sixth image has status/history entries but no numeric measurement rows. The synthetic replay confirms this targeted decimal-preservation repair only; it does not show broad OCR reliability.

The earlier published browser run is a separate checkpoint: deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`, request `csvd5-1792586320875-f9674ed972ba`, HTTP 200 in 267.9 seconds, 19 candidates checked against six synthetic originals and confirmed into a 19/35-field packet. All six uploaded images still carried unreadable status. The PDF link was generated, but the browser automation cannot save blob downloads, so this run's PDF was not rendered or visually inspected. The published build does not contain this local geometry change.

## Verification and limits

Ten geometry-specific tests, the integrated agent parser test, the no-sharpen preprocessing regression, and a fixture-backed real-Tesseract assertion of current HbA1c `5.1%` pass. The full Node suite passes 351/351; `python scripts/verify_docs.py`, `uv run python scripts/verify_project.py --json`, and `git diff --check` pass. A read-only code review recommended the feature only as conservative candidate recovery and identified distant role/date pairs, overlapping columns, and vertical row displacement as risks. These cases now have regression tests and are rejected. The latest six-image replay accepted 20 current values; BMI, FFMI, eGFR, and WBC remain unresolved.

These tests do not prove general image accuracy, deployment reliability, clinical validity, or clinical readiness. Prior-date candidate recovery is not yet implemented. Numeric category-age estimates and age/sex-matched reference ranges remain withheld until their evidence/model gates pass; E-005 remains blocked.

## Next checks

- Add fixture-backed actual OCR acceptance for representative TIFF frames and scanned PDF pages. Current TIFF/PDF evidence is synthetic parser/hOCR coverage only.
- Improve OCR recall only when exact label/value/unit/date geometry remains available.
- After the deployment gate permits release, publish once, repeat the same UI replay, and save/render/inspect its matching PDF.
- Keep OCA-2-R In Progress and update the GitHub Project #4 board with this evidence and remaining release gates.

## Per-page and per-frame extension (2026-10-21 UTC)

The local source index now retains hOCR geometry separately for every scanned PDF page and TIFF frame. Candidates cite the exact original page or frame and carry server-generated attestation of their value, unit, date, timepoint role, location, and evidence. The normal parser rejects any changed or mismatched attestation, including a wrong page/frame citation. Flat OCR fallback is scoped to that page or frame, so a clear repeated field on a later page/frame remains recoverable without borrowing the earlier page's geometry.

Ambiguous rows in a potentially dated measurements/analytes table now suppress flat-text pairing for the affected page/frame even when OCR misses the CURRENT or PRIOR role token. A regression covers both missed-role cases and confirms a clear value on another page remains eligible. The full Node suite passes 356/356; an independent read-only code review found no must-fix. This is unit/parser coverage over synthetic hOCR, not real OCR-quality evidence for TIFFs or scanned PDFs. The local browser agent request failed through the local sandbox path; its cause is unverified. A separate current-production browser run accepted three values visually checked against the synthetic image, missed the HbA1c, albumin, and eGFR rows, and left the file marked unreadable. A six-page browser printout was legible without clipping and clearly withheld unsupported system ages, but it omitted the source collection date and had no age/sex reference ranges. This was a partial UI/PDF check with only 3/35 fields and no exact-ID production log reconciliation; it is not an acceptance pass. Artifact: `.tmp/oca2-production-single-image-checkpoint.pdf`. The published build does not include this local change. OCA-2-R remains In Progress; unsupported category ages, age/sex ranges, and E-005 remain blocked. No clinical or production readiness is implied.
