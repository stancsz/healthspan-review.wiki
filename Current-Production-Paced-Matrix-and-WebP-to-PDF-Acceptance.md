# Current production paced mixed-format matrix and WebP-to-PDF acceptance

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_BeeT8EPijpc7zsZGGEvBJZ5Hm7jt`  
**Status:** browser-to-PDF sample passed; pressure acceptance failed; OCA-2-R remains In Progress

## Published WebP-to-PDF browser sample

The published `/agent` page showed the header Install app button. A synthetic
WebP containing albumin 4.6 g/dL produced one candidate with matching source
evidence. The candidate was unchecked until review and confirmation. The
workbench recorded albumin 4.6 g/dL as user-confirmed and retained the other
34 canonical fields as missing.

The direct **Download PDF report** link produced a seven-page US Letter PDF
(46,829 bytes; SHA-256
`43E94605166EFF86E8C46FC0C2DF51CBF927A4952E693A3075CD904E5563BC22`). All
seven pages were rendered and visually inspected. The report included the
confirmed value and source, full 35-field missingness, domain-specific age
statuses, withheld numeric ages, and unavailable age/sex-matched ranges. Exact
production request `7z95b-1792559242464-3f57e528ddcf` matches one POST log on
this deployment: HTTP 200, 14.8 seconds, one accepted candidate, zero rejects,
unreadable, or unaccounted files, and one successful initial OpenCode attempt.
No provider-key pattern appeared in the saved logs.

This verifies one synthetic WebP browser-to-PDF path only. It does not establish
general image accuracy or remove the OCR/decimal issue below.

## Isolated paced production matrix

One runner submitted four windows of five synthetic mixed-format cases to the
same production deployment. No runner overlap occurred; start gaps were
82,628, 75,003, and 75,011 ms. All 20 request IDs reconcile one-to-one to same-
deployment production POST logs. All requests returned HTTP 200 and accounted
for every uploaded file. There were no retries or provider-key patterns.

The strict source/value/unit oracle passed **15/20** requests:

| Cohort | Passes | Result |
| --- | ---: | --- |
| A — structured/text/XML | 4/4 | Six exact candidates per request |
| B — Office/text | 4/4 | Six exact candidates per request |
| C — JPG/GIF/WebP/TIFF/PNG | 0/4 | Both TIFF values were unreadable in every run; one run also produced duplicate/cross-file candidates and an unreadable PNG |
| D — six-page PDF | 3/4 | One request returned albumin 48 g/dL where the page says 4.8 g/dL, without marking the PDF unreadable |
| E — YAML/LOG/EML/RTF/text | 4/4 | Six exact candidates per request |

Latency was 14.7–82.6 seconds (median 28.0 seconds). Image cohort C repeatedly
omitted creatinine from `source-04.tif` and grip strength from `source-05.tiff`.
In the first run it also assigned HbA1c and albumin from the JPG to the JPG and
claimed creatinine from the PNG, while the expected labels belonged to separate
files. This is a source-attribution defect, not just a missing-candidate count.
The PDF cohort reproduced a decimal-loss error: one candidate reported albumin
48 g/dL for source value 4.8 g/dL and was not flagged unreadable. The separate
single-WebP browser sample passed, demonstrating run-to-run variability rather
than broad image reliability.

Evidence is under `.tmp/oca2-production-paced-matrix-dpl_BeeT8-2026-10-21/`:
`receipt.json`, `production-reconciliation.json`, `vercel-logs.jsonl`, and the
failure summary. The browser report and page renders are under
`.tmp/oca2-current-arbitrary-format-stress-2026-10-21/`.

## Scope and next gates

Production behavior is not ready to claim reliable arbitrary image/PDF
extraction. Keep the API's fail-closed unreadable status and manual confirmation;
do not promote the OCR Preview based on its local tests. Continue work on
per-file visual attribution, TIFF coverage, decimal fidelity, and the protected
Preview browser correction-to-PDF check. Numeric category ages remain
unsupported, and age/sex-matched ranges remain unavailable under
BIOAGE-DOMAIN-1. No clinical-readiness claim follows from these engineering
results.
