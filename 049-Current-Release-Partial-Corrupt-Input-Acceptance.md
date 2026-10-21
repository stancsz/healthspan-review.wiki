# Published mixed readable and unreadable input acceptance — 2026-10-21

## Result

One synthetic mixed-file request was sent to the published `/api/opencode-agent` endpoint on READY deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`. It contained:

- `source-labs.csv`: fasting glucose 98 mg/dL on line 2 and a reference interval on line 3.
- `broken-report.pdf`: a deliberately invalid PDF stub.
- `opaque-binary.bin`: a nine-byte non-text fixture.

The endpoint returned HTTP 200 in 23.0 seconds and one source-grounded candidate: fasting glucose 98 mg/dL from `source-labs.csv`, line 2. It did not return the reference interval. Both the corrupt PDF and opaque binary were explicitly reported unreadable; no file was unaccounted for and no OpenRouter key pattern appeared in the response. The candidate has an empty uncertainty note.

The response request ID was `pdx1::iad1::9rff9-1792579703469-bf49f88a2b3c`. A Vercel lookup scoped to the exact deployment returned one matching production POST/completion log (`9rff9-1792579703469-bf49f88a2b3c`): HTTP 200, 3 input files, 1 accepted candidate, 0 rejected, 2 unreadable, 0 unaccounted, and agent exit 0. Log receipt: `.tmp/oca2-current-release-partial-corrupt-2026-10-21/vercel-log-reconciliation.json`.

## Scope and limits

This is one mixed-failure acceptance check, not a broad file-format or sustained-reliability result. The earlier 20-request matrix still yields 7/20 fully clear requests after candidate-level uncertainty is counted; 45 candidates had review notes across 13 requests. Local PDF coverage corrections remain undeployed due the deployment cap. Repeat the targeted omitted-page PDF case and then the paced cross-format matrix after deployment is available. Keep OCA-2-R In Progress, age-estimate/reference evidence gates open, and do not infer clinical or production readiness.

Full client receipt and sanitized log summary: `.tmp/oca2-current-release-partial-corrupt-2026-10-21/`.

## Historical matrix log-retention check

An independent audit could not recalculate the earlier 20-request matrix's same-deployment log matches because only its summary had been retained. A scoped Vercel CLI query for that window returned two newer records and no matrix IDs; the runtime-log connector returned 403 for team access. The previously saved 20/20 reconciliation remains a summary assertion, not independently reproducible raw-log evidence. This current mixed-file request has a separate exact-ID log receipt above. Future matrix runs should preserve sanitized per-request server logs.
