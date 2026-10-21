# OpenCode measurement review and PDF report

## Latest production scanned-PDF and PNG source-attribution acceptance (2026-10-20)

READY deployment `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` includes a source-location
guard for raster candidates: generic locations are explicitly marked as not
distinguishing the measurement line, while repeated locations for distinct
evidence lines carry a manual visual-check warning. Grounded candidates are
retained, and the server does not invent coordinates. Specific line/region
locators and original PDF page citations are preserved. An independent review
found the focused implementation and tests sound.

Five concurrent synthetic production requests each contained a true image-only
scanned PDF (zero extractable text), a PNG with conflicting readings for the
same three fields, and an opaque binary. The corrected offline reconciliation
matches all six expected field/value/unit/file/evidence candidates per
request; all PDF citations name original page 1, PNG values remain attached to
their own files, every opaque file is unreadable, all uploads are accounted
for, and no provider-key pattern appears. Sanitized Vercel logs match all five
request IDs, response statuses, and candidate/unreadable/unaccounted counters.
The original harness receipt says 0/5 because it compared local Windows paths
instead of the endpoint's canonical basenames for the PNG and opaque files;
that raw receipt is retained beside the corrected recheck. Independent review confirms all five tuples and logs; the visible collection date was conservatively left unattached to individual measurements. No requests were
retried. This one targeted window does not establish sustained reliability or
universal file support. Receipts: `.tmp/oca2-live-scanned-attribution-2026-10-20.json`,
`.tmp/oca2-live-scanned-attribution-vercel-logs.jsonl`, and
`.tmp/oca2-live-scanned-attribution-recheck-2026-10-20.json`.

## Current selectable-PDF and PNG attribution stress recheck (2026-10-20)

The current READY deployment (`dpl_8bZna3YVvwzwmx1xMwC1YJx3GC5Y`) handled five
simultaneous synthetic requests. Each request contained a selectable-text PDF,
a PNG with different measurement values, and an opaque binary. All five returned
HTTP 200 with five candidates, explicitly classified the opaque file as
unreadable, accounted for every upload, and returned no provider-key pattern.
Sanitized Vercel logs match all five request IDs, response statuses, and
candidate/unreadable/unaccounted counters. Independent review found 101–102
extracted text characters and zero rendered pages per PDF; this window did not
test scanned-PDF OCR.

The original strict check passed 2/5 because its PNG location oracle required
the measurement label to appear verbatim in the `location` field. Review of
the saved responses found that all five retained the expected canonical field,
value, unit, filename, and label/value evidence. Descriptions varied in
specificity: some identified explicit measurement lines, while one response
used the same generic “image visible region, body text” location for two rows.
This points to an over-literal test oracle rather than a wrong-file or
wrong-value result, while leaving image-location precision as a quality
concern. No production retry was run after the strict mismatch. This targeted
sample does not establish sustained reliability. Local receipts are
`.tmp/oca2-attribution-stress-2026-10-20.json`,
`.tmp/oca2-attribution-stress-vercel-logs.jsonl`, and
`.tmp/oca2-attribution-stress-recheck-2026-10-20.json`.

The measurement workbench can send user-selected, bounded files through the
separate OpenCode workspace after per-run consent. Only synthetic or
de-identified information may be submitted. The agent proposes candidates;
each value must be reviewed and confirmed before it enters the browser-local
35-field measurement record. Unsupported or ambiguous values remain out of the
record.

## What the PDF contains

The downloadable PDF is generated locally from the current review packet. It
includes a completeness summary, selected confirmed clinical entries, the full
canonical field table (including missing fields), source-citation information
when available, and review limitations. The profile's recorded/missing status
describes whether a value was supplied; it does not verify the source document.
The source file itself is not embedded in the PDF.

The domain page shows age/sex context as supplied, measurement coverage, and
age-report status for 17 supported domains: body composition; fluid and
cellular health; muscle; joints; bone; skin; blood; cardiovascular;
cardiorespiratory; immune and inflammatory; brain and cognitive; metabolic;
kidney; liver; sleep and recovery; lifestyle and function; and mental-health
history.

## Age estimates and reference ranges

Numeric domain-age estimates are withheld. This workflow has no approved
category-specific age models, uncertainty methods, and reference panels.
Chronological age and recorded sex are context only; they are not independently
verified or recalculated. Age/sex-specific reference ranges are labeled
unavailable where no approved applicable panel is available. The report does
not relabel a score, percentile, engineering threshold, or synthetic range as
an age estimate or age-matched reference.

The requested per-category numeric ages remain an open research/model task
(`BIOAGE-DOMAIN-1`). The repository has no runnable validated category-age
model or approved patient reference panel. Some published organ clocks require
specialized assays that the 35-field intake does not contain; for example,
the UK Biobank 11-organ protein clocks were trained on 2,916 Olink
measurements in 44,526 participants. A whole-body blood clock cannot be
renamed as a joint, kidney, liver, or other domain age. Unsupported outputs
will remain null until the model, matched reference cohort, uncertainty,
external validation, subgroup support, and approvals are in place.

The 2026 NHANES KDM paper is a candidate for whole-body, heart, liver, and
kidney models, but no panel is runnable from the current schema. The paper does
not publish its fitted coefficients or analysis code and does not provide
patient-level uncertainty or age/sex-specific reference intervals. A detailed
feature-by-feature compatibility decision is recorded in the
[domain-age compatibility matrix](https://github.com/stancsz/healthspan-review/blob/main/docs/DOMAIN_AGE_MODEL_COMPATIBILITY_2026-10-19.md).
In particular, a whole-body blood-based estimate cannot be labeled as blood,
heart, kidney, liver, or joint age without its own validated construct.

The current report generator produces six pages for a complete 35-field/17-
domain packet, including a candidate-algorithm input-gap page. Production now
serves `report-pdf-v2`; the built-in complete synthetic case was opened in the
browser and the PDF download action was exercised. The downloaded artifact was
reopened and verified as six letter-size pages (41,762 bytes); the cover and
age-model audit page render cleanly. A separate production batch run uploaded
synthetic glucose and grip-strength text files, extracted one source-grounded
candidate from each, and required individual confirmation. Both were retained
in the measurement ledger with filename and source-line evidence. The resulting
six-page PDF (42,932 bytes) was reopened and rendered; the 35-field table
included both values and the two domain pages clearly showed supplied age
context, coverage counts, withheld estimates, and unavailable age/sex-matched
ranges. Batch-merge UI acceptance is complete. A subsequent live endpoint
burst sent five synthetic research requests simultaneously; all returned
HTTP 200 from MiniMax M3 via OpenRouter in 14 seconds. This is one successful
five-way burst under the five-requests/minute firewall, not sustained-load
reliability.

A later two-window production pressure check covered DOCX, PDF, PNG, CSV, and
TXT synthetic fixtures: 9/10 requests returned HTTP 200. The 51-page PDF first
hit the earlier 90-second sandbox cap. A bounded text companion and 150/180-
second sandbox/function configuration were deployed; the first targeted retry
still returned a bounded 502 after 106.6 seconds. A follow-up directed OpenCode
to use the numbered text companion without reopening the original and passed
the same synthetic 51-page case in 100.9 seconds, returning six candidates
with source locations and evidence. The response contained no OpenRouter-key
pattern. Independent review later found the source file was still physically
available in the sandbox. Final commit `5d8fe7b` uses the Vercel SDK's
`sandbox.fs.unlink` after successful companion creation, retains source files
when extraction is blank or removal fails, and maps replacements by exact
workspace path. Deployment `dpl_84BNxkZmNr9VZT7cZpbbQRbSnuSq` passed the same
targeted 51-page synthetic PDF in 109.4 seconds, returning six candidates with
locations/evidence and no key pattern. The independent reviewer found no
concrete defect in that cleanup flow. A second production detail rerun returned
the same six fixture values and page citations (pages 1, 7, 13, 19, 49, and 50)
in 87.2 seconds, but marked one item unreadable while the previous response
marked none. The original two-window pressure result remains 9/10; these
targeted runs are not a reliability guarantee. OCA-2 is done for bounded
synthetic/de-identified file-to-report delivery. Numeric category
ages, age/sex-matched reference ranges, and clinical use remain blocked. See
OCA-2 and BIOAGE-DOMAIN-1 in the repository roadmap.

A fresh five-request production window against the final deployment tested
synthetic DOCX, the same 51-page PDF, screenshot, CSV, and TXT. All five
returned HTTP 200 in 33.3, 66.4, 14.0, 11.8, and 14.9 seconds, with source
locations/evidence, zero unreadable files, and no key-pattern exposure. The PDF
returned six candidates. This is additional bounded mixed-format evidence, not
sustained-load evidence. The long-PDF endpoint path passed; its browser
candidate-confirmation and report-download path has not yet been verified end
to end.

Additional production acceptance (2026-10-19): one mixed request containing
synthetic DOCX, small PDF, PNG, CSV, and TXT returned 17 evidence-bearing
candidates across all five files with zero unreadable files. A separate XLSX
request returned fasting glucose 98 mg/dL and HbA1c 5.6% with source sheet,
row, and cell citations. The candidates match the known synthetic workbook.
This confirms those tested inputs at the agent endpoint, while the full
confirmation/download flow for the long PDF remains unverified.
Production deployment
`dpl_8KaLS7mtzUMXQyEXRqvWxUpk5vBP` and runtime acceptance are tracked in the
repository roadmap.

This feature is for research and wellness measurement review only. It does not
diagnose, recommend treatment, or establish clinical readiness. E-005,
patient-data governance, and user-value research remain open. See
[[System-Specific Age Report]] for the evidence and output contract.

Research references: [UK Biobank organ-specific plasma proteomics clocks](https://pmc.ncbi.nlm.nih.gov/articles/PMC11195058/) and [BioAge methods for published whole-body aging algorithms](https://pmc.ncbi.nlm.nih.gov/articles/PMC8602613/).

Follow-up production acceptance (2026-10-19): deployment `dpl_G1AidvYzRZisKpJQWnvjMDPDfTZW` processed a synthetic DOCX and intentionally opaque binary in one request. Four DOCX candidates carried locations and evidence; the opaque file was explicitly marked unreadable; every file was accounted for and no provider-key pattern appeared. The API now marks any upload omitted from both candidates and unreadable entries for manual review, canonicalizes numbered workspace names consistently, and rejects names that collide after normalization.

The workbench retains a declined same-field candidate as a separate evidence-ledger row linked to the chosen reading. The PDF labels it “Alternative not selected” and states it was not entered into measurements or calculations. It is excluded from confirmed counts. Local PDF tests cover these semantics, and repeated confirmation does not duplicate history. The live `/workbench` header visibly includes **Install app**. `npm test` passes 124/124; the canonical verifier passes all 20 checks with E-005 blocked. This does not establish universal file support or sustained provider reliability. The 51-page PDF confirmation/download flow remains unverified end to end, and numeric category ages/reference ranges remain withheld.

Latest browser acceptance (2026-10-19): the user-confirmed 51-page synthetic PDF path completed. Six candidates returned; HbA1c 5.6% at original page 7 was selected and confirmed; the 6.0% reading at original page 49 remained as alternative evidence and was excluded from calculations. The downloaded report reopened as seven letter-size pages (42,958 bytes). Rendered cover and evidence pages showed one confirmed entry, the withheld numeric-age boundary, the source locations, and the explicit unselected-alternative status. This is one successful flow, not a sustained-load guarantee.

PDF extraction retry follow-up (2026-10-20): the current production build retries one rejected `pdftotext` sandbox command and reports privacy-safe, allowlisted failure categories/codes. Deployment `dpl_6riPcqsKQgU8JULKB12E68FSWzUg` passed 138 Node tests and the canonical verifier's 20 checks with E-005 blocked. An isolated 51-page synthetic PDF returned six page-cited candidates in 94.7 seconds. In a parallel five-request window, four requests returned 200 (PDF 66.4 seconds, clipped XLSX 26.8 seconds, DOCX plus opaque binary 66.1 seconds, DOCX 22.7 seconds); the mixed six-file request returned 502 at the 150-second sandbox deadline. Its PDF extraction was classified `command_unavailable` after the retry, even though the same PDF succeeded alone and concurrently elsewhere in this window. Successful requests accounted for every upload, and no provider-key pattern appeared. This remains a partial pressure result; the retry improves recovery/diagnostics but does not establish production reliability. The 150-second cap remains unchanged. The top-header **Install app** control is available on `/agent` and `/workbench`; numeric category ages and matched reference ranges remain unavailable.

Production pressure follow-up (2026-10-20): two five-request windows against the active deployment initially produced a DOCX schema failure and an XLSX timeout at the 150-second sandbox cap. Each format passed an isolated rerun. Sanitized Vercel logs showed invalid structured output and exit 143 respectively; no provider-key pattern appeared. A bounded XLSX-to-text repair now preserves sheet, row, and cell locations, marks formula cells, fails closed on missing worksheet parts, and carries truncation into an explicit partial-review status. Commit `0c0b0b8` is live as production deployment `dpl_EwASwAaZC5sxrJybN29wGd7DUV9J`. An isolated XLSX request passed in 13.4 seconds. Two four-request windows then passed 8/8: XLSX, DOCX, screenshot, and the 51-page PDF completed in 12.0–90.2 seconds; a six-file mixed batch returned 18 grounded candidates and marked the opaque file unreadable; a 1,800-row clipped XLSX returned no fabricated candidate and an explicit unreadable remainder; CSV and opaque-only requests were also correctly handled. Every upload was accounted for and no provider-key pattern appeared. This confirms these bounded synthetic cases, not sustained capacity, uptime, or universal format support. The live `/agent` header also shows **Install app**; the production manifest, icons, and service worker return HTTP 200.

PDF status refinement (2026-10-20): each domain card now says `Category age: not calculated`, gives its model-specific blocker, and shows observed/missing measurement coverage. The shared age-status panel says age/sex-matched ranges are unavailable and clarifies that mapped-field counts do not establish model-panel completeness. The methods page separates PhenoAge from blood age and explains that cohort MAE is not an individual's uncertainty. A synthetic 35-field report rendered as seven letter-size pages; visual review of the cover and first domain page found no clipping or overlap. `npm test` passes 129/129; the canonical verifier passes 20/20 with E-005 blocked; documentation verification passes. Commit `0093dd5` is deployed as READY production deployment `dpl_EEwRMviEPPGUG8rGryQVvuDtkxqJ`. Production `/docs/report-pdf.js` readback contains the new status/category/range wording and no OpenRouter-key pattern. `/workbench`, `/agent`, manifest, both correctly named PNG icons, service worker, and shared navigation script return HTTP 200; manifest and icon MIME types are correct. The change does not add or calculate a category-age algorithm. Browser-native install prompt remains browser-dependent; the top-header **Install app** control and browser-menu fallback were previously verified.

Timeout-diagnostics deployment (2026-10-20): production deployment `dpl_93UekSLzqnKz3wiGeX87af4eE4aj` now classifies structured Sandbox SDK stop codes, checks session-expiry metadata, and distinguishes non-timeout retry execution failures from invalid measurement JSON. The full Node suite passes 136/136 and the canonical verifier passes 20/20 with E-005 blocked. In a five-request synthetic client window, DOCX (145.5 s), a 51-page PDF (72.0 s), screenshot (16.5 s), CSV (15.3 s), and XLSX (10.3 s) all returned HTTP 200; all uploads were accounted for with source evidence and no provider-key pattern. Vercel recorded four HTTP 200 statuses and one `responseStatusCode: 0`, so platform-level completion of the slow DOCX request remains unconfirmed. This is a partial pass and does not establish reliable or sustained provider capacity. Fresh production browser renders show the top-header **Install app** button on both `/agent` and `/workbench`.

Transient provider recovery acceptance (2026-10-20): one bounded OpenRouter 529/5xx retry was deployed as `dpl_2HkbSzH4zAzSDj9DxxoUcynQfM5w`; its six-file synthetic request returned HTTP 502 after 148.5 seconds. The trace shows eight tool uses before a 529 at 115.4 seconds, then the new OpenCode process exited 137 at sandbox expiry. Deployment `dpl_BtqTpHp6eohHDXAXNhsJjsQrJDpE` changed the retry to continue the existing session. Two isolated reruns still returned 502 in 122.2 and 138.4 seconds. The captured diagnostic showed PDF and XLSX preparation completed in under 0.6 seconds; OpenCode used 10 tools, received a 529 after 101.1 seconds, and its bounded continuation exited 137. No candidate was returned; no key pattern was exposed. The continuation retry did not recover this mixed batch and is not evidence of production reliability. Local handling now maps command exit 137 to a clear `analysis_timeout`. The Node suite passes 143/143 and the canonical verifier passes 20/20 with E-005 still blocked. Production reliability and category-age/reference models remain open.

DOCX completeness follow-up (2026-10-20): bounded preprocessing now retains the original DOCX when text extraction omits footnotes, endnotes, comments, charts, embedded objects, media, or unsupported body wrappers. It marks the file for partial review and asks the agent to inspect retained originals. Text extraction preserves exact text runs, tabs, and line breaks; CSV/TSV citation lines are physical source lines. Source-cleanup failure keeps the original listed, and combined-bundle write failure falls back to individual companions. The independent reviewer confirmed the wrapper-retention and run-boundary fixes. Local checks pass 154 Node tests, all 20 canonical checks with E-005 blocked, and docs verification. Production deployment `dpl_E5bYFHBUEyNxCtUJ8ckPmz1d3sfq` returned HTTP 200 for a synthetic DOCX with a body HbA1c value and a separate footnote measurement: the body candidate kept its paragraph citation, the omitted footnote was flagged for partial review, and no provider-key pattern appeared. This accepts one preprocessing path; provider reliability remains open.

Post-deployment pressure check on `dpl_E5bYFHBUEyNxCtUJ8ckPmz1d3sfq`: a six-file synthetic DOCX/PDF/PNG/CSV/XLSX/opaque request returned HTTP 200 in 61.2 seconds with 16 candidates and no unaccounted uploads. The opaque binary and non-health CSV were marked unreadable; the model's CSV reason incorrectly claimed that the empty final physical line indicated clipping. A standalone 51-page selectable PDF returned six original-page-cited candidates in 32.4 seconds. A 107 KB scanned PDF timed out after 147 seconds and 18 tool uses (exit 137), so scanned-PDF support remains unverified. Successful responses exposed no key pattern. Provider reliability remains open; the 150-second sandbox cap is unchanged.

### Current production confirmation-to-PDF acceptance (2026-10-20 UTC)

The current alias on READY deployment `dpl_81kUsWRTK3aUTGMLyk4V3ZgvBSPL` completed the arbitrary-file browser flow using a synthetic conflict record. Three source-located candidates were returned; glucose 95 mg/dL and HbA1c 5.6% were selected, while glucose 104 mg/dL remained an alternative explicitly excluded from the measurement record and calculations. The local review showed 2/35 fields, six open input groups, and no numeric domain age. The downloaded PDF reopened as eight US-letter pages (49,847 bytes). All pages were rendered and checked: confirmed values, filenames/lines/evidence, the non-selected alternative, missing inputs, and withheld category-age/reference language are intact. The Vercel request completed outer and app HTTP 200 with three candidates accepted, zero rejected/unreadable/unaccounted, in 13.1 seconds.

A concurrent five-request pressure window on the same deployment also passed after offline correction of its expected tuples: 14/14 mixed DOCX/PDF/XLSX/CSV candidates, six long-PDF page citations, six exact 3 MiB batch readings with explicit clipping warnings, ten structured-format values with the injected false value ignored, and seven scan/image candidates. All five Vercel outer records were HTTP 200 and no key pattern appeared. Local validation passes 196/196 Node tests, docs verification, and canonical 20/20 with E-005 blocked. These remain bounded synthetic checks, not sustained availability or universal format guarantees; BIOAGE-DOMAIN-1 remains open.

## Current production ingestion and report status (2026-10-20 UTC)

READY deployment `dpl_G14Yrt9sXcZwmhAo5wpvyrrMCvbp` adds bounded inert text extraction for `.html`/`.htm`; a minimal synthetic table now returns glucose 96 mg/dL and HbA1c 5.1% with line evidence, while an instruction-like 999 value remains excluded. The helper removes hidden script/style/template/head content, strips tags, decodes common/numeric entities, preserves source line numbers, and never executes the upload. Local Node tests pass 197/197.

A fresh 20-request provider-backed pressure matrix passed 20/20 across four spaced concurrent windows. All 20 request IDs correlate to deployment logs; 18 valid analysis calls completed with HTTP 200, two intended preflight rejections returned HTTP 400, successful uploads were accounted for, and no key pattern appeared. This is a bounded synthetic acceptance set, not an uptime or universal-format claim.

The production report is still created locally from the user-confirmed packet. The prior current-alias browser run independently reopened an eight-page, 49,847-byte Letter PDF and checked all pages for selected values, excluded alternatives, source provenance, missingness, and withheld age/range wording. The current deployment also serves the report action; a captured PDF artifact has not been re-read after the HTML-only server change. Numeric category ages and age/sex-matched ranges remain withheld under BIOAGE-DOMAIN-1 pending approved models, panels, uncertainty, and validation; E-005 remains blocked.

### Current READY 20-request pressure and browser/PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A fresh 20-request provider-backed acceptance run passed 20/20 across four concurrent five-request windows beginning at 09:36:15, 09:37:25, 09:38:35, and 09:39:45 UTC, spaced beyond the five-POST-per-IP-per-minute firewall. The matrix covered PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, a six-format DOCX/PDF/PNG/CSV/XLSX/opaque batch, selectable 51-page and scanned PDFs, an exact 2 MiB text file, a six-file 3 MiB batch, a clipped workbook, conflicting readings, instruction-like content, filename-collision rejection, and one-byte-over-limit rejection. All 18 analysis requests returned HTTP 200 with exact expected candidates or explicit partial/unreadable status; both invalid requests returned expected HTTP 400. Every successful upload was accounted for with no unaccounted files; the instruction-like false value was excluded and no OpenRouter-key pattern appeared.

Sanitized Vercel records correlate all 20 request IDs: 18 analysis requests have outer HTTP 200 plus completion events whose candidate/unreadable/unaccounted counts match the receipt; the two preflight rejections have outer HTTP 400 and correctly have no analysis-completion event. The raw log artifact contains only request/runtime diagnostics and synthetic fixture results. Pressure artifacts are `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT.json` and `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-vercel-logs.jsonl`.

A fresh production browser run on the same deployment returned three grounded candidates from the synthetic `current-e2e-labs.txt`: fasting glucose 98 mg/dL (line 2), HbA1c 5.6% (line 3), and albumin 4.3 g/dL (line 4). Each candidate was individually selected and confirmed before local review; the report shows 3/35 recorded and 32 missing fields. The browser downloaded the actual eight-page US-letter PDF (49,099 bytes, SHA-256 `28CB4BF22AE8B62BA7046E573A53537E8CED482615F54F6D52C0FED03BFB54F4`). Its text and all rendered pages were independently checked for selected values, source evidence, explicit missingness, withheld category ages/matched ranges, and layout; no clipping or overlap was found. The artifact and receipt are local acceptance files and are not published in this Wiki. Independent review passed. The receipt has no provider request ID; the browser confirmation sequence and matching downloaded artifact establish the round trip. No patient data was used.

Local checks: Node suite 197/197; documentation verifier passed (179 Python plus 29 Node checks in its receipt); `git diff --check` passed. The canonical project verifier passed 19/20: its only failure is `serving-contract-smoke`, which requires running from an installed distribution. `verify_package_install.py` also cannot import `frailty_engine` from the current uninstalled interpreter, so the installed-wheel smoke remains unverified. Do not present this as a fully green canonical gate.

Keep `OCA-2-R` In Progress. This 20-request run and one complete browser/PDF flow are bounded synthetic evidence, not proof of sustained availability, universal file compatibility, or future uptime; earlier provider/schema/timeout failures remain part of the record. `BIOAGE-DOMAIN-1` remains open because category-specific ages and age/sex-matched reference ranges still lack approved models, compatible panels, uncertainty, and validation. E-005 remains blocked.

### Repeated READY deployment pressure acceptance (2026-10-20 UTC)

The published alias still resolves to READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A second provider-backed 20-request run passed 20/20 across four five-request concurrent windows beginning at 10:00:29, 10:01:39, 10:02:49, and 10:03:59 UTC. The repeated matrix returned exact expected candidates from PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, and XML; it also covered mixed-format/opaque batches, a 51-page PDF, scanned PDF, exact 2 MiB input, a six-file 3 MiB batch, clipped workbook, conflicting readings, embedded instructions, normalized filename collision, and over-limit preflight. Eighteen analysis calls returned HTTP 200 and two expected preflight checks returned HTTP 400. Clipped inputs were explicitly marked partial/unreviewed, opaque files were explicitly unreadable, all successful files were accounted for, and the injected 999 mg/dL value was excluded.

Independent acceptance reconciled all 20 response IDs to sanitized Vercel logs on that deployment. Outer statuses matched; all 18 completion-event candidate/unreadable/unaccounted counters matched the response receipt; both preflight rejections correctly had no completion event. No OpenRouter-key pattern appeared. Provider latency ranged from 15.4 to 55.2 seconds for analysis requests. Receipt, sanitized logs, and reconciliation are `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20.json`, `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20-vercel-logs.jsonl`, and `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20-recheck.json`.

This adds a second consecutive 20/20 bounded matrix on the same READY deployment. It improves repeatability evidence but does not establish uptime, long-duration provider reliability, or universal file support; earlier failures remain in the record. OCA-2-R stays In Progress. The browser upload/confirmation/PDF round trip remains verified by the preceding current-deployment browser receipt. `BIOAGE-DOMAIN-1` remains open, domain ages and age/sex matched ranges stay withheld, and E-005 remains blocked.

### Current DOCX hardening and production pressure update (2026-10-20 UTC)

READY deployment `dpl_9bCJxrpfzvhbBvqVH13wmNsUWmtV` serves the published alias. The latest reviewed DOCX source reconciliation handles body paragraphs, tables, headers, and footers; it fails closed on fabricated units and ambiguous table-cell citations. Targeted DOCX coverage is 13/13. A first concurrent production window returned HTTP 200 for all five requests. The long PDF, clipped workbook, and DOCX-plus-opaque cases passed strict tuple/accounting checks (3/5 overall). Mixed six-format and scanned-PDF-plus-image cases returned the expected 18 and seven grounded candidates, respectively, with all files accounted for and no provider-key pattern. Their first strict score was limited by PNG location expectations in the harness (generic “result row” labels versus the model’s explicit row descriptions); preserve that original receipt as an oracle mismatch, not a confirmed extraction defect.

A corrected high-load rerun received five immediate HTTP 403 responses before the API ran. A later one-file probe returned HTTP 200. This establishes neither a continuing outage nor reliable recovery under load; the 403s remain an unresolved edge/platform failure. The bounded run was stopped, so there is no 20-request completion or log reconciliation for this deployment. Receipts: `.tmp/oca2-docx-fix-pressure-2026-10-20.json`, `.tmp/oca2-docx-fix-pressure-2026-10-20-corrected.json`, `.tmp/oca2-docx-fix-pressure-2026-10-20-png-recheck.json`, and `.tmp/oca2-docx-fix-pressure-2026-10-20-vercel-logs.jsonl`.

Current source verification: 207/207 Node tests, documentation verification (179 Python plus 29 Node checks), canonical verifier 20/20 with E-005 still blocked, and `git diff --check` passed. The install control remains in the page header and browser installation is verified to the extent supported by the browser. Keep OCA-2-R In Progress: the new pressure run is incomplete and the transient 403 remains unexplained. Universal file compatibility, sustained provider reliability, and clinical readiness are not established. BIOAGE-DOMAIN-1 remains open; category ages and age-matched reference ranges stay withheld.

### Current READY pressure and browser/PDF acceptance (2026-10-20 UTC)

READY deployment `dpl_8bZna3YVvwzwmx1xMwC1YJx3GC5Y` passed a fresh 20-request provider-backed synthetic matrix across four paced five-request windows. Eighteen valid analysis calls returned HTTP 200 with exact expected candidates or explicit unreadable/partial status; filename-collision and one-byte-over-limit preflight cases returned expected HTTP 400. All files were accounted for, candidate/unreadable/unaccounted response counters matched sanitized Vercel logs for all 20 request IDs, and no provider-key pattern appeared. Coverage includes a mixed six-format batch, opaque input, long and scanned PDFs, clipped workbook, structured formats, exact size limits, and invalid filename/size inputs. The selectable/scanned PDF pair returned seven exact candidates. This is bounded synthetic evidence; previous provider and timeout failures still apply, so do not claim sustained reliability or universal file compatibility.

A fresh production workbench run uploaded synthetic `current-e2e-labs.txt`, reviewed and individually confirmed glucose 98 mg/dL, HbA1c 5.6%, and albumin 4.3 g/dL from source lines 2–4, and downloaded an eight-page US Letter PDF. The report is 49,789 bytes; its extracted text includes the source lines, 3/35 coverage, missing fields, and a not-calculated domain-age status. The matching production completion event is HTTP 200 with three candidates and no unreadable or unaccounted files. Local receipt and artifact: `.tmp/oca2-browser-e2e-dpl-8bZna3YVvwzwmx1xMwC1YJx3GC5Y.json` and `.tmp/oca2-browser-e2e-dpl-8bZna3YVvwzwmx1xMwC1YJx3GC5Y.pdf`.

The top-header Install app feature is already live. Vercel serves `/workbench`, `/agent`, manifest, 192/512 icons, and service worker with HTTP 200 and expected types; GitHub Pages serves its workbench, manifest, icons, and service worker with HTTP 200. The embedded browser displays its browser-menu fallback because it does not expose `beforeinstallprompt`; native prompt acceptance remains browser-dependent. Numeric domain ages/ranges and E-005 remain blocked. Keep OCA-2-R In Progress.

Visual PDF check (2026-10-20): the current eight-page production report was rendered locally at 1.35x and every page inspected. Page breaks, source evidence, all-35-field missingness table, withheld category ages, footers and page numbers were legible; no clipping or overlap was found.


Final local checks: 218/218 Node tests; canonical verifier 20/20 (status=passed, clinical_gate=E-005 blocked); git diff --check clean. The source hardening is live in READY deployment dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x.

Current production browser acceptance (2026-10-20 UTC): READY deployment `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` passed the full synthetic arbitrary-file flow on `/workbench`. Uploading `current-e2e-labs.txt` returned exactly three grounded candidates: fasting glucose 98 mg/dL (line 2), HbA1c 5.6% (line 3), and albumin 4.3 g/dL (line 4). The UI kept suggestions out of the record until each candidate was selected and confirmed; the local review then showed 3/35 present with source provenance. The server log for request `nplf8-1792499269153-51af9de9c81b` reports HTTP 200, 20.77 seconds, one file, three candidates, zero unreadable, and zero unaccounted. The browser downloaded an eight-page US Letter PDF (49,099 bytes; SHA-256 `D12E0A88A21382F5512D8340831294F0D10E464E211A50D3CF15B970425B94C3`). All pages were rendered and inspected: confirmed values and source lines, all 35 canonical fields, missingness, category-age/model-input status, and unavailable matched-reference context are legible; no clipping or overlap was observed. The report contains no original source document, and domain ages remain not calculated. Evidence: `.tmp/oca2-browser-e2e-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x.json`, `.tmp/oca2-browser-e2e-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x.pdf`, and `.tmp/live-arbitrary-browser-e2e-vercel-logs.jsonl`. This is one synthetic browser flow, not sustained reliability or universal format support. OCA-2-R stays In Progress; E-005 remains blocked.

2026-10-20 current-release timeout-recovery acceptance: READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` serves the public alias. The bounded 20-request six-format production pressure sample passed 20/20 with exact-ID HTTP 200 log reconciliation, six expected candidates per request, and complete file accounting; one case completed a two-pass evidence repair. One bulk log snapshot discrepancy was resolved with an exact-ID query. A direct five-second Sandbox/OpenCode check proved the timeout/continue runtime primitive, but did not exercise the deployed 95-second handler recovery branch. A fresh browser check uploaded synthetic `03-lab-table.csv`, returned Albumin 4.0 g/dL with exact line-2 evidence, required individual confirmation, and produced a seven-page, 46,713-byte US Letter PDF. All pages were rendered and inspected without observed layout defects. The PDF preserves 1/35 completeness, source evidence, missingness, and withheld category ages/matched ranges. The top-header Install app control was visible. Browser request ID was not retained for exact Vercel log reconciliation. Prior 17/20 and 19/20 failures remain in the record. Keep OCA-2-R In Progress; one deliberate production timeout-recovery request remains outstanding, BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked. Local PDF SHA-256: `9D3BB92671480CFCB172C21D40A4FFD619922A3618889DD25D7A2AA1C82F75B2`.

### Four-screenshot visual load follow-up (2026-10-20 UTC)

READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` completed one synthetic visual-load request containing four JPEG screenshots (1,146,639 bytes; 11,880,000 pixels). The client received HTTP 200 in 37.844 seconds and returned all 35 expected canonical candidates with exact field/value/unit/source-file/screenshot-location matches. All files were accounted for, with no missing candidate, unreadable or unaccounted file, parser/evidence rejection, or provider-key pattern. Exact request `kbjsj-1792527030993-6e0f61cc3eeb` reconciles to one POST on that deployment. The completion log reports 35 accepted candidates, zero evidence mismatches, `evidenceRepairStatus: not_needed`, and one initial OpenCode attempt exiting zero. Timeout recovery did not run; the deliberate 95-second production timeout-recovery probe remains open. Receipt: `.tmp/oca2-timeout-recovery-heavy-2026-10-20/`.

### Six-file image and reference-column stress follow-up (2026-10-20 UTC)

One synthetic request on READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` submitted six 2000×1800 JPEGs (21,600,000 pixels, 1,211,740 bytes total), within the six-file, 2 MB-per-file, and 3 MB-total limits. The result column contained all 35 canonical values; adjacent synthetic `TEST RANGE / NOT RESULT` values were not extracted. The client completed HTTP 200 in 74.465 seconds with exact field/value/unit/file/row matches, complete file accounting, zero unreadable/unaccounted/rejected/evidence-mismatch counts, and no provider-key pattern. Exact request `tb9jn-1792527315571-484b07bbe311` maps to one same-deployment POST record; the expanded log reports 35 accepted candidates, `evidenceRepairStatus: not_needed`, and one initial OpenCode attempt exiting zero after 70.351 seconds. This is not a timeout-recovery pass. The deliberate production timeout check remains open. Receipt: `.tmp/oca2-six-image-stress-2026-10-20/`.


## Production agent-to-measurement review and PDF handoff (2026-10-21)

The final production deployment dpl_7S5TwB3buek9xpd5WAD672zU6Lk2 passed one synthetic PPTX browser run from the /agent measurement-report option through the local workbench and downloadable PDF. The 31 kg grip-strength candidate preserved file and slide/paragraph provenance, started unchecked, and entered the local packet only after confirmation. Uploaded bytes did not cross tabs. The 7-page, 47,042-byte US Letter PDF was rendered and all pages were inspected; no clipping or overlap was observed. Exact production request 2rdpc-1792543143410-4b9f293717c5 matches one HTTP 200 log with one accepted, zero rejected/unreadable/unaccounted, and one successful OpenCode attempt. Receipt, PDF, renders, and exact log: .tmp/oca2-production-agent-handoff-2026-10-21/ in the repository workspace.

The file metadata handoff now comes from the exact submitted-file snapshot, closing a race where a changed picker selection could mismatch file sizes. This is one bounded synthetic production pass, not proof of universal format support, arbitrary-document reliability, sustained availability, or clinical readiness. The report continues to withhold numeric domain ages and age/sex-matched reference ranges pending validated methods and approved populations. Keep OCA-2-R In Progress and BIOAGE-DOMAIN-1 open. Poppler emitted unavailable-font substitutions, but all rendered pages were legible.
