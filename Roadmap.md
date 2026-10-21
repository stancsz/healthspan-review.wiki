## OCA-2-R — local OCR concurrency acceptance (2026-10-21 UTC)

A barrier-launched synthetic test exercises real local PDF.js, Sharp, and Tesseract preparation across a hybrid PDF, scanned PDF, raster image, two-frame TIFF, and injected worker-start failure. Five fresh-process repetitions and three test processes launched together passed; the full Node suite passes 377/377. Assertions cover source-specific values and page/frame locators, observed async pipeline overlap, and unreadable failure accounting. See Wiki 061 for details.

Scope remains local helper coverage with stubbed sandbox writes; it does not prove all OCR engine stages overlap, or validate OpenCode, Vercel Sandbox capacity, model extraction, production downloadable PDF, or clinical accuracy. The Hobby Sandbox capacity gate remains through 2026-11-01 00:00 UTC. OCA-2-R remains In Progress; category ages/reference ranges remain withheld, BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked.
## Reject reference thresholds inside inferred measurement bands (2026-10-21 UTC)

**OCA-2-R remains In Progress (P0).** Adversarial hOCR tests found that a one-sided reference threshold could be recovered as a measured current value when it fell inside an inferred current-column band and no row-level marker was present. The geometry parser now filters numeric tokens preceded by reference/normal/target/range/limit/comparator context, narrows the current band using an explicit reference-column header, and normalizes OCR-fused punctuation on dated role/date tokens. Parser fixtures, real-Tesseract synthetic raster-to-parser coverage, and hybrid PDF.js-to-Tesseract integration pass. The PDF test recovers current glucose 98 mg/dL, excludes reference threshold 70 mg/dL, and cites original PDF page 1. Full Node suite passes 364/364. This is synthetic geometry evidence only. The parser fix is uncommitted and undeployed; Vercel Hobby Sandbox capacity remains exhausted through 2026-11-01 00:00 UTC. Next: continue adversarial source-layout coverage locally, then publish the whole verified set when runtime and deployment capacity allow; repeat same-release PDF and production pressure acceptance. Age estimates/reference ranges remain withheld; E-005 remains blocked. No clinical or production-readiness claim.

## Confirmed Sandbox quota gate (2026-10-21 UTC)

**OCA-2-R remains In Progress (P0).** Authenticated Vercel CLI inspection confirms `healthspan-review` is on Hobby and has exceeded its Vercel Sandbox monthly usage limit. Vercel reports that the limit resets at `2026-11-01T00:00:00.000Z` and Pro is required to continue Sandbox use before then. The Vercel app connector lacks this team scope; authenticated CLI project inspection succeeded. No paid plan or billing change was made.

The local API maps Sandbox startup HTTP 402 to sanitized HTTP 503 `agent_capacity_unavailable` and does not retry. Focused tests pass 2/2; full Node suite passes 359/359; documentation and project verifiers pass. This fix is uncommitted and undeployed. Cloudflare Sandbox also requires its Workers Paid plan, so it is not a no-cost replacement. Do not make further production Sandbox requests until the Hobby limit resets or a paid runtime is explicitly authorized. Then deploy the fully tested local changes and repeat same-release browser/PDF and source-grounded stress acceptance. Category ages and age-matched ranges remain withheld; E-005 remains blocked. No production-readiness claim.

## Published endpoint stress failure and hybrid scan coverage (2026-10-21 UTC)

**OCA-2-R remains In Progress (P0).** READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` serves the alias. The fresh exact-source 20-request matrix passed 6/20 strict and 6/20 safe across five cohorts (A/B 3/4 each; image, PDF, and miscellaneous 0/4). Fifteen requests returned HTTP 200; five returned 502. All 20 IDs resolved to the same deployment, but only 13 had one complete POST/completion record; 14 completion events were present. Eight requests contained uncertainty on 29 candidates. No OpenRouter key pattern appeared.

Vercel logs show all five fast 502s failed during sandbox creation with HTTP 402 before upload processing. One PDF OpenCode run exited 137 and recovered through the bounded continuation after 149.8 seconds. Subsequent authenticated CLI inspection confirmed the Hobby Sandbox usage limit is exceeded until the reset in the latest checkpoint. Read-only sandbox metrics require unavailable Observability Plus. No billing or plan change was made. Receipt: `.tmp/oca2-production-stress-dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z-2026-10-21-2026-10-21T13-43-41-471Z-41108/receipt.json`.

Local PDF preparation now OCRs pages with a measurement/analyte heading but no selectable numeric measurement. Real synthetic hybrid PDF and two-frame TIFF tests pass through rendering, Tesseract hOCR geometry, parser, and original page/frame citations. Full Node suite: 358/358; docs and project verifiers pass. Local code is not deployed. OCA-2-R remains In Progress; reliable arbitrary-file production outcomes, same-release browser-to-PDF acceptance, and sustained-load evidence remain open. Category ages/reference ranges and E-005 remain blocked. No clinical or production readiness is implied. See [[053-Hybrid-Scan-and-Sandbox-Availability]].

## Live PDF omission-guard gap and correction (2026-10-21 UTC)

**OCA-2-R remains In Progress.** Two partial-response production replays on READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` omitted creatinine on PDF page 4 but received no page-specific warning. The latest request `vv87t-1792575753461-be3b9a4e51fc` reconciles to one production HTTP 200 completion log with five candidates and zero incomplete warnings. Local Tesseract reproduced `Creatinine: 1.4mgidl.`; the `/` in `mg/dL` is read as `i`, and OCR joins the number and unit. The local detector now treats this recognized OCR spelling as a manual-review signal only and accepts adjacent number/unit text. It does not add or accept candidates. Focused tests pass 3/3; full suite 287/287.

The OCR-signal and server-side unit-validation corrections are not deployed. Vercel rejected the next deploy at its `api-deployments-free-per-day` cap (>100 deployments; retry after 24 hours); the live alias remains on dpl_BFHE. After Vercel allows a deploy, publish the page-coverage refinements, rerun the partial-result PDF to verify a page-4 warning without an accepted creatinine candidate, then repeat the 20-request matrix. See [[Published PDF Page Coverage Guard|Published-PDF-Page-Coverage-Guard]].

A follow-up replay found that a model candidate repeating OCR's `mgidl` spelling was counted by the API because that unit matched the OCR excerpt, even though the browser later disabled confirmation. The local API now rejects units not canonical or explicitly convertible by the workbench. Tests verify the candidate is rejected, page 4 remains incomplete, and the glucose `mmol/L`, creatinine `umol/L`, and albumin `g/L` source conversions remain allowed. Focused PDF/unit tests pass 5/5; full Node suite passes 289/289. This server-side correction is also waiting for deployment quota availability; the alias is unchanged.

## Final-release PDF page and cross-format acceptance (2026-10-21 UTC)

**OCA-2-R remains In Progress.** READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` serves the alias. A paced 20-request matrix across five cohorts returned HTTP 200 for all requests. All 120 expected tuples passed independent field/value/unit/file, evidence-label/value/unit, and source-locator checks; every file was accounted for; all 20 IDs match one same-deployment POST and completion event; no provider-key pattern appeared. Strict warning-free acceptance was 18/20: A/B/C/E passed 4/4; PDF D passed 2/4. The two PDF runs retained unreadable warnings despite six exact candidates, so they are nonpasses. Details and regrade: `docs/wiki/046-pdf-page-coverage-guard.md` in the source repository.

The page-level guard and `agent-review-v10` UI are in the live deployment. The full Node suite passes 287/287. The last local detector refinement keeps a result-plus-reference-range line in coverage checks while ignoring range-only lines; focused tests pass 3/3. It is not live: Vercel rejected another deploy at the `api-deployments-free-per-day` limit (>100 deployments; retry in 24 hours). The current alias remains on dpl_BFHE. After the cap resets, deploy the refinement and run a live omitted-page case. OCA-2-R stays In Progress; age/reference and E-005 gates remain open. No readiness claim.

See [[Published PDF Page Coverage Guard|Published-PDF-Page-Coverage-Guard]].

## PDF page-level completeness guard (2026-10-21 UTC)

**OCA-2-R remains In Progress.** Production review revealed a measurement-like value on one prepared PDF page with neither candidate nor page-specific review note. The final release now adds a conservative per-page completeness warning for canonical label + number + supported unit when no validated same-field candidate cites that original page. Page-specific unreadable notes suppress duplicate warnings, and reference ranges do not trigger the guard. The warning never creates a measurement. Workbench copy is generalized and the cache key is `agent-review-v10`.

The full Node suite passes 287/287, including page-specific regression cases. READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` serves the alias. One six-page synthetic PDF replay returned six page-cited candidates, four OCR disagreement notes, and zero unreadable/incomplete/unaccounted files; request `fk4fq-1792574481622-392e1517de3b` reconciles to an HTTP 200 production log on that deployment. That complete replay did not exercise a live omission warning. The prior 20-request matrix on dpl_Hos scored 19/20 with the independent source/page oracle and exposed the omission. This is not post-fix pressure acceptance. Keep OCA-2-R In Progress; age/reference and E-005 gates remain open. No clinical-readiness claim.

See [[Published PDF Page Coverage Guard|Published-PDF-Page-Coverage-Guard]].


## OCA-2-R local PDF follow-up — 2026-10-21

The PDF completeness detector now joins at most three adjacent extracted/OCR lines and stops cross-line matching at another recognized measurement label; complete same-line measurements in multi-field panels remain detectable. New tests cover split creatinine lines, a reference-range-only block, a separate Albumin line, and a distant value. Focused tests pass 4/4; full Node suite 290/290; `git diff --check` passes. This fix is local and not deployed. The published alias remains on READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`; Vercel's daily cap still gates publication. The local Preview page opened but the browser tools could not target the file input/chooser, so no UI upload was submitted. After quota availability, deploy all PDF guard changes, verify the omitted-page case live, then rerun the paced matrix. Keep OCA-2-R In Progress, the prior 18/20 strict result, BIOAGE-DOMAIN-1, and E-005 as open.

## Current-production mixed-format stress acceptance (2026-10-21 UTC)

**OCA-2-R remains In Progress.** The published deployment `dpl_9tDxYb2ChYwHvaw8eCHDwhthQa17` passed 20/20 paced six-format requests (120 tuples independently checked against source files) with exact production-log reconciliation and no first-attempt failures. A six-format browser review confirmed six cited values into a 6/35 record and downloaded an 8-page PDF. Partial/corrupt handling and an adversarial-source check passed. Evidence repair is untested; small-file results do not establish universal support or sustained availability. The separate 45 MP workbench 502 and later recovery remain open reliability evidence. Domain ages/ranges remain unavailable and no clinical readiness is implied. See [[Published Current Production Mixed-Format Pressure|Published-Current-Production-Mixed-Format-Pressure]].
> Current publication, 2026-10-08: [the complete research app](https://healthspan-review-gules.vercel.app/) is published and independently accepted for synthetic workflows. [Publication details](https://github.com/stancsz/healthspan-review/wiki/App-Revamp-2026-10-08) record source `55722fc`, Linux/Windows CI, Pages, Vercel asset readback, 85 app Node tests and 20 canonical checks. APP-REVAMP-1 and FRM-2 are Done for this bounded synthetic increment; LOCAL-REVIEW-1 remains active. Numeric system ages are withheld and browser FI is not computed. E-005, five-user value study, real-patient governance, exact requested hostname, native mobile keyboards and human screen-reader acceptance remain open. Older dated checkpoints below are retained history.

# Production roadmap

### Updated workbench prompt and published 45 MP acceptance (2026-10-21 UTC)

OCA-2-R remains **In Progress**. The `/workbench` and `/agent` measurement
prompts now treat synthetic/demo/test/not-a-patient banners as descriptive
metadata and exclude reference/test-range placeholders. Regression assertions
were added and `npm test` passes 247/247.

Preview `dpl_JBFLT24mtgcnoQ3udjFyK7UqRUD8` passed the six-image 45 MP fixture
with 70/70 expected tuples in 97.3 seconds on one initial attempt. The exact
updated-prompt Production API replay passed 70/70 in 100.7 seconds on one
initial attempt. Their oracle was reused from a manifest-derived receipt and
not reconstructed independently from pixels.

Production `dpl_9tDxYb2ChYwHvaw8eCHDwhthQa17` serves the published alias. The
first workbench request on that deployment returned HTTP 502 after the 120s
initial attempt and 144.9s continuation both exited 137. A second workbench
request succeeded after continuation: request
`czhk8-1792548300781-27e1a825fa4c` returned 70 accepted candidates, zero
rejects/unreadable/unaccounted, and HTTP 200 in 233.5 seconds. The operator
confirmed 35 current values and downloaded a 23-page, 140,529-byte US Letter
PDF. All pages were rendered and visually checked without observed clipping or
overlap; category ages remain uncalculated and matched ranges unavailable. The
successful retry does not erase the failed production request or prove
sustained reliability. Keep OCA-2-R In Progress and BIOAGE-DOMAIN-1 open.
Receipts, logs, PDF, and renders: `.tmp/oca2-production-45mp-current-prior-2026-10-21/`.

### Published production 45 MP and workbench timeout (2026-10-21 UTC)

OCA-2-R remains **In Progress**. A direct production API request on READY deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2` accepted 70/70 expected current/prior tuples from six synthetic 3000×2500 images (45 MP, 1,036,271 bytes) in 100.4 seconds. All files were accounted for; zero unreadable/unaccounted files, distractor ranges, or key patterns were observed. Exact request `4hljv-1792544137857-3d53324ad3b5` reconciles to one HTTP 200 production log; one initial OpenCode attempt exited 0.

The same 45 MP image set through the production `/workbench` produced HTTP 502 after 268.5 seconds. Exact request `4hljv-1792544330407-258663d6dbb6` logged an initial 210-second OpenCode attempt exiting 137 and a same-session continuation with 53.8 seconds left also exiting 137 without usable output. This exercises and fails the production timeout-recovery path for the workbench prompt; do not collapse it into the direct-API pass. The independent audit confirmed exact deployment/request reconciliation and noted the expected tuples were not reconstructed from pixels. No PDF or confirmed measurement record came from the failed workbench run. Evidence and limits: [[Published-Production-45MP-and-Workbench-Timeout]]. Keep broader arbitrary-file/sustained reliability open; BIOAGE-DOMAIN-1 remains open and category ages/ranges stay withheld.

Preview timeout-split replay: READY deployment `dpl_DSGNUDk6cc3rp73xA8rHsug4Xv3u` contains the 150-second initial / 120-second recovery allocation within the unchanged 270-second Sandbox deadline; handler tests pass 122/122. Browser request `qv6nd-1792545687852-1189f8a76522` used the same six synthetic JPEG byte sequences and the general workbench prompt, and returned HTTP 200 after 229.8 seconds. The initial 150.3-second attempt exited 137; same-session recovery exited 0 after 75.9 seconds. Logs report 70/70 accepted, zero parser/source rejects, zero unreadable/unaccounted files, and no evidence repair. UI validation matched all 70 tuples to the earlier synthetic oracle and checked dated role citations; the oracle was not independently reconstructed from source pixels. The user-confirmed current values produced a 35/35 packet and a visually inspected 23-page PDF; numeric domain ages and age/sex-matched ranges are still withheld. This bounded Preview success does not erase the separate production 502 or establish sustained reliability. Production is unchanged; OCA-2-R remains In Progress.

This roadmap turns the repository goal into the shortest safe path to a

clinician-first, investor-visible research product. It is ordered by

dependency: later stages must not be treated as complete because an earlier

software check is green.

## Current position

Production follow-through: Ready deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz` serves the published alias with service-worker shell v7 and workbench asset v7. The unchanged synthetic image returned all 12 exact current/prior tuples. A real production workbench run returned 12/12 grounded candidates, confirmed six current values into a 6/35 packet, and saved a 63,916-byte, 10-page PDF. Every page rendered and was visually inspected with no clipping or overlap observed. Exact request `t4554-1792540089819-1bfa99e180d2` reconciles to one same-deployment HTTP 200 record with zero rejects/date omissions/conflicts/unreadable/unaccounted files and one initial attempt exit 0. Receipt, PDF, renders and logs: `.tmp/oca2-production-ui-pdf-2026-10-20/`. This closes the bounded production PDF gate, not broader reliability; category ages/ranges remain withheld. Details: [published endpoint timeout recovery and pressure acceptance](Published-Endpoint-Timeout-Recovery-and-Pressure-Acceptance).

### OCA-2-R current release checkpoint (2026-10-20)

Status: **In Progress; bounded candidate and PDF gates passed, broader reliability open.** Preview deployment `dpl_8oUdY3zweVzWHNiBGYUtwQ63Nnsy` passed 20/20 paced mixed-format requests, 12/12 current/prior tuples on the production-failure image, 70/70 tuples on a six-page 45 MP set, and the six-file browser-to-PDF flow with every page inspected. A separate Preview build exercised same-session timeout continuation and accepted 12/12 after the forced initial timeout; client and inner completion telemetry report HTTP 200, while outer Vercel status is 0. The promoted production deployment and public workbench passed the targeted backend replay and the repeated 12-candidate/six-confirmation/PDF download flow on a synthetic screenshot. The first production UI run exposed a disabled PDF link; packet rebuilding now prepares the PDF directly and the browser acceptance passed on the updated deployment. This remains bounded synthetic evidence, not arbitrary-document or sustained-load reliability. Numeric domain ages and age-matched ranges remain withheld; BIOAGE-DOMAIN-1 stays open. Details and receipts: [timeout recovery and pressure acceptance](Published-Endpoint-Timeout-Recovery-and-Pressure-Acceptance).

### PWA-1 — Installable browser app, 2026-10-19

Priority: P2 app delivery. Status: Done for the installable-shell increment.
PWA source commit `a005515ef6dcb84782d28d9511ad4aea83f82c5b` passed Pages run
`39339457917`. Documentation sync commit
`c0b7df06fb10dfb2de1d6ad9147faa2213ebe8bb` passed Pages run `39339780834` and
is served by the latest Ready Vercel deployment
`dpl_54cikkAcqtLeVPoC7b1pxUDii4aP`. Manifest, both PNG icons, and worker return
HTTP 200 on both hosts with expected MIME types. Current source directly links
the app manifest and declares the header action on all app pages. Browser acceptance verified
the header button and menu fallback on both routes. The embedded browser did
not expose the native `beforeinstallprompt` event. See [installation usage and
acceptance](Installable-Browser-App).

### APP-REVAMP-1 — Complete app revamp and publication, 2026-10-08

Priority: P0 for the authorized publication slice. Owner: Codex integrator;

companion implementation: companion builder; independent acceptance: release reviewer.

Status: Done for the bounded research-app publication; independent local and live acceptance passed. Depends on LOCAL-REVIEW-1 and FRM-1 withholding.

1. Revamp the synthetic companion, measurement workspace, manual entry and

   evidence archive with coherent responsive navigation and readable source context.

2. Repair stale manual exports and workspace reset; preserve consent-gated PDF,

   local CSV, missingness, provenance, version-bound approval and withheld ages.

3. Run the complete software gate plus all app Node suites and independent

   desktop/mobile workflow, export and failure-state review.

4. Commit the reviewed integrated changes, push, deploy to the existing Vercel

   project and verify source identity, routes and assets; synchronize Wiki and

   Project #4 with the bounded publication evidence.

Published checkpoint `55722fcfbb529c625226cc305875224f891f9191`: Linux/Windows verification [37812128667](https://github.com/stancsz/healthspan-review/actions/runs/37812128667) and Pages [37812128310](https://github.com/stancsz/healthspan-review/actions/runs/37812128310) passed. Ready Vercel deployment `dpl_77LCnpVdFSno4q9norVLXoe1q3CL` reports that source SHA; live routes/assets and evidence navigation passed readback with no browser errors or failed responses.

Exit evidence: independent READY for the synthetic/local app workflow, software

checks, committed source, successful publication and live readback. E-005,

IR1 user study, patient-data governance and the exact requested hostname remain

open; this release cannot close the broader LOCAL-REVIEW-1 contract.

### MyForme product reshape proposal, 2026-10-07

Implementation checkpoint 2026-10-08: the study specified the buying loop and this work now includes local FRM-1 age-output removal plus a synthetic FRM-2 prototype. Independent behavior QA, responsive review, export readback, and board/Wiki synchronization are complete for this prototype checkpoint; no user-value, clinical, or hosting gate advances. The privacy-policy reread remains unverified.

The [comparison and proposed clinic companion](https://github.com/stancsz/healthspan-review/blob/main/docs/wiki/026-forme-product-reshape-2026-10-07.md)

connects measurement review to clinician-owned wellness plans, bounded patient

follow-through and next-visit review. The local prototype is a synthetic product-research deliverable; no patient

service or clinical use is approved. LOCAL-REVIEW-1 remains the single

active execution goal and E-005 remains blocked. Named human owners for the

roles below are unassigned. The existing IR gates and study thresholds remain.

| Order / ID | Priority | Status | Owner role | Depends on | Exit evidence |

|---|---|---|---|---|---|

| 0 / FRM-0 | P1 | Complete (study only) | Codex integrator; independent reviewer | Current source and live competitor pages | Source-cited comparison and ordered proposal independently reviewed READY on 2026-10-07 and refreshed strategy content on 2026-10-08; docs verification passes. The October 8 strategy closeout verified the earlier Wiki refresh and Project #4 order/status. The current implementation checkpoint is tracked below; no clinical gate has passed. |

| 1 / FRM-1 | P0 | Done | Implementation owner + independent QA; product steward | Existing withholding policy; before FRM-2 acceptance | Browser parser, manual entry, export and MCP withhold generated and caller-supplied ages. Focused and full Python/Node checks pass; independent browser review confirms withheld copy and no numeric output. Active L7 and Wiki 025 reconciled. E-005 remains blocked. |

| 2 / FRM-2 | P1 | Done (synthetic prototype only) | Implementation owner + product steward + independent QA | FRM-1 acceptance; steward-approved synthetic scope | Local prototype covers measured example → clinician draft/save → approval bound to synthetic snapshot/version → patient Today → check-in → follow-up export. Independent desktop/mobile review confirms draft privacy, approval version binding, edit/revoke/expiry locks and follow-up. Synthetic JSON export was read back. No clinic inbox, hosted patient service, real-data workflow or value study is included in this increment. |

| 3 / FRM-3 | P1 | Todo | Product owner + qualified clinician reviewers | Existing IR1 package; FRM-2 for plan-loop study | Existing five-user IR1/manual comparison retained; separate preregistered plan-loop study with actual review burden, errors and scope-comprehension results. Named people/dates and pass/stop rules before sessions. |

| 4 / FRM-4 | P2 | Todo (downstream) | Clinical/governance/security/operations owners | FRM-3 value evidence; approved scope and applicable IR6/IR7 | Permitted use, tenant isolation, authenticated roles, consent/deletion including processors, approval audit, escalation and limited-pilot review. One wearable connector only after prerequisites. E-005 remains required for age/model claims. |

FRM-1 removes heuristic age generation and pass-through in browser, manual-entry, export, and MCP paths. Browser FI remains explicitly not computed. FRM-2 is a synthetic local prototype only; clinician inbox and hosted care remain later scope. Project #4 has Status options only;

priorities, dependencies and proposed role owners are recorded in item bodies.

### PDF capacity to 50 pages, 2026-09-30

Priority: first. Owner: implementation agent. Status: complete for the PDF-capacity slice.

Dependency: source organization and push completed through `1feff10`.

Increase the source cap to 50 pages while retaining the 12 MiB file limit,

six-page / 3.7 MB request bounds, original citations, and human confirmation.

A full document uses nine batches. Pace requests by at least 12.2 seconds,

honor bounded Retry-After waits, and cancel both waits and fetches on consent

withdrawal, file replacement, or reset. Exit evidence requires deterministic

boundary/throttling tests, a production build, deployment readback, and the

complete synthetic 50-page picker-to-export workflow. All of these checks

passed on the prepared snapshot: 68/68 Node tests, 176 Python tests with three

external-data comparisons explicitly skipped, 20/20 canonical checks, and a

Ready production deployment `dpl_AtSVJq3KXqnZmmv3uxNfy9zDHNtR`. The live browser

completed nine HTTP-200 batches with at least 12,200 ms between starts; six

candidates retained pages 1, 7, 13, 19, 49, and 50. Human-confirmed values from

pages 1/49/50 survived readback of the downloaded 15,721-byte JSON. Source page

50 preview, cancellation during a pacing wait, and local page-51 rejection

without a POST were verified. Evidence is retained under

`docs/reviews/pdf-capacity-50-2026-09-30/`. Remote Linux/Windows and Pages passed

the preceding source-cleanup commit `1feff10`. Capacity code commit `c899c94`

also passed remote verify `36740473800` on Linux/Windows and Pages

`36740473857`. Ready Vercel deployment `dpl_9QhSvPvdDKBzpfED3b4ZkcUYsbQW` has

matching Git commit metadata and live UI/helper hashes, retained in

`publication.json` beside the browser receipt. The historical 24-page

API receipt below remains a prior checkpoint, not proof of this extension.

**Current execution priority: LOCAL-REVIEW-1, active (Local Measurement Review Pack with AI-assisted PDF entry).**

Owner: implementation agent with project-owner acceptance. VALUE-TOKEN-1 is complete as a bounded measurement apparatus, while token savings remain unverified. The superseded T1

showcase contract is retained at

`goals/completed/trustworthy-research-showcase/GOAL.md`; the completed

documentation-governance contract is at

`goals/completed/documentation-governance/GOAL.md`; the current active contract

is `goals/active/local-measurement-review-pack/GOAL.md`.

The [audit](https://github.com/stancsz/healthspan-review/blob/main/docs/PROJECT_MATURITY_AND_TRUST_REVIEW.md) and root goal retain

the underlying product and release evidence.

Documentation authority: this roadmap is ordered project guidance below

[`PRODUCT_INTENT.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/product-specs/PRODUCT_INTENT.md),

[`ARCHITECTURE.md`](https://github.com/stancsz/healthspan-review/blob/main/ARCHITECTURE.md), and the active execution contract in

[`goals/active/local-measurement-review-pack/GOAL.md`](https://github.com/stancsz/healthspan-review/blob/main/goals/active/local-measurement-review-pack/GOAL.md).

It records sequencing and exit evidence; it does not redefine product intent

or clinical approval.

The dated production/value evidence package is

[`docs/PRODUCTION_VALUE_EVIDENCE_2026-09-11.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/PRODUCTION_VALUE_EVIDENCE_2026-09-11.md).

It records the prior checkpoint's 20/20 canonical software checks, 176 Python

tests, 28 Node tests,

and a passing loopback smoke, while explicitly leaving clinical readiness,

intended-user value, and frontier-token savings unverified.

The independent 2026-09-11 review added durable open outcomes to `GOAL.md`.

The immediate LOCAL-REVIEW-1 order is: ship and verify the local review packet,

then run the prespecified five-user IR1 comparison. Clinical-review readiness,

scientific validation, human acceptance, staging, and clinical approval retain

their existing IR dependencies and are not advanced by this token measurement.

The live PDF extension now has selectable/scanned and multi-value picker-to-

export evidence, including supported unit conversions and same-date conflict

selection. The live browser completed synthetic extraction, date correction

with warning removal, conflict recalculation after an edit, human confirmation,

and packet-ready export status. The download control reported local completion,

and a follow-up read-only parse of the 15,281-byte JSON confirmed the corrected

and printed dates, human-confirmed provenance, and absence of PDF/image

payloads. User-facing workbench and usage docs describe external AI processing

without naming its implementation provider, while retaining consent and the

service privacy-policy link. Visual browser review caught and fixed an exposed

clinical CSV chooser that caused horizontal overflow. The prior Ready production deployment was

`dpl_1ouEib2kDnGuxcG4amcGyxeY7Gjb`; root, workbench, manual, review-helper, and

API method-guard routes are verified. A synthetic live API request returned

equivalent converted glucose candidates as duplicates and flagged/preserved an

ambiguous HbA1c date. The deployed safeguards recompute duplicate/conflict

groups after date correction, prepare confirmation transactionally, and

exclude blank/invalid values from duplicate warnings. At that checkpoint the

focused suite passed 49 tests and the canonical verifier passed 20/20 with

E-005 blocked. Exact-

hostname evidence remains open.

At the prior 2026-09-29 checkpoint, the PDF source limit was 24 pages / 12 MiB. The browser made four

sequential six-page requests at most, preflights each encoded request, and

preserves original page numbers through the API response. The corrected

production API was exercised with all four batches from a synthetic 24-page

PDF; it returned candidates on source pages 1, 7, 13, and 19. Local tests cover

batch splits, payload bounds, citation validation, and cross-batch conflict

classification. The 24-page production file-picker-to-export UI sequence has

not yet been repeated; previous live file-picker evidence covered single-page

PDFs. The current Ready production deployment is

`https://healthspan-review-gules.vercel.app/`; the full 56-test Node suite, docs

verification, and all 20 canonical checks pass with E-005 blocked. The

feature's research-only boundary and E-005 status do not change.

Source publication checkpoint, 2026-09-30: feature commit `b03b5fc` packages

the PDF source, regression tests, pinned upstream PDF.js/license, binary PDF

fixtures, and deployment exclusions. Owner: implementation agent. Local exit

evidence: 56/56 Node tests, 20/20 canonical checks, and a passing production

build with no test/review/raw-data/model/environment files in its bundle.

The 27 PDF/workbench checks also run in Linux/Windows CI and the Pages gate.

Missing or malformed Origin headers now fail closed in source. Vercel has no

connected Git repository; the existing manual deployment is independent of

this source checkpoint. Remote CI, same-SHA Vercel verification, and the full

24-page browser flow require their own evidence; LOCAL-REVIEW-1 stays active.

The first remote runs for `74e91af` failed before PDF checks because three

Python receipt tests import pandas while the CI environments omitted the

`data` extra. The workflows now install that declared extra alongside their

existing dependencies. Remote execution of the repair must be checked before

claiming a remote software pass.

The dependency repair at `f56dba8` reached six receipt failures caused by a

hardcoded workstation path to external NHANES files. The portable repair adds

always-run synthetic builder checks and preserves three exact receipt

comparisons when `HEALTHSPAN_NHANES_DATA_ROOT` supplies the required files.

The checked scientific receipts are unchanged. Missing raw inputs produce

three explicit skips rather than a claim of exact regeneration in CI.

Order: reconcile public claims and candidate identity; implement a measurement-first

experience; verify visual/behavior states and human comprehension; publish and

inspect the actual URL. T1 closes only with T1.1-T1.8 evidence and IR0-IR3

acceptance. It operationalizes the existing milestone and preserves IR4-IR7.

M1 is the local reviewer candidate; M2 is verified publication; M3 is human

acceptance. Q0-Q4 and the measurement table in T1 define checkpoint evidence.

All milestones remain open.

The live page was visually inspected and differs materially from local work;

the latest local canonical verifier passes all required software checks, but

neither fact establishes T1 completion.

The current Pages refactor is an in-progress local reviewer-first candidate:

it renames the opening surface around frailty measurement review, replaces

engine-forward and promotional language with availability boundaries, and uses

a calmer clinical-research palette. Its exit evidence is the documented local

verifier and browser review, followed by an owner-authorized publication and

same-SHA live inspection. It does not advance E-005, IR1, or any clinical claim.

The active LOCAL-REVIEW-1 slice adds optional MiniMax-M3 PDF extraction to the

Vercel workbench. The PDF remains in the browser; only bounded extracted text

and rendered pages may be transmitted after the per-document processing notice

and de-identification confirmation. Candidates retain page, evidence, printed

value/unit/date, and validation state, and require explicit human confirmation.

The MiniMax key is server-only; same-origin checks, request bounds, and a

5-request/minute/IP Vercel Firewall rule protect the public function. The new

project is live at `https://healthspan-review-gules.vercel.app/`. The live

workbench has completed selectable, scanned, and multi-value synthetic PDF

intake through candidate review, source-page preview, edit/confirm, and JSON

export. Malformed, encrypted, and over-12 MB files were rejected locally.

Root/workbench/manual and the existing synthetic sample are smoke-checked.

Supported unit conversions and same-date conflict choice are verified.

Equivalent normalized values are marked as duplicates in deterministic tests;

the live API flags ambiguous dates and preserves their printed form. The live

browser corrected an ambiguous date, cleared its warning, recalculated edited-

value conflicts, accepted explicit human selections, and reached packet-ready

state; the app reported local download completion. The initial browser

integration did not expose the bytes, but a later read-only parse of the exact

15,281-byte download verified the exported dates, provenance, and absence of

PDF/image payloads.

Vercel rejected assignment

of the exact requested `healthspan-review.vercel.app` alias because it is

already in use; the existing deployment remains intact. Exact-hostname

assignment requires its owner to release or transfer it. This work does not

clear the five-user IR1 study, patient-data governance, or E-005.

On 2026-09-19, a separate owner-private ChatGPT Sites interaction prototype

was published to test the clinician-facing flow with a fixed synthetic record:

review provenance and missingness first, inspect a transparent FI denominator,

then request a bounded documentation draft. Its MiniMax M3 route rejects every

payload except that fixed demo record, so it cannot receive patient data. This

is interaction-design evidence only, not a user session, clinical deployment,

model validation, or IR1 result.

On 2026-09-21, the local measurement-review slice gained a separate Vercel-

ready clinician workspace at `docs/workbench.html`, routed from `/` and

`/workbench` by `vercel.json`. It is deliberately browser-local: a clinician

can load a SECA TableView CSV, add a separate canonical clinical `Field,Value,Unit`

CSV, enter the same 35 fields manually at `/manual`, or open a complete

synthetic case. The complete case shows 10 mapped equipment values, 5 regional

readings, and 35/35 canonical clinical fields with source provenance, while

partial real inputs retain explicit missingness. The workspace supports

descriptive two-scan deltas and deterministic JSON/print output. A local stdio

MCP adapter exposes the same parsing and completeness review without

 persistence or a remote patient-data endpoint.

Focused browser and Node evidence passed. This is a better direct-use

research/wellness interface, not a clinical service, patient-data host, AI

decision-support product, or E-005/IR1 result. The static workspace is now

published and verified at

`https://frailty-index-deficit-accumulation.vercel.app/`; the live root and

`/workbench` routes serve the clinician workspace, while clinical use remains

forbidden and E-005 remains blocked. The newest deployed alias contains the

complete synthetic, separate clinical CSV, and manual-entry slice; this remains

static research software, not clinical production.

The local slice now fronts purpose, intended user, synthetic scope, research-only

status and the primary example action, then leads the selected report with an

observed measurement ledger. Local Chromium captures and the current public

claim inventory are retained under `docs/reviews/`; cross-engine reruns and

human acceptance remain open. The per-check local record is

`docs/reviews/trust-maturity-2026-09-10/t1-local-qa-receipt.json`.

The complete and partial input paths now also display deterministic estimates

for all 17 major categories alongside the metrics. The complete synthetic case

computes all major category estimates, including `Joint age: 35 years`; partial

inputs compute from whatever approved fields are present and show the fields

used and coverage. Each card is labelled

`Estimated age`, preserved in the local packet and MCP output, and keeps the

existing research/wellness use boundary.

After the fresh-preview QA receipt update, the current dirty checkout reran

`uv run python scripts/verify_project.py --json`: all 20 checks passed and

`clinical_gate` remains `E-005 blocked`. This is current local verification,

not same-SHA remote or publication evidence.

The security route and dependency/runtime boundary are now recorded in

`docs/reviews/trust-maturity-2026-09-10/dependency-security-review-2026-09-10.md`;

private GitHub vulnerability reporting is confirmed disabled.

The live publication audit at

`docs/reviews/trust-maturity-2026-09-10/live-publication-audit-2026-09-10.json`

records successful remote workflows for `7fc8fca`, but also records the stale

published wording and missing live claim inventory. T1.6 remains open.

The fresh temporary clean candidate `5dd24112f6582c211b4c93b505db61c2c1e66b26`

also passes locked installation, all 20 verifier checks, documentation checks,

and installed-wheel/loopback HTTP smoke on Windows; the bounded receipt is

`docs/ir0-current-candidate-verification-2026-09-10.json`, with the prepared

freeze record at

`docs/reviews/trust-maturity-2026-09-10/candidate-freeze-manifest-2026-09-10.json`.

The snapshot predates final candidate-reference reconciliation and is not

pushed, published or remotely verified.

The repository is a substantial research-use-only engineering prototype. The

following surfaces have implementation or historical engineering evidence.

This inventory is not a current release pass:

- 35-feature input contract, minimum viable vector (MVV), deterministic

  deficit-accumulation/FI calculation, BIA calibration plumbing, and a

  biological-age response contract;

- optional native XGBoost survival adapter, explicit feature-vector manifest,

  missingness and training-quality receipts, patient-level split controls, and

  external-validation engineering harness;

- local SECA TableView parsing, synthetic Pages examples, wellness report,

  local MVV-gated assessment overlay, and stateless progress comparison;

- deterministic full-body category coverage reports with explicit measured,

  missing, and unavailable states. The target system-age profile is specified

  separately, but numeric domain ages are not yet implemented or validated;

- typed agent skill instructions, CLI/API serving, fail-closed readiness,

  release identity, runtime provenance, security headers, bounded metrics,

  installed-wheel HTTP smoke, Windows/Linux CI, and privacy/security guidance;

- public evidence documents, model-approval and external-validation templates,

  synthetic fixtures, reproducible artifact checks, and a canonical

  `scripts/verify_project.py` gate;

- a clinician-first public GitHub Pages showcase and research report scope,

  with a public-data proof ladder and separate engineering and clinical

  readiness statuses.

- an evidence-informed final report specification for a system-specific

  age-equivalent profile, including chronological-age context, measurement

  provenance, reference-band interpretation, withheld-age behavior, and the

  per-system evidence gate for any future numeric age.

- a recorded product decision baseline: private/proprietary distribution,

  research/wellness use, musculoskeletal-first validation, normative

  age-equivalent semantics, and governed external validation.

The critical limitation is intentional: `E-005` remains blocked. No real

external cohort, clinically reviewed cutoffs/reference panel, validated

uncertainty analysis, or human production-model approval is present. The

development predictor and reference panel must not be used for clinical or

real-person longevity decisions. Public Pages publication is limited to

documentation, synthetic examples, and privacy-safe public-data receipts.

On 2026-09-11, the four planned NHANES 2011-2012 intake files were retrieved

outside the repository and hashed in

`docs/REAL_DATA_INTAKE_RECEIPT_2026-09-11.json`. This makes real source fields

available for reviewed body-composition and muscle/function mapping; it does

not complete IR4 or validate any category. A follow-up intake added real DXA

bone-density, cognitive-testing, full dermatology-questionnaire fields, and a

2003-2004 direct dermatology image-reading file, so every

current category now has a real source field or measured proxy. Joint coverage now

includes arthritis/gout history and adult functional-difficulty items plus an

official 2009-2010 clinical spinal-mobility source with 5,001 records and an

NHANES III fixed-width knee-radiograph source with 2,589 age-eligible records

and bilateral radiographic fields. The source cycles and eligibility boundaries

are explicit rather than silently combined. The same 2009-2010 cycle now also

includes 5,106 ARQ questionnaire records for chronic back or neck pain and

inflammatory-back-pain context. Cycle harmonization,

joint-specific protocols, reference bands, and qualified review remain missing

or unapproved.

The new `scripts/build_category_data_receipt.py` performs the local mapping

check without emitting raw rows or measurements; its 2026-09-11 run verified

17/17 current categories with observed source fields or proxies. The follow-up

mapping adds the official Physical Functioning file's adult walking, standing,

work-limitation, and equipment fields to joint and lifestyle/function coverage,

and adds repeated systolic/diastolic examination readings to cardiovascular and

cardiorespiratory coverage. The latter also now includes baseline spirometry

volume, flow, quality and acceptable-curve fields. Lipid laboratory fields,

sleep duration/disorder fields, and the full depression screener item set have

also been added to their respective categories. Objective wrist-monitor day

summaries are now included for lifestyle/function and sleep, with separate row

and unique-participant counts because each participant can contribute multiple

days. This is source coverage evidence, not clinical validity or category-age

evidence. The companion `scripts/build_category_overlap_receipt.py` now

reports privacy-safe unique-participant coverage and pairwise category overlap

within each survey cycle in

`docs/CATEGORY_OVERLAP_RECEIPT_2026-09-11.json`. It covers five cycles,

including 16 categories with mapped participants in 2011-2012, and deliberately

performs no cross-cycle joins or identifier/measurement emission. This

strengthens participant-level data evidence without claiming a harmonized

clinical cohort. In the 2011-2012 denominator of 9,756 participants, mapped

category coverage ranges from 17.292% to 95.972%, and the all-16-category

intersection is 0 participants. The next data tranche therefore requires

explicit missingness, subsample, and eligibility handling rather than treating

the source catalog as a complete patient dataset.

An additional cycle-specific receipt now covers 17 official 2013–2014 files

for 15 categories, including body, muscle, bone, cognitive, mental-health,

sleep, function, blood, cardiovascular, immune, metabolic, kidney, joint

history, and skin questionnaire data. The category catalog exposes those

sources separately from the 2011–2012 counts. Its receipt records CDC URLs,

hashes, field identities, rows, and participant counts without committing raw

data; fluid/BIA and direct liver elastography remain absent from this cycle.

The primary intake now also has a non-destructive quality receipt for all 17

categories, counting missing rows and candidate special codes without

filtering values. This is the evidence base for the next codebook and

eligibility tranche.

An additional 2015–2016 receipt now covers 15 official files and 15 categories,

including direct body, bone, muscle, skin, blood, cardiovascular, kidney,

metabolic, laboratory liver, sleep, function, and mental-health fields. It

explicitly records the absence of BIA fluid, CFQ cognitive testing, and direct

liver elastography in that cycle. The codebook receipt now covers 81 official

CDC documentation/layout sources across seven source cycles.

The additional 2017–2018 category receipt now covers 18 official files and 15

categories, with BIA fluid and CFQ cognition explicitly absent and direct

liver elastography kept in its separate `LUX_J.XPT` receipt. The full codebook

receipt now covers 96 mapped official documentation/layout sources.

The additional 2021–2023 receipt adds 15 official files for 12 categories and

declares the absent BIA, DXA, grip, cognition, blood-pressure, spirometry, PFQ,

and objective-monitor sources. The full codebook receipt now covers 99 official

documentation/layout sources across eight source cycles.

The recent-cycle overlap receipt reports mapped all-category intersections of

0 across 15 categories in 2013–2014, 1,095 across 15 categories in 2015–2016,

873 in 2017–2018, and 1,360 across 12 categories in 2021–2023,

without emitting identifiers or performing cross-cycle joins.

The new `CATEGORY_NUMERIC_COVERAGE_RECEIPT_2026-09-11.json` verifies

non-missing numeric source fields and positive unique-participant counts for

all 17 categories. Sparse categories remain visible through their minimum

field-level counts; this is source-data coverage, not a harmonized cohort or

clinical validation.

The cycle matrix at `docs/CATEGORY_CYCLE_MATRIX_2026-09-11.json` makes the

boundary auditable: the primary multi-cycle package has all 17 categories,

2013–2014, 2005–2006, 2015–2016, and 2017–2018 have 15 each, 2007–2008 has 13, and 2021–2023 has 12. Declared absences

remain explicit and no cross-cycle joins are performed.

The quality summary at `docs/CATEGORY_QUALITY_SUMMARY_2026-09-11.json` adds

per-category missingness ranges and candidate special-code counts without

filtering values. It makes sparse and dirty fields measurable rather than

presenting source availability as data completeness.

The runtime catalog now exposes `cycle_coverage` for each category, with an

explicit `real_source_present` or `not_collected_in_cycle` state and reason.

This keeps the application from treating omitted source keys as unknown data.

The distribution receipt at `docs/CATEGORY_DISTRIBUTION_RECEIPT_2026-09-11.json`

adds quantiles and unique-participant counts for one real field in every

category. Coded fields remain labeled as source distributions, not reference

intervals.

Runtime category metadata now points each category to its representative

distribution receipt, source file, and field.

## Work-tracking synchronization

Project #4 is authoritative workflow metadata:

https://github.com/users/stancsz/projects/4/views/1

The 2026-09-10 review supersedes the historical P0/P1 completion labels.

Remote CI and Pages still fail at `2f1218b9d20b61ee9682cdae0a5a74dd79a7f653`.

A local dirty-checkout rerun of `uv run python scripts/verify_project.py --json`

now passes all required software checks and reports

`clinical_gate: E-005 blocked`; the linked receipt retains collection metadata

separately from executed-check status. A fresh Windows 3.11 installed-wheel and real

loopback HTTP smoke also passes, with its dirty-tree receipt at

`docs/ir0-wheel-smoke-2026-09-10.json`. A temporary clean snapshot at

`5dd24112f6582c211b4c93b505db61c2c1e66b26` also passes locked installation,

all 20 checks, documentation checks and installed-wheel/real loopback HTTP

smokes on Windows, recorded at

`docs/ir0-current-candidate-verification-2026-09-10.json`. The earlier

`0385ece0d3e65006cc1c58da6b2b015f2e1cd416` receipt retains the separate WSL

Ubuntu evidence. These are local evidence, not a published candidate or

publication result. P0/P1 are reopened for IR0; P2 records the existing contract only. P3/J1 are

constrained by IR4, P4/P5 by IR5, P6 by IR6, and P7/P8 by IR7. R-087 remains

unfinished and is absorbed by IR0/IR3. Board Todo includes blocked work because

the project has no Blocked option. Dependencies here explain the blockers.

The retained desktop publication capture shows the deployed surface still says

`120 / 120 passing` and `v0.1.0 · draft`; it is recorded in

`docs/reviews/trust-maturity-2026-09-10/README.md` and reinforces the open

candidate-identity and publication-reconciliation requirement.

## Current ordered plan, reviewed 2026-09-10

Worker completion review: accept the local software repair milestone only.

An independent rerun passed all 20 verifier checks, but no IR gate is closed.

IR0 still lacks published-candidate and publication evidence. The local Pages

workflow now executes the full Python suite before its evidence and deploy

checks, while the checked-in receipt remains a count receipt rather than a

pass receipt. The current local candidate passes its Windows clean-checkout

gate, but remote verification on that exact candidate remains open. A local

candidate-derived failure branch now records pytest exit 1 with the publication

step unreached, but it is not a remote candidate-branch demonstration.

IR2 retains the denominator regression as a test, while the local comparison

layer now withholds the unsupported aggregate change and reports coverage.

IR1 user-study evidence, IR3 screen-reader/actual-zoom evidence, and IR4-IR7

evidence remain outstanding.

Local Chrome QA now also covers light/dark modes, effective 2x layout

containment, print-to-PDF flow, malformed-import rejection, and page-origin

network privacy. Headed Chrome accessibility-tree review found 119 of 119

interactive controls named, four landmarks, and five polite live regions. Local

Firefox and WebKit checks cover the three target widths,

profile switching, comparison warnings, print reflow, malformed-import

rejection, local-only requests, and page errors. An automated light-theme

computed-style sweep found no failures across 977 visible leaf-text nodes with

a 4.55 minimum ratio. Human screen-reader, actual browser 200% zoom UI,

human contrast/non-color, and IR1 comprehension evidence remain open. See

GOAL.md's worker completion review for the regression and closeout evidence.

This table is the canonical execution order. It supersedes the historical

showcase tranche and P0-P8 sequencing below, which remain background context.

No IR implementation gate was completed by the planning review.

### Next milestone and dependency clarification

Prepare one frozen measurement-only reviewer package under GOAL.md section 7.

Existing local report, comparison repair and receipts are subdeliverables; no

parent IR gate is promoted. Record the selected candidate and any differences

from the temporary snapshot before reusing evidence. Finish remote release

verification while named reviewers perform the five-user study, statistical

review and manual accessibility checks on the frozen local synthetic package.

Public deployment is not a prerequisite for beginning those reviews.

The current local implementation slice is recorded in

`docs/CLAIM_INVENTORY_2026-09-10.md` and

`docs/reviews/trust-maturity-2026-09-10/README.md`. It remains a dirty preview,

not a candidate SHA or published-release result.

For each external blocker, record the missing input, owner role, next action and

review date; named owners and dates remain unassigned until accepted. Continue

independent engineering work. IR4 protocol/data preparation can proceed, but

IR5 fitting and IR7 clinical pilot remain blocked. Defer broader age expansion

and hosted-service work beyond bounded synthetic IR6 preparation until workflow

utility is demonstrated. All original gate acceptance thresholds remain in force.

| ID | Priority | Status | Owner role | Depends on | Exit evidence |

|---|---|---|---|---|---|

| IR0 | 0 | In progress, local gate passes; release blocked | Maintainer | none | Clean candidate SHA passes full Linux/Windows tests, wheel HTTP smokes and publication gate; live identity verified; licensing/visibility wording reconciled. |

| IR1 | 1 | In progress, review pack implemented; five-user study not run | Product owner and clinician | Frozen local package to start; IR0 for release closeout | One workflow and five-user task study meet GOAL thresholds against current manual workflow. |

| IR2 | 1 | In progress, local contract implemented; reviewer sign-off absent | Engineering and statistician | Draft IR1 contract to start; frozen package for review; IR0 for release | Changing measurement coverage alone cannot imply health improvement; provenance and comparison eligibility tests pass and receive statistical review. |

| IR3 | 1 | In progress, report/static boundary, browser journeys, and manual checklist delivered; automated light-theme contrast sweep passes, human review and user evidence absent | Design and documentation | Draft IR1/IR2 contract to start; their review and IR0 to close | Focused site/report, real browser and accessibility evidence, network privacy checks and user comprehension pass. |

| IR4 | 2 | Todo, qualified owners/data needed | Clinical/data lead and statistician | IR1 | One domain protocol, permitted data, baselines, independent split and prespecified acceptance thresholds approved before fitting. |

| IR5 | 2 | Blocked | ML lead and independent reviewers | IR4 | Reproducible candidate and independent comparative validation; E-005 qualified review remains blocked until approved. |

| IR6 | 2 | In progress, synthetic local review recorded; staging and governance not started | Security/operations and governance | IR2; parallel IR4/IR5 | Staging auth, capacity, monitoring, supply-chain and rollback evidence; real use additionally requires applicable approvals. |

| IR7 | 3 | Blocked | Product, clinical and operations | IR3, IR5/E-005, IR6 | Governed pilot meets frozen utility/safety thresholds and release approval, then monitored release. |

### Next agent objectives, 2026-09-10

These are ordered implementation objectives under the single active

LOCAL-REVIEW-1 contract and IR0-IR7 plan. They are not new clinical-validity claims or

parallel active GDE goals.

| Order | Objective | Agent-deliverable acceptance | Explicit boundary |

|---|---|---|---|

| A | Prepare an IR4 protocol and public-data manifest package | A reviewable, non-approving protocol names one musculoskeletal construct, intended research use, population, predictors, target, comparators, cohort eligibility, missingness, survey design, split boundary, metrics, CI precision and stop rule. A machine-checkable manifest records the chosen public files, release/access terms, URLs, hashes, units, sentinels and weights. | No raw cohort data, fitting, performance result, numeric age or approval claim. Protocol and manifest require clinical/data/statistical review before use. |

| B | Make the reviewer package executable | A prepared synthetic package contains the study script, accessibility checklist, statistical comparison-review worksheet, candidate and fixture identity, evidence links, de-identified result forms, and reviewer-role destinations. The package is ready for named review; release freezing and all human results remain open. | An agent may prepare materials but cannot simulate five users, a screen-reader reviewer, a statistician or a clinician. Missing reviews remain not run. |

| C | Reconcile a final public research release | One owner-authorized candidate SHA has clean-install, verifier, platform-smoke, remote CI, failing-test publication-block and post-deploy identity/hash/link/visual evidence. | This can close T1.6 and IR0 only when every receipt names the same candidate. It does not close E-005 or clinical production. |

The public sources, controlled-access boundary and immediate source-backed inputs

for objective A are recorded in [Wiki 017](https://github.com/stancsz/healthspan-review/blob/main/docs/wiki/017-public-evidence-inputs-for-remaining-gates.md).

Objective A now has a reviewable, non-approving protocol at

`docs/IR4_MUSCULOSKELETAL_PROTOCOL_2026-09-10.md` and a machine-checkable

planning manifest at `docs/IR4_PUBLIC_DATA_MANIFEST_2026-09-10.json`.

`py -3 -X utf8 scripts/validate_ir4_manifest.py docs/IR4_PUBLIC_DATA_MANIFEST_2026-09-10.json`

passes. The files deliberately retain null source hashes, pending codebook and

survey-design decisions, no reviewers, and `E-005` blocked.

Objective B preparation is also indexed in

`docs/reviews/trust-maturity-2026-09-10/REVIEWER_PACKAGE.md`, with a comparison

worksheet and de-identified result template. The package is review-ready but

not frozen as a release and has no human results.

The full executable acceptance contract is in [GOAL.md section 7](https://github.com/stancsz/healthspan-review/blob/main/GOAL.md#7-next-steps-and-how-to-verify-them)

and the [industry readiness review](https://github.com/stancsz/healthspan-review/blob/main/docs/INDUSTRY_READINESS_REVIEW.md).

Named owners remain unassigned; no clinical/statistical sign-off is implied.

## Documentation rule

### North Star alignment, 2026-09-10

- Deliverable: `NORTHSTAR.md`, the durable clinician-first direction and

  decision principles derived from GOAL.md.

- Owner: documentation contributor; dependency: current GOAL.md and IR0-IR7 plan.

- Status: drafted and checked for alignment; no IR gate promoted.

- Exit evidence: the document preserves the musculoskeletal-first workflow,

  IR1 usability targets, comparison integrity, evidence-gated ages, and E-005

  boundary. Wiki entry 013 and Project #4 IR1 carry the same direction.

- Research-release and clinical blockers remain those in the ordered plan above.

`README.md` is the short orientation and usage guide. Verbose operational,

scientific, evidence, and feature-contract material belongs in `docs/` and

`docs/wiki/`, with the README linking to it. New user-facing behavior must

update the relevant wiki entry and keep the README focused on what the project

is, what the model does, and how an agent uses the associated skill.

The public Pages site and research report must remain consistent with the goal,

roadmap, evaluation ledger, README, Wiki, and current product decision record.

## Goal-aligned showcase tranche

The 2026-09-01 goal adds a bounded public-facing tranche ahead of clinical

readiness work:

1. Write `docs/RESEARCH_REPORT.md` for clinicians, researchers, and investors.

   It must explain the workflow, current outputs, evidence, limitations,

   practical usage, public-data proof ladder, and both readiness definitions.

2. Refine `docs/` into a public static showcase with synthetic examples,

   local-only SECA demonstration, source-linked evidence, accessible controls,

   and an unmistakable research-use-only boundary.

3. Extend the evidence package around permitted public data: provenance,

   deterministic intake, reproducible development, patient-level holdout,

   independent public replication where appropriate, subgroup support, and

   uncertainty reporting.

4. Reconcile README, Wiki, EVAL, receipts, and Project #4 before publishing.

R-087 (Trust-pass Pages refresh, EVAL E-087): collapses the front-page evidence index, demotes the bioage readout to a `development only · withheld` disclosure, injects CI build metadata from the checked-in test receipt, corrects the joint description to limited measurement context with a null age, and adds five new unverified assumptions covering cutoff review, reference-panel age/sex banding, Gompertz parameter fitness, subgroup coverage, and the absent joint-specific validation. The clinical evidence gate (E-005) is unchanged; this is documentation-only.

Public-data evidence can advance research readiness and may contribute to a

clinical evidence package when it is independent and appropriate. It cannot by

itself establish clinical validity, transportability, safety, or approval.

## Ordered work plan

| ID | Workstream | Status | Depends on | Exit evidence |

|---|---|---|---|---|

| P0 | Publish a clean repository baseline and public-safe showcase boundary | In progress under IR0: local wording/artifact repair is present; candidate publication and licensing/visibility reconciliation remain open | none | Repository and Pages publication contain only intended source or public-safe static documentation, synthetic fixtures, receipts, and tests. No patient exports, credentials, restricted rows, model artifacts, or API deployment are published. `LICENSE.md` records the private/proprietary source decision; any external source/product use still requires written authorization. |

| P1 | Make the software gate fully green | In progress under IR0: dirty-checkout and temporary clean-candidate verifier plus local Windows wheel/HTTP smoke pass; Linux CI and Pages remain unverified | P0 | `uv run python scripts/verify_project.py --json` returns `status: passed`; Ruff format, Python/Node tests, receipts, docs, artifact checks, and real loopback serving all pass. The output still reports `clinical_gate: E-005 blocked`. |

| P2 | Freeze the agent-skill and full-body reporting contract | Complete for current measurement contract; final system-age shape documented; delivery deferred | P1 | `skills/frailty-engine/SKILL.md` documents the supported CLI/service path, current `category_reports`, uncertainty semantics, local-only SECA behavior, versioning, safe error handling, and withheld-age behavior. [`docs/SYSTEM_AGE_REPORT_SPEC.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/SYSTEM_AGE_REPORT_SPEC.md) defines the final system-specific age-equivalent profile. The typed API, Pages demo, and installed-wheel smoke expose deterministic measurement profiles, provenance/reference interpretation, safe next steps, and explicit unavailable skin/bone/brain-cognitive sections. Numeric system ages remain withheld until each domain has its own validated model and approval. |

| P3 | Freeze scientific/data provenance and domain measurement protocols | Partially implemented; clinician-first research report, public-data proof ladder, public-source intake map, and a non-approving IR4 protocol/manifest package now exist. No protocol, data manifest, or review is approved. | P1, P2, IR1, IR4 | A reviewed training manifest identifies exact NHANES/equivalent files, linkage and endpoint rules, units, quality filters, survey-design/weight semantics, split/tuning boundary, BIA transfer panel, mapper provenance, and checksums. The research report and public receipts explain what public data prove and do not prove. For each planned system age, add the construct/target, measurement protocol, repeatability plan, reference population, device/unit rules, and missingness policy; `scripts/validate_system_age_manifest.py` mechanically checks this release-review shape and fails closed on numeric-age or approval flags. Replace all development fixtures in the candidate release with approved/licensed inputs. See [Wiki 017](https://github.com/stancsz/healthspan-review/blob/main/docs/wiki/017-public-evidence-inputs-for-remaining-gates.md), `docs/IR4_MUSCULOSKELETAL_PROTOCOL_2026-09-10.md`, and `docs/IR4_PUBLIC_DATA_MANIFEST_2026-09-10.json`; clinical/data/statistical review remains required. |

| P4 | Train and package candidate overall and system-specific model releases | Blocked by P3 | P3 | A reproducible native model artifact, 36-column feature manifest, supplied Gompertz mapper, and approved reference panel cover the overall model. Any offered system age additionally has a separate domain model, feature/protocol manifest, target, uncertainty method, model/panel hashes, and human-authored approval sidecar that pass `validate_model_release.py`. No artifact is promoted by changing flags alone. |

| P5 | Complete external validation and clinical review (`E-005`) | Blocked | P4 | An approved CLSA or equivalent held-out cohort is evaluated without leakage. The evidence package contains discrimination, censoring-aware horizon calibration, biological-age/homeostatic-deviation calibration, uncertainty, missingness sensitivity, FI denominator sensitivity, clinical utility, and sex/age/ethnicity subgroup support. A qualified clinical/statistical review signs off cutoffs, panel, intended use, limitations, rollback criteria, and production approval. |

| P6 | Harden the deployment boundary | Synthetic local operations review recorded; staging and governance evidence not started | P5 | The approved artifact is served only from an installed, immutable release. Deployment has TLS, authentication/authorization, secret management, rate limiting, network policy, backups/retention rules, and an operator-owned configuration. `/readyz` is HTTP 200 only for the approved artifact/panel/uncertainty/release receipt and complete runtime provenance. |

| P7 | Run a controlled pilot | Not started | P6 | A limited, consented pilot uses a written SOP, synthetic/non-patient smoke tests, support escalation, access controls, incident handling, monitoring, and rollback. Pilot outputs are framed as wellness/healthspan estimates unless the approved intended-use review says otherwise. No outcome or intervention effect is inferred from before/after changes. |

| P8 | Release and maintain | Not started | P7 | Versioned releases have signed/retained receipts, changelogs, model/data drift review, missingness and subgroup monitoring, periodic revalidation, security patching, and a documented change-control process. Any model, panel, cutoff, feature, or mapper change re-enters the relevant approval gates. |

## Detailed acceptance criteria

### P0 — Publish a clean repository baseline

1. Record the private/proprietary distribution terms in `LICENSE.md` and the

   product decision Wiki entry; obtain a separate written agreement before

   external reuse.

2. Stage only project files. Exclude `.venv`, build/wheel smoke directories,

   caches, `.ableton-mcp` failure logs, raw SECA exports, model artifacts,

   downloaded NHANES data, credentials, and patient identifiers.

3. Commit the repository on `main`, push it to

   `https://github.com/stancsz/healthspan-review`, and

   verify that the public tree contains `skills/frailty-engine/SKILL.md`.

4. Enable/verify Actions and GitHub Pages. Pages may publish only the static

   `docs/` surface and synthetic fixtures; it must never receive patient data

   or the assessment API.

### P1 — Make the software gate fully green

Historical local fixes do not establish current release readiness. The latest

reviewed CI and Pages runs failed. Restore the clean-checkout gate under IR0,

regenerate/check the privacy-safe test and demo receipts when inputs change,

then rerun the complete gate from the locked environment. Do not call an

isolated test rerun a full release result.

Required command:

```powershell

uv run python scripts/verify_project.py --json

```

Required interpretation:

- `status: passed` means the software contract is reproducible;

- `clinical_gate: E-005 blocked` must remain visible until P5 is complete;

- a synthetic external-validation report, passing model preflight, or green

  serving smoke is not clinical validation.

### P2 — Freeze the agent-skill contract

The client integration should have one supported path and one explicit

fallback:

- preferred local path: install the locked package and invoke

  `frailty-engine assess` with a JSON request;

- optional service path: call authenticated `POST /v1/assessments` over a

  private, TLS-protected deployment boundary;

- SECA path: parse locally, collect missing MVV values explicitly, and use the

  versioned overlay; never upload or infer missing age, sex, laboratory,

  history, or functional values;

- response path: consume `metrics.biological_age.point_estimate`, FI,

  `homeostatic_deviation_score`, data-quality fields, wellness ranges, model

  boundary, and uncertainty flags without treating them as lifespan, mortality,

  diagnostic, or treatment-effect predictions.

The agent skill must fail closed on missing MVV inputs, development fixtures,

unvalidated uncertainty, model/panel mismatch, and unsafe deployment

configuration. It must never silently substitute a legacy predictor call or

fabricate missing measurements.

The finished user-facing report is specified in

  [`docs/SYSTEM_AGE_REPORT_SPEC.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/SYSTEM_AGE_REPORT_SPEC.md). Its required

semantics are:

- chronological age is calculated from date of birth and the assessment

  reference date and is shown as context, not as a biomarker;

- every system card separates observed measurements/provenance,

  age-appropriate reference interpretation, age-report status, and the safe

  next step;

- the displayed number, when approved, is a named system-specific

  age-equivalent estimate with model, target, reference panel, uncertainty,

  repeatability, validation, subgroup, and approval metadata;

- `withheld_unvalidated` is the expected result when any numeric-age evidence

  gate is incomplete; missing measurements are never treated as normal; and

- illustrative values, vendor scores, z-scores, FI values, or a copied overall

  age cannot be relabeled as a system age.

This specification is an end-state product contract, not evidence that the

current development fixtures satisfy E-005.

### P3 — Freeze scientific/data provenance

The training and validation package must be reviewable without publishing raw

health data. Freeze:

- target population, inclusion/exclusion, age range, sex/ethnicity definitions,

  endpoint, censoring, follow-up unit, and disclosure-control limitations;

- exact source URLs/releases, retrieval dates, file hashes, cycle-specific

  column maps, BIA quality filters, units, derived fields, and missing-value

  sentinels;

- survey-design declaration, weighting and variance plan, optional-feature

  missingness handling, patient-level split, tuning boundary, and sensitivity

  analyses;

- modern SECA reference-panel provenance and transfer-calibration method;

- system-specific measurement protocols, domain targets, repeatability,

  reference populations, device/unit handling, and missingness rules for every

  future age card;

- joint-health tranche: confirm whether the intended construct is joint

  function, osteoarthritis burden, imaging severity, or a separately named

  composite; select a repeatable protocol and reference population; and keep

  the card measurement-only until the per-domain evidence gate is complete;

- all FI cutoff sources and each target-population review decision;

- the fixed XGBoost recipe, random seeds, mapper provenance, dependency

  versions, and artifact-generation command.

`docs/TRAINING_MANIFEST_TEMPLATE.json` and

`docs/EXTERNAL_VALIDATION_PROTOCOL.md` are templates and review aids. Filling

them with a plausible-looking value does not constitute approval.

`docs/SYSTEM_AGE_MODEL_MANIFEST_TEMPLATE.json` is the corresponding per-domain

review aid. Run `uv run python scripts/validate_system_age_manifest.py

docs/SYSTEM_AGE_MODEL_MANIFEST_TEMPLATE.json` to check its non-approving shape;

the command does not create evidence, approve a model, or permit numeric ages.

### P4 — Train and package a candidate release

The candidate release is one immutable unit:

```text

model artifact

  + exact 36-column feature manifest

  + supplied reference panel and file hash

  + supplied Gompertz mapper provenance

  + uncertainty method and validation state

  + training/data manifest

  + human approval sidecar

  + release receipt

```

The release preflight must reject development fixture content, missing or

contradictory booleans, unknown mapper provenance, incomplete runtime

provenance, absent hashes, and a sidecar that does not bind to the exact

artifact/panel/feature order. Numeric uncertainty intervals are allowed only

after the uncertainty review has approved their construction and validity.

### P5 — Complete external validation and clinical review

This is the principal production blocker. The reviewer-owned evidence package

must include:

1. cohort identity, governance/consent or permitted-use basis, endpoint and

   censoring definitions, follow-up sufficiency, and patient-level leakage

   checks;

2. model discrimination with uncertainty and transparent denominators;

3. censoring-aware calibration for the approved horizon and the biological-age

   mapping, with a prespecified statistical analysis plan;

4. outcome-level performance and clinical-utility analysis where the intended

   workflow requires it, including prespecified decisions and thresholds;

5. subgroup results for sex, age bands, and ethnicity, with support warnings,

   missingness, events, comparable pairs, and valid replicates reported;

6. sensitivity analyses for native missingness versus complete-case handling,

   FI denominator completeness, BIA transfer assumptions, cutoffs, survey

   weights/variance, and mapper uncertainty;

7. independent review and sign-off for intended use, patient-facing language,

   reference panel, FI cutoffs, uncertainty, failure modes, monitoring, and

   stop/rollback conditions.

8. domain-specific evidence for every system age displayed: construct and

   target, measurement repeatability, reference-panel transportability,

   uncertainty, subgroup support, and evidence that the system age adds useful

   information beyond chronological age and simpler measures.

Until this package is approved, the product remains research-use-only and the

development predictor/panel cannot produce a production or clinical claim.

### P6–P8 — Deploy, pilot, and maintain

The operations contract already defines readiness, body-free logs, privacy-safe

metrics, release receipts, rollback, and SECA boundaries. Production work adds

the deployment owner's infrastructure controls and a real change-management

process. At minimum, retain:

- immutable release bundles and reproducible environment locks;

- TLS, authenticated access, secret rotation, least privilege, rate limits,

  network allow-lists, and retention/deletion controls;

- aggregate monitoring for availability, latency, errors, oversize requests,

  MVV rejection, missingness, FI denominator, model/panel identity, and

  approved drift/subgroup measures;

- a canary/pilot plan, support and incident contacts, rollback drills, and

  revalidation triggers;

- public documentation that distinguishes software evidence, external clinical

  evidence, and production approval.

## Source-of-truth documents

- [`GOAL.md`](https://github.com/stancsz/healthspan-review/blob/main/GOAL.md) — product scope, feature contract, safety boundaries,

  and required validation.

- [`docs/SYSTEM_AGE_REPORT_SPEC.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/SYSTEM_AGE_REPORT_SPEC.md) — target

  system-card format, measurement map, and numeric-age evidence gate.

- [`docs/SYSTEM_AGE_MODEL_MANIFEST_TEMPLATE.json`](https://github.com/stancsz/healthspan-review/blob/main/docs/SYSTEM_AGE_MODEL_MANIFEST_TEMPLATE.json)

  — per-domain protocol, model, uncertainty, validation, subgroup, and approval

  manifest template; it is not a production approval.

- [`docs/wiki/008-product-decisions.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/wiki/008-product-decisions.md)

  — selected product, distribution, first-domain, measurement, model, and data

  decisions.

- [`LICENSE.md`](https://github.com/stancsz/healthspan-review/blob/main/LICENSE.md) — private/proprietary distribution notice.

- [`EVAL.md`](https://github.com/stancsz/healthspan-review/blob/main/EVAL.md) — criterion-by-criterion engineering evidence; `E-005`

  is the clinical approval gate.

- [`README.md`](https://github.com/stancsz/healthspan-review/blob/main/README.md) — quick start and user-facing commands.

- [`skills/frailty-engine/SKILL.md`](https://github.com/stancsz/healthspan-review/blob/main/skills/frailty-engine/SKILL.md) — agent

  operating contract.

- [`docs/MODEL_CARD.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/MODEL_CARD.md) — intended use, limitations, and

  current evidence.

- [`docs/EXTERNAL_VALIDATION_PROTOCOL.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/EXTERNAL_VALIDATION_PROTOCOL.md)

  — future external-validation and clinical-review template.

- [`docs/MODEL_APPROVAL.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/MODEL_APPROVAL.md) — artifact/panel/sidecar

  promotion gate.

- [`docs/OPERATIONS.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/OPERATIONS.md) — serving, monitoring, rollback,

  privacy, and SECA handoff.

- [`docs/CLINICAL_ML_EVIDENCE_CROSSWALK.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/CLINICAL_ML_EVIDENCE_CROSSWALK.md)

  — standards-to-artifact map.

- [`docs/SYSTEM_AGE_REPORT_SPEC.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/SYSTEM_AGE_REPORT_SPEC.md)

  — final system-specific age-equivalent report shape and evidence gate.

## Definition of production usable

The client can plug the skill into an agent, provide a validated assessment

payload, and receive a deterministic, versioned, privacy-safe age-equivalent

healthspan readout with FI, quality, uncertainty, and wellness context. The

service is reproducible from an immutable release, operationally protected,

documented in the public wiki, and supported by approved external evidence.

The definition is not met by passing software tests alone. It is not met until

P5/E-005 is approved and P6 deployment controls are in place.

### Current READY 20-request pressure and browser/PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A fresh 20-request provider-backed acceptance run passed 20/20 across four concurrent five-request windows beginning at 09:36:15, 09:37:25, 09:38:35, and 09:39:45 UTC, spaced beyond the five-POST-per-IP-per-minute firewall. The matrix covered PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, a six-format DOCX/PDF/PNG/CSV/XLSX/opaque batch, selectable 51-page and scanned PDFs, an exact 2 MiB text file, a six-file 3 MiB batch, a clipped workbook, conflicting readings, instruction-like content, filename-collision rejection, and one-byte-over-limit rejection. All 18 analysis requests returned HTTP 200 with exact expected candidates or explicit partial/unreadable status; both invalid requests returned expected HTTP 400. Every successful upload was accounted for with no unaccounted files; the instruction-like false value was excluded and no OpenRouter-key pattern appeared.

Sanitized Vercel records correlate all 20 request IDs: 18 analysis requests have outer HTTP 200 plus completion events whose candidate/unreadable/unaccounted counts match the receipt; the two preflight rejections have outer HTTP 400 and correctly have no analysis-completion event. The raw log artifact contains only request/runtime diagnostics and synthetic fixture results. Pressure artifacts are `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT.json` and `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-vercel-logs.jsonl`.

A fresh production browser run on the same deployment returned three grounded candidates from the synthetic `current-e2e-labs.txt`: fasting glucose 98 mg/dL (line 2), HbA1c 5.6% (line 3), and albumin 4.3 g/dL (line 4). Each candidate was individually selected and confirmed before local review; the report shows 3/35 recorded and 32 missing fields. The browser downloaded the actual eight-page US-letter PDF (49,099 bytes, SHA-256 `28CB4BF22AE8B62BA7046E573A53537E8CED482615F54F6D52C0FED03BFB54F4`). Its text and all rendered pages were independently checked for selected values, source evidence, explicit missingness, withheld category ages/matched ranges, and layout; no clipping or overlap was found. The artifact and receipt are local acceptance files and are not published in this Wiki. Independent review passed. The receipt has no provider request ID; the browser confirmation sequence and matching downloaded artifact establish the round trip. No patient data was used.

Local checks: Node suite 197/197; documentation verifier passed (179 Python plus 29 Node checks in its receipt); `git diff --check` passed. The canonical project verifier passed 19/20: its only failure is `serving-contract-smoke`, which requires running from an installed distribution. `verify_package_install.py` also cannot import `frailty_engine` from the current uninstalled interpreter, so the installed-wheel smoke remains unverified. Do not present this as a fully green canonical gate.

Keep `OCA-2-R` In Progress. This 20-request run and one complete browser/PDF flow are bounded synthetic evidence, not proof of sustained availability, universal file compatibility, or future uptime; earlier provider/schema/timeout failures remain part of the record. `BIOAGE-DOMAIN-1` remains open because category-specific ages and age/sex-matched reference ranges still lack approved models, compatible panels, uncertainty, and validation. E-005 remains blocked.

### Repeated READY deployment pressure acceptance (2026-10-20 UTC)

The published alias still resolves to READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A second provider-backed 20-request run passed 20/20 across four five-request concurrent windows beginning at 10:00:29, 10:01:39, 10:02:49, and 10:03:59 UTC. Eighteen analysis calls returned HTTP 200 with exact expected values/source evidence; two expected preflight requests returned HTTP 400. The matrix repeated PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, mixed-format/opaque batches, a 51-page PDF, scanned PDF, exact 2 MiB input, six-file 3 MiB batch, clipped workbook, conflicting readings, instruction-like content, filename collision, and over-limit rejection. Clipped inputs were explicitly partial/unreviewed, opaque files were unreadable, uploads were accounted for, and the injected 999 mg/dL value was excluded.

Independent review reconciled every response ID to sanitized Vercel logs on this deployment. Outer statuses matched, all 18 completion counters agreed with the response receipt, both expected preflight rejections had no completion event, and no provider-key pattern appeared. Analysis latency ranged from 15.4 to 55.2 seconds. Reconciliation files are tracked in the OCA-2 page; the live test did not use patient data.

This adds a second consecutive 20/20 bounded matrix on the same READY deployment. It improves repeatability evidence but does not establish uptime, long-duration provider reliability, or universal file support; earlier failures remain part of the record. OCA-2-R stays In Progress. The current-deployment browser upload/confirmation/PDF flow remains supported by the preceding PDF receipt. `BIOAGE-DOMAIN-1` remains open, numeric domain ages and age/sex matched ranges stay withheld, and E-005 remains blocked.

2026-10-20 current-release timeout-recovery acceptance: READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` serves the public alias. The bounded 20-request six-format production pressure sample passed 20/20 with exact-ID HTTP 200 log reconciliation, six expected candidates per request, and complete file accounting; one case completed a two-pass evidence repair. One bulk log snapshot discrepancy was resolved with an exact-ID query. A direct five-second Sandbox/OpenCode check proved the timeout/continue runtime primitive, but did not exercise the deployed 95-second handler recovery branch. A fresh browser check uploaded synthetic `03-lab-table.csv`, returned Albumin 4.0 g/dL with exact line-2 evidence, required individual confirmation, and produced a seven-page, 46,713-byte US Letter PDF. All pages were rendered and inspected without observed layout defects. The PDF preserves 1/35 completeness, source evidence, missingness, and withheld category ages/matched ranges. The top-header Install app control was visible. Browser request ID was not retained for exact Vercel log reconciliation. Prior 17/20 and 19/20 failures remain in the record. Keep OCA-2-R In Progress; one deliberate production timeout-recovery request remains outstanding, BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked. Local PDF SHA-256: `9D3BB92671480CFCB172C21D40A4FFD619922A3618889DD25D7A2AA1C82F75B2`.

2026-10-20 current production check: READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` serves the public alias. The live workbench header shows **Install app**. The embedded browser displays browser-menu instructions because it does not expose `beforeinstallprompt`; native prompt firing remains browser-dependent. PWA-1 remains Done for the installable-shell increment; offline analysis is not claimed.

Current-release asset check: requests to `/workbench`, `/agent`, `/manifest.webmanifest`, `/service-worker.js`, `/icons/app-icon-192.png`, and `/icons/app-icon-512.png` returned HTTP 200. Content types were HTML, `application/manifest+json`, JavaScript, and PNG as expected; the worker sets `Service-Worker-Allowed: /`.

Latest acceptance evidence (2026-10-20 UTC): one synthetic four-screenshot request on READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` uploaded 1,146,639 bytes / 11,880,000 pixels and returned all 35 expected field/value/unit/file/location candidates in 37.844 seconds. Exact request `kbjsj-1792527030993-6e0f61cc3eeb` matches one HTTP 200 POST record with 35 accepted, zero rejected/evidence mismatch/unreadable/unaccounted, and no provider-key pattern. One initial OpenCode attempt exited zero; the timeout recovery branch was not invoked. OCA-2-R remains In Progress; deliberate production timeout recovery, universal file compatibility, sustained availability, BIOAGE-DOMAIN-1, and E-005 remain unresolved.

Latest acceptance evidence (2026-10-20 UTC): one synthetic request on READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` used six 2000×1800 screenshots (21.6 million pixels, 1,211,740 upload bytes) within the six-file/2 MB each/3 MB total bounds. It returned all 35 expected result values with exact field/value/unit/file/row matches and excluded synthetic values in adjacent `TEST RANGE / NOT RESULT` columns. Client HTTP 200 took 74.465 seconds. Exact request `tb9jn-1792527315571-484b07bbe311` maps to one POST log reporting 35 accepted, zero rejected/evidence mismatch/unreadable/unaccounted, and a single initial OpenCode attempt exiting zero after 70.351 seconds. No provider-key pattern appeared. This is not production timeout-recovery evidence; OCA-2-R remains In Progress.

## Candidate Preview diagnostic and current roadmap status (2026-10-20 UTC)

The latest six-image 45 MP candidate returned HTTP 200 after 267.913 seconds but accepted 0/70 measurements, marked all six files unreadable, and did not complete the second repair (exit 137). A one-page diagnostic identified non-specific current/prior column citations as the rejection cause. The prompt now requires one exact dated result column per timepoint candidate. Candidate Preview deployment `dpl_GyaFJgJDbwew18uKwXtV5asm79i1` passed one bounded follow-up with 8/8 expected values, dates, units and source file, excluded all range distractors, and had complete file accounting. Exact request `4wc6f-1792533071080-84469e24debb` matches one HTTP 200 POST log. The sensitive OpenRouter key is configured only for Preview; its value was not exposed. The production alias is unchanged. This narrow pass does not close mixed-format, 45 MP, browser/PDF, or paced-pressure acceptance. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 remains blocked. See [[Published Endpoint Timeout Recovery and Pressure Acceptance|Published-Endpoint-Timeout-Recovery-and-Pressure-Acceptance]].



## Published production mixed-format matrix (2026-10-21 UTC)

READY production deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2` passed 20/20 requests across four synthetic mixed-format windows (PDF, PNG, CSV, XLSX, DOCX, XML), five requests per window at 75-second start intervals, no retries. Client IDs match exactly once to same-deployment production POST logs; every record reports HTTP 200, six accepted candidates, zero rejects/unreadable/unaccounted files, and agent exit 0. This is bounded synthetic coverage only. The oracle was taken from earlier browser-capture data and not rebuilt from fixture bytes; evidence repair was not needed, so missing-label recovery remains untested. The run did not generate a PDF for each request. See [[Published Production Mixed-Format Pressure Matrix|Published-Production-Mixed-Format-Pressure-Matrix]] and [[Agent-to-Measurement-Review-and-PDF-Handoff]]. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open.

## Current production OCR recovery and paced acceptance (2026-10-21 UTC)

OCA-2-R remains In Progress (P0). READY production deployment
`dpl_6KztimFQZWe4Ci1djep5Yzt53dP7` serves the published alias. Independent OCR
recovery now keeps clear transcriptions available for unchecked review and
withholds ambiguous/out-of-range digits. The strict production matrix passed
12/20: text/document cohorts A/B/E passed 12/12, image cohort C 0/4, and PDF
cohort D 0/4. Exact IDs reconcile to 20 same-deployment POST logs: 19 HTTP 200,
one HTTP 502 after a 267.6-second PDF timeout; complete file accounting 19/20.
Node tests passed 269/269. See [[Current Production OCR Recovery and Paced
Acceptance|Current-Production-OCR-Recovery-and-Paced-Acceptance]].

Same-release browser-to-PDF acceptance also passed one synthetic TSV case:
one source-located candidate remained unchecked until confirmation, and the
resulting seven-page, 47,056-byte US Letter PDF was visually inspected. It
retains source evidence, missingness, and withheld domain ages. Exact request
`q7nkn-1792562908917-abc10085a343` matches one same-deployment HTTP 200 POST.

Next: investigate PDF timeout/step budget and OCR page coverage, improve safe
image/PDF partial review, then replay the independent-truth matrix and
browser-confirmation-to-PDF flow on one release. Ages and matched ranges remain
withheld pending validated models; BIOAGE-DOMAIN-1 stays open and E-005 blocked.


## STORAGE-1 — 10 GB binary and installer retention (In Progress, P2)

- **Owner:** Codex integrator; independent acceptance reviewer.
- **Dependencies:** User's cleanup request; resolved-path inventory; execution
  permission for removal of obsolete artifacts.
- **Completed:** Added the aggregate 10,000,000,000-byte retention rule to
  AGENTS.md, including external project copies, pre/post inventory, protected
  source/data/evidence, and obsolete-first cleanup. Conservative initial
  measured usage is below 1.29 GB, including the whole checkout and known
  project-named external files/folders; this is not a whole-machine audit.
- **Blocker:** Automatic approval review rejected both combined cleanup and
  separate literal-path deletion as "blocked by policy". Nothing was deleted.
  Old staging .venv (368,378,063 bytes) and redundant eng.traineddata
  (5,199,098 bytes) remain; total pending removal 373,577,161 logical bytes.
- **Exit evidence:** Both obsolete paths absent, aggregate post-cleanup
  inventory <=10 GB, independent review, and aligned Wiki/Project #4 status.
  Exact manual commands and scope: docs/wiki/064-artifact-storage-budget.md.
- **Readiness:** No change to OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, or
  E-005 blocked. This rule is not an OS filesystem quota.

