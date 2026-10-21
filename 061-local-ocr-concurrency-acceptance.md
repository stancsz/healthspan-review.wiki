# Local OCR concurrency acceptance

**Date:** 2026-10-21 UTC  
**Status:** Local synthetic acceptance only; published runtime remains blocked.

## What was exercised

The test `tests/agent-ocr-concurrency.test.cjs` starts five async preparation
pipelines together: a hybrid PDF, scanned PDF, raster image, two-frame TIFF,
and an injected image OCR worker-start failure. It uses the real local PDF.js,
Sharp, and Tesseract preparation helpers. The sandbox write collector is a
stub, and the OpenCode/Sandbox endpoint is not called.

Assertions check the hybrid PDF's glucose `94 mg/dL` at original PDF page 1,
the scanned PDF's glucose `98 mg/dL` at original PDF page 1, raster HbA1c
`5.1%` with a visible-region locator, and TIFF HbA1c `6%` with separate frame
1 and frame 2 locators. The raster and TIFF deliberately use different source
values and filenames to detect cross-wiring. Successful jobs have no
unaccounted or unreadable files. The injected failure is reported as one
unreadable file and `refreshUnaccountedFiles` confirms it is accounted.

An independent read-only review identified vacuous failure accounting and
same-value raster/TIFF fixtures; those checks and fixtures were corrected. The
final test passed five times in fresh sequential processes and three more times
when three test processes ran together (up to fifteen preparation
jobs). The full Node suite passes 377/377.

## Limits and next steps

The start barrier proves all five jobs were ready to begin together; the active
counter records overlap among async job pipelines. This does not prove all
PDF.js, Sharp, and Tesseract engine stages were simultaneously active, or that
the injected startup failure coincided with each healthy OCR stage. The failure
is a thrown worker-factory exception, not a native Tesseract runtime failure.
The test does not validate OpenCode, Vercel Sandbox, MiniMax output, endpoint
capacity, file chooser behavior, PDF download, or clinical accuracy.

Vercel Hobby Sandbox capacity is exhausted until 2026-11-01 00:00 UTC; no
production requests were sent for this test. OCA-2-R remains In Progress,
BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked. After capacity returns
and a verified release is published, run the same-release browser-to-PDF path
and source-grounded mixed-format pressure matrix with exact deployment-log
reconciliation. No production or clinical readiness claim follows from this
local synthetic test.
