# Current production OCR recovery and paced acceptance

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_6KztimFQZWe4Ci1djep5Yzt53dP7`  
**Alias:** https://healthspan-review-gules.vercel.app  
**Status:** release deployed; arbitrary image/PDF reliability remains below acceptance; OCA-2-R stays In Progress

The server now recovers clearly labeled measurements from independent image,
TIFF, and PDF-page OCR even when the model omitted that field. OCR-recovered
values stay unchecked and carry a verification warning. Ambiguous digits and
values outside configured measurement bounds remain withheld for manual
transcription. A pattern scan of deployable working files found no OpenRouter
key pattern.

The live `/agent` page returned HTTP 200 and included the Install app header
control. The manifest, service worker, and both declared PWA icons also
returned HTTP 200. Local validation passed 269/269 Node tests, and Vercel
marked the production deployment READY.

## Current-release browser-to-PDF smoke

On this same release, the browser flow uploaded synthetic `source-01.tsv` and
returned one fasting-glucose candidate (`92 mg/dL`) with line-2 provenance.
It stayed unchecked until confirmation. Exact request
`q7nkn-1792562908917-abc10085a343` matches a same-deployment HTTP 200 POST
with one candidate, zero unreadable/unaccounted files, and one successful
initial OpenCode attempt.

The confirmed value produced a seven-page, 47,056-byte US Letter PDF. All
pages were rendered and checked; source evidence, 1/35 completeness, missing
inputs, withheld category ages, and algorithm/input gaps are present. No
clipping or overlap appeared. Poppler substituted unembedded display fonts,
but the rendering remained legible. The PDF and page images are in
`.tmp/oca2-production-report-dpl_6Kzt-2026-10-21/`.

## Production matrix

One runner submitted 20 independently sourced synthetic requests in four
non-overlapping five-request windows, with at least 75 seconds between window
starts and no client retries. The five requests within each window were
concurrent.
Exact request IDs match exactly once to POST logs on deployment
`dpl_6KztimFQZWe4Ci1djep5Yzt53dP7` at `/api/opencode-agent`.

- Strict source/value/unit acceptance: **12/20**. Text/document cohorts A, B,
  and E passed **12/12**.
- Image cohort C: **0/4**. Each request returned five exact measurements and
  accounted for all files; albumin from `source-03.webp` remained unresolved
  and withheld because the decimal transcription exceeded configured bounds.
- PDF cohort D: **0/4**. Three requests returned fasting glucose, grip
  strength, and resting heart rate with a manual-review warning. HbA1c and
  creatinine were omitted; albumin remained unresolved. One request timed out
  after 267.6 seconds with HTTP 502 and no file accounting.
- All 20 requests have matching same-deployment production POST logs: 19
  returned HTTP 200 and one returned HTTP 502. Complete file accounting was
  present on 19/20. Latency: 21.1–267.6 seconds, median 54.1 seconds.
- No provider-key pattern appeared in response bodies.

The timed-out request used 15 OpenCode tools during the initial 120-second
attempt, then exhausted a 137-second continuation without producing a result.
This remains an unresolved processing-budget failure.

Receipts, logs, and exact-ID reconciliation are in
`.tmp/oca2-production-paced-matrix-dpl_6Kzt-2026-10-21/`. A separate partial
run on the preceding deployment was excluded after a duplicate local runner
created overlapping 403 responses.

OCA-2-R remains In Progress. Next: investigate the PDF timeout and OCR page
coverage, then repeat the paced source-truth matrix and the browser
confirmation-to-PDF flow. Numeric category ages and age/sex-matched reference
ranges remain withheld pending approved models, reference populations,
uncertainty, and validation. BIOAGE-DOMAIN-1 remains open; E-005 remains
blocked. These engineering checks do not establish clinical readiness.
