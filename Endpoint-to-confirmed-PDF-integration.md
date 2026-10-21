# Endpoint-to-confirmed-PDF integration

**Date:** 2026-10-21 UTC  
**Status:** Local synthetic integration evidence; published agent-to-PDF journey remains unverified.

## Connected journey

The test `tests/agent-endpoint-ocr-concurrency.test.cjs` now starts five
simultaneous synthetic uploads through the actual local measurement endpoint
handler. It covers a hybrid PDF, scanned PDF, raster image, multi-frame TIFF,
and text file using real local PDF.js, Sharp, Tesseract preparation, and source
reconciliation. Sandbox storage, OpenCode execution, and model output are
request-scoped mocks.

After exact endpoint candidate, warning, upload-byte, source-evidence, and
command-overlap checks, the test takes two glucose candidates from the actual
hybrid-PDF and scanned-PDF handler responses. It passes them through the same
confirmed-state merge module used by the workbench, explicitly selects one,
retains the competing result as an unselected alternative, builds a packet,
and invokes the real PDF report renderer. PDF bytes must contain the selected
file/page citation and evidence, disclose the alternative's own citation and
evidence, and state that the alternative was not entered into measurements or
calculations. The PDF framing is also checked.

This closes the earlier gap where endpoint extraction and candidate-to-PDF
provenance were tested in separate tests. It passed in a focused run. The
existing published workbench PDF download and visual inspection remains
separate evidence for the renderer's presentation and browser download path.

## Limits and remaining gates

The new connection is local and synthetic. The two candidates are present in
one two-file handler response: the model stub contributes the scanned-PDF
candidate and the endpoint's real local OCR recovery contributes the hybrid-
PDF candidate. The test invokes the confirmation-state merge function
directly; it does not automate browser controls or save the PDF from the
browser. Sandbox/OpenCode/model behavior is mocked, so no live
MiniMax/OpenRouter or Vercel Sandbox request was made. Five fresh test
processes and three simultaneously started test processes passed (8/8
connected runs); the full Node suite passes 378/378. Vercel Hobby Sandbox
capacity remains exhausted until 2026-11-01 00:00 UTC.

After capacity becomes available, the required published acceptance is a
same-release file upload through the browser, explicit review and confirmation,
completed PDF download and visual inspection, plus the paced arbitrary-format
pressure matrix with exact deployment-log reconciliation. OCA-2-R remains In
Progress; BIOAGE-DOMAIN-1 remains open; E-005 remains blocked. No production or
clinical-readiness claim follows from this local test.
