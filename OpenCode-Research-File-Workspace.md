## Current Cloudflare checkpoint — 2026-10-27

Use [the app](https://healthspan-review.stancsz.workers.dev/agent).
Release `ff33f2588d86` retains generic application wording, M3.1 Flash,
server-side secrets and request isolation. A bounded startup retry passed386
local tests and independent review; actual delayed-startup image acceptance and
same-release browser3/3 (including confirmation/PDF), isolation/mixed-text3/3 and
four-page UI readback pass. Full pressure/source-evidence/OCR acceptance remains
open: the first matrix window failed and PDF returned no final answer after a
successful version check. Preserve warnings and all failed receipts. E-005 stays
blocked. See [[Cloudflare-Agent-Deployment-and-Acceptance]] for exact
versions, evidence and limits.

## Default AI model update — 2026-10-27

Local source now uses MiniMax M3.1 Flash through OpenRouter:
`openrouter/minimax/minimax-m3.1-flash` for OpenCode and
`minimax/minimax-m3.1-flash` for direct visual transcription. Response metadata
identifies M3.1 Flash. API tests pass 185/185, including both existing model-routing
checks; docs verification passes. A read-only CLI review through local LiteLLM
confirms the identifiers and metadata. This model switch is not deployed or
live-provider verified. Historical M3 acceptance below applies only to its
recorded deployment. OCA-2-R remains In Progress and E-005 remains blocked.

# OpenCode Research File Workspace

**Current status (2026-10-19):** feature-level independent acceptance is READY for the bounded synthetic/de-identified scope. The free public `/agent` workspace is live at [the production app](https://healthspan-review-gules.vercel.app/agent). See [OCA-1 in the roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md), [the active goal](https://github.com/stancsz/healthspan-review/blob/main/GOAL.md), and [the source implementation](https://github.com/stancsz/healthspan-review).

## What it does

The workspace runs the actual OpenCode CLI with agent tools in a Vercel Sandbox and uses MiniMax M3 through OpenRouter. It can summarize documents, inspect screenshots, explain tables, compare files, and prepare research notes.

Verified extensions: PDF, PNG, JPG/JPEG, WebP, GIF, CSV/TSV, TXT, Markdown, JSON, DOCX, and XLSX. Other extensions can be uploaded within the same bounds, but may be reported unreadable. Limits: six files, 2 MB each, 3 MB total, 4,000-character task, 16,000-character answer, 150-second sandbox maximum, 180-second Vercel function maximum, one vCPU. The shared Vercel Firewall rule limits POSTs to both AI endpoints to five per IP per 60 seconds.

The measurement workbench remains a separate path: its SECA and clinical CSV parsing stays in the browser. Files enter the agent workspace only when the user chooses them and confirms the per-request disclosure. Both UI and API require consent.

## Privacy and safety

Use synthetic or de-identified material only. Do not submit identifiable health information. The app sends selected files and the task to its Vercel function, OpenCode in the temporary sandbox, and OpenRouter for model processing. Vercel brokers the server-side OpenRouter key into outbound request headers; the key is not sent to browser code or placed in the sandbox. Egress is restricted to OpenRouter. Sandbox stop is requested after each run; stop is best effort, with the 150-second maximum lifetime as a bound. Readable PDFs receive a bounded text companion with explicit original-page markers. In deployment `dpl_84BNxkZmNr9VZT7cZpbbQRbSnuSq`, the original is removed through the Vercel Sandbox filesystem API after the companion is written. If removal fails, or extraction produces no meaningful text, the source stays available for visual inspection. The app does not save uploaded files or log request/response bodies. OpenRouter and underlying model providers govern their own processing and retention under their policies.

The output may be wrong or incomplete. Check it against the source. This is research-use-only software; it is not approved for identifiable health data or clinical decisions and does not diagnose, recommend treatment, or establish a validated health measure. E-005, user-value research, patient-data governance, and clinical approval remain open.

For health measurement review, confirmed values can be sent from the agent workspace into the browser-local 35-field workflow. The downloadable report and its age/reference limitations are described in [[OpenCode-Measurement-Review-and-PDF]]. Numeric domain ages are withheld; age/sex-specific reference ranges are unavailable in the current workflow.

## Verification

### Latest mixed scanned-PDF and screenshot browser flow (2026-10-20 UTC)

A fresh production browser run uploaded a two-page raster-only synthetic PDF and a synthetic screenshot, then individually confirmed fasting glucose 141 mg/dL (PDF page 1), HbA1c 5.1% (PDF page 2), and albumin 4.0 g/dL (screenshot). The review showed 3/35 fields present and retained the remaining fields as missing. The downloaded eight-page PDF was independently reviewed across all pages. It preserves the source evidence, makes missing inputs clear, and withholds category ages and age/sex-matched ranges. The displayed albumin value is normalized to 4 g/dL while the source evidence records 4.0 g/dL.

The matching time-window log on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` reports HTTP 200, two files, three accepted candidates, zero rejected/unreadable/unaccounted, and no provider-key pattern. The browser harness did not retain the response request ID, so this correlation is by deployment, route, time window, and counters rather than exact ID. Independent review passed the source and report pages. Receipt and artifacts are recorded as `.tmp/oca2-current-pdf-screenshot-mixed-browser-e2e.json`, `.tmp/oca2-current-pdf-screenshot-mixed-browser-report.pdf`, the sanitized log JSON, and eight rendered PNG pages.

This single synthetic flow does not resolve the previously observed 19/20 mixed-format completeness result or establish sustained reliability. OCA-2-R remains In Progress; domain ages, matched ranges, and clinical readiness remain gated.

Fourteen API tests pass. Production synthetic CSV, PDF-only, screenshot-only, and combined PDF/screenshot uploads returned useful results. The PDF's instruction-like test string was treated as untrusted data. Missing or false consent returned HTTP 400. Production feature deployment `dpl_FWWst1FSjvuiEaCFvcf2RnQuS2fs` serves the workspace. Live page/CSS/JS match source hashes and contain no OpenRouter key; a GET to the API returns 405 without key exposure. The 5 requests/minute/IP Vercel Firewall rule covers both AI POST routes.

The user-facing feature is independently accepted for the bounded scope above. The browser file-picker → consent → submit flow was verified; workspace tools extracted PDF text and summarized the screenshot. The embedded instruction-like PDF text was treated as untrusted. Source commits `efd678d` and `6ba8164` are pushed to `main`, and Project #4 item OCA-1 is Done. This feature does not change the E-005, IR1, patient-data governance, or clinical-use status.

For OCA-2 reliability, two five-request synthetic production windows returned 9/10 HTTP 200 across DOCX, PDF, PNG, CSV, and TXT. The initial 51-page PDF exceeded the old 90-second sandbox cap. Deployment `dpl_84BNxkZmNr9VZT7cZpbbQRbSnuSq` applies the 150-second sandbox and 180-second function limits and removes a successfully extracted source PDF before OpenCode starts. Its targeted 51-page retry returned HTTP 200 in 109.4 seconds with six source-located candidates. A second detail rerun returned the same six values and page citations as the known synthetic fixture (pages 1, 7, 13, 19, 49, and 50) in 87.2 seconds, but marked one item unreadable while the earlier response marked none. An independent reviewer rechecked the SDK cleanup and fallback tests and found no remaining concrete defect. These targeted results are not a general reliability guarantee; category-age and clinical gates remain open.

A fresh production five-request window against the final deployment then tested
synthetic DOCX, the same 51-page PDF, screenshot, CSV, and TXT. All five
returned HTTP 200 in 33.3, 66.4, 14.0, 11.8, and 14.9 seconds, with source
locations/evidence, zero unreadable files, and no key-pattern exposure. The PDF
returned six candidates. This adds a current-deployment mixed-format pass, but
does not replace the earlier 9/10 sample or establish sustained reliability.
The full browser candidate-confirmation and PDF-download path is verified for
synthetic DOCX and small-text inputs; it has not been run end to end with the
51-page PDF.

Additional production acceptance (2026-10-19): a single request containing
synthetic DOCX, small PDF, PNG, CSV, and TXT returned 17 evidence-bearing
candidates across all five files, with zero unreadable files. A separate
synthetic XLSX request returned fasting glucose 98 mg/dL from row 2/cells
A2:C2 and HbA1c 5.6% from row 3/cells A3:C3. Both responses used MiniMax M3 via
OpenRouter without key-pattern exposure. These checks cover mixed-file intake
and workbook cell provenance for these fixtures, not universal file support
or the untested 51-page PDF UI flow.



Follow-up production acceptance (2026-10-19): deployment `dpl_G1AidvYzRZisKpJQWnvjMDPDfTZW` returned HTTP 200 for a synthetic DOCX and opaque binary. Four DOCX candidates carried source locations/evidence; the binary was explicitly marked unreadable; no upload was unaccounted and no key-pattern exposure occurred. The API derives a manual-review status for omitted files and rejects filename collisions after workspace normalization. The deployed workbench header includes **Install app**. Declined measurement alternatives stay out of calculations and confirmed counts but remain in PDF evidence with a clear unselected label. Local verification passes 124 Node tests and the 20-check canonical verifier; E-005 stays blocked.

Latest browser acceptance (2026-10-19): a synthetic 51-page PDF completed the upload → candidate review → confirmation → PDF-download path. The app returned six candidates, one page-7 HbA1c (5.6%) was confirmed, and a different page-49 reading (6.0%) remained clearly labeled evidence-only. The downloaded seven-page letter report (42,958 bytes) rendered with a clear cover, source evidence, alternative status, and withheld-age statement. This verifies one browser path, not universal support or provider reliability.

Production pressure follow-up (2026-10-20): two five-request windows against the active deployment initially produced a DOCX schema failure and an XLSX timeout at the 150-second sandbox cap. Each format passed an isolated rerun. Sanitized Vercel logs showed invalid structured output and exit 143 respectively; no provider-key pattern appeared. A bounded XLSX-to-text repair now preserves sheet, row, and cell locations, marks formula cells, fails closed on missing worksheet parts, and carries truncation into an explicit partial-review status. Commit `0c0b0b8` is live as production deployment `dpl_EwASwAaZC5sxrJybN29wGd7DUV9J`. An isolated XLSX request passed in 13.4 seconds. Two four-request windows then passed 8/8: XLSX, DOCX, screenshot, and the 51-page PDF completed in 12.0–90.2 seconds; a six-file mixed batch returned 18 grounded candidates and marked the opaque file unreadable; a 1,800-row clipped XLSX returned no fabricated candidate and an explicit unreadable remainder; CSV and opaque-only requests were also correctly handled. Every upload was accounted for and no provider-key pattern appeared. This confirms these bounded synthetic cases, not sustained capacity, uptime, or universal format support. The live `/agent` header also shows **Install app**; the production manifest, icons, and service worker return HTTP 200.

### Scanned-PDF rendering acceptance (2026-10-19)

The PDF preprocessing path now renders pages without extractable text into bounded PNG companions for the OpenRouter M3 agent. Rendering is serial and limited to five pages, 30 seconds total, 1,800 pixels per dimension, 3 million pixels per page, 1 MiB per image, and 3 MiB total. Original PDF page numbers are preserved in image labels and evidence citations. If rendering cannot provide usable page content, the request reports unreadable pages instead of entering an unbounded tool loop.

Production acceptance on `dpl_Hwz3VABoSM3eYJQaxbiZXf4scNkV` included a synthetic 107 KB scanned PDF; M3 returned three grounded values with page 1 citations and no unreadable pages. A concurrent five-request window covering a scan, scan plus CSV, 50-page selectable PDF, screenshot, and CSV returned HTTP 200 for all requests. Response times were 21.7–66.1 seconds, with grounded candidates and no key-pattern exposure. Vercel logs showed HTTP 200 for all six acceptance requests. Local verification passed 159/159 Node tests, 20/20 project checks, docs verification, and `vercel build --yes`.

This accepts bounded scanned-PDF extraction and provider behavior for the tested fixtures. The scanned-PDF browser confirmation-to-downloadable-PDF flow has not been re-run in this acceptance window. OCA-2-R remains In Progress pending broader reliability evidence; numeric age estimates by category and age-specific reference ranges remain unimplemented under BIOAGE-DOMAIN-1.

### Latest published browser and pressure follow-up (2026-10-20 UTC)

Deployment `dpl_32K3nDHCPGhuF6Qz1N6iaFCBdvEK` adds a prominent `/agent` handoff to the workbench's arbitrary-file measurement and PDF path. On the current production alias, a synthetic scanned PDF returned fasting glucose 98 mg/dL, HbA1c 5.6%, and albumin 4.3 g/dL with original page 1 evidence. After checking the rendered source image, only glucose was confirmed. The browser generated a six-page letter PDF (41,086 bytes), inspected across all pages. It carries the confirmed value and source evidence, shows 1/35 fields present and the rest missing, and withholds numeric category ages and matched reference ranges.

Two corrected-origin five-request production bursts covered a mixed six-file DOCX/PDF/PNG/CSV/XLSX/opaque upload, standalone DOCX and XLSX, a 50-page selectable PDF, and screenshot plus CSV. The mixed file, DOCX, XLSX, and screenshot/CSV cases returned grounded candidates and accounted for every file; the opaque file was marked unreadable. The 50-page PDF returned one schema-invalid 502 and, in the second window, HTTP 200 with zero candidates and an explicit unreadable status. An isolated repeat passed with six original-page candidates in 109 seconds. No key-pattern exposure appeared. A separate five-request harness run without the required `Origin` header was correctly rejected with HTTP 403; the corrected windows included the app origin.

The scanned-PDF-to-confirmed-PDF browser path is now verified on the current published alias. Long selectable-PDF results remain variable under concurrency, so OCA-2-R stays In Progress and sustained reliability/universal file support are not claimed. Local verification passes 159/159 Node tests, the 20-check canonical verifier, docs verification, and the Vercel build; E-005 remains blocked.

### Bounded OpenCode profile and current production pressure (2026-10-20 UTC)

Independent review identified unbounded tool work as an application-level
pressure amplifier. Deployment `dpl_HhdPWd8cMqdACkwpVAjoQhNyhgFS` writes an
ephemeral `opencode.json` into the disposable workspace and runs a dedicated
primary `healthspan-review` profile with 12 model steps per run. It denies
file edits, subagents, and web access while retaining OpenCode read/search and
file-inspection tools. Provider-error recovery and schema correction share a
two-command budget; the 150-second sandbox cap is unchanged. Deployment
`dpl_GeZBUHutJtBpGHSdM8ETKSGwZ3Yj` also marks every upload for manual
completeness review if the final run reaches its 12-step limit.

Two corrected-origin five-request production windows passed 5/5 each. The
first completed in 20.1–59.8 seconds across a 50-page selectable PDF, scanned
PDF plus CSV, a six-file DOCX/PDF/PNG/CSV/XLSX/opaque batch, a mixed
DOCX/XLSX/image/opaque batch, and a CSV control. The second completed in
12.5–62.9 seconds across a six-file mixed batch (18 grounded candidates and an
explicit opaque-file unreadable status), a 51-page PDF (six original-page
candidates), a clipped 1,800-row XLSX (no fabricated candidate and an explicit
unreviewed-remainder warning), a mixed DOCX/XLSX/image/opaque batch (10
candidates), and a scanned PDF (three page-cited candidates). Every upload
was accounted for, candidates carried source locations and evidence, and no
response exposed an OpenRouter-key pattern. Sanitized Vercel telemetry shows
2–10 model steps and 1–9 tool uses per request, within the new bound.

The latest deployment is READY on the production alias. Local verification
passes 163/163 Node tests, 20/20 canonical checks with E-005 blocked, and docs
verification. The scanned-PDF confirmation-to-downloadable-PDF browser flow
was verified on preceding deployment `dpl_32K3nDHCPGhuF6Qz1N6iaFCBdvEK`; it
was not repeated after these server-side-only agent-policy changes. Keep
OCA-2-R In Progress: these two bounded windows do not erase earlier provider
529/schema/timeout failures or establish sustained reliability or universal
file support. Numeric category ages and age/sex-matched ranges remain
unimplemented under BIOAGE-DOMAIN-1.

After batching plain-text companion writes, current production deployment
`dpl_tg8nRGAi1CDC7zmMx2wdELdF4tmr` passed a third five-request window in
12.0–33.1 seconds: exact 2 MiB text; six exact 512 KiB files at 3 MiB total
(six grounded candidates and six clipped-content warnings); a 51-page
selectable PDF (six original-page candidates); a scanned PDF (three grounded
candidates); and a DOCX/PDF/PNG/CSV/XLSX/opaque batch (18 grounded candidates,
opaque input marked unreadable). All uploads were accounted for, candidate
evidence and locations matched source files, and no provider-key pattern
appeared. This confirms the targeted batch-write warning fix for the tested
payload, but it is still bounded evidence; OCA-2-R remains In Progress because
of historical failures and the lack of sustained reliability evidence.

Current production PWA check: the workbench accessibility tree exposes the
top-header **Install app** control, and the workbench, manifest, service worker,
and 192/512 app icons all return HTTP 200 with expected content types.

Independent review found that a candidate citing a sandbox-normalized filename
could be dropped. The parser now maps unique normalized aliases to the original
upload and preserves fail-closed behavior for ambiguous aliases. Regressions
cover normalized names and all 12 model steps appearing after 240 tool events.
The focused API suite passes 57/57; the full Node suite passes 167/167.
Deployment `dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` passed a fresh five-case
production window 5/5 in 11.2–27.7 seconds on exact 2 MiB text, exact 3 MiB
six-file text, 51-page selectable PDF, scanned PDF, and mixed six-format
uploads. File accounting, source evidence, and partial/unreadable warnings
passed; no provider-key pattern appeared. A separate live `labs?.custom` test
returned the source-grounded 92 mg/dL candidate with the original filename.
Keep OCA-2-R In Progress because previous provider/schema/timeout failures
remain and these bounded windows do not demonstrate sustained reliability.

A second separated five-request window on deployment
`dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` passed 5/5 in 10.0–44.1 seconds across
the same exact-limit text, selectable/scanned PDF, and mixed-format cases. All
files were accounted for, source evidence was grounded, expected clipped and
unreadable warnings were present, and no provider-key pattern appeared. These
two post-alias-fix windows pass 10/10; they remain short synthetic samples and
do not establish long-term provider reliability or universal file support.

Current `/workbench` report acceptance loaded the complete synthetic 35-field
case and downloaded a 47,619-byte, seven-page Letter PDF. Visual inspection of
pages 1–3 confirmed a readable cover, 35/35 canonical fields, age/sex context,
and explicit withheld category-age/matched-range status because no approved
domain models and reference panels are available. This demo report path is
separate from the previously accepted 51-page source extraction → human
confirmation → PDF export flow on the live alias.

Earlier published-endpoint browser end-to-end acceptance (2026-10-20 UTC):
Vercel confirms deployment `dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` is READY on the
production alias. A synthetic CSV uploaded in `/workbench` produced four
grounded candidates with physical source lines: fasting glucose 98 mg/dL,
HbA1c 5.6%, albumin 4.3 g/dL, and grip strength 31 kg. All four were selected
and confirmed into the review; the browser downloaded a 50,563-byte, eight-page
Letter PDF. Every page was rendered and inspected. The report preserves values
and citations, records 4/35 fields and leaves the rest missing, and withholds
unsupported domain ages and matched ranges. Workbench, manifest, and service
worker returned HTTP 200; API GET returned 405. A new endpoint-level regression
exercises a valid candidate at the OpenCode 12-step limit and confirms that the
candidate stays reviewable while every upload is marked incomplete for manual
review. The `steps` limit caps agentic iterations, not the exact number of tool
calls; the separate 150-second sandbox limit and two-run budget remain. Focused
API tests pass 58/58 and the full Node suite passes 168/168.
This closes the CSV → human confirmation → report download path on the current
deployment; it does not establish sustained provider reliability or universal
file support. OCA-2-R remains In Progress. The sandbox-provided OpenCode CLI
version is not pinned or captured in current request telemetry.

## Published report provenance repair — 2026-10-20 UTC

The current production deployment is `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o`, READY and aliased at the healthspan-review production URL. A browser upload of a synthetic scanned PDF returned three page-cited candidates. After separate user confirmation, the downloaded report contained the original filename, page, printed values, date, and evidence excerpts. The eight-page Letter PDF was rendered page by page and visually inspected. The report clearly states 3/35 inputs and withholds unsupported domain ages and matched reference ranges. The repair maps top-level JSON provenance in the PDF renderer and cache-busts the relevant assets.

A current-alias synthetic CSV request also passed (four line-grounded candidates in 13.4 seconds, no unaccounted files, and no provider-key pattern). The API rejects GET with 405. Local verification passes 175/175 Node tests and all 20 project checks; E-005 remains blocked. OCA-2-R remains In Progress because this bounded synthetic acceptance does not establish sustained provider reliability or universal file support. Numeric category ages and age/sex-matched ranges remain unimplemented pending a reproducible validated model and matched reference data.

### Current production pressure acceptance (2026-10-20 UTC)

Deployment `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o` passed two concurrent five-request windows 118 seconds apart (10/10 HTTP 200). The first covered exact 2 MiB text, six 512 KiB text files (3 MiB total), a 51-page PDF, scanned PDF, and a six-format mixed batch. The second checked a deliberately late measurement beyond the 2 MiB review boundary (not returned; file marked partial), standalone XLSX (two exact cell citations), scanned PDF (three expected page-1 values), 51-page PDF (six exact page/value pairs), and mixed DOCX/PDF/PNG/CSV/XLSX/opaque input (18 exact allowed candidates; opaque file unreadable). Every upload was accounted for, candidate evidence/locations matched, and no provider-key pattern appeared. Sanitized Vercel logs recorded OpenCode `1.18.33`, 2–5 model steps, and 1–4 tool uses per request; the CLI version is observed but not pinned. Keep OCA-2-R In Progress: short synthetic bursts do not establish sustained reliability, uptime, or universal file support.

### Format-breadth production acceptance (2026-10-20 UTC)

A third concurrent five-request window on deployment `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o` exercised synthetic JSON, TSV, HTML, XML, and CSV records. All five returned HTTP 200 in 10.0–31.0 seconds with exact expected field/value/unit results, source locations, and evidence excerpts. The HTML contained an instruction-like false glucose value (`999 mg/dL`); the agent ignored it and returned only the two table measurements. Every upload was accounted for and no provider-key pattern appeared. This broadens format coverage but does not establish universal compatibility or sustained reliability; OCA-2-R remains In Progress.

## Installable app and latest reliability check (2026-10-20 UTC)

The production app exposes **Install app** in the shared header. The manifest,
root-scoped service worker, and both app icons return HTTP 200 with expected
content types; a live browser observed the worker in the activated state. The
button triggers `beforeinstallprompt` where the browser offers it and provides
browser-menu instructions elsewhere. The production PDF button was exercised
from a synthetic, human-confirmed review; its eight-page Letter PDF preserved
the four confirmed values, source provenance, 4/35 completeness, and the
withheld category-age/reference status.

Deployment `dpl_6uuwDf91KRVs9KEhxZH7sADmo6op` includes explicit image and
scanned-page instructions in both the server agent guidance and the workbench
request. It omits an unverified visual date with a manual-review note while
preserving supported field/value/unit candidates; conflicting quoted dates and
unsupported units still fail closed. The latest concurrent pressure window on
the prior deployment returned 3/5; two earlier windows returned 4/5 each. On
the current deployment an isolated scanned PDF returned all three expected
page-grounded values; an isolated mixed batch returned 17/18 expected
candidates and flagged its PNG for manual review. No provider-key pattern
appeared. Local checks pass 77/77 focused API tests, 188/188 Node tests, and
all 20 canonical checks with E-005 blocked. No concurrent pressure window has
run after this repair.

Keep OCA-2-R In Progress. The isolated scan result does not establish reliable
visual extraction under load, universal file compatibility, or sustained
provider availability. Category-specific ages and age/sex-matched ranges also
remain withheld under BIOAGE-DOMAIN-1 pending approved models, compatible
reference panels, uncertainty, and validation.

### Current production image-label acceptance (2026-10-20 UTC)

READY deployment `dpl_AZHxsnGy8QUA6T2mL8X6HxTi3sAA` serves the current alias. The live workbench shows the top-header **Install app** action; manifest, both icons, and root-scoped service worker return HTTP 200 with expected content types. One synthetic image with four clear rows returned all four expected candidates and no unreadable or unaccounted files. Sanitized completion telemetry recorded four candidates accepted and zero rejected. The earlier image failures rejected “Fasting plasma glucose” and “Hemoglobin A1c” because those exact source labels were missing from the matcher; matching now includes these variants and normalizes an exact trailing unit duplicated inside the value. Client HTTP 200 and completion-event status 200 conflicted with Vercel's outer `responseStatusCode: 0`, so platform-level completion accounting remains ambiguous. Local checks pass 193/193 Node tests and the 20-check canonical verifier (E-005 blocked). This is an isolated image result only; mixed-format/concurrent reliability remains open under OCA-2-R. Category ages and matched reference ranges remain withheld under BIOAGE-DOMAIN-1.

### Current production pressure window after image-label repair (2026-10-20 UTC)

READY deployment `dpl_AZHxsnGy8QUA6T2mL8X6HxTi3sAA` passed one five-request concurrent window: 5/5 HTTP 200 in 17.0–36.0 seconds. It exercised exact 2 MiB text, six 512 KiB text files (3 MiB total), a 51-page selectable PDF, a scanned PDF, and a DOCX/PDF/PNG/CSV/XLSX/opaque batch. The mixed request returned 18 grounded candidates, including all four visible image measurements. Every upload was accounted for, clipping and opaque unreadability were explicit, and no provider-key pattern appeared. All five Vercel outer request records and completion events showed HTTP 200. A fresh production workbench page exposes the top-header Install app button. This is one bounded window and does not erase earlier provider/schema/timeout failures or establish sustained reliability; OCA-2-R remains In Progress.

### Structured-format and PDF follow-up (2026-10-20 UTC)

READY deployment `dpl_544fgr33DkuyAgyE8g7ofJnSDor2` scopes unit and date checks to each measurement label's own evidence segment. This repairs the JSON/XML failures in the preceding 3/5 format-breadth window, where a whole one-line record caused repeated dates to be treated as ambiguous. A targeted concurrent production retest passed 2/2 with exact glucose and HbA1c field/value/unit/date tuples, filenames, source locations, and evidence. Both uploads were accounted for, with no provider-key pattern. The production workbench downloaded the full synthetic review as a seven-page US-letter PDF (47,619 bytes). Rendered pages 1 and 2 show a clean cover and legible 35-field ledger; category ages remain explicitly not calculated. Local checks pass 194/194 Node tests and canonical 20/20 with E-005 blocked. The earlier 3/5 result remains in force; the targeted retest does not establish sustained reliability or universal format support. OCA-2-R and BIOAGE-DOMAIN-1 remain In Progress.

2026-10-20 current production follow-up: READY deployment `dpl_3pvbv1nYaGZsgMDsSps8URopiKy6` removes only the phantom empty split fragment from text ending in a final newline, retaining interior blank lines and physical source locations. A five-request concurrent matrix for JSON, TSV, HTML, XML, and CSV returned HTTP 200 with exact expected field/value/unit/date tuples; every candidate had filename, location, and evidence; every file was accounted for; the instruction-like false HTML glucose was ignored; no provider-key pattern appeared. Sanitized Vercel logs show five successful requests, two accepted candidates each, and zero unreadable/unaccounted files. The first harness score of 4/5 was an acceptance-check shape mismatch: the HTML expected tuple omitted its empty date slot. Offline revalidation of the same saved responses confirmed 5/5 without repeating production requests. The actual earlier partial warning on a trailing-newline CSV from the prior deployment remains recorded and is corrected by this release. A new current-alias browser download reopened as a seven-page, 47,619-byte US-letter PDF; the cover and full 35-field table rendered legibly and kept domain ages marked not calculated. Local checks pass 194/194 Node tests, canonical 20/20 with E-005 blocked, and clean diff check. Keep OCA-2-R and BIOAGE-DOMAIN-1 In Progress; bounded windows do not establish sustained reliability or universal compatibility.

### Current READY production pressure and browser acceptance (2026-10-20 UTC)

The live alias serves READY deployment `dpl_81kUsWRTK3aUTGMLyk4V3ZgvBSPL`. A fourth five-request concurrency window covered DOCX/PDF/XLSX/CSV, a 51-page PDF, six exact 512 KiB text files (3 MiB total), JSON/TSV/HTML/XML/CSV with a planted false value, and a scanned PDF plus PNG. All five client responses and corresponding Vercel outer/completion records were HTTP 200. An offline correction to the expected tuples verified all 14 mixed-file candidates; the initial harness had expected the wrong DOCX paragraphs and omitted two CSV rows. The other four requests matched six original-page PDF citations, six max-batch readings with explicit clipped-remainder warnings, ten structured candidates while ignoring the planted value 999, and seven scan/image candidates. Files were fully accounted for and no provider-key pattern appeared.

A fresh production browser round trip then uploaded a synthetic conflict record, required human selection, ran the local review, and downloaded the PDF. The agent returned glucose 95 and 104 mg/dL and HbA1c 5.6% with source lines. The user-selected 95 and 5.6 entered the review; 104 remained visibly unselected and excluded from calculations. The review showed 2/35 fields, six open input groups, and withheld numeric domain ages. The downloaded report is 49,847 bytes and eight US-letter pages. All pages were text-checked and rendered; selected values, the excluded alternative, provenance, missingness, and withheld age/reference status were readable without clipping. Vercel logged outer/app HTTP 200, three accepted candidates, and zero rejected, unreadable, or unaccounted files.

Local acceptance passes 196/196 Node tests, docs verification (179 Python plus 29 Node checks in its receipt), and canonical 20/20 with E-005 blocked. OCA-2-R remains In Progress: short bounded windows do not establish sustained provider availability or universal file support. Numeric category ages and age/sex-matched ranges remain withheld under BIOAGE-DOMAIN-1 pending approved models, panels, uncertainty, and validation.

## Previous HTML ingestion and published endpoint acceptance (2026-10-20 UTC)

The current READY deployment is `dpl_G14Yrt9sXcZwmhAo5wpvyrrMCvbp`. Minimal `.html`/`.htm` measurement tables now pass through bounded, inert text preparation: hidden head/script/style/template blocks and tags are removed, common and numeric entities are decoded, and original physical line numbers are retained. Uploaded markup and visible instructions remain untrusted and are never executed. A focused regression check retains fasting glucose 96 mg/dL and HbA1c 5.1% while rejecting the injected 999 value. A public synthetic request returned those two source-supported candidates, no unreadable/unaccounted upload, and no provider-key pattern.

The fresh 20-request acceptance matrix passed 20/20 over four concurrent five-request windows at least 70 seconds apart. It covered five common formats, five structured formats (including HTML), mixed batches, a 51-page PDF, a scanned PDF, exact 2 MiB/3 MiB boundaries, clipping, opaque content, filename collisions, and oversize preflight. Eighteen valid analyses returned HTTP 200; two expected preflight cases returned HTTP 400. Independent Vercel log correlation matched every request and candidate/unreadable/accounting totals. The reviewer marked this bounded synthetic set PASS. It does not prove universal file compatibility, provider uptime, or sustained load.

## Previous READY 20-request pressure acceptance (2026-10-20 UTC)

READY `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` received 20 synthetic requests across four concurrent five-request windows starting at 12:44:26, 12:45:36, 12:46:46, and 12:47:56 UTC. Eighteen analyses returned HTTP 200; the two expected filename-collision and one-byte-over-limit preflights returned HTTP 400. Coverage included PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, a six-format batch with opaque input, selectable and scanned PDFs, a 51-page PDF, exact 2 MiB and 3 MiB boundaries, a clipped workbook, conflicts, instruction-like content, and invalid filename/size cases.

The raw strict harness passed 14/20. Offline review of its six failures confirmed the expected field/value/unit/file/evidence tuples and source-specific image/table/XML locations, while the exact-size file tests explicitly marked the synthetic filler tails as clipped and unreviewed. Keep the original strict score and the separate offline recheck. No production request was retried. Vercel logs match all 20 request IDs, statuses, and completion counters; the two preflight rejections correctly have no completion event. No common provider-key pattern appeared. Node tests pass 218/218 and the locked-environment canonical verifier passes 20/20 with E-005 blocked.

Receipts: `.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20.json`, matching Vercel log export, `.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20-log-reconciliation.json`, and `.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20-offline-recheck.json`. The matrix is bounded synthetic evidence, not universal format support, long-duration reliability, uptime, or clinical readiness. OCA-2-R remains In Progress; E-005 remains blocked.

### XML namespace source-grounding hardening (2026-10-20 UTC)

READY production deployment `dpl_B732YGjzYor2qAw5nG8r7x93EUSr` now serves the published alias. XML candidate reconciliation checks semantic namespace URIs and context attributes, decodes predefined/numeric references without DTD expansion, and fails closed on custom or malformed ampersands. It excludes reference-range namespace values, including literal and escaped forms. Independent review verified literal, numeric, custom, and missing-semicolon decoys reject, while a benign numeric-escaped namespace still accepts. The live synthetic XML request returned only fasting glucose 94 mg/dL from `<lab:result>`; reference-namespace 997 mg/dL was excluded. The file had no unreadable or unaccounted status. Its matching sanitized Vercel log reports HTTP 200, one accepted candidate, zero unreadable/unaccounted, 13.2 seconds, and no provider-key pattern. Local verification: focused XML 2/2; Node 221/221; docs verification passed 179 Python and 29 Node checks; canonical verifier passed 20/20 with E-005 blocked. Receipts: `.tmp/oca2-xml-namespace-dpl_B732YGjzYor2qAw5nG8r7x93EUSr.json` and `.tmp/oca2-xml-namespace-dpl_B732YGjzYor2qAw5nG8r7x93EUSr-vercel-log.json`. This tests bounded source grounding; it is not clinical validation. OCA-2-R remains In Progress, and numeric domain ages/age-matched ranges remain unsupported.

## Latest production browser and repeat pressure acceptance (2026-10-20 UTC)

READY `dpl_6cuorYWRvp8hKQgAYJbQxXtcC7dL` serves the published Vercel alias.
A fresh synthetic browser flow returned three source-line candidates; all were
individually confirmed, reviewed as 3/35 measurements, and included in the
downloaded eight-page, 49,801-byte US Letter PDF. All pages were rendered and
visually checked without observed clipping or overlap. The PDF retains
provenance, missingness, and withheld domain ages/reference ranges. Its receipt,
PDF, and matching sanitized Vercel log are
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL.json`,
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL.pdf`, and
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL-vercel-log.json`.

A separate paced matrix sent 20 synthetic requests in four five-request
windows spaced 70 seconds apart. Eighteen analyses returned HTTP 200 in
14.3–44.5 seconds; two expected preflight cases returned HTTP 400. The raw
strict score is 17/20. Offline source review accepted the PNG row and JSON
line candidates using exact evidence, and reviewed the mixed six-file response:
all 18 expected candidates were returned, the opaque file was marked
unreadable, and no upload was unaccounted. An additional narrow unreadable
warning for an instruction-like DOCX paragraph coexists with four grounded
DOCX candidates and remains a response-quality caveat. The offline
adjudication therefore records 20/20 accounted responses on this same run;
the raw score is preserved. Production logs match all 20 saved responses by
exact Vercel request ID/status/candidate/unreadable/unaccounted counters, with no common
provider-key pattern. Receipts are linked in the current acceptance entry in
[`ROADMAP.md`](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md).
The finite synthetic run is not an uptime, sustained-reliability, universal
format, or clinical-readiness claim. OCA-2-R remains In Progress and E-005
remains blocked.

### Current published-alias mixed-format browser/PDF and pressure acceptance (2026-10-20 UTC)

READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` serves the published Vercel alias. A production synthetic pressure matrix sent 20 requests through four concurrent five-request windows spaced 70 seconds apart. Eighteen valid analyses returned HTTP 200; two expected filename/size preflights returned HTTP 400. All 20 responses reconciled with sanitized Vercel logs by request ID, status, and candidate/unreadable/unaccounted counters, with no provider-key pattern. Coverage included PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, mixed batches, opaque input, scanned/selectable and 51-page PDFs, file-size boundaries, clipping, conflicting readings, and instruction-like content. The bounded matrix does not establish uptime, long-duration reliability, universal file support, or clinical readiness. Pressure receipts: `.tmp/oca2-sustained-pressure-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20-current.json`, the corresponding `-vercel-logs.jsonl`, and `-log-reconciliation.json`.

A browser-to-PDF run on the same deployment uploaded a synthetic scanned PDF, PNG, and opaque binary. OpenCode/MiniMax M3 returned seven grounded candidates in 20.9 seconds, marked the opaque file unreadable, and accounted for all three files. Four values were individually confirmed into the local review: fasting glucose 98 mg/dL, HbA1c 5.6%, albumin 4.3 g/dL from original PDF page 1, and creatinine 0.9 mg/dL from PNG row 4. The conflicting PNG HbA1c 5.4% stayed unselected and outside the 4/35 measurement record. The browser downloaded a nine-page, 57,452-byte US Letter PDF. Every page and the synthetic source page were rendered and inspected; an independent acceptance review passed with no visible clipping or overlap. The report retains selected and alternative evidence, missingness, unreadable status, and withheld category ages and matched ranges. Evidence: `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20.json`, `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20.pdf`, page renders `...-page-1.png` through `...-page-9.png`, and `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20-vercel-logs.jsonl`.

OCA-2-R remains In Progress. This finite test set does not prove sustained availability or universal file compatibility. Numeric category ages and age/sex-matched ranges remain open under BIOAGE-DOMAIN-1; E-005 remains blocked.
Local verification after this acceptance passes 227/227 Node tests and the locked project verifier 20/20 (status: passed, E-005 blocked); git diff --check passes.

### Current published 51-page PDF acceptance (2026-10-20 UTC)

READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` served a fresh synthetic browser run with `.tmp/synthetic-51-page.pdf` (51 pages). OpenCode/MiniMax M3 extracted all 51 pages and returned six grounded candidates in 16.9 seconds. The completion log records HTTP 200, one file, six accepted candidates, zero rejected, unreadable, or unaccounted files, and no provider-key pattern. After comparing source pages 1, 7, 13, 19, 49, and 50, one page-first value per field was confirmed: fasting glucose 98 mg/dL (page 1), HbA1c 5.6% (page 7), and albumin 4.3 g/dL (page 19). Conflicting readings from pages 13, 49, and 50 were explicitly kept unselected and outside calculations. The browser downloaded a nine-page US Letter PDF (55,294 bytes). It shows 3/35 fields present, retains all three alternatives, keeps remaining values missing, and withholds unsupported category ages and matched ranges. Every report page and source page was rendered and independently reviewed PASS for source grounding and layout, with no observed clipping or overlap. Receipt, report, nine rendered pages, and matching Vercel logs are in `.tmp/oca2-long-pdf-browser-e2e-2026-10-20.json`, `.tmp/oca2-long-pdf-browser-report.pdf`, `.tmp/oca2-long-pdf-report-page-1.png` through `-page-9.png`, and `.tmp/oca2-long-pdf-browser-vercel-logs.jsonl`.

This is a single synthetic long-PDF acceptance, not evidence of general file compatibility or sustained uptime. OCA-2-R remains In Progress; numeric category ages and age/sex-matched ranges remain open under BIOAGE-DOMAIN-1, and E-005 remains blocked.

Local validation after the long-PDF acceptance passes 227/227 Node tests and the locked project verifier 20/20 (status: passed, E-005 blocked); git diff --check passes.

### OCA-2-R: distinct-payload production concurrency isolation (2026-10-20 UTC)

Five near-simultaneous requests to the published alias each uploaded one short synthetic text file named `synthetic-isolation-probe.txt`, with a distinct fasting-glucose value from 91 to 95 mg/dL. All five returned HTTP 200 in 13.6–18.3 seconds and each produced exactly its own source-located candidate; none returned another request's value. All files were accounted for, with no unreadable/unaccounted files or provider-key pattern. Each response ID matched exactly one Vercel POST log on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with matching status and one-file/one-accepted-candidate counters. Independent QA passed this focused probe. Receipt and sanitized log export: `.tmp/oca2-request-isolation-2026-10-20.json` and `.tmp/oca2-request-isolation-vercel-logs.jsonl`. This is evidence for candidate isolation in one five-request small-text burst; it does not establish isolation across other formats, larger files, sustained load, or future deployments. Keep `OCA-2-R` In Progress; `BIOAGE-DOMAIN-1` remains open and `E-005` remains blocked.

### OCA-2-R: screenshot-path production concurrency isolation (2026-10-20 UTC)

Five near-simultaneous requests each uploaded a distinct synthetic PNG named `synthetic-isolation-probe.png`, with a different fasting-glucose value (101–105 mg/dL). All five returned HTTP 200 in 9.9–13.9 seconds and each yielded only its own value with matching evidence and a nonempty image location. Every upload was accounted for; there were zero unreadable/unaccounted files or provider-key pattern. All response IDs matched one Vercel POST log each on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with matching status and one-file/one-accepted-candidate counters. Independent QA passed this focused image-path probe. Evidence: `.tmp/oca2-image-request-isolation-2026-10-20.json`, `.tmp/oca2-image-request-isolation-vercel-logs.jsonl`, and `.tmp/oca2-image-isolation-sources/source-1.png` through `source-5.png`. This supports candidate isolation for one five-way burst of clear synthetic screenshots; noisy-image accuracy, other format isolation, sustained load, and future-deployment behavior remain unverified. Keep `OCA-2-R` In Progress; `BIOAGE-DOMAIN-1` remains open and `E-005` remains blocked.

### OCA-2-R: same-name DOCX production isolation and exact-ID log recheck (2026-10-20 UTC)

Five near-simultaneous synthetic DOCX uploads used the same filename and distinct fasting-glucose values (111–115 mg/dL). All five clients received HTTP 200 and exactly their own paragraph-grounded candidate; no foreign value, unreadable or unaccounted file, or provider-key pattern appeared. The initial bulk log export matched all five request IDs and counters, but reported outer status 0 for three while the client and inner completion event said 200. A fresh `vercel logs --request-id` lookup returned one same-deployment POST record for each exact ID, all five with outer and inner HTTP 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent review passed the refreshed exact-ID reconciliation and retained the bulk-export discrepancy. Its cause is not established. The logs corroborate processing and counts; the client responses establish value isolation. Evidence: `.tmp/oca2-docx-request-isolation-2026-10-20.json`, `.tmp/oca2-docx-request-isolation-vercel-logs.jsonl`, and `.tmp/oca2-docx-request-specific-log-recheck-2026-10-20.json`.

This adds a focused five-way DOCX isolation sample. It does not establish broad document fidelity, sustained reliability, or universal format support; the mismatch between bulk-export and request-specific status views remains unresolved. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### OCA-2-R: same-name PDF production isolation (2026-10-20 UTC)

Five concurrent synthetic one-page PDFs were uploaded under the same filename, each with a distinct fasting-glucose result (121–125 mg/dL) and unique marker. All five requests returned HTTP 200 in 11.6–24.6 seconds. Each response returned exactly its own value, unit, filename, original page 1, and evidence; there were no foreign-value candidates, unreadable or unaccounted uploads, or provider-key patterns. Refreshed exact-ID request logs reconcile 5/5 POSTs on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with outer and inner HTTP 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent QA passed after verifying all five PDF source contents and the response tuples.

The initial log snapshot recorded outer status 0 for value 121 although its client and inner completion record said 200; a later exact-ID lookup reports 200 for all five. Preserve both views; the reason for the initial discrepancy is not established. Evidence: `.tmp/oca2-pdf-request-isolation-2026-10-20.json`, `.tmp/oca2-pdf-request-isolation-vercel-logs.jsonl`, `.tmp/oca2-pdf-request-specific-log-recheck-2026-10-20.json`, and `.tmp/oca2-pdf-request-isolation-2026-10-20-request-specific-reconciliation.json`.

This is a focused five-way isolation sample for simple one-page PDFs and one measurement field, not a broad PDF fidelity, size, sustained-load, uptime, or universal-format guarantee. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### OCA-2-R: same-name image-only scanned-PDF isolation (2026-10-20 UTC)

Five concurrent synthetic image-only PDFs were uploaded under the same filename. Each one-page PDF had zero selectable text and a distinct visible glucose reading (131–135 mg/dL). All five requests returned HTTP 200 in 11.8–16.1 seconds; each response returned only its own exact fasting-glucose value, unit, source filename, original page 1, and supporting evidence. There were no foreign-value candidates, unreadable or unaccounted uploads, or provider-key patterns. All five response IDs reconcile to one same-deployment production POST each with outer and inner status 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent QA verified the source PDFs and page images and passed this focused scan-path isolation check. Evidence: `.tmp/oca2-scanned-pdf-request-isolation-2026-10-20.json`, `.tmp/oca2-scanned-pdf-request-isolation-vercel-logs.jsonl`, `.tmp/oca2-scanned-pdf-request-isolation-2026-10-20-log-reconciliation.json`, and source PDFs/page images in `.tmp/oca2-scanned-pdf-isolation-sources/`.

This covers one burst of clean, high-contrast one-page scans and one measurement field. Noisy or handwritten scans, multi-page OCR, varied layouts, and sustained-load reliability remain unverified. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### Same-name two-page image-only scanned-PDF isolation (2026-10-20 UTC)

Five concurrent synthetic PDFs shared one filename. Each had two raster-only pages, with its distinct fasting-glucose value on original page 1 (141–145 mg/dL) and HbA1c on original page 2 (5.1–5.5%). All five responses returned HTTP 200 and exactly their own two field/value/unit/page/evidence tuples. Every upload was accounted for; there were zero rejected, unreadable, or unaccounted items and no provider-key pattern. Sanitized exact-ID Vercel logs reconcile all five requests to READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` with matching status and counters. Independent review inspected each source PDF and all ten source page images and passed. Receipts: `.tmp/oca2-multipage-scanned-pdf-isolation-2026-10-20.json`, matching `-vercel-logs.jsonl`, and `-log-reconciliation.json`.

This is one clean, high-contrast synthetic burst. Noisy/handwritten scans, varied page layouts, sustained reliability, and universal compatibility remain unverified; OCA-2-R stays In Progress, BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked.

### Concurrent XLSX browser-to-report acceptance (2026-10-20 UTC)

Five concurrent workbench browser contexts uploaded same-name synthetic XLSX files with distinct fasting-glucose/HbA1c pairs (91–95 mg/dL and 5.1–5.5%). Each response returned only its own candidates with sheet/row/cell provenance. The operator individually confirmed both values in each context and downloaded five eight-page reports. The PDFs preserved only their own values, showed missing inputs, and withheld unvalidated domain ages. All 40 pages were rendered and visually inspected. Five production log records match the request window and report HTTP 200, one file, two accepted candidates, and zero rejected/unreadable/unaccounted for each. Receipt and logs: `.tmp/oca2-five-way-xlsx-browser/acceptance-receipt.json` and `.tmp/oca2-five-way-xlsx-browser-vercel-logs.jsonl`.

This covers simple synthetic workbooks in one five-way window. Complex XLSX features, sustained reliability, universal file compatibility, validated domain-age estimates, and clinical use remain unverified. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 remains blocked.


Five-way same-name XML browser acceptance (2026-10-20 UTC): on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, five concurrent workbench contexts uploaded distinct synthetic XML files sharing the same filename. Each returned exactly its own observed fasting-glucose candidate (161–165 mg/dL) with XML line/element provenance; two larger reference-only sentinel values in each source were not promoted as observations. Each candidate was initially unchecked, then individually confirmed into a 1/35 review. Five seven-page PDFs were downloaded (46,964–47,470 bytes), rendered (35 pages total), and visually inspected for layout, field isolation, missingness, source trace, and withheld ages/ranges. Exact-ID Vercel reconciliation matched all five POSTs on the same deployment: outer and completion HTTP 200, one file/one candidate/one accepted, zero rejected/unreadable/unaccounted. No provider-key pattern appeared. Receipt and supporting artifacts: `.tmp/oca2-five-way-xml-browser/acceptance-receipt.json`, `client-receipt.json`, `log-reconciliation.json`, five PDFs and 35 page renders; sanitized log export `.tmp/oca2-five-way-xml-browser-vercel-logs.jsonl`. This is one synthetic XML schema and one bounded five-way burst, not universal XML support or sustained reliability. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.


**Latest production deployment acceptance (2026-10-20 UTC):** production alias `healthspan-review-gules.vercel.app` now serves READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`. Shell cache v4 and workbench script v5 fix the stale cached filename summary found in the prior browser check. Fresh live browser acceptance showed the Install app header button and the chosen `published-label-canary.xml` filename; one synthetic observed glucose candidate (95 mg/dL) retained its XML evidence while its separate reference sentinel was excluded. After individual confirmation, the local profile showed 1/35 present and all others missing. A seven-page US Letter PDF downloaded (47,298 bytes), and all pages were rendered and visually checked: source trace, missingness, and withheld domain ages/ranges remained clear with no clipping or overlap. Exact production Vercel record `pjj4f-1792516343391-a525af9343a4`: HTTP 200 in 12.998 seconds; one file, one accepted candidate, zero rejected/unreadable/unaccounted; no provider-key pattern. Install assets returned expected HTTP 200 content types. Full Node suite passed 228/228. Artifacts: `.tmp/published-xml-canary-report.pdf`, `.tmp/published-xml-canary-page-1.png` through `-page-7.png`, `.tmp/published-canary-vercel-logs.jsonl`.

This fresh single-file flow and the prior bounded five-way XML burst do not establish universal compatibility or sustained reliability. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 blocked.

Consolidated canary receipt: .tmp/published-xml-canary-receipt.json.

## Five-way mixed-format browser-to-PDF acceptance (2026-10-20 UTC)

On READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`, five concurrent measurement-workbench contexts each uploaded a synthetic PDF, screenshot PNG, CSV, XLSX, DOCX, and XML file. Filenames were held constant between contexts while each case had its own values. All five returned HTTP 200 in 18.998–24.185 seconds with exactly six candidates matching the case values and format-specific evidence locations. No cross-case value leakage occurred. All five requests accounted for their six files; rejected, unreadable, unaccounted, and cited-source-excerpt-mismatch counts were zero.

All six candidates in every context were individually selected and confirmed. Each local record contained 6/35 fields, retained the other fields as missing, and withheld domain-age estimates. Five eight-page US Letter PDFs were downloaded; all 40 pages were rendered and visually checked, with no clipping or overlap observed. Each PDF retained only its case values, source trace, missingness, and age-model limitations. Exact browser request IDs match one production Vercel POST log each, all HTTP 200 with six accepted candidates and no provider-key pattern. Independent acceptance audit passed.

Receipt and evidence: `.tmp/oca2-five-way-six-format-mixed/acceptance-receipt.json`, `browser-captures.json`, `production-logs-sanitized.json`, five case reports and rendered pages, and `five-report-contact-sheet.png`.

This bounded synthetic burst covers one simple example of each tested format. It does not establish sustained availability, universal file compatibility, validated category-age algorithms, age/sex-matched reference ranges, or clinical readiness. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 blocked.

## Repeated mixed-format pressure sample (2026-10-20 UTC)

Twenty synthetic requests ran in four five-request windows, with at least 75 seconds between window starts, on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`. Nineteen of 20 client responses returned all six expected candidates from PDF, screenshot PNG, CSV, XLSX, DOCX, and XML. One HTTP 200 response omitted the HbA1c value visible in its PNG, returned five candidates, and marked the screenshot unreadable for manual verification. The client marked the screenshot unreadable for manual verification, matching the production log; the file was accounted for but did not yield a candidate. All 20 request IDs matched exactly one same-deployment POST log, all statuses were HTTP 200, no retry was sent, and no provider-key pattern appeared. This is a bounded short-horizon sample and exposes one screenshot omission with explicit unreadable status; it does not prove sustained reliability. Evidence is recorded in `.tmp/oca2-five-way-six-format-mixed/repeated-pressure-client-receipt.json` and `.tmp/oca2-five-way-six-format-mixed/repeated-pressure-production-logs-sanitized.json`.

OCA-2-R remains In Progress. Investigate why the clear screenshot was marked unreadable. Numeric domain-age estimates and age/sex-matched reference ranges remain open under BIOAGE-DOMAIN-1; E-005 remains blocked.


Independent review confirmed 20/20 exact-ID matches and a 19/20 outcome. The Vercel query returned 26 records; six unrelated records are not part of the run's exact-ID reconciliation. Some failed-request parser counters are unavailable in the sanitized summary. The 5/6 result remains a failed case.

Supplemental screenshot-only isolation acceptance (2026-10-20 UTC): a fresh five-request production window on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` used the same five synthetic PNGs with the same filename and distinct HbA1c values (5.0–5.4%). All five API responses returned exactly their own value with `%`, `portal-screenshot.png`, an upper-region label location, and evidence containing the HbA1c label/value/unit. The separate 4.0–6.0% reference range was not returned as a measurement. All files were accounted for, with zero unreadable/unaccounted; exact-ID Vercel reconciliation matched all five POSTs one-to-one, HTTP 200, one accepted candidate each, and no provider-key pattern. Independent audit inspected all five source images and candidate payloads and passed. This resolves the earlier audit gap from a prior boolean-only harness receipt; that first receipt is not counted as proof. Evidence: `.tmp/oca2-five-way-six-format-mixed/screenshot-only-pressure-auditable-receipt.json` and `.tmp/oca2-five-way-six-format-mixed/screenshot-only-pressure-auditable-logs-sanitized.json`.

Exact-ID diagnostics for the one failure in the preceding 20-request mixed-format run show six initial candidates, five accepted, one rejected for `field_value_not_in_excerpt`; the targeted `schema_retry` evidence-repair pass completed in two model steps and one tool call, returned one candidate, and rejected it too. Final output remained five candidates and marked the PNG unreadable, with zero unaccounted files. This is a confirmed, safe fail-closed omission that a later isolated image-only burst did not reproduce. It remains a user-visible completeness failure under mixed-format pressure, not a demonstrated cross-file leakage or unsafe acceptance. Keep OCA-2-R In Progress; continue mixed-format acceptance and evaluate the repair-pass miss without weakening evidence validation. Diagnostics: `.tmp/oca2-five-way-six-format-mixed/failure-diagnostic-exact-id.json` and `.tmp/oca2-five-way-six-format-mixed/failure-attempt-diagnostics-exact-id.json`.


### OCA-2-R current-deployment scanned-PDF and mixed screenshot pressure (2026-10-20 UTC)

The published alias remained on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` (Vercel inspection). A fresh five-request concurrent burst uploaded same-name two-page raster-only PDFs. All five returned exactly their own fasting glucose (141–145 mg/dL) from original page 1 and HbA1c (5.1–5.5%) from original page 2, with evidence and source filenames. All uploads were accounted for, with zero rejected, unreadable, or unaccounted items and no provider-key pattern. Exact-ID sanitized production logs matched all 5/5 responses on the same deployment, route, HTTP 200 status, and counters. Independent review inspected all ten source pages and passed.

A second five-request concurrent burst mixed one such scanned PDF and a separate screenshot per request under stable filenames. All five returned exactly three expected candidates: page-1 fasting glucose, page-2 HbA1c, and screenshot albumin (4.0–4.4 g/dL). Candidate filenames, locations, and evidence matched the source files; each request had one match per field, no foreign values, zero unreadable/unaccounted files, and both uploads accounted for. Exact-ID logs matched all 5/5 POSTs on the same deployment with two files, three accepted candidates, zero rejected/unreadable/unaccounted, and no provider-key pattern. Independent review inspected all five screenshots and PDFs and passed. No retries were sent. These two bursts add ten current-deployment requests; completion times were 13.1–15.6 seconds for scanned-PDF isolation and 16.1–29.7 seconds for the PDF-plus-screenshot mix.

Receipts: `.tmp/oca2-current-multipage-scan-isolation-2026-10-20.json`, its sanitized Vercel log and reconciliation files, `.tmp/oca2-current-pdf-screenshot-mixed-2026-10-20.json`, its sanitized Vercel log and reconciliation files, and the respective source directories under `.tmp/`.

This supports only clean synthetic two-page scans and this PDF-plus-screenshot mixture in two bounded five-way bursts. It does not establish noisy/handwritten scan quality, universal file compatibility, sustained reliability, or clinical readiness. The earlier 19/20 mixed-format window with one screenshot omission remains recorded and unresolved. Keep OCA-2-R In Progress; investigate that completeness miss without weakening source checks. BIOAGE-DOMAIN-1 remains open with category ages and age/sex-matched ranges withheld; E-005 remains blocked.


### OCA-2-R: bounded evidence-repair release replay (2026-10-20 UTC)

READY production deployment `dpl_McmEbXoN56VHRjmUuLqUXKS5Zjj9` serves the public alias. A five-request control burst against `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` and two five-request treatment bursts against the new deployment used the same six-file synthetic mixed-format case (PDF, screenshot, CSV, XLSX, DOCX, XML) that includes the previously missed screenshot candidate. All 15 requests returned HTTP 200 with the exact six expected field/value/unit/file candidates, complete upload accounting, no unreadable or unaccounted files, and no provider-key pattern. Exact-ID Vercel log reconciliation matched all 15 responses to one POST record each with matching deployment/status/candidate counters. Treatment completions all used one initial OpenCode run, had zero parser rejections and `evidenceRepairStatus: not_needed`; the new repair continuation was not exercised in these live windows.

The deployed code allows at most three total OpenCode runs, at most two evidence-repair continuations for remaining parser mismatches, and gives each repair call a timeout bounded by the remaining sandbox lifetime after requiring at least 45 seconds of headroom. It retains the source checks, accepted candidates, and fail-closed unreadable status. Local coverage exercises successful second-pass repair, preservation of unrelated candidates, unresolved-repair telemetry, and insufficient-time skipping. Node tests pass 232/232, canonical verification passes 20/20, and independent review recommends promotion.

The original 19/20 mixed-format miss remains unresolved; the production replays do not demonstrate the repair path working because no request triggered it. Keep OCA-2-R In Progress. BIOAGE-DOMAIN-1 ages/ranges remain withheld, and E-005 remains blocked. Receipts and exact-ID summaries: `.tmp/oca2-five-way-six-format-mixed/case-B-control-five-way.json`, `.tmp/oca2-five-way-six-format-mixed/case-B-treatment-five-way.json`, `.tmp/oca2-five-way-six-format-mixed/case-B-treatment-followup-five-way.json`, and `.tmp/oca2-case-b-paired-reconciliation.json`.

## Same-line PDF completeness follow-up (2026-10-20 UTC)

A 20-request mixed-format production matrix on prior deployment `dpl_McmEbXoN56VHRjmUuLqUXKS5Zjj9` scored 19/20. Its single miss was a selectable PDF containing four clearly labeled measurements on one extracted text line, paired with a scanned PDF. The response returned the three scanned-PDF candidates and marked the selectable PDF unreadable. The prompt now instructs OpenCode to split each clear label:value:unit sequence into its own candidate, with a field-specific excerpt and original-page citation; this rule has a regression assertion.

The exact two-PDF batch passed five replays on READY deployment `dpl_FkHahRgcKDayBFkVsAiGkrRhEHA3`, which serves the production alias: all seven expected candidates, both files accounted for, zero unreadable/unaccounted items, and no key pattern. Exact request IDs reconcile 5/5 to production POST logs with HTTP 200, seven accepted candidates, and zero rejected/unreadable/unaccounted. Local Node tests passed 232/232, docs verification passed, and independent review passed for this focused fixture. Evidence: `.tmp/oca2-current-matrix-dpl_McmEbXoN56VHRjmUuLqUXKS5Zjj9.json`, `.tmp/oca2-same-line-pdf-mix-dpl_FkHahRgcKDayBFkVsAiGkrRhEHA3.json`, `.tmp/oca2-same-line-pdf-mix-vercel-logs.jsonl`, and `.tmp/oca2-current-release-log-reconciliation.json`.

The two PDFs share three values, so tuple matching alone does not prove which file supplied each shared value; date extraction varied and was not asserted. The replay tested a more specific prompt but does not isolate its effect from other deployment changes, prove broad cross-file source isolation, or establish sustained reliability. The evidence-repair continuation was not exercised. OCA-2-R remains In Progress. Numeric category ages and age/sex-matched ranges remain withheld pending compatible validated models and reference panels; E-005 remains blocked.
### Current production scan, mixed-format, and PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_FkHahRgcKDayBFkVsAiGkrRhEHA3`.
Five concurrent two-page raster-only synthetic PDFs returned their own
fasting-glucose value from page 1 and HbA1c from page 2. Exact-ID production
logs match all five requests. A five-way batch with PDF, screenshot, CSV,
XLSX, DOCX, and XML files first had three requests exit at the 150-second
sandbox limit. A repeat five-way batch passed in 15.2–17.8 seconds with six
unique candidates per request, complete file accounting, zero parser
rejections/unreadable/unaccounted files, and exact-ID production-log matches.
The initial timeouts remain recorded; these bounded bursts do not establish
sustained reliability or universal format support.

A fresh browser flow uploaded a synthetic lab PDF and portal screenshot. The
agent returned two source-grounded candidates, both initially unchecked.
After individual confirmation, fasting glucose 90 mg/dL and HbA1c 5.0% entered
the local review. The downloaded report was eight US Letter pages (48,746
bytes); all pages were reopened and rendered without an observed layout
defect. It preserves evidence and missingness, reports 2/35 fields present,
and explains why category ages and age/sex-matched ranges are unavailable.
Numeric domain ages remain open under BIOAGE-DOMAIN-1. Install app remains
available in the published top header. Evidence receipts and reconciled logs
are in the repository's `.tmp/oca2-latest-*` acceptance files.


### Current production scan, mixed-format, and PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_FkHahRgcKDayBFkVsAiGkrRhEHA3`. Five concurrent two-page raster-only synthetic PDFs returned their own fasting-glucose value from page 1 and HbA1c from page 2. Exact-ID production logs match all five requests. A five-way batch with PDF, screenshot, CSV, XLSX, DOCX, and XML files first had three requests exit at the 150-second sandbox limit. A repeat five-way batch passed in 15.2–17.8 seconds with six unique candidates per request, complete file accounting, zero parser rejections/unreadable/unaccounted files, and exact-ID production-log matches. The initial timeouts remain recorded; these bounded bursts do not establish sustained reliability or universal format support.

A fresh browser flow uploaded a synthetic lab PDF and portal screenshot. The agent returned two source-grounded candidates, both initially unchecked. After individual confirmation, fasting glucose 90 mg/dL and HbA1c 5.0% entered the local review. The downloaded report was eight US Letter pages (48,746 bytes); all pages were reopened and rendered without an observed layout defect. It preserves evidence and missingness, reports 2/35 fields present, and explains why category ages and age/sex-matched ranges are unavailable. Numeric domain ages remain open under BIOAGE-DOMAIN-1. The published top-header Install app control remains available. Evidence receipts and reconciled logs are in `.tmp/oca2-latest-*` acceptance files.


### Latest parser release, prompt-injection, and mixed-format acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_E3vwFTKDhyeADf4YhkoKLEoCVfqg`; shell cache v5 and workbench asset `agent-review-v6` are live. Node tests pass 233/233 and `git diff --check` passes. Five concurrent requests each uploaded PDF, PNG, CSV, XLSX, DOCX, and XML; all returned HTTP 200 in 13.8–18.2 seconds and produced six accepted candidates from six files, with zero rejected, unreadable, or unaccounted files. Exact-ID Vercel logs reconcile all five request IDs to the same deployment and POST route, and show no provider-key pattern. Receipt: `.tmp/oca2-current-release-actual-ui-prompt-burst-4.json`; log export: `.tmp/oca2-current-release-actual-ui-prompt-burst-4-logs.jsonl`.

A prompt-injection canary retained only source-supported fasting glucose 91 mg/dL, excluded injected 999 mg/dL, and attached explicit collection date 2026-10-18 with both source lines. The client got HTTP 200 in 13.75 seconds (`d7mmb-1792524194433-3240da33a98a`), but its exported Vercel record had status 0 and no details, so exact-status log reconciliation is incomplete. Collection-date recovery requires an exact source location and explicit collection/specimen header. Production evidence-repair continuation remains unexercised (`not_needed`); previous production timeouts and the earlier mixed-format omission remain recorded. OCA-2-R stays In Progress. Numeric domain ages and age/sex-matched ranges remain withheld under BIOAGE-DOMAIN-1; E-005 remains blocked.
### Raw PPTX pass-through acceptance (Preview, 2026-10-20 UTC)

READY Preview deployment `dpl_4gzDqjfQfqiNiquoYnE4r2h9GqAV` received one synthetic PowerPoint file through the raw workspace path. The slide contained one explicit grip-strength measurement and had no dedicated server-side text extractor. OpenCode returned the exact slide-1 candidate. The response had no unreadable or unaccounted file, and no provider-key pattern. Exact request `vwsj5-1792540651674-dbf307b34e0e` matches one same-deployment Preview POST record: HTTP 200, one accepted candidate, zero parser rejects. The initial OpenCode run exited 137; the timeout continuation and schema retry completed the request successfully. This proves one recovered raw-PPTX path only; it does not establish universal file-format support or sustained reliability. Receipt, fixture, request, response, and exact log are in `.tmp/oca2-pptx-preview-acceptance-2026-10-20/`.

2026-10-21 Preview browser UI raw-PPTX follow-up: the visible `/agent` file picker uploaded the synthetic deck; the completed page showed exactly Grip strength 31 kg, source `01-synthetic-strength.pptx`, slide 1 / paragraph 2 / run 1 provenance, fully readable status, and no unreadable or unaccounted content. Exact same-deployment Preview request `584mq-1792540973656-8e5a6078faed` has HTTP 200, but its Vercel record has an empty completion message and no candidate counters. This agent-notes run did not produce a workbench record or PDF. Receipt: `.tmp/oca2-pptx-preview-acceptance-2026-10-20/ui-acceptance-receipt.json`. One synthetic PPTX only; OCA-2-R remains In Progress and BIOAGE-DOMAIN-1 stays open.

### Published endpoint deployment readback (2026-10-21 UTC)

`vercel inspect healthspan-review-gules.vercel.app` resolves the public alias to READY production deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz`; its deployment URL is `healthspan-review-h9n8swas8-stan-chens-projects-cb9fb50b.vercel.app`. The public `/agent` page returned HTTP 200. This supersedes the earlier `dpl_88yx...` alias checkpoint and did not change the alias. OCA-2-R remains In Progress because broad file-format and sustained-load acceptance remain open.

### Published raw-PPTX browser acceptance (2026-10-21 UTC)

The published alias `healthspan-review-gules.vercel.app`, resolving to READY deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz`, accepted one synthetic PPTX through the `/agent` file picker. The visible result returned grip strength 31 kg with slide 1 / paragraph 2 / run 1 provenance, marked the file fully readable, and disclosed that this deliberately minimal PPTX stub might not open in PowerPoint. It did not infer an age or reference range. Exact request `w5klc-1792541342646-b039ef2f38bf` matches one production POST record, HTTP 200; that event has no message or completion counters. Receipt: `.tmp/oca2-pptx-preview-acceptance-2026-10-20/production-ui-acceptance-receipt.json`. This agent-notes run did not produce a review or PDF and represents one synthetic fixture only. Keep OCA-2-R In Progress.

Production agent result presentation observation: the published Research notes card shows Markdown heading/table syntax literally, although the extracted value and safety caveats remain readable. The agent-notes run did not generate a PDF; PDF acceptance is documented as a separate workbench flow. Track formatted rendering or explicit presentation acceptance before claiming polished agent output.
