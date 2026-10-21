# Agent-to-measurement review and PDF handoff

## Published production acceptance (2026-10-21 UTC)

The measurement-report option on `/agent` uploads selected files once to the temporary OpenCode workspace, returns bounded measurement candidates, and offers a separate user-triggered handoff to the local workbench. The handoff uses a short-lived, one-time same-origin token; it sends candidate provenance and file accounting but no uploaded file bytes across tabs. Candidates start unchecked and must be explicitly selected and confirmed before they enter the local review packet.

The final Preview deployment `dpl_9WutJdyxg38JG8aL794HTScwRBy8` passed the synthetic PPTX UI upload and returned grip strength 31 kg from Slide 1, paragraph 2. Its exact runtime log `nx92z-1792542651111-918a7d4ade02` records HTTP 200, one accepted candidate, zero parser rejects, zero unreadable/unaccounted files, and one successful OpenCode attempt. The code now snapshots file names and sizes from the same immutable list sent to the API, so a later file-picker change cannot corrupt handoff metadata.

The verified build is READY as production deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2`, serving `healthspan-review-gules.vercel.app`. A production browser run confirmed the candidate, then downloaded a 7-page, 47,042-byte US Letter PDF. All pages were rendered and visually inspected with no clipping or overlap. Exact request `2rdpc-1792543143410-4b9f293717c5` matches one production POST log with HTTP 200, one accepted, zero rejected/unreadable/unaccounted, and one successful initial attempt. Receipt, exact log, downloaded PDF and page renders are retained in `.tmp/oca2-production-agent-handoff-2026-10-21/` in the repository workspace.

The report records 1/35 fields, missing inputs, source evidence, and domain-age status. It does not calculate numeric category ages or age/sex-matched ranges: validated domain models and compatible reference panels are not yet approved. The report is research/wellness only and not a clinical assessment.

This closes one bounded synthetic production agent-to-PDF run. It does not establish universal format support, arbitrary-document reliability, sustained availability, or clinical readiness. Keep OCA-2-R In Progress and BIOAGE-DOMAIN-1 open. Poppler reported unavailable Symbol, Arial Narrow, Book Antiqua, and Arial Unicode fonts; fallback rendering remained legible.

## Related evidence

- Exact production request log: `.tmp/oca2-production-agent-handoff-2026-10-21/vercel-logs.jsonl`
- PDF and seven rendered pages: `.tmp/oca2-production-agent-handoff-2026-10-21/`
- [Estimated Age Signals](Estimated-Age-Signals) documents the age-model and reference-range evidence gate.
