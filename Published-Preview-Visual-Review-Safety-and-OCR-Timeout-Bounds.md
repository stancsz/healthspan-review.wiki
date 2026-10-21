# Preview visual review safety and OCR timeout bounds

**Checkpoint:** 2026-10-21 UTC  
**Status:** hardening verified locally; visual acceptance failed; OCA-2-R remains In Progress  
**Preview:** READY deployment `dpl_C3cJYem7MriRbrJVWau3Ng15EAj5`

## Implementation

Raster and TIFF OCR candidates now identify their location as a visible region
with OCR corroboration and direct the reviewer to check the original image.
Each OCR-backed candidate carries an uncertainty note that OCR does not verify
pixels or decimal marks. Existing workbench review keeps extracted candidates
unchecked until the user confirms them, and the report preserves candidate
uncertainty as a review note.

Visual preparation now shares a 100-million-pixel budget across TIFF frame
rendering and OCR preparation. Sharp preprocessing is allowed to finish within
that input/pixel bound; the handler checks the remaining OCR deadline before
starting recognition. OCR recognition has a separate time bound and worker
cleanup. This avoids treating a Promise race as cancellation for an active
Sharp operation. A timed-out OCR stage returns an explicit failure state; the
request fails safely rather than reporting a partial successful review.

## Synthetic image replay

The six-image cohort was submitted once to READY Preview. The original sources
show JPG glucose 96 mg/dL, GIF HbA1c 5.6%, WebP albumin 4.6 g/dL, TIFF
creatinine 1.2 mg/dL, TIFF grip strength 35 kg, and PNG heart rate 66 bpm.
The response returned five candidates. GIF, both TIFFs, and PNG matched their
source; the JPG was marked unreadable after source-excerpt validation rejected
its candidate. The WebP source says `Albumin: 4.6 g/dL`, but OCR and the model
returned `46 g/dL`. That value was not corrected heuristically; its uncertainty
requires visual review and correction before confirmation.

The exact Vercel request `krwdh-1792557739653-f7a809f9e58c` reconciles to one
POST on the same Preview deployment. The completion event reports HTTP 200,
five candidates, one rejected candidate, one unreadable file, zero unaccounted
files, an evidence repair that accepted no replacement candidate, and 48.6
seconds elapsed. OCR preparation reports all six images ready; no provider-key
pattern was found in the saved response or logs.

This is a failed strict acceptance result (four of six expected exact tuples),
not an image-accuracy pass. BrowserOS could not reach the protected Preview UI
without a Vercel sign-in, so the manual correction and PDF review-note path was
not exercised against this build. The local workbench/PDF contract tests pass,
but do not replace that end-to-end check. Production was not promoted.

## Verification and remaining work

- Focused OpenCode API tests: 137/137 passed.
- Full Node suite: 263/263 passed.
- `git diff --check`: passed; only existing CRLF normalization warnings.
- Shared pixel budget and OCR recognition timeout cleanup have regression tests.
- Image-to-manual-correction-to-PDF remains an open browser acceptance item.
- Broad-format reliability, sustained availability, and model evidence-repair
  coverage remain open. Numeric domain ages and age/sex matched ranges remain
  unsupported and withheld under BIOAGE-DOMAIN-1. No clinical readiness claim
  follows from these engineering checks.

Evidence: `.tmp/oca2-current-arbitrary-format-stress-2026-10-21/preview-C.json`,
`preview-image-cohort-logs.jsonl`, and synthetic sources in `fixtures/C/`.
