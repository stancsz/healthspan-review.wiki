# Published Production Mixed-Format Pressure Matrix

## Production acceptance (2026-10-21 UTC)

The alias `healthspan-review-gules.vercel.app` resolved to READY production deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2`. Four windows of five concurrent requests ran 75 seconds apart, with no client retries. Each of five synthetic cases uploaded six files: PDF, PNG screenshot, CSV, XLSX, DOCX, and XML. Each case used distinct expected values.

All 20 requests returned HTTP 200 and matched the six-candidate per-case oracle captured in the earlier browser acceptance; all files were accounted for and the client responses had no unreadable or unaccounted files, parser rejects, observed cross-case values, or provider-key pattern. Client latency was 14.7–42.9 seconds (median 24.0 seconds). The independent reviewer confirmed the screenshot citations included the literal HbA1c label, expected value, and percent sign.

The Vercel runtime-log API returned 403. A CLI fallback using explicit project, team, deployment, and time scope returned 20 production records. All 20 client request IDs matched exactly one `POST /api/opencode-agent` record for the same deployment. Each record reports HTTP 200, six accepted candidates, zero rejects, unreadable or unaccounted files, and an OpenCode attempt exit code 0.

## Limits

This is bounded synthetic mixed-format acceptance, not universal-format coverage, sustained availability, or clinical readiness. Expected tuples came from an earlier browser-capture receipt and were not independently rebuilt from the fixture bytes. The harness citation predicate only required the value; post-run review confirmed that screenshot citations also contained HbA1c and `%`. `evidenceRepairStatus` was `not_needed` for all requests, so this matrix does not exercise missing-label recovery. The API pressure run did not generate a PDF per request; see [[Agent-to-Measurement-Review-and-PDF-Handoff]] for the separately tested single-file production PDF download.

OCA-2-R remains In Progress. BIOAGE-DOMAIN-1 remains open, and numeric domain ages and matched age/sex ranges remain withheld pending validated methods and reference populations.

## Evidence

- Client receipt, exact logs, and reconciliation: repository folder `.tmp/oca2-production-matrix-2026-10-20/`
- [Repository roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md)