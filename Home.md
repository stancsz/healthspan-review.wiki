## Current Cloudflare checkpoint - 2026-10-27

Release `7473412ec297`, Worker `3b3f90bd-43f3-41f2-8f0d-0f4fc0251ec1`, image `sha256:02c6555defc4d3ad06ce3721c3f77570bacd67a5c9bb1c95f243a03d4233b954`, is live at [the app](https://healthspan-review.stancsz.workers.dev/agent). Root408 tests and native PDF/EML/YAML/JSON/recovery proofs are reused by verified unchanged API/runner/image identities; Cloudflare26/26 and types are fresh. Nine image files match the current manifest. The edge-only fixed app prefix isolates the per-IP rate counter from raw-IP counters in shared namespace1001, retaining six/60seconds and429before allocation. Regression exercises actual transpiled Worker.fetch: rawIPcounter90 unaffected, six admissions thenseventh429; oldcodefails and independentreviewpasses. Localconfiguration collision is verified; exact historical cross-app traffic causality remains unproven. M3.1 Flash, deadlines, isolated request workspaces, source validators, warnings and server-only credentials remain.

The preceding738cf980 release passed a fresh50.618second six-fact PDF confirmation/export and71.471second six-fact E preflight. Its attempted first pressure window returnedfour429 andone source-correct200, despite documented85seconds of pacing. This prompted counter isolation; that failed window is retained and does not count as full pressure acceptance. The sequential generated-warning bookkeeping fix is locally reproduced and reviewed; exact prior live failure causality remains unproven.

Current747 E preflight passes allsix source facts in49.338seconds. Current PDF request334cc837-db51-4957-8d2c-644f285592b9 returns200 in101.748seconds with allsix correct source facts/pages and disclosed OCR uncertainty, but retains an opaque explicit unreadable claim about page2/HbA1c after independent retranscription. The current exact warning scope cannot safely be inferred from truncated prose, so confirmation/export acceptance stays failed and the20-request run has not started. No warning or oracle was waived. Council supports optional structured field/page/date/timepoint attribution for future readability warnings, retaining all untyped/general warnings; only an independently source-validated exact-role repair may move its precisely attributed earlier warning into candidate uncertainty for explicit human confirmation/export. One bounded write-enabled LiteLLM4000/default CLI leaf is implementing that narrow API/test change; local acceptance and publication remain pending.

Four-page generic UI and current public HTML/direct JavaScript scan pass. The scan covers six Cloudflare/GitHub Pages resources and three known provider-key prefixes only; no history, unreferenced assets, unknown secret formats or third-party scripts were checked. The live Worker lists OPENROUTER_API_KEY as secret_text; its value was not read or printed. Last known-root/images/task-era-cache inventory5765762404 conservative logicalbytes is below10GB, with current plus one rollback; unknown copies, cache overlap and unmeasured physical reclamation remain explicit.

CF-1/OCA-2-R remain In Progress; APP-COPY-1 Done. Owner permits disclosed OCR uncertainty only with explicit human confirmation; original strict warning-free diagnostic remains separate. E-005 remains Todo with external-validation dependency blocked. No clinical-readiness or age-estimate claim. Evidence `.tmp/rate-isolation-acceptance-20261027/`, `.tmp/cloudflare-matrix-1793160885602/receipt.json`. Operational docs update after the immutable deployment snapshot.


Older checkpoints below are historical.

[//]: # (2026-10-21 concurrency and candidate-to-PDF acceptance)
> Latest local OCA-2-R checkpoint: 24 simultaneous synthetic endpoint requests pass in separate mocked sandboxes with exact filename/value isolation and cleanup. A source-validated candidate confirmation test also builds a PDF with the local renderer and verifies the selected value retains its filename, line, and evidence; the competing reading is disclosed but excluded from confirmed counts. Full Node suite: 375/375; docs and canonical project verification pass. The PDF test checks renderer bytes, not a browser-saved download, and endpoint capacity remains unverified at the published runtime while Sandbox startup is unavailable until 2026-11-01 00:00 UTC. E-005 remains blocked; ages/reference ranges remain withheld. See [[Concurrent-Isolation-and-PDF-Provenance]].

[//]: # (2026-10-21 mixed-source endpoint acceptance)
> Latest local OCA-2-R checkpoint: a mixed RTF/YAML/log measurement endpoint integration test now exercises 12 changing synthetic uploads, verifies exact bundled source citations and candidate tuples, and rejects cross-file and cross-record claims. Full local Node suite: 373/373; docs and canonical project verification pass. The test mocks the OpenCode/Sandbox boundary; live runtime, same-release browser-to-PDF, and production pressure acceptance remain open because Sandbox startup is unavailable until 2026-11-01 00:00 UTC. E-005 remains blocked and ages/reference ranges remain withheld. See [[Mixed-Format-Endpoint-Integration]].

[//]: # (2026-10-21 adjacent-line PDF omission coverage)
> Latest OCA-2-R local follow-up: PDF page coverage now scans bounded adjacent-line windows and stops cross-line matching at another field label while preserving same-line panels. The warning-only change catches split OCR label/value/unit text while keeping reference-range-only text unflagged. Focused tests pass 4/4 and the Node suite passes 290/290. This is not deployed; the public browser upload was not exercised in this run. See [[PDF-Adjacent-Line-Coverage]]. OCA-2-R remains In Progress.
[//]: # (2026-10-21 latest production prompt follow-up)
> Latest OCA-2-R checkpoint, 2026-10-21 UTC: READY production `dpl_BeeT8EPijpc7zsZGGEvBJZ5Hm7jt` serves the alias. A narrow prompt fix now retains explicit readable values in synthetic/demo/test-labeled files. One isolated six-file YAML/LOG/EML/RTF/TXT/TSV replay returned six exact grounded candidates and reconciles to HTTP 200 with six accepted and zero rejected/unreadable/unaccounted. The preceding current-release arbitrary-format run still failed and its WebP decimal error, TIFF unreadability, PDF omission and inconsistent Office/text results remain open. This does not establish broad reliability or reference-range exclusion. Numeric domain ages and matched ranges remain withheld. See [[Current-Production-Arbitrary-Format-Rerun]]. OCA-2-R remains In Progress.
> Latest OCA-2-R checkpoint, 2026-10-21 UTC: the 20-request matrix on READY `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` returned HTTP 200 for all requests and all 120 tuples passed independent source checks; the old 18/20 count was file-status-only; a candidate-level regrade found only 7/20 requests with no uncertainty notes. Two targeted partial-result PDF requests later omitted creatinine from page 4 without an incomplete warning. Local OCR shows why: `Creatinine: 1.4mgidl.`. Follow-up testing also found that the API counted a model candidate with that OCR-confused unit, although the browser disabled confirmation. The local server now rejects unsupported candidate units and keeps page 4 incomplete; the supported `mmol/L` conversion still passes. Full suite 289/289. These corrections are not deployed because Vercel's daily deployment cap was reached. OCA-2-R remains In Progress; see [[Published PDF Page Coverage Guard|Published-PDF-Page-Coverage-Guard]]. No clinical readiness is implied.

[//]: # (2026-10-21 current production mixed-format acceptance)
> Current OCA-2-R checkpoint, 2026-10-21 UTC: the published alias resolves to READY deployment `dpl_9tDxYb2ChYwHvaw8eCHDwhthQa17`. A fresh paced matrix passed 20/20 six-format requests (120 independently sourced tuples), each reconciled to a same-deployment HTTP 200 log on the initial attempt. A six-format browser flow produced six cited candidates, manual confirmation and an inspected 8-page PDF while preserving a 6/35 incomplete record. Partial/corrupt-file handling and a source-grounded adversarial prompt also passed. These bounded results do not establish universal support or sustained availability; the separate 45 MP workbench 502 and subsequent recovery remain material. Evidence repair was not exercised; domain ages and matched ranges remain unavailable. See [[Published Current Production Mixed-Format Pressure|Published-Current-Production-Mixed-Format-Pressure]]. OCA-2-R remains In Progress.
# Frailty Engine

[//]: # (2026-10-21 production 45 MP update)
> Current OCA-2-R result, 2026-10-21 UTC: the workbench prompts now explicitly treat synthetic/demo/not-a-patient banners as descriptive metadata and exclude reference/test-range placeholders. A Preview 45 MP replay and an exact-prompt production API replay each returned 70/70 tuples in about 97–101 seconds. On the published production UI, one run still timed out at the sandbox deadline; a second recovered and completed a 35/35 review plus a visually inspected 23-page PDF in 233.5 seconds. The PDF withholds category ages and matched ranges. The manifest-derived oracle was not independently reconstructed from image pixels, and one successful UI retry does not establish sustained reliability. OCA-2-R stays In Progress. See [[Published-Production-45MP-and-Workbench-Timeout]].

[//]: # (2026-10-21 published production acceptance)
> Current OCA-2-R update, 2026-10-21 UTC: the published alias resolves to READY deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2`. Four paced windows of five mixed-format requests passed 20/20, and all client IDs reconcile exactly once to same-deployment POST logs with HTTP 200, six accepted candidates, zero rejects/unreadable/unaccounted, and OpenCode exit 0. This is bounded synthetic pressure acceptance; it does not establish universal format compatibility, sustained reliability, or clinical readiness. Screenshot evidence included the HbA1c label/value/unit, but the harness oracle came from prior browser captures and its citation predicate did not independently require label/unit. The image-repair branch was not exercised. See [[Published Production Mixed-Format Pressure Matrix|Published-Production-Mixed-Format-Pressure-Matrix]] and [[Agent-to-Measurement-Review-and-PDF-Handoff]]. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open.

> Current 2026-10-20: PWA-1 adds an **Install app** action to each app header,
> with a directly linked standalone manifest and bounded app-shell service worker. It is
> live on Vercel and GitHub Pages; the browser-menu fallback passed acceptance.
> See [[Installable Browser App|Installable-Browser-App]]
> and the current [repository roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md).

> Current OCA-2-R checkpoint, 2026-10-20: an exact dated-column prompt correction passed one bounded synthetic Preview run (8/8 current/prior values, no range leakage, complete file accounting). The latest large 45 MP candidate request still failed to accept any of 70 candidates, so broad reliability work remains In Progress and production was not changed. See [[Published Endpoint Timeout Recovery and Pressure Acceptance|Published-Endpoint-Timeout-Recovery-and-Pressure-Acceptance]].

> Current 2026-10-19: [the OpenCode file workspace](https://github.com/stancsz/healthspan-review/wiki/OpenCode-Research-File-Workspace) is live at [the production app](https://healthspan-review-gules.vercel.app/agent). CSV, PDF, screenshot, and mixed PDF/image synthetic runs passed through OpenCode, including a real browser picker, consent, and submit flow. API consent is enforced; the provider key remains server-side. Feature acceptance is READY for the documented bounded synthetic/de-identified scope. Production feature deployment `dpl_FWWst1FSjvuiEaCFvcf2RnQuS2fs`; source commits `efd678d` and `6ba8164` are pushed and Project #4 OCA-1 is Done. This does not approve patient data or clinical use.

> Current report, 2026-10-19: [the downloadable measurement PDF](https://github.com/stancsz/healthspan-review/wiki/OpenCode-Measurement-Review-and-PDF) includes 17 domain coverage cards and the full 35-field profile. The requested per-domain numeric-age and age/sex reference work is tracked as BIOAGE-DOMAIN-1; no validated domain-age model or approved patient panel is currently available. The current local five-page PDF revision still needs live verification. This is not clinical validation or approval to submit identifiable health data.

> Current publication, 2026-10-08: [the complete research app](https://healthspan-review-gules.vercel.app/) is published and independently accepted for synthetic workflows. [Publication details](https://github.com/stancsz/healthspan-review/wiki/App-Revamp-2026-10-08) record source `55722fc`, Linux/Windows CI, Pages, Vercel asset readback, 85 app Node tests and 20 canonical checks. APP-REVAMP-1 and FRM-2 are Done for this bounded synthetic increment; LOCAL-REVIEW-1 remains active. Numeric system ages are withheld and browser FI is not computed. E-005, five-user value study, real-patient governance, exact requested hostname, native mobile keyboards and human screen-reader acceptance remain open. Older dated checkpoints below are retained history.


> 2026-10-08 strategy refresh: the same [MyForme study](https://github.com/stancsz/healthspan-review/wiki/MyForme-Product-Reshape-2026-10-07) now specifies the clinic buying loop, proposed modules, approval/rule precedence and narrow commercial experiment. Independent strategy review is READY; implementation is unchanged. FRM-1 through FRM-4 remain Todo, LOCAL-REVIEW-1 remains active and E-005 blocked. The prior privacy-policy observation was not freshly verified. Patient hosting/coaching and clinical/commercial readiness remain unapproved or unverified.

> 2026-10-07 strategy checkpoint: [MyForme comparison and clinic-companion proposal](https://github.com/stancsz/healthspan-review/wiki/MyForme-Product-Reshape-2026-10-07) is complete for planning only. FRM-1 through FRM-4 remain Todo: repair unsupported heuristic-age output, prototype a synthetic approved-plan/check-in loop, obtain actual workflow-value evidence, then review hosted governance and later one wearable connector. LOCAL-REVIEW-1 remains active and E-005 blocked. Existing heuristic system ages contradict the governing withholding policy; browser FI is not computed. Code is unchanged. Patient coaching/hosting is not approved, and no clinical/commercial readiness is established. See [the ordered roadmap](https://github.com/stancsz/healthspan-review/wiki/Roadmap).

> Current review, 2026-09-30: research-use-only prototype. LOCAL-REVIEW-1 accepts consent-gated, source-cited PDF input up to 50 pages / 12 MiB. A live synthetic selectable-text fixture completed nine paced batches, surfaced citations on pages 1, 7, 13, 19, 49, and 50, supported page-50 preview and confirmation, and produced a 15,721-byte JSON readback with confirmed values from pages 1/49/50 and no PDF/image payload. Consent withdrawal cancelled a pacing wait; 51-page input was rejected locally without a POST. Capacity commit `c899c94` passed Linux/Windows verification ([36740473800](https://github.com/stancsz/healthspan-review/actions/runs/36740473800)) and Pages verification/deployment ([36740473857](https://github.com/stancsz/healthspan-review/actions/runs/36740473857)). Ready production deployment `dpl_9QhSvPvdDKBzpfED3b4ZkcUYsbQW` reports the exact source SHA and matching deployed UI/helper asset hashes; docs-only commit `5c505e9e319f1f1dd50230fb5d6b84264e649526` passed Linux/Windows verification ([36740981343](https://github.com/stancsz/healthspan-review/actions/runs/36740981343)) and Pages verification/deployment ([36740981356](https://github.com/stancsz/healthspan-review/actions/runs/36740981356)). Latest Ready deployment `dpl_2cjUYne56RprWGGCe1FS3ucwrWyF` reports that exact source SHA; `/` returned 200, the 50-page notice was visible, and `GET /api/extract-pdf` returned the expected 405 guard. Local checks: 68 Node tests, 176 Python tests with three external-data skips, and 20/20 canonical checks. This establishes the tested synthetic selectable-text flow; scanned-only 50-page input and live 429 recovery were not separately exercised. The five-user IR1 workflow comparison and patient-data governance remain open; E-005 remains blocked. Synthetic engineering results do not establish clinical validity or permission to process patient data.

The Frailty Engine is a research-use-only Python package and agent skill for a
deterministic deficit-accumulation score, BIA calibration plumbing, and an
age-equivalent healthspan readout.

## Start here

- [[Getting Started]] — install the package, run a sample assessment, and use
  the agent skill.
- [[Roadmap]] — the ordered path from this engineering prototype to a
  production-usable client integration.
- [[Evidence and Validation]] — what is verified, what is synthetic, and what
  still requires external clinical review.
- [[Local-Measurement-Review-Pack]] — PDF-assisted measurement entry,
  deployment state, and privacy/acceptance boundary.
- [[OpenCode-Research-File-Workspace]] — opt-in, bounded OpenCode file analysis.
- [[OpenCode-Measurement-Review-and-PDF]] — confirmed file measurements,
  domain-age status, and the downloadable report.
- [[Vercel Clinician Workspace|Vercel-Clinician-Workspace]] — workspace usage, PDF page limits, and deployment/source verification boundaries.
- [[System-Specific Age Report]] — the target system-by-system report shape,
  measurement map, terminology, and numeric-age evidence gate.
- [[Operations and Safety]] — serving, readiness, privacy, rollback, and the
  SECA/PDF handoff boundaries.
- [[Research Report]] — the clinician-first measurement-review narrative,
  evidence ledger, limitations, readiness gates, and practical usage.
- [[Comparison Integrity]] — how item coverage and provenance prevent an
  unsupported aggregate progress interpretation.
- [[Frontier-Token-Value-Measurement]] — the paired-run token measurement
  contract and the boundary between synthetic mechanics and real savings.
- [[Clinician-Flow-Prototype]] — the owner-private synthetic interaction
  prototype and its non-clinical boundary.

## Important status

`E-005` remains blocked. There is no approved external cohort, clinically
approved cutoff/reference panel, validated uncertainty package, or human
production-model approval in this repository. Do not use this project for
diagnosis, treatment decisions, lifespan or mortality prediction, or real-person
clinical decisions.

The repository source of truth is on
[GitHub](https://github.com/stancsz/healthspan-review).

## Product direction

- [[North Star|North-Star]]: clinician-first measurement review, success
targets, and decision principles.

## Active execution goal

[OCA-2-R](OpenCode-Research-File-Workspace) is the current published-agent and
file-to-PDF production-reliability goal. [BIOAGE-DOMAIN-1](System-Specific-Age-Report)
remains In Progress; numeric category ages and matched ranges are withheld pending
approved model, reference, and validation evidence. [LOCAL-REVIEW-1](Local-Measurement-Review-Pack)
is the underlying measurement contract. VALUE-TOKEN-1 is completed as a bounded
measurement apparatus; its receipt verifies mechanics only and real paired runs
remain unavailable.

The [2026-09-11 work log](021-work-log-2026-09-11) records earlier engineering
changes and verification evidence; the active contract/roadmap contain newer
PDF and deployment state.

- [Clinic Companion Preview](Clinic-Companion-Preview): local synthetic clinic workflow.
- [Estimated Age Signals](Estimated-Age-Signals): numeric outputs withheld pending evidence.

- [[Published-Endpoint-Timeout-Recovery-and-Pressure-Acceptance]] — bounded agent timeout behavior, production pressure evidence, and current prior-date acceptance status.

- [[Agent-to-Measurement-Review-and-PDF-Handoff]] — bounded production browser evidence for candidate confirmation and PDF export, with age-model and reliability limits.

- [[Published-Current-Production-Format-Hardening]] — current production XML/XLSX/image hardening, bounded replay evidence, and open format/age-model limits.
- [[Current-Production-Arbitrary-Format-Rerun]] — current-production rerun details, format-specific correctness defects, and the invalid overlapping 403 windows.

* [[Current-Production-Arbitrary-Format-Rerun|Current-production arbitrary-format rerun]] — failed stress run, labeled-value prompt fix follow-up, and remaining reliability limits.

- [[Published-Preview-Visual-Review-Safety-and-OCR-Timeout-Bounds]] — OCR source uncertainty, shared visual-pixel budget, failed Preview image oracle, and remaining UI-to-PDF acceptance.

- [[Current-Production-Paced-Matrix-and-WebP-to-PDF-Acceptance]] — current release 20-request exact-log matrix, production WebP-to-PDF sample, and remaining image/PDF correctness failures.

- [[Current Production OCR Recovery and Paced Acceptance]] — READY release `dpl_6KztimFQZWe4Ci1djep5Yzt53dP7`, 12/20 strict passes, image/PDF gaps, timeout, and next acceptance work.

- [[Current-Production-Final-Paced-Matrix]] — latest 20-request production acceptance, latency, and unresolved image/PDF gaps; OCA-2-R remains In Progress.

- [[Latest-Production-PDF-Export]] — report script cache refresh, current-deployment browser-to-PDF evidence, and remaining image/PDF extraction gaps.

- [[Production-Visual-OCR-Recovery-Replay]] — guarded OCR disagreement validation and latest image/PDF replay with remaining acceptance gaps. — guarded OCR disagreement validation and latest image/PDF replay with remaining acceptance gaps.
- [[Published-Agent-Upload-Filename-Evidence]] — screenshot/CSV Preview and production replay, original-name handling, and remaining reliability limits.

- [[048-Published-PDF-Browser-Acceptance]] — synthetic browser-to-PDF flow, warning-state render, candidate-uncertainty regrade, and published Blob-save limit.

- [[049-Current-Release-Partial-Corrupt-Input-Acceptance]] — current-release mixed valid/unreadable upload acceptance and scope limits.

- [[050-Production-Matrix-Harness-Hardening]] — uncertainty-aware strict scoring, deployment binding, and exact-ID log retention for the next paced matrix.
- [[051-Production-45MP-Current-Prior-Image-Acceptance]] — current 45 MP image extraction outcome, source uncertainty, and matching PDF acceptance gates.
- [[052-Dated-Image-OCR-Geometry-Recovery]] — local dated current-column OCR geometry, conservative candidate recovery, adversarial checks, and remaining release and coverage limits.
- [[053-Hybrid-Scan-and-Sandbox-Availability]] — real-byte hybrid PDF/TIFF OCR integration, the latest exact-source production pressure matrix, and the Vercel Sandbox HTTP 402 gate.

- [[RTF-Paragraph-Preparation-and-Capacity-Check]] — bounded RTF paragraph extraction, source citation checks, and the latest published Sandbox capacity failure.
- [[058-local-browser-pdf-blob-review]] — local Chrome candidate confirmation and seven-page PDF Blob inspection, with the canceled browser save and mocked runtime limits.
- [[059-mixed-format-concurrency-isolation]] — 24 simultaneous mixed-format reviews with unique values, cross-request rejection, one failed request, sibling completion, and cleanup; mocks do not establish published reliability.
- [[060-published-workbench-pdf-download]] — completed public workbench PDF download and seven-page visual review; no agent request during the capacity block.
- [[061-local-ocr-concurrency-acceptance]] — real local PDF.js/Sharp/Tesseract preparation overlap, exact visual-source checks, failure accounting, and production limits.
- [[Concurrent-endpoint-OCR-source-evidence]] — local mixed-file endpoint-handler concurrency, exact OCR evidence, per-request byte scoping, and live-runtime limits.

- [[Endpoint-to-confirmed-PDF-integration]] — same-response multi-file agent candidates through manual confirmation state into the report PDF, with mocked-runtime and browser-download limits.

## Project artifact retention — 2026-10-21

[[Artifact-Storage-Budget]] records the combined 10 GB binary/installer/build
budget. Initial measured checkout plus known external project copies is below
1.29 GB. STORAGE-1 remains In Progress: automatic approval review blocked
373,577,161 logical bytes of obsolete-file deletion; nothing was deleted.

- [Web agent browser acceptance and reproduced outage](065-Web-Agent-Browser-Acceptance) — 2026-10-27: real browser upload fails at Sandbox startup; repeatable web release gate and local regression.
