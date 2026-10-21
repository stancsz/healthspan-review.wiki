# Hybrid scan coverage and published sandbox availability

**Date:** 2026-10-21 UTC  
**Work item:** OCA-2-R — Production reliability acceptance (In Progress)

## Adjacent reference-interval boundary acceptance

An adversarial hybrid-PDF fixture placed a clear current glucose result near
the edge of its inferred column next to a reference interval containing two
numeric endpoints. Real Tesseract hOCR showed that the geometry parser used only
the first word (`REFERENCE`) as the column anchor even when the heading read
`REFERENCE RANGE`. That made the current band too narrow and incorrectly dropped
the observed value along with the reference endpoints. The parser now anchors
multiword reference headings using their full word span. The real PDF.js-to-
Tesseract-to-candidate integration accepts current `98 mg/dL` on 2026-10-01,
excludes reference endpoints 70 and 100 and prior value 92, and retains original
PDF page 1 provenance. A deterministic 100-layout geometry stress check varies
header spacing and OCR box jitter while requiring exact current value/date
recovery and exclusion of the adjacent reference interval. Full Node suite
passes 366/366. The generated PDF and
image contain synthetic data; this is local evidence and the code is undeployed.
It does not establish accuracy on real records or production reliability.

The deployment blocker is unchanged: Vercel's Hobby Sandbox quota is exhausted
until 2026-11-01 00:00 UTC. Continue local adversarial scan coverage; after
capacity returns, deploy the verified revision and rerun same-release browser-
to-PDF and source-grounded pressure acceptance. Keep OCA-2-R In Progress, ages
and matched ranges withheld, and E-005 blocked.

## Adversarial reference-column correction

Two synthetic hOCR cases exposed and then closed a false-positive path: a one-sided reference threshold could be mistaken for a current measurement if it sat inside the inferred current band without an explicit row label. The parser now ignores numeric tokens preceded by reference/normal/target/range/limit/comparator context, narrows the inferred current band when the header identifies a reference column, and normalizes punctuation that OCR attaches to role/date tokens. Parser fixtures and real-Tesseract synthetic raster-to-parser coverage pass. A hybrid PDF.js-to-Tesseract integration fixture also recovers current glucose `98 mg/dL`, excludes the `70 mg/dL` reference threshold, and preserves original PDF page 1 citation. The full Node suite passes 364/364. This is synthetic evidence, not real-record or production acceptance. The fix is local and undeployed; it does not change the current Vercel Sandbox quota gate.

## Confirmed Vercel Sandbox quota gate

Authenticated Vercel CLI inspection confirms the project is on Hobby and has exceeded its Vercel Sandbox monthly usage limit. The CLI reports that the limit resets at **2026-11-01 00:00 UTC** and that Pro is required to continue Sandbox use before then. The Vercel connector could list the project but did not have permission to inspect it or list its sandboxes under the team scope; the local authenticated CLI successfully inspected the project and read the sandbox API error. No paid plan or billing change was made.

The local API now maps a Sandbox startup HTTP 402 to sanitized HTTP 503 `agent_capacity_unavailable`, without retrying or returning provider details. Focused error-handling tests pass 2/2; the full Node suite passes 359/359, and docs/project verifiers pass. This fix is not deployed and does not bypass the exhausted quota. Cloudflare Sandbox uses Workers Containers, which its current pricing documentation marks as available on the Workers Paid plan, so it is not a free replacement. Do not send more production Sandbox requests until capacity resets or a paid plan is explicitly authorized.

## Published endpoint pressure run

The current production alias resolves to READY deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`. A four-window matrix submitted 20 synthetic requests across text/structured data (A), Office files (B), images (C), scanned PDFs (D), and miscellaneous formats (E).

- Exact-source strict acceptance: **6/20**; safe-handling acceptance: **6/20**.
- Cohorts A/B: **3/4** each; C/D/E: **0/4** each.
- HTTP status: 15 requests returned 200; five returned 502.
- Candidate uncertainty: eight requests, 29 candidates.
- Every client ID resolved to the intended deployment, but only 13/20 requests had exactly one complete matching application POST/completion; 14 completion events were present.
- No OpenRouter key pattern was present in the inspected logs.

The five fast 502s failed during sandbox startup with Vercel Sandbox HTTP 402. They failed before file preparation or model execution. Another scanned-PDF request had an OpenCode exit 137, then completed through the bounded continuation in 149.8 seconds. These results show that the published endpoint is not reliable under this run. Subsequent authenticated CLI inspection confirmed the Hobby Sandbox monthly usage limit is exceeded until the reset above. A read-only sandbox metrics query returned `payment_required` because this team lacks Observability Plus. No account plan or billing setting was changed.

Receipt and exact-ID reconciliation: `.tmp/oca2-production-stress-dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z-2026-10-21-2026-10-21T13-43-41-471Z-41108/receipt.json`.

## Local hybrid PDF and TIFF correction

PDF preparation previously rendered only pages with an entirely empty text layer. It now also renders pages whose text layer identifies a measurement/analyte table but lacks a selectable numeric value with a supported unit. Those raster companions remain attached to the original PDF page; ordinary text-only pages with selectable values are not sent through this extra OCR path.

New synthetic fixtures exercise actual bytes through preparation and OCR:

- The hybrid PDF has a selectable header/table heading and a rasterized dated measurements table. The integration test verifies PDF.js rendering, real Tesseract hOCR, current-column geometry, the exact current date, the fasting-glucose value, and its original PDF page citation.
- The two-frame TIFF verifies real Sharp frame rendering, Tesseract hOCR, retained frame-local geometry, and separate frame citations.

Full Node suite: **358/358**. Documentation verification and canonical project verification pass; `git diff --check` passes. These are deterministic synthetic fixtures and do not prove broad scan accuracy or production reliability. The local changes are not deployed.

## Remaining acceptance

1. Restore Sandbox capacity after the Hobby monthly limit resets, or obtain explicit authorization for a paid runtime; no automatic retry or plan change is appropriate for a payment-required response.
2. Add adversarial scan fixtures for irregular/misaligned result columns and mixed text/image pages. Keep uncertain values and dates withheld.
3. Publish the tested local revision when deployment is permitted, then verify the same-release browser upload, explicit candidate confirmation, downloaded PDF bytes, and rendered PDF pages.
4. Rerun the source-grounded matrix on that same READY deployment and require strict outcomes, complete file accounting, and one-to-one application log reconciliation.
5. Keep unsupported category ages and age/sex reference ranges withheld; BIOAGE-DOMAIN-1 and E-005 remain open.

No clinical or production-readiness claim is established by this synthetic engineering evidence.
