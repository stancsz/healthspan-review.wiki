# PDF page-level measurement coverage guard

**Checkpoint:** 2026-10-21 UTC  
**Production:** READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`  
**Alias:** https://healthspan-review-gules.vercel.app  
**OCA-2-R:** In Progress

## Final-release paced matrix update

READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` is the current alias deployment. Its paced 20-request matrix covered text/structured, Office/document, image, six-page PDF, and miscellaneous text cohorts. All 20 returned HTTP 200. All 120 expected tuples passed independent exact field/value/unit/file, evidence-label/value/unit, and source-locator checks; every file was accounted for, all 20 IDs reconcile to exactly one same-deployment POST and completion event, and no provider-key pattern appeared. Strict warning-free acceptance was 18/20: A/B/C/E passed 4/4; PDF D passed 2/4. Both PDF nonpasses returned all six exact candidates but retained an unreadable warning, so they remain nonpasses. The six-page single replay returned six page-cited candidates and four OCR disagreement notes without an incomplete warning. The live omitted-page branch was not triggered.

The full Node suite passes 287/287. After this live matrix, the local detector received a final refinement: a measured result line that also contains a reference range still triggers the missing-page completeness check, while a range-only line remains excluded. Focused coverage regressions pass 3/3. This final refinement is not deployed because Vercel rejected the subsequent deploy at the `api-deployments-free-per-day` limit (>100 deployments; retry in 24 hours); no retry was made. The alias remains on READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`, which contains the earlier page-level guard and `agent-review-v10` UI copy.

Next: after the Vercel cap allows deployment, publish the final range-line refinement and run a targeted live omitted-page PDF case. The paced matrix is complete as recorded above. OCA-2-R remains In Progress; live 429/fallback behavior, numeric domain ages, matched age/sex ranges, and E-005 remain open. No clinical or production readiness is implied.

The preceding production pressure run exposed a PDF page with measurement-like source text but no candidate or page-specific completeness note. A page 2 unreadable warning accounted for the file as a whole and hid the independent page 4 omission.

After extraction, OCR recovery, visual transcription, and evidence repair, the server now scans prepared PDF page text for a canonical measurement label, a number, and a supported unit. If there is no validated candidate for that exact field on the same original page and no page-specific unreadable/manual-review note, the response adds a `reviewIncomplete` reason naming the page and field. Reference-range lines are excluded. The guard never creates a candidate or infers a measurement. Workbench copy now describes a completeness check without attributing every warning to the agent step limit; the asset key is `agent-review-v10`.

Local suite: 287/287. Regressions cover a missing page/value, exact field/page coverage, candidates on another page, an already flagged page, and reference-range-only text. `git diff --check` passes.

The latest release is READY and serves the alias. A six-page synthetic scanned/selectable PDF returned six exact page-cited candidates, with four OCR disagreement notes and zero unreadable, incomplete, or unaccounted files. Request `fk4fq-1792574481622-392e1517de3b` reconciles to a production HTTP 200 POST log on `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`. The complete replay did not exercise a live missing-page warning; that behavior is regression-tested. The pre-fix `dpl_HosBymtNDcFWjgBvzZeTrKQztcFG` matrix passed 19/20 under an independent source/page oracle and identified the omission.

The fix does not close OCA-2-R. Repeat paced cross-format acceptance on the final release with strict independent source/page checks and same-deployment log reconciliation. Live 429 retry and structured-output fallback remain untested. Category ages and matched age/sex ranges remain unavailable; E-005 remains blocked. Synthetic engineering checks do not establish clinical or production readiness.
