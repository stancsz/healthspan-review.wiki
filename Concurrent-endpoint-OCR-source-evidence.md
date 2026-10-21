# Concurrent endpoint OCR and source evidence

**Date:** 2026-10-21 UTC  
**Status:** Local synthetic endpoint acceptance; live production behavior remains unverified.

## What was exercised

`tests/agent-endpoint-ocr-concurrency.test.cjs` invokes the actual local
measurement endpoint handler concurrently for five uploads: a hybrid PDF, a
scanned PDF, a raster image, a two-frame TIFF, and a text file. The test uses
real local PDF.js, Sharp, Tesseract preparation, and source reconciliation for
the uploaded sources. It replaces Sandbox writes, OpenCode commands, and model
responses with request-scoped mocks.

The assertions compare the full candidate set, including exact field, value,
unit, uploaded filename, source location, evidence text, and date. They check
the exact unreadable/incomplete warning set, compare workspace upload bytes to
the submitted bytes, ensure each command prompt refers only to its own file,
and make all five primary command stubs wait at a barrier before returning.
The hybrid PDF's missing validated HbA1c is explicitly retained as an
incomplete-coverage warning rather than treated as a clean review.

The focused test passed five fresh sequential Node processes and three
concurrently started processes. The full Node test suite passed 378/378;
documentation and project verification were rerun for the roadmap update.

## Limits

The concurrent command barrier is reached after each request finishes local
OCR preparation. It demonstrates simultaneous endpoint handling and request
scoping, not overlapping PDF.js/Sharp/Tesseract engine stages. The separate
`tests/agent-ocr-concurrency.test.cjs` covers async preparation overlap.

Raster and TIFF fixtures contain some equal-valued rows. HbA1c 5.1% versus 6%
is the distinct cross-source sentinel; all rows are additionally checked
against their exact evidence and filename. This does not claim distinct
sentinels for every measurement row.

The test does not run a real OpenCode process, call OpenRouter, create a real
Vercel Sandbox, test the published API under load, or prove universal file
format support, PDF download, or clinical accuracy. Vercel Hobby Sandbox
capacity is exhausted until 2026-11-01 00:00 UTC; no production agent request
was sent for this acceptance. OCA-2-R remains In Progress,
BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked. There is no clinical
or production-readiness claim.
