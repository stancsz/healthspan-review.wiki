# Current-production arbitrary-format rerun

**Checkpoint:** 2026-10-21 UTC  
**Status:** acceptance failed; OCA-2-R remains In Progress  
**Production deployment:** `dpl_5i3SgJR9s26nhGS2oVSe812orBoz`

## Result

A 20-request synthetic replay across five format cohorts did not establish
general upload reliability. Only 3/20 requests passed the strict
field/value/unit/source oracle. The receipt is
`.tmp/oca2-production-stress-current-2026-10-21/receipt.json`.

- Structured/text/XML inputs returned six exact candidates in both completed
  responses.
- In the Office/text cohort, one response returned all expected values while
  also marking every file unreadable. A later response returned only five
  candidates and still marked six files unreadable. The inconsistent file
  status prevents counting either as a clean pass.
- Image results preserved JPG/GIF/PNG values, but WebP albumin `4.6` became
  `46 g/dL`; both TIFFs were unreadable. This reproduces a decimal-safety issue
  despite the separate Preview replay that preserved `4.6`.
- The six-page selectable/scanned PDF returned glucose, HbA1c, albumin,
  creatinine, and resting heart rate, but omitted grip strength and marked the
  PDF unreadable.
- The YAML/LOG/EML/RTF/text cohort returned all six values once and only two
  on its later response, with four files marked unreadable.

## Load-run limitation

A second copy of the 20-request runner was accidentally started against the
same endpoint while the first was active. It was stopped when discovered. All
ten calls in the next two windows received HTTP 403. Those overlapping windows
cannot establish ordinary availability or model quality. The receipt's request
IDs have not been reconciled to same-deployment Vercel POST records.

The earlier 20/20 mixed-format sample belongs to a preceding deployment and
does not generalize to this current release. The isolated Office replay and
Preview image replay in [036](036-current-production-format-hardening.md) stay
scoped to their individual fixtures. A current-release browser confirmation
and PDF replay has not been completed for this rerun. Re-test the failed cases
one at a time, then repeat paced cohorts with one runner and reconcile exact
request IDs before making a format-support claim.

Numeric category ages and age/sex-matched reference ranges remain unavailable
under BIOAGE-DOMAIN-1. The engineering results do not establish clinical
readiness.

## Follow-up: labeled-value prompt fix (2026-10-21 UTC)

The original rerun used READY production deployment
`dpl_5i3SgJR9s26nhGS2oVSe812orBoz`. Investigation found the server-side
measurement prompt omitted an instruction already present in the browser-side
prompt: synthetic/demo/test labels are metadata and must not suppress explicit
readable observations. The shared OpenCode prompt now includes this rule while
still requiring printed observed values and excluding reference intervals and
test-range placeholders. A prompt regression assertion is covered by the full
255/255 Node suite.

The same six-file synthetic E cohort (YAML, LOG, EML, RTF, TXT, TSV) passed once
in Preview and once after deploying READY production
`dpl_BeeT8EPijpc7zsZGGEvBJZ5Hm7jt`. The production response returned all six
expected field/value/unit/file/evidence tuples, zero unreadable or unaccounted
files, HTTP 200, and no provider-key pattern. Exact Vercel request
`2nfpf-1792554873775-e8dc70ec1d82` matches one same-deployment production
`POST /api/opencode-agent` log with six accepted, zero rejected, zero
unreadable/unaccounted, initial attempt exit 0, and `evidenceRepairStatus:
not_needed`. Preview evidence and reviewer note are recorded under
`.tmp/oca2-preview-synthetic-metadata-2026-10-21/`; production response and
receipt are under `.tmp/oca2-production-synthetic-metadata-2026-10-21/`.

This one focused cohort does not test whether reference-range distractors are
excluded; it also does not retest arbitrary format support or the browser-to-PDF
flow. The prior mixed-format run remains failed overall, with WebP decimal
corruption, unreadable TIFFs, a missing PDF grip-strength candidate, and
inconsistent Office/text results. OCA-2-R stays In Progress. Numeric domain
ages and age/sex-matched ranges remain unsupported and withheld; no clinical
readiness is implied.

Independent acceptance audit passed the six exact source tuples and production request/log reconciliation without defects. The reviewer confirmed this is one synthetic request and did not cover range distractors, image/PDF input, or evidence repair.
