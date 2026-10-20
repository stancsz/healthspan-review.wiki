# 031 — Published endpoint timeout recovery and pressure acceptance

## Production promotion and UI PDF acceptance (2026-10-20 UTC)

The Ready production deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz` serves
`https://healthspan-review-gules.vercel.app` with service-worker cache v7 and
workbench asset v7. The production browser flow used the same synthetic
screenshot that carries the current/prior date regression evidence. Exact
request `t4554-1792540089819-1bfa99e180d2` matches one same-deployment runtime
record: HTTP 200, 12 candidates and 12 accepted, zero rejected/date
omissions/conflicts, zero unreadable/unaccounted files, evidence repair not
needed, and one initial OpenCode attempt exiting zero.

Six current values were confirmed into a 6/35 local review. The published PDF
link enabled, Chrome saved a 63,916-byte, 10-page US Letter report, and all ten
pages were rendered and visually inspected. The report preserves the confirmed
values, prior values as unselected alternatives, source evidence, explicit
missingness, and withheld domain ages/ranges. No clipping or overlap was
observed. Poppler logged font-substitution warnings, but every page rendered
legibly. Receipt, saved report, renders, and exact log:
`.tmp/oca2-production-ui-pdf-2026-10-20/`.

The first production UI attempt exposed a disabled PDF link after packet
rebuild. Packet creation now prepares the PDF directly, and the shell/workbench
asset versions advance to invalidate stale installable-app caches. The new
production browser flow passes. This closes only the bounded synthetic
production PDF gate; arbitrary-document and sustained-load reliability remain
open. Domain-age methods and matched ranges remain unsupported.

**Date:** 2026-10-20 UTC  
**Status:** bounded release evidence; broader reliability acceptance remains open  
**Current deployment:** `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz` on the production alias


## Preview browser-to-PDF acceptance update (2026-10-20 UTC)

The later Preview workbench run supersedes earlier statements on this page that the direct Blob download was unverified. On `dpl_8oUdY3zweVzWHNiBGYUtwQ63Nnsy`, six synthetic PDF/PNG/CSV/XLSX/DOCX/XML candidates were individually confirmed into a 6/35 review. Exact request `lfc52-1792537592775-99aa6f44fbf5` reconciles to HTTP 200, six accepted, zero rejected/unreadable/unaccounted, and one successful OpenCode run. Chrome saved the **Download PDF report** as a 55,733-byte, nine-page US Letter PDF. All pages were rendered and inspected; source evidence and missingness were clear, unsupported ages and matched ranges remained withheld, and no clipping or overlap was observed. Poppler emitted font-substitution warnings although the pages remained legible. Artifact and renders: `.tmp/oca2-workbench-pdf-downloads/`.

This closes the browser-save/render gate for this Preview candidate only. Production remains on `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh`; its latest image test omitted all 12 expected dates. OCA-2-R remains In Progress, broader timeout and varied-input reliability remains open, and domain-age algorithms/reference populations remain unsupported.

## Latest Preview current/prior date-grounding acceptance (2026-10-20 UTC)

The latest Preview deployment `dpl_8oUdY3zweVzWHNiBGYUtwQ63Nnsy` was replayed with the same one-page synthetic JPEG used by the production date-omission failure. Its SHA-256 matches exactly: `12EAD1BA6A181DD4B4303DA8D089B3B553E1EE76CF653701DE3276C44773AF3B`. All 12 expected current/prior field/value/unit/date/file tuples passed. An independent read-only reviewer checked the criteria. The stricter receipt additionally verifies each expected Current or Prior role and date in both candidate location and evidence, binds each candidate to one result column, excludes the range distractor, verifies file accounting, and checks for provider-key patterns. All checks pass: `.tmp/oca2-latest-preview-current-prior-2026-10-20/strict-acceptance-receipt.json`.

Exact request `jx8rr-1792537933093-9fe255e29003` reconciles to one Preview runtime record: HTTP 200, 12 candidates and 12 accepted, zero rejected, zero date omissions/conflicts, zero unreadable/unaccounted, evidence repair not needed, and one initial OpenCode run exiting zero. Response, request, receipt, and exact log are in `.tmp/oca2-latest-preview-current-prior-2026-10-20/`. This resolves the targeted fixture on Preview; production still omitted all 12 dates and its alias was not changed. OCA-2-R remains In Progress pending broader reliability and release acceptance.
## Image-label repair and paced mixed-format acceptance (2026-10-20 UTC)

The Preview-only code change adds a literal-label instruction to evidence
repair when an image or PDF candidate was rejected with
`field_label_missing`. It requires the printed label, value, and full unit in
one excerpt; unreadable labels stay unresolved. Parser checks were not relaxed.
Focused API tests pass 122/122, including a negative test that rejects missing
printed labels for both a screenshot and scanned PDF. An independent read-only
review approved the targeted scope.

Fresh Preview deployment `dpl_8oUdY3zweVzWHNiBGYUtwQ63Nnsy` passed the earlier
six-format failure fixture with 6/6 expected candidates. It then passed four
paced windows of five synthetic mixed PDF/PNG/CSV/XLSX/DOCX/XML requests: 20/20
HTTP 200, 6/6 exact candidates per request, complete file accounting, zero
rejections, unreadable files, or unaccounted files. All 20 client request IDs
match exact Vercel completion logs. Receipt and logs:
`.tmp/oca2-preview-paced-20-image-label-fix-2026-10-20/`. The fourth window's
server-side completions took 53–63 seconds, slower than the first three.

The previous 9/10 Preview pressure result remains part of the history. This
20/20 result establishes one bounded synthetic mixed-format campaign, not
general image or arbitrary-document reliability or clinical readiness. The
production alias `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` was not changed. A production
image request still omitted all 12 requested dates. Actual PDF saving and page
rendering for the latest local direct-Blob link change remain unverified; an
earlier published PDF report was saved and visually checked. Category ages and age-matched ranges remain
unsupported and must not be fabricated. OCA-2-R remains In Progress.

### Ordered remaining gates

1. Continue varied visual, mixed-format, and timeout-recovery acceptance with
   exact runtime-log reconciliation.
2. Validate evidence-backed per-domain age algorithms and age-specific
   reference populations before displaying category-age estimates.

## Exact-column image prompt passes one-page and 45 MP Preview checks (2026-10-20 UTC)

Preview deployment `dpl_Cv9x5riKAjGvtVFvMthQZPt2rnFk` received two bounded
synthetic image runs after a code-owned prompt correction required each
candidate to cite exactly one dated result column. The 7.5 MP one-page case
returned 12/12 expected field/value/unit/date/file tuples in 17.770 seconds.
The six-page 45 MP case returned 70/70 exact tuples in 109.130 seconds. All
six files were accounted for; no range distractors, unreadable or unaccounted
files, parser rejections, evidence/date conflicts, or provider-key pattern
appeared. Exact six-page request `dftzl-1792535708627-69e001271691` matches one
same-deployment Preview POST log. That log reports 70 accepted candidates,
zero rejections, `evidenceRepairStatus: not_needed`, and one initial OpenCode
attempt exiting zero. Receipts and exact log are under
`.tmp/oca2-one-page-column-prompt-preview-2026-10-20/` and
`.tmp/oca2-six-page-column-prompt-preview-2026-10-20/`.

This closes the targeted synthetic image grounding and 45 MP Preview cases.
It does not establish general image reliability, arbitrary file compatibility,
production timeout recovery, or sustained pressure tolerance. OCA-2-R remains
In Progress; the production alias remains unchanged. Actual PDF save and page
rendering remain unverified because the browser-control surface cannot capture
Blob downloads. Category-age estimates and age-matched ranges remain
unsupported and must not be fabricated.

## Latest Preview browser acceptance: file review confirmed; PDF save unverified (2026-10-20 UTC)

Preview deployment `dpl_4QZNRoXm9zdxASpghsgcmfTRfvMN`
(`https://healthspan-review-ca4l0oads-stan-chens-projects-cb9fb50b.vercel.app`)
contains the current local PDF-link change. The synthetic browser workflow
uploaded PDF/PNG/CSV/XLSX/DOCX/XML, returned six exact candidates, and let me
individually confirm all six into the local record (6/35 present). Exact request
`nrjcb-1792535420917-109f3feb3b76` matches one same-deployment HTTP 200 POST log
with six accepted, zero rejected, and zero unreadable or unaccounted files.
Exact log: `.tmp/oca2-ui-pdf-final-preview-2026-10-20-exact-log.jsonl`.

The PDF export now prepares a direct local `<a download>` link backed by a Blob
URL from the confirmed local packet. The page showed the expected filename and
“PDF report is ready” status. The browser-control tool reports that Blob
downloads are unsupported and did not return a download event or saved PDF, so
actual saving and page-by-page rendering remain unverified. The earlier false
“downloaded” message was removed. Focused workbench tests pass 8/8; the full
Node suite passed 245/245 before the final direct-link adjustment.

The earlier exact-current-code six-page 45 MP Preview request returned HTTP 502
after 271.301 seconds; both the 210-second initial command and 54.041-second
same-session recovery exited 137 without usable output. A single 7.5 MP page
returned HTTP 200 but 0/12 candidates: the model generated twelve candidates,
then validation rejected their value-to-current/prior-column grounding. This
does not establish unreadable image pixels. Exact IDs and logs are in
`.tmp/oca2-fresh45mp-preview-2026-10-20/` and
`.tmp/oca2-one-page-45mp-preview-2026-10-20/`. No retry was sent.

The user enabled Chrome’s “Allow access to file URLs” for synthetic testing.
Age estimates and age-matched ranges remain unsupported; do not fabricate them.
OCA-2-R stays In Progress and production alias `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh`
remains unchanged.

## Latest candidate diagnostic: current/prior column citation (2026-10-20 UTC)

The six-image 45 MP candidate run on `dpl_GfpvDvqKAmG6w7EDuiVPz4DZBeEC`
returned HTTP 200 after 267.913 seconds but accepted 0/70 expected current/prior
measurements and marked all six files unreadable. Two evidence-repair passes
did not resolve the excerpt mismatch; the second repair exited 137. This is a
failed extraction and does not establish successful timeout recovery. Receipt
and exact-ID log:
`.tmp/oca2-timeout-budget-candidate-GfpvD-2026-10-20/production-acceptance.json`
and `production-exact-id-log.jsonl`.

A one-page, four-category synthetic diagnostic then returned HTTP 200 on
Preview deployment `dpl_3VQLCjhGSaT78hEoTpRbkswiser9` with eight model
candidates, but the parser rejected all eight because their locations omitted
the unique dated result-column locator. The exact log reported eight
`column_date_missing` rejections, then eight `column_locator_ambiguous`
rejections in the repair. A code-owned prompt instruction now requires every
current/prior candidate to cite exactly one role-and-date column in both its
location and evidence; parser gates did not change.

The follow-up Preview deployment `dpl_GyaFJgJDbwew18uKwXtV5asm79i1` passed
the same bounded case: eight of eight expected field/value/unit/date/file
tuples accepted, including identical current/prior `Hypertension: No`
values; no range distractors, unreadable files, unaccounted files, or key
patterns. The client completed in 33.429 seconds. Exact request
`4wc6f-1792533071080-84469e24debb` matches one Preview POST log with HTTP 200.
Receipt, request body, and matching log are under
`.tmp/oca2-four-candidate-diagnostic-2026-10-20/`.

The first keyed Preview deployment returned 503 before starting the agent
because Preview had no `OPENROUTER_API_KEY`. The key is now configured as a
sensitive Preview-only Vercel variable; the value was not printed. Production
alias `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` remains unchanged. The latest
244/244 Node suite and Preview build pass. This bounded diagnostic does not
prove 45 MP reliability, arbitrary-format coverage, current UI/PDF acceptance,
or paced pressure. OCA-2-R stays In Progress.

## Previous bounded command timeout behavior (superseded)

The earlier staged handler configured a temporary Vercel Sandbox with a
150-second lifetime. This was an application setting, not Vercel's platform
maximum. At that stage the initial OpenCode command received a 95-second limit
only when there was at least 110 seconds of sandbox headroom.

If that command exited 137, the earlier handler could continue the same
OpenCode session once, with a maximum 35-second command limit and at least 12
seconds of sandbox headroom. The continuation reused the same workspace. Its
output went through the same source-evidence validation as an uninterrupted
run. Exit 143, a natural sandbox deadline, and requests without enough
recovery time remained fail-closed. Provider, schema, evidence repair, and
timeout attempts shared a three-run request cap. The current candidate-only
configuration is recorded at the end of this page.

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
This validates the runtime primitive, not the high-load deployed handler. Two
production 45 MP timeout-recovery attempts have since failed before yielding
usable output; the exact results and updated candidate-only settings are
recorded below. Do not describe production recovery as passed.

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

## Latest 45 MP candidate timeout and revised budget (2026-10-20 UTC)

Candidate deployment `dpl_F3ZyDC7MyxTyQgGxKS6sjhefGiKR` received one six-image
synthetic request (45 MP; 70 expected current/prior candidates) and returned
HTTP 502 `analysis_timeout` after 148.011 seconds with no candidates. Exact
request `d57db-1792531118315-d52894b77332` maps to one POST record on that
deployment. The initial OpenCode command exited 137 after 85.179 seconds with
five model steps and seven tool uses. Its same-session `--continue` exited 137
after 57.703 seconds with one model step, no tool use, and no output. Sandbox
lifecycle was 147.193 seconds. The app's configured 150-second session ended
first; this is not the Vercel platform maximum and exit 137 alone does not
establish OOM. No provider-key pattern appeared. The candidate was not
promoted, and the public alias remains
`dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh`.

Current official Vercel documentation permits Sandbox sessions up to 45
minutes on Hobby and 24 hours on Pro/Enterprise; Fluid Compute Functions
permit 300 seconds on Hobby and 800 seconds on Pro/Enterprise. Sources:
[Sandbox duration and persistence](https://vercel.com/kb/guide/vercel-sandbox-duration-and-persistence),
[Function duration limits](https://vercel.com/docs/functions/configuring-functions/duration).
The local candidate configuration now sets Sandbox lifetime to 270 seconds,
initial OpenCode timeout to 210 seconds, and same-session timeout recovery to
at most 60 seconds, bounded by remaining lifetime minus the existing 3-second
reserve. `vercel.json` permits this function to run for 300 seconds, leaving
30 seconds after the session cap. vCPU count and validation/attempt/file-
accounting gates are unchanged. No request has yet exercised this revised
configuration.

The full local Node suite passes 243/243, including the cross-timepoint
value/unit regressions and a hard-budget regression. The candidate build and
one distinct synthetic 45 MP production acceptance request are still needed.
Keep the public alias unchanged until current/prior dates, exact values and
units, all-file accounting, mixed-format coverage, browser-to-PDF acceptance,
and paced production pressure pass. The timeout path itself is currently a
demonstrated production failure, not a pass. Codex Advisor council favored this
bounded experiment; independent review recommended a more conservative
240-second sandbox and additional timing instrumentation. Both are advice, not
acceptance. Receipt: `.tmp/oca2-timeout-next-design-packet.txt` and
`.tmp/oca2-timeout-budget-advisor-receipt.json`.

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
promoted. At this checkpoint the latest local parser fix recovered prior dates
only from a matching explicit prior column and had not yet been deployed.
Candidate deployments and subsequent timeout failures are recorded below.
Timeout recovery is still unverified; OCA-2-R remains In Progress.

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
latest parser change had not yet been deployed or checked at that point. It was
later included in candidate deployments, whose timeout failures are recorded
below. The newest local timeout budget has not yet received a candidate
request. OCA-2-R remains In Progress with timeout recovery unverified.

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
## Bounded Preview release gate evidence (2026-10-20 UTC)

The bounded pre-promotion operational gates are met on Preview deployment `dpl_8oUdY3zweVzWHNiBGYUtwQ63Nnsy`: 20/20 paced mixed-format requests; a six-file browser-to-PDF flow with the nine-page report downloaded and visually inspected; 12/12 exact current/prior date tuples on the image that previously failed in production; and 70/70 tuples on the six-page 45 MP image set. Receipts and exact logs are retained in `.tmp/oca2-preview-paced-20-image-label-fix-2026-10-20/`, `.tmp/oca2-workbench-pdf-downloads/`, `.tmp/oca2-latest-preview-current-prior-2026-10-20/`, and `.tmp/oca2-latest-preview-45mp-current-prior-2026-10-20/`.

A separate Ready Preview deployment `dpl_4gzDqjfQfqiNiquoYnE4r2h9GqAV` exercised same-session timeout continuation. The initial attempt exited 137 at the forced eight-second cap; the retry completed with 12/12 accepted candidates and no rejects, date omissions/conflicts, unreadable or unaccounted files, or provider-key pattern. Client HTTP and inner completion record both report 200, while the outer Vercel status field is 0. This telemetry discrepancy must remain visible in production reconciliation. Exact receipt and log: `.tmp/oca2-deployed-timeout-recovery-probe-2026-10-20/`.

The verified Preview candidate passed the bounded pre-promotion gate; production results are recorded below. This bounded synthetic acceptance does not establish arbitrary-document or sustained-load reliability. BIOAGE-DOMAIN-1 remains open: domain-age estimates and age-matched ranges are withheld pending defensible methods and reference populations. OCA-2-R remains In Progress; no clinical or production readiness is implied.
## Production promotion and date-regression smoke (2026-10-20 UTC)

Vercel Ready deployment `dpl_88yxCKy8vH1ie175Satebjdw12S9` now serves `healthspan-review-gules.vercel.app`. The same synthetic image, SHA-256 `12EAD1BA6A181DD4B4303DA8D089B3B553E1EE76CF653701DE3276C44773AF3B`, passed all 12 exact current/prior field/value/unit/date/file tuples, role/date binding in evidence and location, single-column binding, range exclusion, full file accounting, and no-key-pattern checks. Production request `dljpf-1792538759849-3e6beb11812d` reconciles to one same-deployment POST log reporting HTTP 200, 12 accepted, zero rejected/date omissions/conflicts, zero unreadable/unaccounted files, no evidence repair required, and one initial run exit 0. Receipt and exact log: `.tmp/oca2-production-current-prior-smoke-2026-10-20/`.

This resolves the targeted published-endpoint date regression and verifies the promoted alias on this synthetic fixture. Broader arbitrary-document and sustained-load reliability remain open; BIOAGE-DOMAIN-1 remains open, with numeric category ages and age-matched ranges withheld.

