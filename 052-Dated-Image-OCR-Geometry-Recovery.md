# Dated image OCR geometry recovery

**Status:** local bounded recovery feature; OCA-2-R remains In Progress.

## What changed

The raster-image preparation path now preserves Tesseract hOCR word boxes. A geometry helper only proposes numeric values when it finds one unambiguous `MEASUREMENT` / dated `CURRENT` / dated `PRIOR` header, the measurement label lies left of the result columns, and exactly one supported numeric value plus its exact unit lies within the current-column bounds. Role/date pairs must be close and vertically aligned. Current/prior header regions cannot overlap. The label, value, and unit must align vertically within one OCR row. Text/range-only cells, binary fields, duplicates, unsupported or OCR-damaged units, and ambiguous geometry are excluded.

Recovered candidates still pass the normal parser's field, evidence, unit, bounds, date, and timepoint checks. The workbench retains the image verification warning and requires explicit user confirmation. Where a dated current/prior hOCR header is recognized, flat text-only recovery is disabled for that image; rows without precise cell geometry remain unresolved.

## Synthetic replay evidence

Six synthetic 3000 × 2500 JPEGs (45 MP total) were run through the local Tesseract/hOCR preparation and integrated parser after the header-spacing and row-alignment guards were added. The path accepted 16 current-dated values from five result images, with zero geometry mismatches. Multiple expected numeric rows were not recovered; a sixth image held history/status text but no dated measurement table and remained unaccounted. The local replay does not exercise MiniMax, the published endpoint, or PDF rendering.

The earlier published browser run is a separate checkpoint: deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`, request `csvd5-1792586320875-f9674ed972ba`, HTTP 200 in 267.9 seconds, 19 candidates checked against six synthetic originals and confirmed into a 19/35-field packet. All six uploaded images still carried unreadable status. The PDF link was generated, but the browser automation cannot save blob downloads, so this run's PDF was not rendered or visually inspected. The published build does not contain this local geometry change.

## Verification and limits

Nine geometry-specific tests and the integrated agent parser test pass. The full Node suite passes 348/348; `python scripts/verify_docs.py`, `uv run python scripts/verify_project.py --json`, and `git diff --check` pass. A read-only code review recommended the feature only as conservative candidate recovery and identified distant role/date pairs, overlapping columns, and vertical row displacement as risks. These cases now have regression tests and are rejected. The exact synthetic Tesseract replay after these guards still accepted 16 current values.

These tests do not prove general image accuracy, deployment reliability, clinical validity, or clinical readiness. Prior-date candidate recovery is not yet implemented. Numeric category-age estimates and age/sex-matched reference ranges remain withheld until their evidence/model gates pass; E-005 remains blocked.

## Next checks

- Re-run the six fixture images after the additional geometry guards; inspect every candidate against the original pixels.
- Improve OCR recall only when exact label/value/unit/date geometry remains available.
- Add separate geometry acceptance for TIFF frames and scanned PDF pages before broadening the feature.
- After the deployment gate permits release, publish once, repeat the same UI replay, and save/render/inspect its matching PDF.
- Keep OCA-2-R In Progress and update the GitHub Project #4 board with this evidence and remaining release gates.
