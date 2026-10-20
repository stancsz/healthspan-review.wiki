# 031 — Published endpoint timeout recovery and pressure acceptance

**Date:** 2026-10-20 UTC
**Status:** bounded release evidence; broader reliability acceptance remains open
**Deployment:** `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` on the production alias

## Bounded command timeout behavior

Each request uses a temporary Vercel Sandbox with a 150-second maximum
lifetime. The initial OpenCode command receives a 95-second limit only when
there is at least 110 seconds of sandbox headroom. This preserves an observed
81.4-second successful OpenCode run while leaving room for recovery.

If that command exits 137, the handler may continue the same OpenCode session
once, with a maximum 35-second command limit and at least 12 seconds of sandbox
headroom. The continuation reuses the same workspace. Its output goes through
the same source-evidence validation as an uninterrupted run. Exit 143, a
natural sandbox deadline, and requests without enough recovery time remain
fail-closed. Provider, schema, evidence repair, and timeout attempts share a
three-run request cap.

The local Node suite covers exit-137 continuation, insufficient-headroom
skipping, exit-143 behavior, schema recovery after timeout recovery, and the
shared attempt cap. The full suite passed 239/239 after these changes.

## Published mixed-format pressure sample

Four concurrent windows each sent five synthetic requests, spaced 75,016,
75,004, and 75,002 ms apart. Every request uploaded six formats: PDF, PNG,
CSV, XLSX, DOCX, and XML. The 20 client responses returned HTTP 200 in
12.762–24.623 seconds, each with its own exact six expected field/value/unit
candidates, source evidence, and complete file accounting. No value leaked
between cases. All 20 request IDs matched exactly one production POST record on
the named deployment; each log returned HTTP 200 and reported six final
candidates with zero unreadable or unaccounted files. The bulk log snapshot
gave one request status 0 and no details; its exact-ID follow-up returned one
HTTP 200 POST record with the expected counters. No provider-key pattern
appeared.

One request had one candidate rejected on the initial evidence check. Two
bounded evidence-repair continuations did not accept it on the first attempt;
the second repair corrected the evidence and the final response contained all
six expected candidates. This provides one production example of the evidence
repair path completing safely. The 95-second timeout-recovery branch did not
run in this pressure sample.

## What remains unverified

A direct integration probe with the Vercel Sandbox SDK and OpenCode 1.18.33
used a five-second command limit: it observed exit 137, verified the sandbox
remained usable, and recovered a synthetic measurement through `--continue`.
This validates the runtime primitive, not the deployed handler after a
95-second timeout. A deliberate timeout-triggering production request remains
outstanding.

Earlier 17/20 and 19/20 production samples with timeouts or a safe evidence
omission remain in the reliability history. The current 20/20 result is a
bounded sample, not an uptime guarantee or universal format-support claim.
Category-age estimates and age/sex-matched reference ranges remain unavailable
until supported models and panels pass their separate evidence gates; clinical
readiness remains blocked.

## Fresh browser-to-PDF check on the published release

On the same alias and deployment, the workbench accepted a synthetic CSV with
one albumin row. The agent returned one candidate citing `03-lab-table.csv`,
line 2, with the exact excerpt `Albumin,4.0,g/dL`. The candidate remained
outside the record until individually selected and confirmed. The resulting
PDF is seven US Letter pages and 46,713 bytes. Its profile shows 1/35 fields
present, preserves the confirmed value and source line, lists missing inputs,
and labels all category ages as not calculated and age/sex-matched ranges as
unavailable. All seven pages were rendered and visually inspected without
observed clipping or overlap. SHA-256:
`9D3BB92671480CFCB172C21D40A4FFD619922A3618889DD25D7A2AA1C82F75B2`.
The browser did not retain an exact request ID for Vercel reconciliation, so
this is UI and artifact acceptance rather than request-log reconciliation.
The top-header Install app control was visible during this run. The downloaded
artifact was `healthspan-measurement-review (51).pdf`.

## Receipts

- `.tmp/oca2-release-paced-20-dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh/client-receipt.json`
- `.tmp/oca2-release-paced-20-dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh/production-reconciliation.json`
- `.tmp/oca2-release-serial-timeout-isolation/sandbox-kill-continuation-check.json`

## Four-screenshot visual load follow-up (2026-10-20 UTC)

READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` completed a one-shot
synthetic visual load request with four JPEG screenshots, 1,146,639 upload
bytes, and 11,880,000 image pixels. The client received HTTP 200 in 37.844
seconds and returned all 35 expected canonical candidates with exact
field/value/unit/source-file/screenshot-location matches. No expected
candidate was missing; all four files were accounted for; no candidate was
unreadable or unaccounted; and no provider-key pattern appeared.

Exact request ID `kbjsj-1792527030993-6e0f61cc3eeb` reconciles to one POST log
on the same deployment. The completion record reports HTTP 200, 35 accepted
candidates, zero rejected candidates or evidence mismatches, zero unreadable
or unaccounted files, and `evidenceRepairStatus: not_needed`. It shows one
initial OpenCode attempt exiting zero; timeout recovery did not run. This is a
bounded high-resolution screenshot acceptance result, not evidence that the
95-second timeout branch works in production. The deliberate production
timeout-recovery probe remains open.

Receipts: `.tmp/oca2-timeout-recovery-heavy-2026-10-20/expected.json`,
`production-client-receipt.json`, and the sanitized
`production-exact-id-log.jsonl`.

## Six-file image and reference-column stress follow-up (2026-10-20 UTC)

One synthetic request used six 2000×1800 JPEGs (21,600,000 pixels total,
1,211,740 upload bytes), within the six-file, 2 MB-per-file, and 3 MB-total
limits. The images contained all 35 canonical values in a RESULT column and
synthetic numeric distractions in columns labeled `TEST RANGE / NOT RESULT`.
The production agent returned exactly the 35 expected candidates, preserving
field/value/unit/file/row, and did not extract the reference-column values.
All six files were accounted for, with zero unreadable, unaccounted, rejected,
or evidence-mismatched candidates and no provider-key pattern. Client HTTP
200 latency was 74.465 seconds. Exact request
`tb9jn-1792527315571-484b07bbe311` matches one same-deployment POST record;
the expanded completion log reports HTTP 200, six files, 35 accepted
candidates, `evidenceRepairStatus: not_needed`, and one initial OpenCode
attempt exiting zero after 70.351 seconds. This is a near-limit image load
and reference/result separation pass, not a timeout-recovery pass. The
deliberate production timeout check remains outstanding.

Receipts: `.tmp/oca2-six-image-stress-2026-10-20/expected.json`,
`production-client-receipt.json`, and `production-exact-id-log.jsonl`.

## Production timeout-recovery stress failure (2026-10-20 UTC)

One synthetic request within the configured limits used six JPEGs (2,590,401
bytes total; each under 2 MB), 45 million image pixels, 70 current/prior dated
measurement rows, and explicit synthetic range distractors. The endpoint
returned HTTP 502 `analysis_timeout` after 136.196 seconds and returned no
usable candidates. Exact request
`pjj4f-1792527625092-b73bc68e9e1f` on deployment
`dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` reconciles to one same-deployment POST log.
The initial OpenCode run exited 137 after 95.218 seconds. The same-session
`timeout_retry` also exited 137 after 35.179 seconds; neither produced
structured output. No provider-key pattern was observed, and the request was
not retried.

This directly exercises the deployed retry branch and shows it did not
complete this workload. A local change now raises only the timeout recovery
cap to 60 seconds while still bounding it by remaining sandbox lifetime minus
the existing 3-second reserve; transient-upstream retries remain at 35
seconds. Two deterministic tests cover the expanded and reduced timeout
budgets; `npm test` passes 241/241. The change is included in staged deployment
`dpl_7EEDyS7DQpeEriDxyiXJcfMPmBxx`, but its production request completed before
timeout recovery and omitted all 35 prior dates. The candidate was not
promoted. The latest local parser fix recovers prior dates only from a matching
explicit prior column and remains undeployed. Timeout recovery is still
unverified; OCA-2-R remains In Progress.

Receipts: `.tmp/oca2-timeout-targeted-two-date-2026-10-20/production-client-receipt.json`,
`production-exact-id-log.jsonl`, and `timeout-recovery-advisor-receipt.json`.

## Local 45 MP image run and staged prior-date acceptance failure (2026-10-20 UTC)

A fresh actual MiniMax M3 run reviewed six synthetic 3000×2500 JPEGs
(45,000,000 pixels, 1,247,643 upload bytes), with 35 current/prior fields,
70 expected candidates, and synthetic range distractors. The local application
parser accepted all 70 candidates with exact values, units, filenames, and
dates; all six files were accounted for, and no range distractor was accepted.
The run completed in 124.225 seconds and cost about $0.031.

One request then tested staged production deployment
`dpl_7EEDyS7DQpeEriDxyiXJcfMPmBxx` using the same six synthetic images. Exact
request `dcjj6-1792529085593-ffa594740332` returned HTTP 200 in 50.552 seconds
with 70 accepted candidates, zero parser rejections, zero unreadable or
unaccounted files, and no range or provider-key leak. Exact-ID telemetry shows
35 omitted dates. The model evidence placed prior collection dates and prior
column headers before each measurement label, outside the parser's then-current
field-specific evidence segment. The initial OpenCode run exited zero after
47.102 seconds; timeout recovery did not run. This fails the strict date
acceptance check and is not a timeout-recovery pass.

The staged candidate was not promoted; the public alias remains on
`dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh`. A local parser change now reads the full
quoted row only for a prior candidate whose cited location names the same
prior column and exact date. Repeated date tokens must all match, and a current
collection date cannot be reused for a prior candidate. Deterministic tests
cover the exact captured evidence shape and the current/prior contamination
case. The full Node suite passes 241/241 and `git diff --check` passes. This
latest parser change had not yet been deployed or checked at that point. A
later isolated candidate request is recorded below; it timed out before
parsing. No further production model request has been sent, and OCA-2-R remains
In Progress with timeout recovery unverified.

Receipts: `.tmp/oca2-local-m3-45mp-preflight-2026-10-20/opencode-local-timepoint-preflight.jsonl`,
`production-retest-new-dpl.json`, and `production-log-summary.json`.

## Local text-backed timepoint recovery audit (2026-10-20 UTC)

Independent review found one remaining local parser path: if a current/prior
column claim failed scoped validation, generic source-text recovery could find
the same value elsewhere in the complete CSV row and accept it under the wrong
timepoint. The handler now rejects failed explicit timepoint claims without
calling generic whole-row recovery, and does not apply collection-date recovery
to explicit current/prior candidates. A source-indexed CSV regression places
the claimed current value only in the prior column and confirms rejection.

Independent review found no remaining generic-recovery bypass. Current/prior
readings in narrative text without an explicit dated column locator are
rejected; supporting them requires a separately scoped rule. The full suite
passes 241/241. Replaying the saved actual MiniMax M3 output still accepts all
70 expected candidates across 35 fields, with both exact dates, complete file
accounting, and no range leakage. This fix remains local and has not been
deployed or model-tested. The earlier staged production request omitted all 35
prior dates, and timeout recovery remains unverified. Keep OCA-2-R In
Progress.

## Corrected candidate timeout-recovery failure (2026-10-20 UTC)

The local timepoint-scoping fix passed the 241-test suite, passed independent
review, and replayed the saved actual MiniMax M3 output at 70/70. A fresh
candidate deployment `dpl_9Ak2RJcbs13MUCnJ5Ws1cXH3zxUP` then received one
request with the same six synthetic 3000×2500 JPEGs (45 MP; 1,247,643 bytes;
70 expected current/prior candidates). It returned HTTP 502 `analysis_timeout`
after 148.042 seconds with no candidates. Exact request
`jx8rr-1792530597998-3dccd907a0ce` reconciles to one production POST log on
this deployment. The initial OpenCode run exited 137 after 95.146 seconds; the
same-session continuation exited 137 after 48.637 seconds. No key pattern
appeared.

Because no model output reached parsing, this request does not validate
prior-date acceptance. The 60-second recovery cap is reduced to about 48 seconds
by remaining sandbox lifetime after the 95-second initial timeout. The
candidate was not promoted, and the public alias remains on
`dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh`. Timeout recovery is still a demonstrated
failure. Do not send another production model request until the initial and
recovery budgets are revised; keep OCA-2-R In Progress.

Receipt: `.tmp/oca2-prior-date-candidate-9Ak2RJ-2026-10-20/production-retest-response.json`;
headers and exact-ID log are in the same directory.

## Local timeout-budget and timepoint-unit follow-up (2026-10-20 UTC)

The local OpenCode initial-command cap is now 85 seconds and same-session
recovery remains capped at 60 seconds, dynamically bounded by sandbox lifetime
minus the existing 3-second shutdown reserve. The 150-second sandbox cap is
unchanged. A deterministic test models 60 seconds remaining at recovery time,
checks the maximum 57-second timeout, verifies `--continue`, and confirms
fail-closed behavior. The independent reviewer found the split stays within the
platform lifetime.

Unit validation for explicit current/prior candidates now checks only the
cited timepoint column. A CSV regression with the same number but different
units in current and prior columns rejects borrowing the prior unit. The full
Node suite passes 242/242; saved actual MiniMax M3 output still parses 70/70
with the exact dates and no range leakage. These changes are local only. No
additional production model request has run, so prior-date acceptance on the
corrected code and timeout recovery remain unverified. OCA-2-R remains In
Progress.
