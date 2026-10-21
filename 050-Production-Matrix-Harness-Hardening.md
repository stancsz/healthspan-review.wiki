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
