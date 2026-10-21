# Production matrix harness hardening — 2026-10-21

## Findings and changes

The next-run temporary matrix harness was not safe to reuse unchanged. It named a stale deployment (`dpl_5i3SgJR9s26nhGS2oVSe812orBoz`) while sending to the current public alias, ignored candidate-level uncertainty and `reviewIncomplete` in its strict result, excluded `reviewIncomplete` from file accounting, and expected TIFFs to be unreadable even though the latest production matrix returned all image candidates with review notes. Its source check required a value excerpt but did not independently anchor field labels and source locations. It also saved no exact-ID log records.

The durable harness is now in `scripts/acceptance/production-matrix/`:

- It requires `HEALTHSPAN_DEPLOYMENT_ID` and checks that `vercel inspect` reports the same READY production deployment on the public alias before sending requests.
- Its strict lane requires exact tuples, field/value/unit evidence anchors, format-specific source locations (including original PDF page), complete file accounting, no unreadable or review-incomplete files, no candidate uncertainty, and no provider-key pattern.
- Its safe-handling lane accepts only source-grounded returned candidates when any omitted expected tuple belongs to a file explicitly marked unreadable or review-incomplete. Uncertainty notes remain visible in the receipt.
- It retains one sanitized server-log record per client request and requires a unique exact-ID POST/completion on the expected deployment with matching status and counters.
- `tests/production_matrix_quality.test.cjs` covers strict versus safely flagged results, missing-file handling, label/unit/location mismatches, PDF page citations, and key-pattern rejection.

The harness checks passed 8/8 predicate cases. The alias verifier and exact-ID collector also passed against the current READY release and the recent mixed-readable/unreadable production request. No 20-request matrix was run during this harness change. The prior matrix remains 20/20 HTTP 200 and 120/120 expected tuples, but its raw logs are no longer available and only 7/20 requests were fully clear after candidate-level uncertainty was counted. The current deployment cap still gates the next release. After a deploy is permitted, run the targeted omitted-page PDF check and then this paced matrix. OCA-2-R remains In Progress; this harness does not establish broad reliability or clinical readiness.
