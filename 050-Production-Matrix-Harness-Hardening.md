# Production matrix harness hardening — 2026-10-21

## Purpose

The previous temporary matrix runner was unsafe to reuse. It targeted an old deployment ID while posting to the current alias, omitted candidate-level uncertainty and `reviewIncomplete` from strict grading, did not preserve exact-ID logs, and had weak source/location checks. Earlier audit work also found that historical matrix log summaries cannot be independently recalculated because raw per-request logs were not retained.

## Current harness

The durable runner is in `scripts/acceptance/production-matrix/`.

- Requires the exact production deployment ID and verifies that the public alias resolves to that READY production deployment before posting.
- Strict grading requires exact expected tuples, complete upload accounting, no unreadable/incomplete files, no candidate uncertainty, no key-pattern exposure, and evidence tying the field to its value and immediately following full unit on the same excerpt line.
- Reference/range-labeled evidence is not accepted as a measured result.
- Image sources require a numbered region, row, or frame, or coordinates. Text locators use whole-number boundaries; RTF and ODT fallbacks cannot pass with a bare paragraph label.
- Safe partial handling is scored separately. An omitted expected value is allowed only when its file is explicitly unreadable or review-incomplete, and all returned candidates remain source-grounded.
- Exact-ID server-log reconciliation requires one same-deployment POST and exactly one completion event per request, matching HTTP status and file/candidate/status counters, zero agent exit code, zero parser rejections, and no provider-key pattern.
- The matrix reports overall success only when all 20 requests have unique IDs, all 20 pass strict grading, and the complete log reconciliation passes. A failed gate preserves the receipt and returns a nonzero process exit.
- Every run writes to a unique receipt directory.

## Verification and limits

The targeted grading/log suite passes 18/18 tests. The full Node suite passes 308/308; `verify_docs.py`, `verify_project.py`, and `git diff --check` pass. The independent read-only auditor confirmed the final predicate corrections. No 20-request production matrix was sent during this harness repair.

The previous live matrix remains 20/20 HTTP 200 and 120/120 exact tuples with complete file accounting, but only 7/20 requests were fully clear after candidate-level uncertainty was counted. Its raw logs are unavailable for independent recalculation. After Vercel deployment capacity is available, publish the pending PDF page-coverage fixes, run the targeted omitted-page PDF case, then run the paced matrix and retain sanitized per-request logs. The same-release browser Blob save/render, numeric domain ages and age/sex-matched reference ranges, and E-005 remain open. OCA-2-R stays In Progress. These synthetic engineering checks do not establish clinical or production readiness.

## Fresh current-alias acceptance — 2026-10-21 UTC

The durable matrix ran 20 paced synthetic requests against the current READY production alias. All 20 returned HTTP 200; all uploads were accounted for; request IDs were unique; and no key pattern appeared. The first in-run grade was 0/20 strict because it did not yet handle HTML table separators, structured JSON/XML, multiline YAML, or delayed log ingestion. A corrected offline regrade, using the saved client response and refreshed logs without resending any model requests, scored 7/20 strict and 15/20 safe. Cohort A passed strict 4/4; B passed strict 3/4 and safe handling 4/4; C passed safe handling 0/4 because generic visible-region locators were not specific enough and visual review warnings remained; D passed safe handling 4/4 with all six page-cited tuples but four OCR verification notes each; E passed safe handling 3/4. Twelve requests carried 54 candidate uncertainty notes, and one Office request had unreadable/incomplete status.

The initial exact-ID log scrape ran before the final Vercel record was available. A delayed refresh after the 15-second ingestion wait reconciled 20/20 unique IDs to same-deployment POST/completion records with matching statuses/counters, zero final parser rejections, and no provider-key pattern. The original receipt and corrected regrade are under `.tmp/oca2-production-stress-dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z-2026-10-21-2026-10-21T11-10-56-543Z-62492/`. Overall acceptance remains false because only 7/20 were strict and the image cohort lacks precise locators. Keep OCA-2-R In Progress; deploy the pending PDF page-coverage change after quota clears, exercise the omitted-page case, improve or preserve image-location uncertainty, and run another matrix on the updated release. Browser Blob save/render, defensible domain ages and matched ranges, and E-005 remain open. These tests do not establish clinical or production readiness.

## Independent-oracle limitation — 2026-10-21 UTC

A read-only acceptance review found that the offline grader checks model-returned excerpts against expected tuple text and checks locations against predefined patterns, but does not validate either against the actual uploaded fixture bytes. Therefore, the recorded 7/20 strict and 15/20 safe-handling scores are useful tuple/telemetry results, but are not independent proofs that each response excerpt and location matches its uploaded source. Future matrix grades must add fixture-byte and location reconciliation before claiming source-grounded acceptance. The 314/314 full Node suite, docs verifier, Python project verifier, and whitespace check pass; these results do not close the source-oracle gap. OCA-2-R remains In Progress. No clinical or production readiness conclusion follows.

## Fixture-grounded production rerun — 2026-10-21 UTC

The runner now reads and hashes the exact fixture bytes it uploads, extracts text/Office/PDF/image OCR segments from those bytes, and checks each returned field/value/unit excerpt and citation against the corresponding source segments. JSON/XML/YAML objects and blocks are reconciled through source-derived measurement lines. RTF `\par` markers preserve paragraph numbers; bounded ZIP inflation checks actual output size; and negative/unavailable/unmeasured status phrases cannot ground a candidate. The independent reviewer found no remaining issue in the tested source predicates. Focused oracle tests pass 48/48; the full Node suite passes 338/338.

A fresh 20-request paced matrix on READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` returned HTTP 200 and six candidates per request. Exact-hash offline regrade scored 5/20 strict and 6/20 safe handling: A 3/4 strict; B 2/4; C/D/E 0/4. Six requests had exact grounded tuples. Twelve requests carried 47 candidate uncertainty notes. Generic image-region citations, scanned-PDF OCR disagreement, and document paragraph-location errors remained nonpasses. Exact-ID logs reconciled 20/20 unique requests to one same-deployment POST/completion each, with matching counters, zero final parser rejections, and no provider-key pattern. Receipt and offline regrade: `.tmp/oca2-production-stress-dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z-2026-10-21-2026-10-21T11-54-44-606Z-11652/`.

The published browser returned a useful source-grounded summary for the synthetic TSV. A clearly labeled synthetic JSON measurement packet returned 18 candidates and marked the file unreadable; the workbench/PDF confirmation and downloaded PDF render were not verified in this browser run. Keep OCA-2-R In Progress. The next gates are source-location reliability across images/documents, same-release workbench handoff and PDF download/render, defensible category-age/reference evidence, and E-005. These synthetic checks do not establish clinical or production readiness.
