# Production 45 MP current/prior image acceptance

**Status:** partial result; OCA-2-R remains In Progress.

On 2026-10-21 UTC, the published `/agent` workflow uploaded six synthetic 3000 × 2500 images (45 megapixels total) to READY deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`. The request returned HTTP 200 after 231.3 seconds. Exact request ID `kl2qz-1792584888814-ad155c208052` reconciles to the same-deployment runtime log.

OpenCode on MiniMax M3 returned 70 candidates, all 70 rejected because their excerpts did not match the cited image source. Independent OCR recovered 18 source-checked candidates from 23 labeled numeric OCR lines; one additional OCR value was rejected as ambiguous or out of bounds. All six source files remained marked unreadable, although each image OCR preparation reported ready. The handoff exposed the candidate list, and the workbench reached a local PDF-ready state after explicit confirmation.

The PDF link for this run was not verified as a saved artifact. Chrome's C: download volume had zero free space; the inspected 54 KB PDF was an earlier six-entry packet and did not match this 45 MP request. A separate prior 45 MP run has a 23-page, 140,529-byte downloaded PDF with 35 current entries and has rendered and visually inspected pages. Its exact PDF receipt is `.tmp/oca2-production-45mp-current-prior-2026-10-21/production-prompt-fix-ui-success-receipt.json`; it belongs to a different deployment and cannot close the current-run PDF gate.

The latest OCR recovered only 18 measurement values, omitting prior-date pairs and additional fields even though the OCR text included dated current/prior rows. A read-only acceptance review found the flattened OCR text lacks column geometry; changing the regex alone cannot safely assign current/prior roles and dates. Recovery needs OCR word/line boxes to bind a unique labeled row to uniquely dated result headers and column values. Missing, duplicated, or ambiguous labels/headers/cells stay unresolved. Do not infer unit glyphs or decimals from the field name. Preserve all OCR disagreements and require user confirmation against the original image.

## Follow-up

- Add targeted tests for geometry-backed numeric and binary current/prior rows, exact date/role locators, missing or ambiguous headers/cells, swapped columns, distractor ranges, repeated values, and OCR-damaged units/decimals.
- Return separate values only when each value can be grounded to its own explicit current/prior column and date. Keep ambiguous readings unresolved.
- Fix file-level unreadable status only when per-file OCR and model evidence support that status change.
- Repeat this exact 45 MP workload through the published UI; require same-deployment request logs and a matching PDF that is saved, text-checked, rendered, and visually inspected.
- Keep domain ages and matched age/sex ranges withheld until compatible validated models, uncertainty, and reference populations are established. E-005 remains blocked.

This bounded synthetic run does not establish arbitrary-format reliability, sustained availability, clinical validity, or clinical readiness. OCA-2-R remains In Progress.
