# Local Measurement Review Pack with AI-assisted PDF entry

Status: active LOCAL-REVIEW-1 work; In Progress in GitHub Project #4.
Last reviewed: 2026-09-29.

## Current use

The clinician workspace is a research and wellness measurement review tool. It
keeps the original PDF in the browser and can read selectable text or render
scanned pages with bundled PDF.js. The user must review the external-processing
notice and confirm the PDF is de-identified before the browser sends bounded
page text and images to the same-origin MiniMax-M3 function on Vercel.

The model returns candidates in the existing 35-field schema. Each candidate
retains its source page, nearby evidence, printed value/unit/date, normalized
value, and validation state. The candidate is not a record value until the user
checks and confirms it. The accepted value and PDF provenance remain in the
browser review and local JSON packet; the app does not store the document or
extracted content.

## Privacy and limits

- Never submit direct identifiers or material you are not authorized to share.
  This app does not guarantee automatic de-identification.
- The selected page text and rendered images are sent through Vercel to
  MiniMax after consent. MiniMax's [API privacy policy](https://platform.minimax.io/protocol/privacy-policy)
  governs provider handling and retention.
- The MiniMax API key is a sensitive server-side Vercel environment variable.
  It is not sent to the browser.
- The endpoint enforces same-origin checks, 12 MB source limit, 8-page maximum,
  request size limits, canonical field validation, and a Vercel Firewall limit
  of 5 POST requests per minute per IP.
- This is not an authenticated or governed patient-data service. Clinical use
  remains forbidden; E-005, patient-data governance, and IR1 remain open.

## Deployment and verification

The new Vercel project is live at
[healthspan-review-gules.vercel.app](https://healthspan-review-gules.vercel.app/).
Current production deployment is `dpl_3w1E8orAprPUKZc2cV2MRoLGBqYZ` (Ready).
Live synthetic selectable-text and scanned-image PDFs each returned three
page-cited normalized candidates after consent. The live no-consent API path
returned HTTP 400. The existing 35/35 synthetic sample still loads, and `/`,
`/workbench`, and `/manual` return the workspace.

The requested `healthspan-review.vercel.app` alias is already in use; Vercel
rejected assignment, and its existing deployment remains intact. The live
workbench completed local inspection, consent, candidate review, page preview,
edit/confirm, and packet export for selectable input; scanned input returned
the same candidates and rendered page preview. Malformed, encrypted, and
oversized PDFs were rejected locally. A live multi-value PDF verified supported
glucose, creatinine, and albumin conversions, same-date conflict flags and
exclusive user choice, and packet provenance for printed and normalized
values. The live API also flags an ambiguous printed date and preserves its raw
form; deterministic tests cover equivalent duplicates, corrected-date
regrouping, atomic apply, and blank/invalid value handling. The latest live API
request returned equivalent converted glucose sources as duplicates and
flagged/preserved the ambiguous HbA1c date. The deployed workbench and review
helper return HTTP 200. The focused suite passes 49 tests and the canonical
verifier passes all 20 checks with E-005 blocked. The live browser completed
date correction with warning removal, edited-value conflict recomputation,
human confirmation, and packet-ready state. The app reported local download
completion, but browser integration did not expose JSON bytes for independent
readback.

See the [active contract](https://github.com/stancsz/healthspan-review/blob/main/goals/active/local-measurement-review-pack/GOAL.md),
[roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md),
and [Project #4](https://github.com/users/stancsz/projects/4/views/1) for current
acceptance state. Software and synthetic checks do not establish clinical
validity, intended-user value, patient-data governance, or production clinical
readiness.
