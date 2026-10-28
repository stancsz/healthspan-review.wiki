## Six-image reliability candidate — 2026-10-28

A local six-image prepared-input candidate retains original sources, attests source and converted image hashes, requires complete frame coverage and an untruncated source bundle, and preserves OCR warnings and confirmation. Image conversion runs in a bounded child with the remaining shared visual pixel budget checked before frame conversion. Timed-out children receive bounded termination and escalation; unconfirmed closure fails the request before the model can run. Independent review found the previously identified budget and termination defects corrected. The API suite passed 222/222 and runner tests 24/24; an independent focused review passed six checks. The real TIFF check uses a two-frame fixture; pixel accounting conservatively overcounts stacked frames. These are local tests, not proof of model quality or native six-image delivery.

The previous delegated Windows sandbox denied Docker access. No workaround, build, deployment, or native six-image replay was performed. Confirm actual six-image bytes, source bundle, initial tool suppression and continuation in the packaged runtime before considering publication, then verify affected live cohort and full same-release pressure acceptance. The cause of the live image timeout remains unproven. The served release remains 8ec21; the latest recorded pressure run passed 4/5, with full 20-request acceptance unmet. CF-1 and OCA-2-R remain In Progress; OCR uncertainty requires explicit human confirmation. Evidence: `.tmp/image-conversion-safety-worker-20261028/findings.md`, `.tmp/image-attestation-worker-20261028/`, `.tmp/cloudflare-matrix-1793175785934/receipt.json`.

## Local timeout syntax diagnostic — 2026-10-28

A bounded LiteLLM CLI worker added a local, fixed-enum syntax label to timeout tool snapshots. It recognizes only a narrow literal leading executable basename and maps compounds, dynamic Python `-c`, shell wrappers, non-ASCII, control characters, malformed and oversized inputs to `unknown`. It never outputs commands, arguments, paths, filenames, source text, values or hashes. The label describes syntax, not verified executable identity, execution or timeout cause. Parent refined the label and independent review approved privacy and truthfulness; runner tests pass 23/23. Existing tool name/status schema and model, deadlines, isolation, validators, warnings and public response are unchanged.

OpenCode's [v1.15.10 tool-state types](https://github.com/anomalyco/opencode/blob/v1.15.10/packages/sdk/js/src/gen/types.gen.ts) and [shell implementation](https://github.com/anomalyco/opencode/blob/v1.15.10/packages/opencode/src/tool/shell.ts) support the source-level possibility of structured input and a command parameter; they do not prove the failed live request contained one. The delegated worker's Windows sandbox denied Docker access and its OpenCode CLI failed creating the existing config directory (`EEXIST`); no Docker/native replay was attempted to evade that restriction. Native runtime compatibility and live diagnostic usefulness remain unverified. No build, deployment or provider test was performed. The live release remains 8ec21, prior image pressure failure remains 4/5 and full 20-request acceptance is unmet. CF-1/OCA-2-R In Progress; evidence `.tmp/tool-operation-worker-20261028/` and `.tmp/tool-syntax-worker-20261028/`.

## Image OCR replay and timeout-log privacy — 2026-10-28

A network-disabled replay in the current packaged image prepared the same six synthetic image fixtures. OCR completed for all six in 1.496 seconds; with a reconstructed empty review, five source-labelled values were recovered and the albumin OCR reading `46 g/dL` was rejected as out of bounds rather than guessed. This is a local synthetic replay, not the same live request and not proof of its timeout cause. Evidence `.tmp/image-native-ocr-20261028/receipt.json`.

A bounded worker proposed only relabeling timeout tool names, which adds no causal information. Parent retained the privacy improvement as a local fixed allowlist for tool names/statuses, preserving the existing `name` field and known tool distinctions while mapping arbitrary text to `unknown`; independent review approved the scoped refinement. Runner tests pass 22/22. This is not deployed and does not fix the live timeout. Full same-release pressure acceptance remains unmet; CF-1/OCA-2-R In Progress. Evidence `.tmp/tool-category-worker-20261028/`.

## Current release: correlated recovery diagnostics live — 2026-10-28

Release `8ec21ba59c33d3747ebbbb2a4cfe394c3d27957c79b0e62598452a734fb62aa4`, Worker `06c9bed6-cde6-45a4-abf6-18f3589dd53b`, pinned image `sha256:1d41318eab734f3c5fc132b40b8446456e903fcfe9792d18acc8b882b0331f37`, is live with M3.1 Flash. Candidate source and packaging passed independent review, 434/434 root tests, 31/31 Cloudflare tests, types, native lifecycle and controlled native continuation. Wrangler image preparation took 613 seconds and completed; the previous pending checkpoint is historical.

Fresh hosted sample and six-page PDF confirmation/export passed with independent report review. Request `2016b5a9-e512-4b0f-9a27-b8361c57ddc4` correlated to this Worker and emitted exactly one allowlisted private stage event: six OCR measurement lines, two rejected OCR readings, two correction targets with two available images and two resolved mismatches. The actual public response omitted the private diagnostic. This is aggregate instrumentation, not per-field causality or proof for killed jobs. The fresh concurrent pressure run stopped at 4/5 policy passes: image request `f1c049d6-b735-4491-b633-71e3f335a955` returned 502 after 271.852 seconds and two command timeouts. OCR preparation took 4.549 seconds; the trace shows read/bash activity, including a running bash at the second timeout, and both aborts settled idle. Recovery counters were zero because no final review was parsed, not proof OCR found no text. The other four cohorts passed. A bounded investigation found the trace does not reveal tool arguments or prove redundant work; expanding the prepared-input guard for images could weaken source verification. No speculative fix was made and the cause remains unproven. The previous release 8cae stopped at 14/15 with page-4 creatinine withheld and remains failed. Full 20-request acceptance is unverified. Evidence `.tmp/cloudflare-matrix-1793175785934/receipt.json` and `.tmp/recovery-boundary-worker-20261028/matrix-stage-summary.json`. CF-1/OCA-2-R In Progress; APP-SAMPLE-1 and APP-COPY-1 Done; external validation remains blocked. Evidence `.tmp/recovery-boundary-worker-20261028/`.

One obsolete local image and temporary archive were removed after receipts; current and one rollback image retained. Known roots/images/task-era cache total 6,410,241,570 conservative logical bytes after cleanup, below 10 GB. Unknown copies, cache overlap and physical reclamation remain unmeasured. No clinical-readiness claim.

## Recovery diagnostics candidate — deployment pending — 2026-10-28

A privacy-preserving stage diagnostic was prepared to carry aggregate OCR-recovery counts, correction-target/image availability, fixed correction status and bounded stage durations through the private job result to a Worker log correlated with its generated request ID. No filenames, OCR text, values or prompts are included in the new diagnostic. The Worker strips the private diagnostic from its completion log and does not include it in the public response. Independent review accepted the local source and built-image checks. A real container-job failure proof verifies private transport for a normal handler error; killed jobs, direct-correction exceptions and hosted transport remain unverified. Counters are aggregate and do not establish the cause of a specific omitted field.

Candidate release `8ec21ba59c33d3747ebbbb2a4cfe394c3d27957c79b0e62598452a734fb62aa4` pins image `sha256:1d41318eab734f3c5fc132b40b8446456e903fcfe9792d18acc8b882b0331f37`. Root 434/434, Cloudflare 31/31, types, packaged native continuation and expiry checks pass. A single Wrangler deployment was started at 08:08 UTC and is still running in image preparation; no completion has been observed. The public version check still reports release `8caefc720ef739a087dc23090ea8a90a21698ed1afcbfd3bfef6d1db8b53acbc`. Do not repeat the deployment while that process is active. Hosted diagnostic verification and full 20-request pressure acceptance remain open. CF-1/OCA-2-R In Progress. Evidence `.tmp/recovery-boundary-worker-20261028/`.

One obsolete local image was removed after recording its digest, with the deployed image retained as rollback; a temporary candidate archive remains while deployment is pending. Known roots/images/task-era cache total 6,637,645,537 conservative logical bytes after archive creation, below 10 GB; unknown copies, cache overlap and physical reclamation are not measured.

## Current Cloudflare release: runner fix live; PDF pressure failure — 2026-10-28

Release `8caefc720ef739a087dc23090ea8a90a21698ed1afcbfd3bfef6d1db8b53acbc`, Worker `442a9d56-4454-4e71-80fb-59ffc6faa332`, pinned image `sha256:cc96bc779f76ac46f5685be81f47cc92f2cd0d145e8b76f24173e644d772103d`, is live at https://healthspan-review.stancsz.workers.dev/agent with M3.1 Flash. A local runner deadline classification repair is deployed; root 432/432, Cloudflare 28/28 and types passed. Built-image tests used actual child processes and native OpenCode 1.15.10 with a controlled local model, verified initial source attachments and same-session continuation; they do not prove live model quality or explain the earlier image timeout.

Fresh hosted synthetic sample and six-page PDF confirmation/export journeys passed with independent report review. The current concurrent matrix stopped after three batches at 14/15 policy passes: PDF request `e9e455b1-acca-4513-87c6-1e26b0338a4a` returned five exact values and withheld creatinine on page 4 with explicit unreadable/coverage warnings. One command timeout recovered after idle settlement in 84 ms; HTTP 200 does not make the result complete. All 15 requests correlated to this Worker. A bounded worker confirmed the page-4 source but found the same-request OCR text, rejected candidate details and visual-correction outcome were not captured; cause remains unproven and no speculative repair was made. Full 20-request acceptance is not met. Original strict warning-free results remain separate, and OCR uncertainty requires explicit human confirmation. CF-1/OCA-2-R In Progress; APP-SAMPLE-1 and APP-COPY-1 Done; E-005 external validation remains blocked. Evidence `.tmp/runner-native-acceptance-20261028/` and `.tmp/cloudflare-matrix-1793172925821/receipt.json`.

A six-asset public scan found no known provider-key prefixes; it excludes Git history, unreferenced assets, unknown formats and third-party scripts. Registry initially rejected an image attestation with HTTP 400; an image built without that attestation was independently rechecked and successfully published. One obsolete rollback image and temporary archives were removed after recording receipts; current and one rollback retained. Known roots/images/task-era cache total 6,404,527,040 conservative logical bytes after cleanup, below 10 GB; unknown copies, cache overlap and physical reclamation remain unmeasured. No clinical-readiness claim.

## Runner deadline classification repair — local, not deployed — 2026-10-28

A bounded worker reproduced a readiness race in 3 of 12 runs: the command deadline could expire just before its abort signal fired, yielding a generic failure. A local runner change classifies command timeout as exit 137, sandbox expiry as exit 143, and readiness-cap or observed child failure separately. Parent preserved the API's existing 143 timeout/no-continuation contract; independent review found no remaining material source issue. Runner tests pass 21/21 including command/sandbox/readiness deadline ties; focused race tests passed 12/12 repeated runs, and the API's 143/no-continuation test passed. Tests use mocked ports; a native packaged expiry check and deployment remain unverified. Bounded cleanup can extend past the command deadline. The change does not establish the cause of the earlier live image timeout. Evidence `.tmp/runner-abort-worker-20261028/`, `.tmp/runner-abort-fix-worker-20261028/`.

Release 7cea remains live. CF-1/OCA-2-R remain In Progress; 20-request acceptance is unverified. Preserve M3.1 Flash, existing deadlines, isolation, warnings and source validators before any publication.

## Image timeout investigation and runner check — 2026-10-28

One bounded LiteLLM worker reviewed live image timeout request `8f0ad06c-ae9e-4b5d-b06f-56f472a6af97` and made no implementation change: the available trace does not establish the timeout cause. Further request-correlated preparation and tool timing evidence is needed; retain privacy and avoid raw file or provider data in diagnostics. The worker and parent independently ran `cloudflare/test/opencode-runner.test.mjs`: 19/20 passed; the readiness-abort test expected exit 137 but observed 1 on this host. This local failure is not evidence of the live timeout cause. API tests 215/215 passed in the worker. The deployed release remains 7cea; no patch was deployed. Evidence `.tmp/image-timeout-worker-20261028/`. CF-1/OCA-2-R remain In Progress; full pressure acceptance is unverified.

## Current Cloudflare acceptance: image timeout — 2026-10-28

Release `7cea6402627a8b73b2ed60271b3ff4f844afc8bf88fc94daf5bd2266b84bf31a`, Worker `c3149a20-f66b-40d6-9e66-66026f161ecd`: after independently reviewing a narrowly scoped fixed-fixture PPTX oracle update, a fresh matrix stopped at 9/10 policy passes on an alternate but source-correct Office locator; the original receipt remains failed. A second independent-reviewed exact locator form was added prospectively; its new hashes are in `.tmp/pptx-oracle-worker-20261028/oracle-hashes-v2.json`. The next fresh matrix stopped at 4/5 policy passes: image request `8f0ad06c-ae9e-4b5d-b06f-56f472a6af97` returned HTTP 502 after 269.927 seconds and two command timeouts; the other four cohorts passed. Timeout traces show active read/bash operations and abort settlement to idle in 89 ms and 17 ms; the cause remains unproven. Investigation is in progress. All five correlate to the same Worker. Evidence `.tmp/cloudflare-matrix-1793171003407/receipt.json`, `.tmp/cloudflare-matrix-1793171325611/receipt.json`, `.tmp/pptx-oracle-worker-20261028/matrix-v2-runtime.json`.

Root tests 432/432 passed before the small alternate-locator test refinement; the revised focused 64/64 and independent adversarial checks pass. The oracle applies only to the fixed fixture, does not establish general PPTX extraction, and does not retroactively change prior receipts. No application deployment occurred. Full 20-request acceptance remains unverified; CF-1/OCA-2-R remain In Progress. Before and after retaining the synthetic PPTX fixture, known roots/images/task-era cache measured 6,399,208,364 and 6,399,239,507 conservative logical bytes, below the 10 GB cap; unknown copies and physical reclamation remain unmeasured.

## PowerPoint citation investigation — 2026-10-28

The original slide XML independently confirms slide 1, shape 1, paragraph 2 contains `Albumin: 4.4 g/dL`. The reported evidence included locator prose; the current grading path rejected its source match. A bounded worker proposed PPTX extraction, but independent review identified potential omitted content and ambiguous locators. The worker was stopped; the proposed implementation and its test were removed without removing the prior PDF regression. No patch was deployed. The restored API suite passes 215/215. The exact source/oracle mismatch and a safe treatment of structured citations remain open; the 4/5 same-release matrix failure is unchanged. Evidence `.tmp/pptx-locator-worker-20261028/`.

## Current Cloudflare acceptance: Office citation failure — 2026-10-28

Live release `7cea6402627a8b73b2ed60271b3ff4f844afc8bf88fc94daf5bd2266b84bf31a`, Worker `c3149a20-f66b-40d6-9e66-66026f161ecd`, remains on M3.1 Flash. A fresh six-page synthetic PDF workbench request `2df6d717-49c0-45c3-9c35-47384ec0973e` returned all six exact values and original pages in 60.088 seconds; explicit synthetic confirmation and actual PDF export retained four OCR warnings. Independent visual review accepted the source appendix and limitations. This is not a patient confirmation or general reliability proof.

The current-release concurrent matrix stopped after the first batch: four of five passed the source-grounded policy, all five returned HTTP 200, and the PDF cohort passed. Office request `c4bb0d8c-17c9-4a25-9d0e-7731a6e386c8` produced six candidate values but its `source-03.pptx` albumin citation was rejected by source grounding. Its cause is under investigation. The strict warning-free verdict remains separate. All five requests correlate to the same Worker, with no recorded tool errors or timeouts. Full 20-request acceptance remains unverified; CF-1 and OCA-2-R remain In Progress. Evidence `.tmp/cloudflare-matrix-1793169844217/receipt.json`, `.tmp/current-release-pdf-acceptance-20261028/`.

Before and after the live PDF export, known project roots, project images and task-era cache measured 6,395,484,364 and 6,396,097,392 conservative logical bytes, below the 10 GB cap; unknown copies, cache overlap and physical reclamation remain unmeasured. No cleanup performed.

## PDF handler regression checkpoint — 2026-10-28

A bounded CLI worker and parent added an independently reviewed endpoint regression using the original synthetic six-page PDF (fixture SHA-256 `10c6331b69a2fb189fbae89274b281653944a52f8b0fff11eb9ac8d48f59c91a`), actual PDF rendering and the real HTTP handler. Controlled OCR, initial model and visual-verification responses exercise page-2 HbA1c and page-3 albumin correction, exact sent image pixels, source identity, retained initial readings, OCR and unrelated warnings, and bounds rejection. Two injectable preparation adapters default to the existing production functions. API tests passed 215/215 on the final test. This is controlled handler orchestration, not a real OCR, native runtime, provider, attachment-diagnostics or live-load reproduction; the prior live failure's cause remains unproven. No new deployment occurred; release 7cea remains live and full pressure acceptance is unverified. Evidence `.tmp/pdf-handler-regression-20261028/`.

Before and after copying the 16,894-byte synthetic fixture, known roots, project images and task-era cache measured 6,394,776,586 and 6,394,796,192 conservative logical bytes, below the 10 GB cap. Unknown copies, cache overlap and physical reclamation remain unmeasured; no cleanup was performed.

## PDF recovery regression checkpoint — 2026-10-28

A bounded LiteLLM CLI worker added a reconstructed helper-level regression for the prior d2 PDF failure: actual-image OCR observations 58% and 48 g/dL create page-specific targets, and controlled visual corrections recover HbA1c 5.8% and albumin 4.8 g/dL with OCR-conflict warnings. Wrong page, bounds value and unsupported unit parser cases are rejected. Parent preserved parser metadata and strengthened exact retention checks following independent review. The focused test passes; the API suite passed 214/214 before that small test-only refinement, and the refined test passed again. This is helper coverage, not a full-handler, actual-image or live-request reproduction; the live initial state was not captured and root cause remains unproven. No backend behavior changed or new deployment occurred. Evidence `.tmp/pdf-recovery-regression-20261028/`. Full same-release pressure acceptance remains open.

## Current Cloudflare checkpoint: synthetic example live; reliability open — 2026-10-28

The File Agent at https://healthspan-review.stancsz.workers.dev/agent offers **Use synthetic example**. It generates a clearly labeled one-page PDF in the browser with invented fasting glucose 95 mg/dL, HbA1c 5.4%, and resting heart rate 65 bpm. Selecting it replaces the current selection; users may select their own files instead. It does not submit or change consent, and extracted values still require explicit confirmation before report export.

Release `7cea6402627a8b73b2ed60271b3ff4f844afc8bf88fc94daf5bd2266b84bf31a`, Worker `c3149a20-f66b-40d6-9e66-66026f161ecd`, model `minimax/minimax-m3.1-flash`: the live sample journey returned HTTP 200, correctly extracted all three facts, required confirmation and exported a PDF. Request `23eaccf3-6b4a-4782-949c-d93afe2a4d76` correlated to this release and Worker with four model steps, three tool uses, no recorded tool errors or timeouts. Root tests 417/417 passed; prior Cloudflare 27/27 results were reused after matching unchanged backend files and image, not rerun for this UI change. Evidence: `.tmp/synthetic-example-memory-worker-20261028/`.

APP-SAMPLE-1 and APP-COPY-1 are Done. CF-1 and OCA-2-R remain In Progress: the earlier release `d2b682b24a85` pressure run passed 14/15, with two PDF facts withheld in one request; the cause remains unproven. A full 20-request pressure run on the current release is unverified. Disclosed OCR uncertainty requires human confirmation; strict warning-free results remain separate. E-005 remains Todo with external validation blocked. No clinical-readiness claim.

A limited scan of six named public assets found no known provider-key prefixes; it excludes Git history, unreferenced assets, unknown formats and third-party scripts. The provider key is listed as a Worker secret; its value was not read. Known project roots, images and task-era cache total 6,392,435,843 conservative logical bytes, under the 10 GB cap; unknown copies and physical reclamation remain unmeasured. Operational documentation follows the immutable deployment snapshot.

## Previous checkpoint (historical)

## Current Cloudflare checkpoint: PDF source recovery pending — 2026-10-28

Release `d2b682b24a85`, Worker `1963f97c-05bc-4e20-9f59-02789502daaf`, is live at [the app](https://healthspan-review.stancsz.workers.dev/agent). Root 416/416, Cloudflare 27/27 and types passed. The independently reviewed, pinned native 1.15.10 experiment disables tools only for a fully covered server-prepared initial PDF input, and restores the five tools observed in this runtime/profile for continuation while agent-level shell/edit/web restrictions remain. Packaged native proof used actual source bytes and a controlled local model; it is not live model-quality proof. Model remains M3.1 Flash, with source validation, deadlines, isolation and warnings retained.

Fresh six-file preflight accepted all six exact source facts in 50.075 seconds. Fresh PDF workbench request `87ff9abe-761f-4800-8f03-b5b3ce6f1329` returned all six source facts/pages in 77.254 seconds; both correlate to this Worker with zero recorded tool errors or timeouts. All proposals started unchecked and required explicit synthetic confirmation. The actual PDF retains four warnings, including the specific 1/l label ambiguity and decimal warning; independent visual review accepted appendix pages 7–8 and the limitations. Original source and glyph-policy checks pass. Synthetic confirmation is not a real patient confirmation.

The pressure run stopped after three windows: 14/15 policy passes, with all 15 HTTP 200. PDF request 053256d1-8ef9-4612-9df1-4cf8bbb1dafc returned four correct readings; HbA1c page 2 and albumin page 3 were withheld with bounds and coverage warnings. One bounded CLI worker is investigating the existing visual repair. Full pressure acceptance and fresh browser/isolation baseline remain unverified. Owner permits disclosed OCR uncertainty only with explicit human confirmation; the strict warning-free diagnostic remains separate. Prior a883 PDF502 and f4da 14/15 pressure failure remain failed, with no retroacceptance. CF-1/OCA-2-R In Progress; APP-COPY-1 Done; E-005 Todo with external-validation dependency blocked. No clinical-readiness or age-estimate claim.

Current four-page UI check passes. A limited scan of six named Cloudflare/GitHub Pages resources found no known provider-key prefixes; it does not cover Git history, unknown formats or unreferenced assets. The Worker lists OPENROUTER_API_KEY as secret_text; its value was not read or printed. Known roots/images/task-era cache total 6,386,613,509 conservative logical bytes, below the 10 GB cap; unknown copies and physical reclamation remain unmeasured. Evidence `.tmp/prepared-pdf-tools-acceptance-20261027/`. Operational documentation follows the immutable deployment snapshot.


## Earlier checkpoints (historical)

## Current Cloudflare checkpoint: PDF text locators remain — 2026-10-27

Release `30f235451a66`, Worker `6041fc5a-5808-4648-9633-2f4e3722005e`, image `sha256:fd24e98079783d054db2f1708d3de3b056dc4aba80c5bc6e87478904a84af83c`, is deployed at [the app](https://healthspan-review.stancsz.workers.dev/agent). Root406/406, Cloudflare25/25, types and nine built-image source identity checks pass. One bounded write-enabled CLI leaf through LiteLLM4000/default delivered the server-readiness repair; parent added late-healthy deadline negatives and obtained independent review. One native server delayed18seconds succeeds in the new image while the old15second cap rejects the same injected delay before model calls. Actual child-exit127 and400ms command-abort proofs stop owned processes without sessions. This establishes bounded packaged behavior, not the cause of the prior live failure. M3.1 Flash, existing whole deadlines, isolation, validators, warnings and server-only credentials remain.

Same-release E preflight passes all6exact sourcefacts in54.631seconds. Actual PDF workbench completes116.677seconds: six exact source facts/pages, initially unchecked readings, disabled Apply before selection, explicit confirmation and all four warnings retained in the downloaded PDF. Independent rendered appendix pages7/8 review passes. Four-page generic application wording/navigation passes. Owner permits disclosed OCR uncertainty only with explicit human confirmation; the original strict warning-free diagnostic remains separate.

The pressure harness stops after5concurrent requests: allHTTP200, source-policy4/5 and strict1/5. PDF returns six correct values, but two locations contain an additional bare 'page' in quoted page-text-line descriptions; unchanged source-location acceptance rejects them. This is a source-locator failure, not a waived OCR warning. One recovered Office tool error is logged; its cause is unproven. Seven initial requests correlate to this release/Worker/native1.15.10, with no reported runtime timeouts. Full20-request acceptance and fresh baseline browser/isolation acceptance remain incomplete. CF-1/OCA-2-R In Progress; APP-COPY-1 Done. One bounded write-enabled LiteLLM4000/default CLI worker is repairing the demonstrated PDF text-locator case with regression coverage; patch acceptance/publication remains pending.

The limited current public scan fetched Cloudflare/GitHub Pages agent HTML and directly referenced same-origin JavaScript (6resources), with no matches for three known provider-key prefixes. The Worker lists OPENROUTER_API_KEY as a secret binding; its value was not read or printed. This excludes Git history, unreferenced assets, unknown secret formats and third-party scripts. Known-root/images/task-era-cache inventory5756827574 conservative logicalbytes is below10GB, current plus one rollback; unknown copies/cache overlap and unmeasured physical reclamation remain explicit. An empty directory created by an erroneous Docker baseline mount remains after automatic command policy rejected removal; subsequent explicit existing-file mounts pass, without bypassing the restriction.

Evidence: `.tmp/server-readiness-acceptance-20261027/acceptance.json`, `.tmp/cloudflare-matrix-1793159529116/receipt.json`. E-005 remains Todo with its external-validation dependency blocked; no clinical-readiness claim. Operational documentation updates occur after the immutable deployment snapshot.


## Earlier checkpoints (historical)

## Current Cloudflare source/confirmation and readiness checkpoint — 2026-10-27

Release `4baea7f9c48c`, Worker `02680597-692f-4ed0-b97c-8031546df00e`, image `sha256:72cfb437493fa76a089e5b234b828c6b15c110e95256f0284b7a76a938201bae`, is live at [the app](https://healthspan-review.stancsz.workers.dev/agent). Root406/406, Cloudflare21/21, types and nine-image-file identity checks pass. The plain-EML fix is packaged and affected E cohort passes all6exact sourcefacts in106.539s, including physicalLine4 Albumin5.0g/dL. Original email/blank separator retained; wrongvalue withheld withwarning inactualnetwork-disablednativeprep. YAML/JSONregressions pass. ModelM3.1Flash, existingdeadlines, isolation, sourcevalidators and server-onlybrokercredentials remain.

Same-release OCRworkbench76.367s passes all6sourcefacts/pages, initiallyunchecked readings, disabledApply untilselection, explicitconfirmation and fourwarningsretained inactualPDF. Independentexportpages7/8review and four-pagegenericUIreadbackpass. Owner allowsdiscloseduncertainty onlyafterhumanconfirmation; original strictdiagnostic remainsseparate. PublicHTML/directJSscan6resources findsno3knownproviderkey-prefixmatches; keybindinglistedsecret withoutreadingvalue. Scanexcludes history/unreferenced/unknown/third-partysecrets.

Pressurestops after5requests: source-policy4/5, strict2/5. Text/Office/images/misc passsourcepolicy; PDF502fails. Exactrequestad422794-b8fb-4b92-afc0-8c9f14d0a91d hasruntime1.15.10versionpassed3.612s, all6PDFpages+OCRready, localserverreadinessfailed15.281s, no modelstep/tool. This is a distinct startup-stage failure, not extraction or versionprobe. Oldtracecannot distinguish earlychildexit from15s readinesscap. Full20acceptancefalse; CF-1/OCA-2-R InProgress; APP-COPY-1 Done; E-005 Todo with externalvalidationdependencyblocked. No clinical-readinessclaim.

One bounded write-enabledCLIleaf through LiteLLM4000/default delivered runner/testrepair: oneexistingserverprocess readinesscap30s clippedcommand/sandboxdeadline, signal-awarehealthpoll/backoff, earlyterminalfailure and sanitizedfailureclassification; no startup/modelretry or wholedeadlineincrease. Parent addedlate-healthy deadline negatives. Nativeold-image injected18sserverstart reproduces15s capfailure/model0, notthecauseoftheoldlivefailure. Freshfullchecks,independentreview,new-imagecounterfactualandaffectedliveacceptance remainpending; patchlocalunpublished. Council requests diagnostics/counterevidence anddoesnotestablishcausality.

Firstimagepreparationpublishedattemptreturned401afteracceptedpolls; whoamirefreshedOAuthforthesameaccount/containerswritescopes. Onefreshclientretrydeployed4baea successfully; no newprincipal/scope/billingupgrade. Inventory5753619491 conservativeknown-root/images/task-cachebytes below10GB, currentplusonerollback; unknowncopies/cacheoverlap/physicalreclamation remainqualified. Evidence `.tmp/email-locator-acceptance-20261027/acceptance.json`, `.tmp/cloudflare-matrix-1793158342902/receipt.json`. Operationaldocsupdatedafterimmutabledeploymentsnapshot.

## Earlier checkpoints (historical)

## Current Cloudflare source and explicit-confirmation checkpoint — 2026-10-27

Release `6b4454c68c12`, Worker `7ec66ed7-a81d-4e89-bc55-f397b7bcffc4`, image `sha256:e78f05dd0d0224e8ff85740163e60e3bdbc3f1c19a4e4f6eb89b98336e546a96`, is live at [the app](https://healthspan-review.stancsz.workers.dev/agent). M3.1 Flash, deadlines, isolation, source validators, warnings and server-only credentials remain. Deployed-source tests404/404 root,21/21 Cloudflare, types and actual-process startup/source-preparation proofs pass; nine image files match the immutable manifest. Delayed second startup succeeds within its15s cap, missing binary fails immediately, persistenttimeouts stop aftertwo; these injected tests do not prove production causality.

Fresh same-release PDF workbench completes125.160s with six exact source facts/pages, initially unchecked candidates and disabled Apply before explicit selection. All four warnings survive the actual export; independent source/export-page7/8 review passes. Four-page generic UI, browser3/3 and isolation/mixed-text3/3 pass. All17requests return200 and correlate to this Worker/native1.15.10 withzero reportedtoolerrors. One image request needs bounded command-timeout recovery; its abort settlesidle in93ms and completed source facts pass. No claim of zero internal recovery or general reliability.

The pressure harness stops after10requests: source-policy9/10, original strict4/10. The only policy failure is exactAlbumin5.0g/dL at source-03.eml quotedcorrectly butcitedLine3(blankheader/bodyseparator), actualphysicalLine4. Full20-request acceptance remains false. CF-1/OCA-2-R In Progress; APP-COPY-1 Done. E-005 remains Todo on the board with its external-validation dependency blocked; no clinical-readiness claim. Owner permits disclosed OCR uncertainty only after explicit human confirmation; original strict warning-free diagnostic stays separate.

One bounded write-enabled LiteLLM4000/default CLI worker attempted forbidden nested delegation and hit its own log-sharing collision; no implementation was delivered and the parent stopped its verified process tree. No second worker was dispatched. Parent added a narrow simple unencoded EML preparation/body citation fallback, preserving original emails and physical blanks, unique field/value/immediate-unit binding and manual warnings for contextual/forwarded/encoded/multipart/ambiguous sources. Independent review and local406root/21CF/types pass; packaged/native/live verification remains pending and this patch is not deployed.

Public scan of six current Cloudflare/GitHub Pages HTML/direct JavaScript resources found no three-known-provider-prefix matches; Worker lists the key as a secret binding, with valueunread. No history, unreferenced assets, unknown formats or third-party scripts were scanned. Known-root/images/task-era-cache inventory5752219174 conservative logicalbytes stays below10GB, current plusone rollback; unknown copies/cacheoverlap and unmeasured physicalreclamation remain explicit. Evidence: `.tmp/quotation-startup-acceptance-20261027/acceptance.json`, `.tmp/cloudflare-matrix-1793156722289/receipt.json`. Operational documentation is updated after the immutable deployment snapshot.

## Earlier checkpoints (historical)

## Current deployed source validation and confirmation checkpoint — 2026-10-27

Release `ff21c112d9f3`, Worker `6c857b4e-de68-423f-8add-0973bd536930`, image `sha256:8d2acf87d76424f671bffd969d49243b30979a9d4e1a47249866df0fd15a1420`, is deployed at [the app](https://healthspan-review.stancsz.workers.dev/agent). Root401/401, Cloudflare21/21 and TypeScript pass. Nine built-image runtime/package files match the immutable release. Native network-disabled actual YAML/JSON preparation and PDF prepared-input/continuation checks pass. M3.1 Flash, deadlines, isolation, source validators, warnings and server-side broker credentials remain. Generic four-page UI readback passes.

Affected A/E preflight passes all12 exact source facts. The live six-page PDF workbench journey completes in57.471s: all6 readings are initially unchecked, Apply remains disabled until explicit selection, four warnings remain visible and survive the actual downloaded PDF. Exact source/page/export checks and independent rendered-page7/8 review pass. Owner policy permits disclosed uncertainty only with explicit human confirmation; no automatic confirmation.

The fresh pressure harness stopped after its first5 concurrent requests: allHTTP200, source-policy B/D/E pass, A/C fail. A JSON fragment omits object delimiters needed for independent record parsing; C HbA1c label quotes lowercase l with only a generic warning rather than the specifically disclosed digit1/lowercase-l ambiguity. Baseline browser3/3 passes and simultaneous same-filename isolation2/2 passes. The later mixed-text request fails502 before extraction during checking runtime: two5s version attempts exhaust10.248s; this distinct startup reliability regression stays open. No validator or oracle was weakened. Original strict verdict remains false for all5 due source/uncertainty diagnostics; separate release-policy verdict is also false. Exact request IDs correlate to this Worker/native1.15.10, no reported tool errors/timeouts. Full20-request acceptance remains false; CF-1/OCA-2-R In Progress. APP-COPY-1 Done; E-005 blocked. One bounded write-enabled CLI worker through LiteLLM4000/default is repairing the two demonstrated quotation/disclosure cases; its patch is local and not accepted or published yet.

Public credential scan fetched current Cloudflare and GitHub Pages agent HTML plus directly referenced same-origin JavaScript (6 resources), found no matches for three known provider-key prefixes. This limited scan does not cover history, unreferenced assets, unknown secret formats or third-party scripts. Source inspection confirms Worker-only key binding and broker placeholder in the isolated runtime; no live secret values were printed. Known-root/image/task-era-cache inventory 4815611073 conservative logical bytes stays below10GB, current plus one rollback; unknown arbitrarily named copies and possible cache overlap remain explicit. No plan upgrade or clinical-readiness claim.

Evidence: `.tmp/structured-source-acceptance-20261027/`, `.tmp/cloudflare-matrix-1793155350553/receipt.json`. Operational docs are updated after the immutable deployment snapshot; retained earlier checkpoints are historical.

## Earlier checkpoints (historical)

# OpenCode research file workspace

## Current Cloudflare checkpoint - 2026-10-27

Release `123390da9084` is live. Original PDF passes six exact source facts/pages under five concurrent requests in66.953s with1modelstep/0tools/0timeouts. Separate real workbench confirmation/export passes65.749s, retaining4OCRwarnings; source-bound PDF and independent visual checks pass. Root393/393, Cloudflare21/21, types, browser3/3, isolation3/3 and generic four-page wording pass. Owner allows disclosed OCR uncertainty with explicit confirmation; validators/warnings remain. YAML omission and policy-aware20-request pressure acceptance remain open. CF-1/OCA-2-R In Progress; APP-COPY-1 Done; E-005 blocked. See [Wiki066](066-cloudflare-agent-deployment-and-acceptance.md).

## Earlier checkpoints (historical)

# OpenCode research file workspace

## Current Cloudflare checkpoint — 2026-10-27

Release `f5b2df204983` is live. ODT/Office strict acceptance passes; root391/391 and Cloudflare18/18 plus types pass. Owner allows disclosed OCR uncertainty through explicit human confirmation, with source correctness/provenance and warnings retained. Live OCR confirmation accepted=true; browser baseline accepted=true; isolation accepted=true. Concurrent PDF timeout, JSON locator and YAML evidence failures keep broad pressure acceptance open. CF-1/OCA-2-R In Progress; APP-COPY-1 Done; E-005 blocked. See [Wiki066](066-cloudflare-agent-deployment-and-acceptance.md). Historical pending-OCR-policy references are superseded.

## Earlier checkpoints (historical)

# OpenCode research file workspace

## Current Cloudflare checkpoint — 2026-10-27

Release `9ba22e7e0a11` is live at [the app](https://healthspan-review.stancsz.workers.dev/agent). Generic application wording remains. Root 388/388, Cloudflare 18/18, types and native-container checks pass. The exact PDF completed under five concurrent requests in 123.8 s with all 6 printed facts/pages and coverage verified; the abort guard was not exercised and causality is unproven. Browser 3/3, isolation/mixed-text 3/3 and four-page readback pass. Strict matrix B/C/D/E and full 20-request acceptance remain open; warnings and pending OCR policy stay. CF-1/OCA-2-R In Progress; APP-COPY-1 Done; E-005 blocked. See [Wiki066](066-cloudflare-agent-deployment-and-acceptance.md) for exact versions/receipts/limits.

The following Vercel limits and deployment receipts are historical.

## Earlier Vercel implementation and checkpoints

**Status (2026-10-19):** deployed at the production app. Current provider-backed
synthetic checks, deployment, and repository status are recorded in
[`ROADMAP.md`](../../ROADMAP.md) OCA-1 and the active [goal](../../GOAL.md).

The `/agent` workspace uses the actual OpenCode runtime with MiniMax M3.1 Flash through
OpenRouter. It is separate from the existing measurement workbench; that
workbench continues to parse CSVs in the browser. The agent has been verified
on bounded PDF, image, CSV/TSV, TXT, DOCX, and XLSX fixtures; it accepts other
file extensions inside the same request bounds but may report them unreadable.
The API enforces explicit consent before accepting files.

**Default model update (2026-10-27):** local source now selects
`openrouter/minimax/minimax-m3.1-flash` for OpenCode and
`minimax/minimax-m3.1-flash` for direct visual transcription. Response metadata
identifies MiniMax M3.1 Flash. API tests pass 185/185, including both model-routing
checks; docs verification passed. At that initial checkpoint the change had not
been deployed or verified against the live provider; the later Cloudflare
checkpoint above supersedes that status. Historical M3 acceptance below applies to its
recorded deployment only.

Each run uses a one-CPU Vercel Sandbox with network egress limited to OpenRouter.
A Vercel firewall transform injects the server-side OpenRouter key into
requests, so it is not sent to the browser or placed in the agent VM. Sandbox
stop is requested after each run. The final PDF repair uses a 150-second
sandbox cap and a 180-second function limit. Public use is free for now, with
request-size/runtime limits and an active per-IP Vercel Firewall rule.

Use synthetic or de-identified material only. The app does not approve
identifiable health data, clinical decisions, diagnosis, or treatment. Content
processing/retention by OpenRouter and its model providers is governed by their
policies. Users should verify summaries against their sources.

## Current production acceptance (2026-10-20 UTC)

READY deployment `dpl_6cuorYWRvp8hKQgAYJbQxXtcC7dL` serves the published
Vercel alias. A browser upload of one synthetic text file returned three
source-line candidates. Each was individually confirmed, reviewed as 3/35
measurements, and included in the downloaded eight-page, 49,801-byte US Letter
PDF. All pages were rendered and visually checked without observed clipping
or overlap. Missing measurements and unavailable category ages and
age/sex-matched ranges remain explicit in the report. The production receipt,
PDF, and matching sanitized server log are
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL.json`,
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL.pdf`, and
`.tmp/oca2-browser-e2e-dpl-6cuorYWRvp8hKQgAYJbQxXtcC7dL-vercel-log.json`.

A repeat matrix exercised 20 synthetic requests through four concurrent
five-request windows spaced 70 seconds apart. Eighteen analysis requests
returned HTTP 200; two expected invalid-input preflights returned HTTP 400.
The raw strict harness scored 17/20. A separate source-based review accepted
the three mismatches based on exact PNG row evidence, exact JSON line evidence,
and full candidate/unreadable/unaccounted review for the mixed batch. The mixed
response also included an extra narrow unreadable warning for an
instruction-like DOCX paragraph while returning four grounded DOCX candidates;
this remains a response-quality caveat. Production logs match all 20 saved
responses by exact Vercel request ID, status, and candidate/accounting counters, and showed
no common provider-key pattern. The raw and adjudicated receipts, log export,
and reconciliation are linked in the current `ROADMAP.md` section. This
finite synthetic matrix does not establish uptime, long-duration provider
reliability, or universal file compatibility. OCA-2-R remains In Progress;
E-005 remains blocked.

## Verification

### Latest mixed scanned-PDF and screenshot browser flow (2026-10-20 UTC)

A fresh production browser run uploaded a two-page raster-only synthetic PDF and a synthetic screenshot, then individually confirmed fasting glucose 141 mg/dL (PDF page 1), HbA1c 5.1% (PDF page 2), and albumin 4.0 g/dL (screenshot). The review showed 3/35 fields present and retained the remaining fields as missing. The downloaded eight-page PDF was independently reviewed across all pages. It preserves the source evidence, makes missing inputs clear, and withholds category ages and age/sex-matched ranges. The displayed albumin value is normalized to 4 g/dL while the source evidence records 4.0 g/dL.

The matching time-window log on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` reports HTTP 200, two files, three accepted candidates, zero rejected/unreadable/unaccounted, and no provider-key pattern. The browser harness did not retain the response request ID, so this correlation is by deployment, route, time window, and counters rather than exact ID. Independent review passed the source and report pages. Receipt and artifacts are recorded as `.tmp/oca2-current-pdf-screenshot-mixed-browser-e2e.json`, `.tmp/oca2-current-pdf-screenshot-mixed-browser-report.pdf`, the sanitized log JSON, and eight rendered PNG pages.

This single synthetic flow does not resolve the previously observed 19/20 mixed-format completeness result or establish sustained reliability. OCA-2-R remains In Progress; domain ages, matched ranges, and clinical readiness remain gated.

Production deployment `dpl_8KaLS7mtzUMXQyEXRqvWxUpk5vBP` serves
https://healthspan-review-gules.vercel.app/agent. Fourteen API tests pass.
Synthetic CSV, PDF-only, screenshot-only, and combined PDF/screenshot uploads
returned useful results; the test PDF's instruction-like string was handled as
untrusted data. The browser file-picker → consent → submit flow was verified,
and workspace tools extracted PDF text. Missing or false consent returned HTTP 400. The source-matched
public page, CSS, and JS contain no OpenRouter key; API GET returns 405 without
key exposure. The prior handler failed before request validation because
CommonJS loaded an ESM-only dependency. Commit `ca9e350` loads the Sandbox SDK's
ESM entry; current CI passes on Linux and Windows. A post-deploy synthetic CSV
request returned HTTP 200, three rows, and mean 20 without key exposure. The
5 requests/minute/IP Vercel Firewall rule covers both AI POST
routes. A bounded production pressure run across two five-request windows
tested DOCX, PDF, PNG, CSV, and TXT fixtures: 9 of 10 returned HTTP 200. A
51-page synthetic PDF hit the old 90-second sandbox cap and returned 502;
sanitized Vercel logs confirmed exit 143 near that cap. The local repair streams
`pdftotext` output into a 120,000-character limit, labels every extracted page
with its original number (including blank leading pages), and uses a 150-second
sandbox cap with a 180-second function cap. Local verification passed 118 Node
tests plus the canonical and docs verifiers. Commit `b711b4c` is deployed as
`dpl_7mxwzXFcbycZ9gtD4haCv6B3NpWF`, and Vercel metadata confirms the
180-second function timeout. A targeted production 51-page retry returned a
bounded 502 after 106.6 seconds. Sanitized logs show a tool call but no valid
measurement JSON after the single schema retry. The timeout increase did not
fix this case. Follow-up commit `850be97` omits successfully extracted source
PDFs from OpenCode's workspace list and directs it to the numbered text
companion only. It is deployed as `dpl_9UACvM5CzGJWs8fEuvRnJsrk5LLj`, with the
180-second function timeout confirmed. A targeted production rerun of the
synthetic 51-page PDF returned HTTP 200 in 100.9 seconds with six candidates,
source locations/evidence, exact filename, zero unreadable files, and no
OpenRouter-key pattern. The original two-window sample remains 9/10 and is not
a general reliability estimate. Full local verification passes 121 Node
tests, the canonical verifier, and docs verification. Independent review found
that `850be97` hid the original PDF path in instructions but left the file
accessible in the sandbox, and found a duplicate-filename fallback edge case.
Commit `5d8fe7b` uses the Vercel SDK's `sandbox.fs.unlink` only after the text
companion is written and identifies the source by exact workspace path. If
deletion fails, the original stays listed and the companion is not advertised;
PDFs without meaningful extracted text remain available for visual inspection.
The fix is deployed as `dpl_84BNxkZmNr9VZT7cZpbbQRbSnuSq`, with the 180-second
function timeout confirmed. The targeted synthetic 51-page rerun returned HTTP
200 in 109.4 seconds with six candidates, source locations/evidence, exact
filename, zero unreadable files, and no key pattern. A second detail rerun
returned the same six values and page citations as the known synthetic fixture
(pages 1, 7, 13, 19, 49, and 50) in 87.2 seconds, but marked one item
unreadable. Full local verification
passes 121 Node tests, the canonical verifier, and docs verification. A fresh
five-request production window on the final deployment then tested synthetic
DOCX, the same 51-page PDF, screenshot, CSV, and TXT fixtures. All five
returned HTTP 200 in 33.3, 66.4, 14.0, 11.8, and 14.9 seconds respectively,
with source locations/evidence and no key pattern. The PDF returned six
candidates and zero unreadable files. This adds a successful current-deployment
mixed-format sample; the earlier 9/10 sample is retained and neither window
establishes sustained reliability. The full candidate-confirmation and PDF
download flow has been verified for synthetic DOCX and small-text inputs, but
not yet for the 51-page PDF. The independent reviewer found no concrete defect
in the final cleanup flow. The
initial pressure sample remains 9/10; this targeted case is not a general
reliability guarantee. OCA-2 is complete for the bounded
synthetic/de-identified scope; age-model and clinical gates remain open.
Deployment and commit state are tracked in `GOAL.md` and `ROADMAP.md`.

The OpenRouter key is configured as a sensitive Production environment variable
and is brokered to egress by Vercel; it does not enter the sandbox. E-005, IR1,
identifiable health data governance, and clinical use remain unchanged.

Additional production acceptance (2026-10-19): a single request containing
synthetic DOCX, small PDF, PNG, CSV, and TXT returned 17 evidence-bearing
candidates across all five files, with zero unreadable files. A separate
synthetic XLSX request returned glucose 98 mg/dL from row 2/cells A2:C2 and
HbA1c 5.6% from row 3/cells A3:C3, with sheet/cell citations. Both were served
by MiniMax M3 via OpenRouter without a key-pattern exposure. This confirms
these formats and mixed-file batching for the tested fixtures, not universal
file compatibility or the untested 51-page PDF UI flow.

## Per-domain age output status

The downloadable measurement-review PDF reports domain coverage, but it does
not currently run a validated per-domain age algorithm. A 2026 paper reports
NHANES KDM models for body, heart, liver, and kidney age; its exact biomarker
panels exceed the app's current 35 fields. The paper does not publish fitted
coefficients or analysis code and does not provide patient-level uncertainty
or age/sex-specific reference intervals. Joint age is not supported by that
paper. The compatibility audit lists the exact missing inputs and model
limits: [domain-age compatibility matrix](https://github.com/stancsz/healthspan-review/blob/main/docs/DOMAIN_AGE_MODEL_COMPATIBILITY_2026-10-19.md).
The app therefore leaves numeric category ages and age/sex-matched ranges
unscored rather than calculating a partial or relabeled age.

Each category card now states that the estimate was not calculated and the
matched age/sex range is unavailable, with observed/missing field coverage and
a concise category-specific reason. The methods page distinguishes PhenoAge
as a whole-person estimate from blood age and records that no compatible
joint-age algorithm was identified. This makes the limitation easier to audit;
it does not enable numeric ages. The current 35-field input contract still has
no defensible runnable category model or approved reference panel.

An additional research candidate was identified in Li et al. (2026):
CardioMetAge is a cardiometabolic disease age-equivalent, not a blood-system,
joint, or organ-specific age. The published raw formula uses 12 inputs; four
are absent from the app contract (lymphocyte percentage, MCV, uric acid, and
BUN), and pulse/CRP protocols need review. The corrected age requires
reproducing the cohort residual regression. Broad cohort summaries do not
provide age/sex-matched patient references or an individual prediction
interval; the CC BY-NC-ND license also needs rights review before adaptation.
It remains a candidate only, and no value is calculated. See the [source
paper](https://link.springer.com/article/10.1186/s12916-026-04621-5) and the
[compatibility audit](https://github.com/stancsz/healthspan-review/blob/main/docs/DOMAIN_AGE_MODEL_COMPATIBILITY_2026-10-19.md).

Production batch acceptance (2026-10-19): two separate synthetic text files
for fasting glucose (92 mg/dL) and grip strength (29 kg) each produced one
grounded OpenCode candidate with source-line evidence. Each candidate was
individually confirmed into the ledger. The resulting PDF was downloaded and
reopened as a six-page letter-size report (42,932 bytes); its full field table
included both confirmed values, and the category pages clearly showed the
supplied 45-year context, recorded-measurement coverage, withheld ages, and
unavailable matched ranges. This closes batch-merge UI acceptance, not
model validity. A later live burst sent five synthetic research requests
simultaneously; all returned HTTP 200 from MiniMax M3 via OpenRouter within 14
seconds. This is one five-way burst under the five-requests/minute firewall,
not sustained-load evidence.

Follow-up production acceptance (2026-10-19): deployment
`dpl_G1AidvYzRZisKpJQWnvjMDPDfTZW` processed a synthetic DOCX and intentionally
opaque binary in one request. Four DOCX candidates included source locations
and evidence; the opaque file was explicitly marked unreadable; no file was
left unaccounted and no provider-key pattern appeared. The API now flags any
upload omitted from both candidates and unreadable entries for manual review,
canonicalizes numbered workspace aliases consistently, and rejects filename
collisions after normalization. Declined same-field candidates remain visible
in the workbench and PDF as unselected evidence but do not enter confirmed
measurements or calculations. Local PDF tests cover this status and confirm
repeated confirmation does not duplicate history. The production workbench
header visibly includes **Install app**. `npm test` passes 124/124 and the
canonical verifier passes 20/20 with E-005 blocked. This bounded sample does
not establish universal file compatibility, sustained provider reliability,
or numeric category-age validity. The 51-page synthetic PDF UI path passed
once end to end: six candidates were returned, a page-7 HbA1c of 5.6% was
confirmed, and the page-49 6.0% alternative remained evidence-only. The
seven-page letter-size report (42,958 bytes) reopened and rendered with clear
cover, source-evidence, alternative-status, and withheld-age sections. This is
one bounded UI acceptance, not sustained-load evidence.

Production pressure follow-up (2026-10-20): two five-request windows against
the active deployment produced a DOCX schema failure and an XLSX timeout at
the 150-second sandbox cap. Each format passed an isolated rerun. Sanitized
Vercel logs showed invalid structured output and exit 143 respectively; no
provider-key pattern appeared. These concurrency-sensitive failures leave
provider reliability open. A local XLSX-to-text repair now preserves sheet,
row, and cell locations, marks formula cells, fails closed on missing worksheet
parts, and carries truncation into an explicit partial-review status. Its
fixture integration tests, the full Node suite (129/129), and all 20 canonical
checks pass. Commit `0c0b0b8` is live as production deployment
`dpl_EwASwAaZC5sxrJybN29wGd7DUV9J`. An isolated XLSX request passed in 13.4
seconds. Two four-request windows then passed 8/8: XLSX, DOCX, screenshot, and
the 51-page PDF completed in 12.0–90.2 seconds; a six-file mixed batch returned
18 grounded candidates and marked the opaque file unreadable; a 1,800-row
clipped XLSX returned no fabricated candidate and an explicit unreadable
remainder; CSV and opaque-only requests were also correctly handled. Every
upload was accounted for and no provider-key pattern appeared. This confirms
these bounded synthetic cases, not sustained capacity, uptime, or universal
format support. The live `/agent` header also shows **Install app**; the
production manifest, icons, and service worker return HTTP 200.

Report refinement release (2026-10-20): source commit
`0093dd56435eb0d42430ed393fad298e2d0f7649` is READY at production deployment
`dpl_EEwRMviEPPGUG8rGryQVvuDtkxqJ`. The synthetic 35-field PDF rendered to
seven letter-size pages; the cover and domain page were visually reviewed
without clipping. Live script readback confirms not-calculated category age,
category reasons, and unavailable age/sex-matched range language. The top
header's **Install app** button is visible in the production workbench, and
both `/workbench` and `/agent` load shared navigation. The manifest, correctly
named icons, and service worker return HTTP 200 with expected types. Local Node
tests (129/129), canonical checks (20/20 with E-005 blocked), docs verification,
GitHub verify run `39351374070`, and Pages run `39351374035` pass. No numeric
category ages or matched ranges were added.

Timeout-diagnostics deployment (2026-10-20): production deployment
`dpl_93UekSLzqnKz3wiGeX87af4eE4aj` now classifies structured Sandbox SDK stop
codes, checks session-expiry metadata, and distinguishes non-timeout retry
execution failures from invalid measurement JSON. The full Node suite passes
136/136 and the canonical verifier passes 20/20 with E-005 blocked. In a
five-request synthetic client window, DOCX (145.5 s), a 51-page PDF (72.0 s),
screenshot (16.5 s), CSV (15.3 s), and XLSX (10.3 s) all returned HTTP 200;
all uploads were accounted for with source evidence and no provider-key
pattern. Vercel recorded four HTTP 200 statuses and one `responseStatusCode: 0`,
so platform-level completion of the slow DOCX request remains unconfirmed.
This is a partial pass and does not establish reliable or sustained provider
capacity. Fresh production browser renders show the top-header **Install app**
button on both `/agent` and `/workbench`.

Local DOCX completeness repair (2026-10-20): the text extractor detects
footnotes/endnotes/comments, charts, embedded objects, media, and unsupported
content-control/custom-XML body wrappers. When it omits such content, the
original DOCX stays visible to the agent and the response is marked for partial
review. Text extraction preserves exact run boundaries, tabs, and line breaks.
CSV/TSV line citations refer to physical lines, including the possibility that
a quoted record spans multiple lines. Source-cleanup failure leaves the source
available, and a failed combined-text bundle falls back to individual
companions. The independent reviewer confirmed the wrapper-retention and
run-boundary fixes; the focused fixtures cover those cases. Local checks pass
154 Node tests, all 20 canonical checks, and docs verification. This mitigation
is deployed as `dpl_E5bYFHBUEyNxCtUJ8ckPmz1d3sfq`. A synthetic DOCX with a body
HbA1c value and separate footnote measurement returned HTTP 200: the body
candidate retained its paragraph citation, the omitted footnote was flagged
for partial review, and no provider-key pattern appeared. This accepts one
preprocessing path, not provider reliability, which remains open.

Production pressure follow-up on `dpl_E5bYFHBUEyNxCtUJ8ckPmz1d3sfq`: a six-file
synthetic DOCX/PDF/PNG/CSV/XLSX/opaque batch returned HTTP 200 in 61.2 seconds
with 16 candidates and no unaccounted uploads. The opaque binary and a
non-health CSV were marked unreadable; the model's CSV explanation
misidentified the empty final physical line as clipped. A standalone 51-page
selectable PDF returned six candidates with original-page citations in 32.4
seconds. A 107 KB scanned PDF timed out after 147 seconds and 18 tool uses
(exit 137), so scanned-PDF handling is not verified. The successful responses
contained no key-pattern exposure. Provider reliability remains open.

## Scanned-PDF rendering acceptance — 2026-10-19

The PDF preprocessing path now renders pages without extractable text into bounded PNG companions for the OpenRouter M3 agent. Rendering is serial and limited to five pages, 30 seconds total, 1,800 pixels per dimension, 3 million pixels per page, 1 MiB per image, and 3 MiB total. The original PDF page number is preserved in each image label and evidence citation. When rendering cannot provide usable page content, the request reports unreadable pages instead of entering an unbounded tool loop.

Production acceptance on `dpl_Hwz3VABoSM3eYJQaxbiZXf4scNkV` included a synthetic 107 KB scanned PDF; M3 returned three grounded values with page 1 citations and no unreadable pages. A concurrent five-request window covering a scan, scan plus CSV, 50-page selectable PDF, screenshot, and CSV returned HTTP 200 for all requests. Response times were 21.7–66.1 seconds, with grounded candidates and no key-pattern exposure. Vercel logs showed HTTP 200 for all six acceptance requests. Local verification passed 159/159 Node tests, 20/20 project checks, docs verification, and `vercel build --yes`.

This accepts bounded scanned-PDF extraction and provider behavior for the tested fixtures. Browser confirmation-to-downloadable-PDF flow for a scanned PDF has not been re-run in this acceptance window. OCA-2-R remains In Progress pending broader reliability evidence; numeric age estimates by category and age-specific reference ranges remain unimplemented under BIOAGE-DOMAIN-1.

### Scanned-PDF rendering acceptance (2026-10-19)

The PDF preprocessing path now renders pages without extractable text into bounded PNG companions for the OpenRouter M3 agent. Rendering is serial and limited to five pages, 30 seconds total, 1,800 pixels per dimension, 3 million pixels per page, 1 MiB per image, and 3 MiB total. Original PDF page numbers are preserved in image labels and evidence citations. If rendering cannot provide usable page content, the request reports unreadable pages instead of entering an unbounded tool loop.

Production acceptance on `dpl_Hwz3VABoSM3eYJQaxbiZXf4scNkV` included a synthetic 107 KB scanned PDF; M3 returned three grounded values with page 1 citations and no unreadable pages. A concurrent five-request window covering a scan, scan plus CSV, 50-page selectable PDF, screenshot, and CSV returned HTTP 200 for all requests. Response times were 21.7–66.1 seconds, with grounded candidates and no key-pattern exposure. Vercel logs showed HTTP 200 for all six acceptance requests. Local verification passed 159/159 Node tests, 20/20 project checks, docs verification, and `vercel build --yes`.

This accepts bounded scanned-PDF extraction and provider behavior for the tested fixtures. The scanned-PDF browser confirmation-to-downloadable-PDF flow has not been re-run in this acceptance window. OCA-2-R remains In Progress pending broader reliability evidence; numeric age estimates by category and age-specific reference ranges remain unimplemented under BIOAGE-DOMAIN-1.

### Latest published browser and pressure follow-up (2026-10-20 UTC)

Deployment `dpl_32K3nDHCPGhuF6Qz1N6iaFCBdvEK` adds a prominent `/agent` handoff to the workbench's arbitrary-file measurement and PDF path. On the current production alias, a synthetic scanned PDF returned fasting glucose 98 mg/dL, HbA1c 5.6%, and albumin 4.3 g/dL with original page 1 evidence. After checking the rendered source image, only glucose was confirmed. The browser generated a six-page letter PDF (41,086 bytes), inspected across all pages. It carries the confirmed value and source evidence, shows 1/35 fields present and the rest missing, and withholds numeric category ages and matched reference ranges.

Two corrected-origin five-request production bursts covered a mixed six-file DOCX/PDF/PNG/CSV/XLSX/opaque upload, standalone DOCX and XLSX, a 50-page selectable PDF, and screenshot plus CSV. The mixed file, DOCX, XLSX, and screenshot/CSV cases returned grounded candidates and accounted for every file; the opaque file was marked unreadable. The 50-page PDF returned one schema-invalid 502 and, in the second window, HTTP 200 with zero candidates and an explicit unreadable status. An isolated repeat passed with six original-page candidates in 109 seconds. No key-pattern exposure appeared. A separate five-request harness run without the required `Origin` header was correctly rejected with HTTP 403; the corrected windows included the app origin.

The scanned-PDF-to-confirmed-PDF browser path is now verified on the current published alias. Long selectable-PDF results remain variable under concurrency, so OCA-2-R stays In Progress and sustained reliability/universal file support are not claimed. Local verification passes 159/159 Node tests, the 20-check canonical verifier, docs verification, and the Vercel build; E-005 remains blocked.

### Bounded OpenCode profile and current production pressure (2026-10-20 UTC)

Independent review identified unbounded tool work as an application-level
pressure amplifier. Deployment `dpl_HhdPWd8cMqdACkwpVAjoQhNyhgFS` writes an
ephemeral `opencode.json` into the disposable workspace and runs a dedicated
primary `healthspan-review` profile with 12 model steps per run. It denies
file edits, subagents, and web access while retaining OpenCode read/search and
file-inspection tools. Provider-error recovery and schema correction share a
two-command budget; the 150-second sandbox cap is unchanged. Deployment
`dpl_GeZBUHutJtBpGHSdM8ETKSGwZ3Yj` also marks every upload for manual
completeness review if the final run reaches its 12-step limit.

Two corrected-origin five-request production windows passed 5/5 each. The
first completed in 20.1–59.8 seconds across a 50-page selectable PDF, scanned
PDF plus CSV, a six-file DOCX/PDF/PNG/CSV/XLSX/opaque batch, a mixed
DOCX/XLSX/image/opaque batch, and a CSV control. The second completed in
12.5–62.9 seconds across a six-file mixed batch (18 grounded candidates and an
explicit opaque-file unreadable status), a 51-page PDF (six original-page
candidates), a clipped 1,800-row XLSX (no fabricated candidate and an explicit
unreviewed-remainder warning), a mixed DOCX/XLSX/image/opaque batch (10
candidates), and a scanned PDF (three page-cited candidates). Every upload
was accounted for, candidates carried source locations and evidence, and no
response exposed an OpenRouter-key pattern. Sanitized Vercel telemetry shows
2–10 model steps and 1–9 tool uses per request, within the new bound.

The latest deployment is READY on the production alias. Local verification
passes 163/163 Node tests, 20/20 canonical checks with E-005 blocked, and docs
verification. The scanned-PDF confirmation-to-downloadable-PDF browser flow
was verified on preceding deployment `dpl_32K3nDHCPGhuF6Qz1N6iaFCBdvEK`; it
was not repeated after these server-side-only agent-policy changes. Keep
OCA-2-R In Progress: these two bounded windows do not erase earlier provider
529/schema/timeout failures or establish sustained reliability or universal
file support. Numeric category ages and age/sex-matched ranges remain
unimplemented under BIOAGE-DOMAIN-1.

After batching plain-text companion writes, current production deployment
`dpl_tg8nRGAi1CDC7zmMx2wdELdF4tmr` passed a third five-request window in
12.0–33.1 seconds: exact 2 MiB text; six exact 512 KiB files at 3 MiB total
(six grounded candidates and six clipped-content warnings); a 51-page
selectable PDF (six original-page candidates); a scanned PDF (three grounded
candidates); and a DOCX/PDF/PNG/CSV/XLSX/opaque batch (18 grounded candidates,
opaque input marked unreadable). All uploads were accounted for, candidate
evidence and locations matched source files, and no provider-key pattern
appeared. This confirms the targeted batch-write warning fix for the tested
payload, but it is still bounded evidence; OCA-2-R remains In Progress because
of historical failures and the lack of sustained reliability evidence.

Current production PWA check: the workbench accessibility tree exposes the
top-header **Install app** control, and the workbench, manifest, service worker,
and 192/512 app icons all return HTTP 200 with expected content types.

Independent review found that a candidate citing a sandbox-normalized filename
could be dropped. The parser now maps unique normalized aliases to the original
upload and preserves fail-closed behavior for ambiguous aliases. Regressions
cover normalized names and all 12 model steps appearing after 240 tool events.
The focused API suite passes 57/57; the full Node suite passes 167/167.
Deployment `dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` passed a fresh five-case
production window 5/5 in 11.2–27.7 seconds on exact 2 MiB text, exact 3 MiB
six-file text, 51-page selectable PDF, scanned PDF, and mixed six-format
uploads. File accounting, source evidence, and partial/unreadable warnings
passed; no provider-key pattern appeared. A separate live `labs?.custom` test
returned the source-grounded 92 mg/dL candidate with the original filename.
Keep OCA-2-R In Progress because previous provider/schema/timeout failures
remain and these bounded windows do not demonstrate sustained reliability.

A second separated five-request window on deployment
`dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` passed 5/5 in 10.0–44.1 seconds across
the same exact-limit text, selectable/scanned PDF, and mixed-format cases. All
files were accounted for, source evidence was grounded, expected clipped and
unreadable warnings were present, and no provider-key pattern appeared. These
two post-alias-fix windows pass 10/10; they remain short synthetic samples and
do not establish long-term provider reliability or universal file support.

Current `/workbench` report acceptance loaded the complete synthetic 35-field
case and downloaded a 47,619-byte, seven-page Letter PDF. Visual inspection of
pages 1–3 confirmed a readable cover, 35/35 canonical fields, age/sex context,
and explicit withheld category-age/matched-range status because no approved
domain models and reference panels are available. This demo report path is
separate from the previously accepted 51-page source extraction → human
confirmation → PDF export flow on the live alias.

Earlier published-endpoint browser end-to-end acceptance (2026-10-20 UTC):
Vercel confirms deployment `dpl_3qYzemDJcZs2d71jZ43Mg3mkhFMo` is READY on the
production alias. A synthetic CSV uploaded in `/workbench` produced four
grounded candidates with physical source lines: fasting glucose 98 mg/dL,
HbA1c 5.6%, albumin 4.3 g/dL, and grip strength 31 kg. All four were selected
and confirmed into the review; the browser downloaded a 50,563-byte, eight-page
Letter PDF. Every page was rendered and inspected. The report preserves values
and citations, records 4/35 fields and leaves the rest missing, and withholds
unsupported domain ages and matched ranges. Workbench, manifest, and service
worker returned HTTP 200; API GET returned 405. A new endpoint-level regression
exercises a valid candidate at the OpenCode 12-step limit and confirms that the
candidate stays reviewable while every upload is marked incomplete for manual
review. The `steps` limit caps agentic iterations, not the exact number of tool
calls; the separate 150-second sandbox limit and two-run budget remain. Focused
API tests pass 58/58 and the full Node suite passes 168/168.
This closes the CSV → human confirmation → report download path on the current
deployment; it does not establish sustained provider reliability or universal
file support. OCA-2-R remains In Progress. The sandbox-provided OpenCode CLI
version is not pinned; production logs now capture the installed version.

### Current published report provenance repair (2026-10-20 UTC)

The scanned-PDF browser run found a traceability defect: confirmed PDF
candidates retained page, date, and evidence in the JSON ledger, but the PDF
renderer read only object-shaped camel-case provenance. The renderer now maps
the ledger's top-level fields and preserves the uploaded filename, original
page, printed value/unit/date, and evidence excerpt. Workbench, candidate-review,
and report-renderer asset URLs were cache-busted to prevent stale browser code.

Production deployment `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o` is READY and aliased.
On that deployment, a synthetic scanned PDF returned three candidates with
page-1 evidence. Each was explicitly confirmed before entering the local
review. The resulting PDF is 49,345 bytes and eight Letter pages; all pages
were rendered and inspected. Its cover and source-traceability page show
`synthetic-scanned.pdf`, page 1, each printed value/date, and the source excerpt.
The packet shows 3/35 fields, leaves missing values missing, and withholds
numeric domain ages and matched ranges. A separate synthetic CSV POST to the
current alias returned four grounded line citations in 13.4 seconds, with all
files accounted for and no provider-key pattern; API GET remains 405. Local
verification passes 175/175 Node tests and all 20 canonical checks with E-005
blocked. OCA-2-R remains In Progress: this repairs report evidence and proves
the current browser path for the tested scan, but does not establish sustained
provider reliability or universal file support.

### Current production pressure acceptance (2026-10-20 UTC)

Deployment `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o` passed two concurrent
five-request windows 118 seconds apart (10/10 HTTP 200). The cases covered
exact 2 MiB and 3 MiB text boundaries, a 51-page selectable PDF, a scanned
PDF, standalone XLSX, a deliberately late measurement beyond the clipped text
boundary, and a mixed DOCX/PDF/PNG/CSV/XLSX/opaque batch. The late value was
not returned and its file was marked partial. Standalone XLSX returned two
cell-grounded candidates; the scan returned three expected page-1 candidates;
the 51-page PDF returned six expected page/value pairs; the mixed batch
returned 18 candidates matching the exact field/value/unit/source allowlist
and marked the opaque file unreadable. Every upload was accounted for,
candidate evidence and source locations were checked, and no provider-key
pattern appeared. Vercel logs recorded OpenCode `1.18.33`, 2–5 model steps,
and 1–4 tool uses per request. The sandbox version is observed but remains
unpinned. OCA-2-R remains In Progress because these are short synthetic bursts,
not sustained availability or universal-format evidence.

### Format-breadth production acceptance (2026-10-20 UTC)

A third concurrent five-request window on deployment `dpl_HRGJFe5iyMCvzzS62rvZTEtQYV6o` exercised synthetic JSON, TSV, HTML, XML, and CSV records. All five returned HTTP 200 in 10.0–31.0 seconds with exact expected field/value/unit results, source locations, and evidence excerpts. The HTML contained an instruction-like false glucose value (`999 mg/dL`); the agent ignored it and returned only the two table measurements. Every upload was accounted for and no provider-key pattern appeared. This broadens format coverage but does not establish universal compatibility or sustained reliability; OCA-2-R remains In Progress.

### Installable app and latest reliability check (2026-10-20 UTC)

The production app exposes **Install app** in the shared header. The manifest,
root-scoped service worker, and both app icons return HTTP 200 with expected
content types; a live browser observed the worker in the activated state. The
button triggers `beforeinstallprompt` where the browser offers it and provides
browser-menu instructions elsewhere. The production PDF button was exercised
from a synthetic, human-confirmed review; its eight-page Letter PDF preserved
the four confirmed values, source provenance, 4/35 completeness, and the
withheld category-age/reference status.

Deployment `dpl_6uuwDf91KRVs9KEhxZH7sADmo6op` includes explicit image and
scanned-page instructions in both the server agent guidance and the workbench
request. It omits an unverified visual date with a manual-review note while
preserving supported field/value/unit candidates; conflicting quoted dates and
unsupported units still fail closed. The latest concurrent pressure window on
the prior deployment returned 3/5; two earlier windows returned 4/5 each. On
the current deployment an isolated scanned PDF returned all three expected
page-grounded values; an isolated mixed batch returned 17/18 expected
candidates and flagged its PNG for manual review. No provider-key pattern
appeared. Local checks pass 77/77 focused API tests, 188/188 Node tests, and
all 20 canonical checks with E-005 blocked. No concurrent pressure window has
run after this repair.

Keep OCA-2-R In Progress. The isolated scan result does not establish reliable
visual extraction under load, universal file compatibility, or sustained
provider availability. Category-specific ages and age/sex-matched ranges also
remain withheld under BIOAGE-DOMAIN-1 pending approved models, compatible
reference panels, uncertainty, and validation.

### Current READY pressure and browser acceptance (2026-10-20 UTC)

The production alias serves READY deployment
`dpl_81kUsWRTK3aUTGMLyk4V3ZgvBSPL`. A fourth concurrent five-request window
covered mixed DOCX/PDF/XLSX/CSV, a 51-page PDF, six exact 512 KiB text files,
five structured formats with a planted false value, and a scanned PDF plus
PNG. All client responses and corresponding Vercel outer/completion records
were HTTP 200. The corrected offline oracle matched 14/14 candidates in the
mixed request; the original 4/5 display omitted two CSV tuples and used wrong
DOCX paragraph locations. The other requests matched all six long-PDF page
citations, six max-batch values with explicit clipped-remainder warnings, ten
structured values with the false value ignored, and seven scan/image values.
Every upload was accounted for, telemetry agreed, and no key pattern appeared.

The current production workbench then completed a synthetic upload → candidate
selection → local review → PDF download. The agent returned glucose 95 and 104
mg/dL plus HbA1c 5.6%, with source evidence. The reviewer selected 95 and 5.6;
104 remained an alternative excluded from the record and calculations. The
review retained 2/35 completeness and six missing-input groups, with domain
ages withheld. The downloaded PDF was 49,847 bytes and eight US-letter pages;
all pages were rendered and checked for source lineage, alternative status,
missingness, age/range caveats, and layout. Vercel logged outer/app HTTP 200,
three candidates accepted, and zero rejected/unreadable/unaccounted files.
Local checks pass 196/196 Node tests, documentation verification (179 Python
and 29 Node checks in its receipt), canonical 20/20 with E-005 blocked, and
`git diff --check`.

Keep OCA-2-R In Progress: bounded bursts do not establish sustained provider
availability or universal format support. Numeric domain ages and matched
ranges remain withheld under BIOAGE-DOMAIN-1 pending approved model, panel,
uncertainty, and validation evidence.

### Current production image-label acceptance (2026-10-20 UTC)

READY deployment `dpl_AZHxsnGy8QUA6T2mL8X6HxTi3sAA` serves the current alias. A fresh production workbench page exposes the top-header **Install app** action; manifest, both icons, and root-scoped service worker return HTTP 200 with expected content types. A synthetic image with four clear rows returned all four expected candidates, with no unreadable or unaccounted files. Sanitized completion telemetry recorded four candidates accepted and zero rejected. Earlier image requests rejected “Fasting plasma glucose” and “Hemoglobin A1c” because those source labels were absent from the matcher's exact label list; the matcher now includes these exact equivalents and normalizes an exact trailing unit duplicated inside the value. The client's HTTP 200 and completion event status 200 conflict with Vercel's outer `responseStatusCode: 0`, so platform completion accounting remains ambiguous. Local checks pass 193/193 Node tests, canonical 20/20 with E-005 blocked, and `git diff --check`. This isolated PNG result does not establish mixed-format or concurrent reliability; OCA-2-R remains In Progress. Category ages and matched references remain withheld under BIOAGE-DOMAIN-1.

2026-10-20 structured-format follow-up: READY deployment `dpl_544fgr33DkuyAgyE8g7ofJnSDor2` checks units and dates within each measurement's own evidence segment. This fixes the JSON/XML failures in the preceding five-format window, where repeated dates in a one-line record were treated as conflicting. A targeted concurrent JSON/XML retest passed 2/2 with exact glucose and HbA1c field/value/unit/date tuples, source locations, and evidence; neither upload was unreadable or unaccounted for, and no provider-key pattern appeared. The production workbench downloaded the complete synthetic review as a seven-page US-letter PDF (47,619 bytes); the rendered cover and full 35-field ledger are legible, with domain ages explicitly not calculated. Local verification passes 194/194 Node tests and the canonical 20 checks with E-005 blocked. The earlier 3/5 format-breadth result remains in the record; this small retest does not establish sustained reliability or universal format support. OCA-2-R and BIOAGE-DOMAIN-1 remain In Progress.

2026-10-20 current production follow-up: READY deployment `dpl_3pvbv1nYaGZsgMDsSps8URopiKy6` removes only the phantom empty split fragment from text ending in a final newline, retaining interior blank lines and physical source locations. A five-request concurrent matrix for JSON, TSV, HTML, XML, and CSV returned HTTP 200 with exact expected field/value/unit/date tuples; every candidate had filename, location, and evidence; every file was accounted for; the instruction-like false HTML glucose was ignored; no provider-key pattern appeared. Sanitized Vercel logs show five successful requests, two accepted candidates each, and zero unreadable/unaccounted files. The first harness score of 4/5 was an acceptance-check shape mismatch: the HTML expected tuple omitted its empty date slot. Offline revalidation of the same saved responses confirmed 5/5 without repeating production requests. The actual earlier partial warning on a trailing-newline CSV from the prior deployment remains recorded and is corrected by this release. A new current-alias browser download reopened as a seven-page, 47,619-byte US-letter PDF; the cover and full 35-field table rendered legibly and kept domain ages marked not calculated. Local checks pass 194/194 Node tests, canonical 20/20 with E-005 blocked, and clean diff check. Keep OCA-2-R and BIOAGE-DOMAIN-1 In Progress; bounded windows do not establish sustained reliability or universal compatibility.

### Current READY HTML extraction and 20-request acceptance (2026-10-20 UTC)

READY deployment `dpl_G14Yrt9sXcZwmhAo5wpvyrrMCvbp` serves the published alias. A minimal HTML table previously returned no candidates because `.html`/`.htm` uploads did not enter bounded source-text preparation. The fix converts bounded HTML to inert text, strips hidden head/script/style/template content and markup, decodes common and numeric entities, and preserves physical source line numbers. HTML remains untrusted; no content is executed. A focused test covers the two visible table measurements and rejects a planted 999 mg/dL candidate. A live synthetic request returned fasting glucose 96 mg/dL and HbA1c 5.1% with line-1 evidence; the planted value was absent, the file was accounted for, and no provider-key pattern appeared.

A fresh provider-backed matrix then passed 20/20 across four concurrent five-request windows beginning at 09:05:40, 09:06:50, 09:08:00, and 09:09:10 UTC (at least 70 seconds apart). It covered PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, mixed batches, a selectable 51-page PDF, a scanned PDF, exact 2 MiB and 3 MiB boundaries, clipped workbooks, opaque input, injection-like text, filename collisions, and total-size rejection. The 18 analysis requests returned HTTP 200 with exact expected candidates or explicit partial/unreadable status; two invalid requests returned their expected HTTP 400 preflight errors. Independent log correlation matched all 20 request IDs to this deployment; completion counts agreed, every successful upload was accounted for, and no key pattern appeared. The independent acceptance reviewer marked this bounded synthetic set PASS.

The local Node suite passes 197/197 and `git diff --check` passes. This is a bounded synthetic acceptance set, not universal format support, uptime, or sustained capacity. The current browser packet page displays the PDF action and its local-download status; the last fully captured PDF artifact remains the prior eight-page production browser acceptance. `OCA-2-R` stays In Progress. `BIOAGE-DOMAIN-1` remains In Progress; numeric category ages and age/sex-matched ranges remain withheld pending approved models, panels, uncertainty, and validation. E-005 remains blocked.

### Current READY 20-request pressure and browser/PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A fresh 20-request provider-backed acceptance run passed 20/20 across four concurrent five-request windows beginning at 09:36:15, 09:37:25, 09:38:35, and 09:39:45 UTC, spaced beyond the five-POST-per-IP-per-minute firewall. The matrix covered PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, a six-format DOCX/PDF/PNG/CSV/XLSX/opaque batch, selectable 51-page and scanned PDFs, an exact 2 MiB text file, a six-file 3 MiB batch, a clipped workbook, conflicting readings, instruction-like content, filename-collision rejection, and one-byte-over-limit rejection. All 18 analysis requests returned HTTP 200 with exact expected candidates or explicit partial/unreadable status; both invalid requests returned expected HTTP 400. Every successful upload was accounted for with no unaccounted files; the instruction-like false value was excluded and no OpenRouter-key pattern appeared.

Sanitized Vercel records correlate all 20 request IDs: 18 analysis requests have outer HTTP 200 plus completion events whose candidate/unreadable/unaccounted counts match the receipt; the two preflight rejections have outer HTTP 400 and correctly have no analysis-completion event. The raw log artifact contains only request/runtime diagnostics and synthetic fixture results. Pressure artifacts are `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT.json` and `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-vercel-logs.jsonl`.

A fresh production browser run on the same deployment returned three grounded candidates from the synthetic `current-e2e-labs.txt`: fasting glucose 98 mg/dL (line 2), HbA1c 5.6% (line 3), and albumin 4.3 g/dL (line 4). Each candidate was individually selected and confirmed before local review; the report shows 3/35 recorded and 32 missing fields. The browser downloaded the actual eight-page US-letter PDF (49,099 bytes, SHA-256 `28CB4BF22AE8B62BA7046E573A53537E8CED482615F54F6D52C0FED03BFB54F4`). Its text and all rendered pages were independently checked for selected values, source evidence, explicit missingness, withheld category ages/matched ranges, and layout; no clipping or overlap was found. The artifact and receipt are `.tmp/oca2-browser-e2e-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT.pdf` and `.tmp/oca2-browser-e2e-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT.json`. Independent review passed. The receipt has no provider request ID; the browser confirmation sequence and matching downloaded artifact establish the round trip. No patient data was used.

Local checks: Node suite 197/197; documentation verifier passed (179 Python plus 29 Node checks in its receipt); `git diff --check` passed. The canonical project verifier passed 19/20: its only failure is `serving-contract-smoke`, which requires running from an installed distribution. `verify_package_install.py` also cannot import `frailty_engine` from the current uninstalled interpreter, so the installed-wheel smoke remains unverified. Do not present this as a fully green canonical gate.

Keep `OCA-2-R` In Progress. This 20-request run and one complete browser/PDF flow are bounded synthetic evidence, not proof of sustained availability, universal file compatibility, or future uptime; earlier provider/schema/timeout failures remain part of the record. `BIOAGE-DOMAIN-1` remains open because category-specific ages and age/sex-matched reference ranges still lack approved models, compatible panels, uncertainty, and validation. E-005 remains blocked.

### Repeated READY deployment pressure acceptance (2026-10-20 UTC)

The published alias still resolves to READY deployment `dpl_4EnREyuVB8ti5hCsqyzCKkdxufFT`. A second provider-backed 20-request run passed 20/20 across four five-request concurrent windows beginning at 10:00:29, 10:01:39, 10:02:49, and 10:03:59 UTC. The repeated matrix returned exact expected candidates from PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, and XML; it also covered mixed-format/opaque batches, a 51-page PDF, scanned PDF, exact 2 MiB input, a six-file 3 MiB batch, clipped workbook, conflicting readings, embedded instructions, normalized filename collision, and over-limit preflight. Eighteen analysis calls returned HTTP 200 and two expected preflight checks returned HTTP 400. Clipped inputs were explicitly marked partial/unreviewed, opaque files were explicitly unreadable, all successful files were accounted for, and the injected 999 mg/dL value was excluded.

Independent acceptance reconciled all 20 response IDs to sanitized Vercel logs on that deployment. Outer statuses matched; all 18 completion-event candidate/unreadable/unaccounted counters matched the response receipt; both preflight rejections correctly had no completion event. No OpenRouter-key pattern appeared. Provider latency ranged from 15.4 to 55.2 seconds for analysis requests. Receipt, sanitized logs, and reconciliation are `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20.json`, `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20-vercel-logs.jsonl`, and `.tmp/oca2-sustained-pressure-dpl-4EnREyuVB8ti5hCsqyzCKkdxufFT-repeat-2026-10-20-recheck.json`.

This adds a second consecutive 20/20 bounded matrix on the same READY deployment. It improves repeatability evidence but does not establish uptime, long-duration provider reliability, or universal file support; earlier failures remain in the record. OCA-2-R stays In Progress. The browser upload/confirmation/PDF round trip remains verified by the preceding current-deployment browser receipt. `BIOAGE-DOMAIN-1` remains open, domain ages and age/sex matched ranges stay withheld, and E-005 remains blocked.

### Current DOCX hardening and production pressure update (2026-10-20 UTC)

READY deployment `dpl_9bCJxrpfzvhbBvqVH13wmNsUWmtV` serves the published alias. The latest reviewed DOCX source reconciliation handles body paragraphs, tables, headers, and footers; it fails closed on fabricated units and ambiguous table-cell citations. Targeted DOCX coverage is 13/13. A first concurrent production window returned HTTP 200 for all five requests. The long PDF, clipped workbook, and DOCX-plus-opaque cases passed strict tuple/accounting checks (3/5 overall). Mixed six-format and scanned-PDF-plus-image cases returned the expected 18 and seven grounded candidates, respectively, with all files accounted for and no provider-key pattern. Their first strict score was limited by PNG location expectations in the harness (generic “result row” labels versus the model’s explicit row descriptions); preserve that original receipt as an oracle mismatch, not a confirmed extraction defect.

The follow-up completed 20 requests across four five-request windows. Strict scoring was 14/20: four mixed-format candidate rows were rejected by stale location expectations in the harness although the responses contained the expected grounded candidates, one sandbox-start request returned a real 502, and one 403 was rejected before the function ran. The 403 timing is consistent with the verified shared five-POST-per-IP-per-60-second firewall rule; it is not evidence of a continuing outage. The complete log export reconciles 19/20 matrix IDs to serverless records with matching statuses; the remaining 403 correctly has no function record. Candidate/unreadable/unaccounted counters match for all 18 HTTP 200 responses. Keep the 502 and bounded score visible; this is not a reliability pass. Receipts: `.tmp/oca2-docx-fix-pressure-2026-10-20.json`, `.tmp/oca2-docx-fix-pressure-2026-10-20-corrected.json`, `.tmp/oca2-docx-fix-pressure-2026-10-20-png-recheck.json`, `.tmp/oca2-docx-fix-pressure-2026-10-20-vercel-logs-complete.jsonl`, and `.tmp/oca2-docx-fix-pressure-2026-10-20-log-recheck.json`.

Current source verification: 207/207 Node tests, documentation verification (179 Python plus 29 Node checks), canonical verifier 20/20 with E-005 still blocked, and `git diff --check` passed. The install control remains in the page header and browser installation is verified to the extent supported by the browser. Keep OCA-2-R In Progress: the new pressure run is incomplete and the transient 403 remains unexplained. Universal file compatibility, sustained provider reliability, and clinical readiness are not established. BIOAGE-DOMAIN-1 remains open; category ages and age-matched reference ranges stay withheld.

### Latest current-alias pressure and report acceptance (2026-10-20 UTC)

READY deployment `dpl_8bZna3YVvwzwmx1xMwC1YJx3GC5Y` passed a fresh 20-request provider-backed synthetic matrix across four paced five-request windows. Eighteen analysis calls returned HTTP 200 with exact expected candidates or explicit partial/unreadable status; two intended invalid-input checks returned HTTP 400. All files were accounted for, the response counters and statuses matched the sanitized Vercel records for all 20 request IDs, and no provider-key pattern appeared. Coverage included a six-format mixed batch, opaque input, 51-page and scanned PDFs, clipped workbook, structured formats, exact size boundaries, and invalid filename/size cases. The mixed selectable/scanned PDF batch returned 7/7 exact candidates. See the matching `.tmp/oca2-sustained-pressure-dpl-8bZna3YVvwzwmx1xMwC1YJx3GC5Y-2026-10-20.json`, Vercel log export, and log-recheck receipt.

A same-deployment browser flow uploaded synthetic `current-e2e-labs.txt`, reviewed and individually confirmed three source-located candidates, and downloaded an eight-page US Letter PDF (49,789 bytes). Its extracted text includes the three values and source lines, 3/35 presence, missing fields, and a withheld domain-age status. The matching Vercel completion record is HTTP 200 with three candidates and no unreadable or unaccounted files. Browser receipt and PDF are stored in `.tmp/oca2-browser-e2e-dpl-8bZna3YVvwzwmx1xMwC1YJx3GC5Y.json` and `.tmp/oca2-browser-e2e-dpl-8bZna3YVvwzwmx1xMwC1YJx3GC5Y.pdf`.

This bounded synthetic run does not establish uptime, sustained provider reliability, universal format support, or clinical readiness; earlier failures remain part of the evidence. `OCA-2-R` stays In Progress. Numeric category ages and age/sex-matched ranges remain withheld under `BIOAGE-DOMAIN-1`, and E-005 remains blocked.

The current production PDF was also rendered and visually reviewed page by page at 1.35x; all eight letter-size pages showed readable content, source citations, missingness and withheld-age wording, with no clipping or overlap.

### Latest production image-location hardening and scanned-file acceptance (2026-10-20 UTC)

READY deployment `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` adds a prompt and parser guard for visual locations. Generic PNG/JPEG locations are explicitly marked as not distinguishing a measurement line, and repeated locations for different evidence receive an extra manual-check warning. The parser retains grounded values and quotes, does not invent coordinates, and leaves detailed locations and scanned-PDF page citations intact. Independent review found the focused change sound; local agent pressure tests pass 17/17.

Five concurrent synthetic requests each combined an image-only scanned PDF (zero extractable text), a PNG with conflicting readings for the same three fields, and an opaque binary. Independent review and corrected offline reconciliation confirm six exact candidates per request with correct file/value/unit/evidence and PDF page-one citations; all uploads are accounted for, opaque inputs are marked unreadable, no key pattern appears, and sanitized logs match all five request IDs, statuses, and counters. The raw harness reported 0/5 because it compared local Windows paths instead of canonical uploaded basenames; preserve that raw receipt with the corrected 5/5 recheck. The visible collection date was conservatively left unattached to individual measurements. This is one targeted synthetic window, not sustained reliability or universal support. See `.tmp/oca2-live-scanned-attribution-2026-10-20.json`, `.tmp/oca2-live-scanned-attribution-vercel-logs.jsonl`, and `.tmp/oca2-live-scanned-attribution-recheck-2026-10-20.json`.

Final local checks after the last test assertion pass: 218/218 Node tests, canonical verifier 20/20 (`status=passed`, `clinical_gate=E-005 blocked`), and `git diff --check`. The source change is live in the READY deployment above.

Current production browser acceptance (2026-10-20 UTC): READY deployment `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` passed the full synthetic arbitrary-file flow on `/workbench`. Uploading `current-e2e-labs.txt` returned exactly three grounded candidates: fasting glucose 98 mg/dL (line 2), HbA1c 5.6% (line 3), and albumin 4.3 g/dL (line 4). The UI kept suggestions out of the record until each candidate was selected and confirmed; the local review then showed 3/35 present with source provenance. The server log for request `nplf8-1792499269153-51af9de9c81b` reports HTTP 200, 20.77 seconds, one file, three candidates, zero unreadable, and zero unaccounted. The browser downloaded an eight-page US Letter PDF (49,099 bytes; SHA-256 `D12E0A88A21382F5512D8340831294F0D10E464E211A50D3CF15B970425B94C3`). All pages were rendered and inspected: confirmed values and source lines, all 35 canonical fields, missingness, category-age/model-input status, and unavailable matched-reference context are legible; no clipping or overlap was observed. The report contains no original source document, and domain ages remain not calculated. Evidence: `.tmp/oca2-browser-e2e-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x.json`, `.tmp/oca2-browser-e2e-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x.pdf`, and `.tmp/live-arbitrary-browser-e2e-vercel-logs.jsonl`. This is one synthetic browser flow, not sustained reliability or universal format support. OCA-2-R stays In Progress; E-005 remains blocked.

### Current READY 20-request pressure acceptance (2026-10-20 UTC)

READY `dpl_BGD2hcZquDahT5RP9ULgcz2Crr2x` received 20 synthetic requests across
four concurrent five-request windows beginning at 12:44:26, 12:45:36, 12:46:46,
and 12:47:56 UTC. Eighteen analysis requests returned HTTP 200 and the two
invalid filename/size preflights returned their expected HTTP 400 responses.
The matrix covered PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, a six-format
batch with opaque input, selectable and scanned PDFs, a 51-page PDF, exact 2
MiB and 3 MiB request boundaries, a clipped workbook, conflicts, instruction-
like content, filename collision, and over-limit input.

The raw strict harness passed 14/20 because it rejected several grounded
image/table/XML location phrasings and treated explicit clipped-tail warnings
as an accounting conflict. Offline review of all six strict failures confirmed
the expected field/value/unit/file/evidence tuples and source-specific
locations or explicit partial-content warnings; the raw receipt remains
unchanged. Vercel logs match all 20 response IDs, outer statuses, and completion
counters. The two preflight rejections correctly have no completion event.
No common provider-key pattern appeared. Node tests pass 218/218; the canonical
locked-environment verifier passes all 20 checks with E-005 blocked.

Artifacts: `.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20.json`,
`.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20-vercel-logs.jsonl`,
`.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20-log-reconciliation.json`,
and `.tmp/oca2-sustained-pressure-dpl-BGD2hcZquDahT5RP9ULgcz2Crr2x-2026-10-20-offline-recheck.json`.
The matrix is bounded synthetic evidence, not universal format support,
long-duration reliability, uptime, or clinical readiness. OCA-2-R remains In
Progress, and E-005 remains blocked.

### XML namespace evidence safeguards (2026-10-20)

XML measurement candidates are grounded to an allowlisted measurement element and exact label, value, and unit attributes. Namespace and context metadata are checked for reference, expected, historical, baseline, range, and similar non-observed semantics. The check decodes only predefined/numeric XML character references and fails closed on custom or malformed references; it does not expand DTD entities. Regression cases include reference-range namespaces expressed literally, with numeric character references, with custom entities, and with missing semicolons. Independent review confirmed these are rejected and a benign encoded namespace remains accepted. READY deployment `dpl_B732YGjzYor2qAw5nG8r7x93EUSr` is live. A synthetic XML request returned only observed glucose 94 mg/dL and excluded reference-range value 997 mg/dL, with no unreadable or unaccounted file status. Matching sanitized Vercel logs report HTTP 200, one accepted candidate, zero unreadable/unaccounted, 13.2 seconds, and no provider-key pattern. Receipts: `.tmp/oca2-xml-namespace-dpl_B732YGjzYor2qAw5nG8r7x93EUSr.json` and `.tmp/oca2-xml-namespace-dpl_B732YGjzYor2qAw5nG8r7x93EUSr-vercel-log.json`. Focused XML tests pass 2/2; the full Node suite passes 221/221; docs verification passes 179 Python plus 29 Node checks; and the canonical verifier passes 20/20 with E-005 blocked. This safeguards source attribution only; it does not establish clinical validity or category-age models.

### Current published-alias mixed-format browser/PDF and pressure acceptance (2026-10-20 UTC)

READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` serves the published Vercel alias. A production synthetic pressure matrix sent 20 requests through four concurrent five-request windows spaced 70 seconds apart. Eighteen valid analyses returned HTTP 200, and the two expected filename/size preflights returned HTTP 400. All 20 results reconciled with sanitized Vercel records by request ID, status, and candidate/unreadable/unaccounted counters; no provider-key pattern appeared. Coverage included PDF, DOCX, PNG, CSV, XLSX, JSON, TSV, HTML, XML, mixed batches, opaque input, scanned/selectable and 51-page PDFs, file-size boundaries, clipping, conflicting readings, and instruction-like content. These bounded synthetic checks do not establish uptime, long-duration reliability, universal file support, or clinical readiness. Pressure receipts: `.tmp/oca2-sustained-pressure-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20-current.json`, the corresponding `-vercel-logs.jsonl`, and `-log-reconciliation.json`.

A browser-to-PDF run on the same deployment uploaded `synthetic-scanned.pdf`, `synthetic-healthspan.png`, and `synthetic-opaque.bin`. The actual OpenCode/MiniMax M3 run returned seven grounded candidates in 20.9 seconds, accepted all seven candidates, explicitly marked the opaque file unreadable, and accounted for all three files. The user confirmed four values in the existing local review: fasting glucose 98 mg/dL, HbA1c 5.6%, and albumin 4.3 g/dL from original PDF page 1, plus creatinine 0.9 mg/dL from PNG row 4. The conflicting PNG HbA1c 5.4% stayed in the ledger as unselected; only the four confirmed values entered the 4/35 record. The downloaded PDF is nine US Letter pages (57,452 bytes). Every report page and the synthetic scanned source page were rendered and inspected; an independent acceptance review passed with no visible clipping/overlap. The PDF retains the confirmed sources, alternatives, missing values, unreadable-file explanation, and withheld domain ages/matched ranges. Browser evidence is `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20.json`, `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20.pdf`, page renders `...-page-1.png` through `...-page-9.png`, and `.tmp/oca2-browser-e2e-dpl-CRrHZsqMRodmr6VpgNEsbmExXcQB-2026-10-20-vercel-logs.jsonl`.

 A fresh browser flow on the same READY deployment uploaded `.tmp/synthetic-51-page.pdf` (51 pages, 28,808 bytes). OpenCode/MiniMax M3 completed in 16.9 seconds and returned six grounded candidates, one on each of original pages 1, 7, 13, 19, 49, and 50. The request used one attempt, two model steps, one tool call, and extracted all 51 pages (5,189 characters) without truncation or rendered-page failures. The six source pages were visually checked. One page-first reading per field was confirmed for this controlled synthetic run: fasting glucose 98 mg/dL (page 1), HbA1c 5.6% (page 7), and albumin 4.3 g/dL (page 19). Conflicting same-file readings—glucose 110 (page 13), HbA1c 6.0% (page 49), and albumin 4.5 g/dL (page 50)—remained explicitly unselected and outside calculations. The local review and PDF show 3/35 present, the other fields missing, and domain ages/ranges withheld. The browser downloaded a nine-page US Letter PDF (55,294 bytes; SHA-256 `DFD46AD770B38B62740C9B1197C4B7D404A651BC082A06E34470778559FA544D`). All pages were rendered and independently inspected; no clipping or overlap was observed. The matching sanitized Vercel record is HTTP 200 with six accepted candidates, zero rejected, unreadable, or unaccounted, and no key pattern. Receipt, PDF, nine page renders, source-page renders, and log export: `.tmp/oca2-long-pdf-browser-e2e-2026-10-20.json`, `.tmp/oca2-long-pdf-browser-report.pdf`, `.tmp/oca2-long-pdf-report-page-1.png` through `-page-9.png`, `.tmp/long-source-pg-1.png`, `-pg-7.png`, `-pg-13.png`, `-pg-19.png`, `-pg-49.png`, `-pg-50.png`, and `.tmp/oca2-long-pdf-browser-vercel-logs.jsonl`. Independent reviewer `current_acceptance_audit` returned PASS. This is a single synthetic long-PDF path, not broad compatibility or uptime evidence.

A separate simultaneous pressure window sent five requests to the same published alias, each with `.tmp/synthetic-51-page.pdf` (51 pages, 28,808 bytes). All five returned HTTP 200 in 12.8–16.5 seconds and produced the same six expected field/value/unit/original-page tuples. Every response accounted for the file, with zero rejected, unreadable, or unaccounted items and no provider-key pattern. All five `x-vercel-id` values matched exactly one Vercel record on the same deployment by request ID, POST route, status, and completion counters (5/5). Receipt and sanitized log export: `.tmp/oca2-51-page-concurrent-pressure-2026-10-20.json` and `.tmp/oca2-51-page-concurrent-pressure-vercel-logs.jsonl`. This adds a focused five-way long-PDF concurrency sample; it does not establish sustained uptime or general format reliability.

A distinct-payload isolation burst then sent five near-simultaneous requests to the same published alias, each uploading one short synthetic text file named `synthetic-isolation-probe.txt` but carrying a different fasting-glucose value (91–95 mg/dL). All five returned HTTP 200 in 13.6–18.3 seconds, with exactly one source-located candidate matching that request's value and no foreign-value candidates. Each file was accounted for; there were zero unreadable or unaccounted files and no provider-key pattern. All five request IDs reconciled one-to-one with production POST logs on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with matching HTTP status and one-file/one-accepted-candidate counters. Independent QA returned PASS for this focused probe. Receipt and sanitized log export: `.tmp/oca2-request-isolation-2026-10-20.json` and `.tmp/oca2-request-isolation-vercel-logs.jsonl`. This supports candidate isolation for one five-way burst of small text files; it does not establish isolation across other formats, larger files, sustained load, or future deployments.

A complementary screenshot-isolation burst sent five near-simultaneous requests, each with a distinct synthetic PNG image named `synthetic-isolation-probe.png` and fasting-glucose value from 101 to 105 mg/dL. All five returned HTTP 200 in 9.9–13.9 seconds with exactly their own value, matching evidence, a nonempty image location, and no foreign-value candidate. Each upload was accounted for with zero unreadable/unaccounted files and no provider-key pattern. All five response IDs matched one production log each on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with matching statuses and one-file/one-accepted-candidate counters. Independent QA passed this focused image-path probe. Receipt, sanitized logs, and generated synthetic sources are `.tmp/oca2-image-request-isolation-2026-10-20.json`, `.tmp/oca2-image-request-isolation-vercel-logs.jsonl`, and `.tmp/oca2-image-isolation-sources/source-1.png` through `source-5.png`. This supports candidate isolation for one five-way burst of clear synthetic screenshots; it does not establish noisy-image accuracy, other format isolation, sustained load, or future-deployment behavior.

Keep OCA-2-R In Progress. This matrix and browser journeys are finite samples, not sustained-reliability or universal-format claims. Numeric category ages and age/sex-matched reference ranges remain open under BIOAGE-DOMAIN-1; E-005 remains blocked. Local validation after the long-PDF acceptance passes 227/227 Node tests and the locked project verifier 20/20 (`status: passed`, `E-005 blocked`); `git diff --check` passes.

### OCA-2-R: same-name DOCX production isolation and exact-ID log recheck (2026-10-20 UTC)

Five near-simultaneous synthetic DOCX uploads used the same filename and distinct fasting-glucose values (111–115 mg/dL). All five clients received HTTP 200 and exactly their own paragraph-grounded candidate; no foreign value, unreadable or unaccounted file, or provider-key pattern appeared. The initial bulk log export matched all five request IDs and counters, but reported outer status 0 for three while the client and inner completion event said 200. A fresh `vercel logs --request-id` lookup returned one same-deployment POST record for each exact ID, all five with outer and inner HTTP 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent review passed the refreshed exact-ID reconciliation and retained the bulk-export discrepancy. Its cause is not established. The logs corroborate processing and counts; the client responses establish value isolation. Evidence: `.tmp/oca2-docx-request-isolation-2026-10-20.json`, `.tmp/oca2-docx-request-isolation-vercel-logs.jsonl`, and `.tmp/oca2-docx-request-specific-log-recheck-2026-10-20.json`.

This adds a focused five-way DOCX isolation sample. It does not establish broad document fidelity, sustained reliability, or universal format support; the mismatch between bulk-export and request-specific status views remains unresolved. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### OCA-2-R: same-name PDF production isolation (2026-10-20 UTC)

Five concurrent synthetic one-page PDFs were uploaded under the same filename, each with a distinct fasting-glucose result (121–125 mg/dL) and unique marker. All five requests returned HTTP 200 in 11.6–24.6 seconds. Each response returned exactly its own value, unit, filename, original page 1, and evidence; there were no foreign-value candidates, unreadable or unaccounted uploads, or provider-key patterns. Refreshed exact-ID request logs reconcile 5/5 POSTs on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, with outer and inner HTTP 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent QA passed after verifying all five PDF source contents and the response tuples.

The initial log snapshot recorded outer status 0 for value 121 although its client and inner completion record said 200; a later exact-ID lookup reports 200 for all five. Preserve both views; the reason for the initial discrepancy is not established. Evidence: `.tmp/oca2-pdf-request-isolation-2026-10-20.json`, `.tmp/oca2-pdf-request-isolation-vercel-logs.jsonl`, `.tmp/oca2-pdf-request-specific-log-recheck-2026-10-20.json`, and `.tmp/oca2-pdf-request-isolation-2026-10-20-request-specific-reconciliation.json`.

This is a focused five-way isolation sample for simple one-page PDFs and one measurement field, not a broad PDF fidelity, size, sustained-load, uptime, or universal-format guarantee. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### OCA-2-R: same-name image-only scanned-PDF isolation (2026-10-20 UTC)

Five concurrent synthetic image-only PDFs were uploaded under the same filename. Each one-page PDF had zero selectable text and a distinct visible glucose reading (131–135 mg/dL). All five requests returned HTTP 200 in 11.8–16.1 seconds; each response returned only its own exact fasting-glucose value, unit, source filename, original page 1, and supporting evidence. There were no foreign-value candidates, unreadable or unaccounted uploads, or provider-key patterns. All five response IDs reconcile to one same-deployment production POST each with outer and inner status 200 and matching one-file/one-candidate/one-accepted/zero-rejected/unreadable/unaccounted counters. Independent QA verified the source PDFs and page images and passed this focused scan-path isolation check. Evidence: `.tmp/oca2-scanned-pdf-request-isolation-2026-10-20.json`, `.tmp/oca2-scanned-pdf-request-isolation-vercel-logs.jsonl`, `.tmp/oca2-scanned-pdf-request-isolation-2026-10-20-log-reconciliation.json`, and source PDFs/page images in `.tmp/oca2-scanned-pdf-isolation-sources/`.

This covers one burst of clean, high-contrast one-page scans and one measurement field. Noisy or handwritten scans, multi-page OCR, varied layouts, and sustained-load reliability remain unverified. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

### Same-name two-page image-only scanned-PDF isolation (2026-10-20 UTC)

Five concurrent synthetic PDFs shared one filename. Each had two raster-only pages, with its distinct fasting-glucose value on original page 1 (141–145 mg/dL) and HbA1c on original page 2 (5.1–5.5%). All five responses returned HTTP 200 and exactly their own two field/value/unit/page/evidence tuples. Every upload was accounted for; there were zero rejected, unreadable, or unaccounted items and no provider-key pattern. Sanitized exact-ID Vercel logs reconcile all five requests to READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` with matching status and counters. Independent review inspected each source PDF and all ten source page images and passed. Receipts: `.tmp/oca2-multipage-scanned-pdf-isolation-2026-10-20.json`, matching `-vercel-logs.jsonl`, and `-log-reconciliation.json`.

This is one clean, high-contrast synthetic burst. Noisy/handwritten scans, varied page layouts, sustained reliability, and universal compatibility remain unverified; OCA-2-R stays In Progress, BIOAGE-DOMAIN-1 remains open, and E-005 remains blocked.

### Concurrent XLSX browser-to-report acceptance (2026-10-20 UTC)

Five concurrent workbench browser contexts uploaded same-name synthetic XLSX files with distinct fasting-glucose/HbA1c pairs (91–95 mg/dL and 5.1–5.5%). Each response returned only its own candidates with sheet/row/cell provenance. The operator individually confirmed both values in each context and downloaded five eight-page reports. The PDFs preserved only their own values, showed missing inputs, and withheld unvalidated domain ages. All 40 pages were rendered and visually inspected. Five production log records match the request window and report HTTP 200, one file, two accepted candidates, and zero rejected/unreadable/unaccounted for each. Receipt and logs: `.tmp/oca2-five-way-xlsx-browser/acceptance-receipt.json` and `.tmp/oca2-five-way-xlsx-browser-vercel-logs.jsonl`.

This covers simple synthetic workbooks in one five-way window. Complex XLSX features, sustained reliability, universal file compatibility, validated domain-age estimates, and clinical use remain unverified. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 remains blocked.


Five-way same-name XML browser acceptance (2026-10-20 UTC): on READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB`, five concurrent workbench contexts uploaded distinct synthetic XML files sharing the same filename. Each returned exactly its own observed fasting-glucose candidate (161–165 mg/dL) with XML line/element provenance; two larger reference-only sentinel values in each source were not promoted as observations. Each candidate was initially unchecked, then individually confirmed into a 1/35 review. Five seven-page PDFs were downloaded (46,964–47,470 bytes), rendered (35 pages total), and visually inspected for layout, field isolation, missingness, source trace, and withheld ages/ranges. Exact-ID Vercel reconciliation matched all five POSTs on the same deployment: outer and completion HTTP 200, one file/one candidate/one accepted, zero rejected/unreadable/unaccounted. No provider-key pattern appeared. Receipt and supporting artifacts: `.tmp/oca2-five-way-xml-browser/acceptance-receipt.json`, `client-receipt.json`, `log-reconciliation.json`, five PDFs and 35 page renders; sanitized log export `.tmp/oca2-five-way-xml-browser-vercel-logs.jsonl`. This is one synthetic XML schema and one bounded five-way burst, not universal XML support or sustained reliability. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.


Latest production deployment acceptance (2026-10-20 UTC): production alias `healthspan-review-gules.vercel.app` now serves READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`. The release increments the shell cache to `healthspan-review-shell-v4` and the workbench script URL to `agent-review-v5`; this fixes an observed stale installed-shell cache that continued to serve the previous filename summary after the script change. On a fresh published browser session, the header Install app control remained visible; choosing `published-label-canary.xml` displayed the selected filename, and the agent returned one fasting-glucose candidate (95 mg/dL) with exact XML source evidence. Its separate `<reference>` sentinel was identified as a reference interval and not used as the result. After individual confirmation, the local review showed 1/35 present and the full 35-field profile kept all other measurements missing. The browser downloaded a seven-page US Letter PDF (47,298 bytes); all seven pages were rendered and visually inspected. The report retained the confirmed value and XML source, explicit missingness, and not-calculated domain ages / unavailable matched ranges, with no observed clipping or overlap. The exact production Vercel record is `pjj4f-1792516343391-a525af9343a4`: HTTP 200 in 12.998 seconds, one file, one accepted candidate, zero rejected/unreadable/unaccounted; no OpenRouter-key pattern appeared in the saved logs. Manifest, service worker, workbench, agent, and 192/512 icons returned HTTP 200 with expected content types. Full Node suite passes 228/228 and `git diff --check` passes. PDF and renders: `.tmp/published-xml-canary-report.pdf`, `.tmp/published-xml-canary-page-1.png` through `-page-7.png`; log export `.tmp/published-canary-vercel-logs.jsonl`.

This is a fresh single-file XML production flow plus a bounded prior five-way XML burst, not universal format support or sustained reliability. Keep OCA-2-R In Progress, BIOAGE-DOMAIN-1 open, and E-005 blocked.

Consolidated canary receipt: .tmp/published-xml-canary-receipt.json.

## Five-way mixed-format browser-to-PDF acceptance (2026-10-20 UTC)

On READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`, five concurrent measurement-workbench contexts each uploaded a synthetic PDF, screenshot PNG, CSV, XLSX, DOCX, and XML file. Filenames were held constant between contexts while each case had its own values. All five returned HTTP 200 in 18.998–24.185 seconds with exactly six candidates matching the case values and format-specific evidence locations. No cross-case value leakage occurred. All five requests accounted for their six files; rejected, unreadable, unaccounted, and cited-source-excerpt-mismatch counts were zero.

All six candidates in every context were individually selected and confirmed. Each local record contained 6/35 fields, retained the other fields as missing, and withheld domain-age estimates. Five eight-page US Letter PDFs were downloaded; all 40 pages were rendered and visually checked, with no clipping or overlap observed. Each PDF retained only its case values, source trace, missingness, and age-model limitations. Exact browser request IDs match one production Vercel POST log each, all HTTP 200 with six accepted candidates and no provider-key pattern. Independent acceptance audit passed.

Receipt and evidence: `.tmp/oca2-five-way-six-format-mixed/acceptance-receipt.json`, `browser-captures.json`, `production-logs-sanitized.json`, five case reports and rendered pages, and `five-report-contact-sheet.png`.

This bounded synthetic burst covers one simple example of each tested format. It does not establish sustained availability, universal file compatibility, validated category-age algorithms, age/sex-matched reference ranges, or clinical readiness. OCA-2-R remains In Progress; BIOAGE-DOMAIN-1 remains open and E-005 blocked.

## Repeated mixed-format pressure sample (2026-10-20 UTC)

Twenty synthetic requests ran in four five-request windows, with at least 75 seconds between window starts, on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp`. Nineteen of 20 client responses returned all six expected candidates from PDF, screenshot PNG, CSV, XLSX, DOCX, and XML. One HTTP 200 response omitted the HbA1c value visible in its PNG, returned five candidates, and marked the screenshot unreadable for manual verification. The client marked the screenshot unreadable for manual verification, matching the production log; the file was accounted for but did not yield a candidate. All 20 request IDs matched exactly one same-deployment POST log, all statuses were HTTP 200, no retry was sent, and no provider-key pattern appeared. This is a bounded short-horizon sample and exposes one screenshot omission with explicit unreadable status; it does not prove sustained reliability. Evidence is recorded in `.tmp/oca2-five-way-six-format-mixed/repeated-pressure-client-receipt.json` and `.tmp/oca2-five-way-six-format-mixed/repeated-pressure-production-logs-sanitized.json`.

OCA-2-R remains In Progress. Investigate why the clear screenshot was marked unreadable. Numeric domain-age estimates and age/sex-matched reference ranges remain open under BIOAGE-DOMAIN-1; E-005 remains blocked.


Independent review confirmed the exact-ID audit and 19/20 outcome. The Vercel query returned 26 records; six unrelated records are not part of the 20-request reconciliation. Some parser counters for the failed request are unavailable in the sanitized summary. The logged 5/6 output is retained as a failure.

Supplemental screenshot-only isolation acceptance (2026-10-20 UTC): a fresh five-request production window on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` used the same five synthetic PNGs with the same filename and distinct HbA1c values (5.0–5.4%). All five API responses returned exactly their own value with `%`, `portal-screenshot.png`, an upper-region label location, and evidence containing the HbA1c label/value/unit. The separate 4.0–6.0% reference range was not returned as a measurement. All files were accounted for, with zero unreadable/unaccounted; exact-ID Vercel reconciliation matched all five POSTs one-to-one, HTTP 200, one accepted candidate each, and no provider-key pattern. Independent audit inspected all five source images and candidate payloads and passed. This resolves the earlier audit gap from a prior boolean-only harness receipt; that first receipt is not counted as proof. Evidence: `.tmp/oca2-five-way-six-format-mixed/screenshot-only-pressure-auditable-receipt.json` and `.tmp/oca2-five-way-six-format-mixed/screenshot-only-pressure-auditable-logs-sanitized.json`.

Exact-ID diagnostics for the one failure in the preceding 20-request mixed-format run show six initial candidates, five accepted, one rejected for `field_value_not_in_excerpt`; the targeted `schema_retry` evidence-repair pass completed in two model steps and one tool call, returned one candidate, and rejected it too. Final output remained five candidates and marked the PNG unreadable, with zero unaccounted files. This is a confirmed, safe fail-closed omission that a later isolated image-only burst did not reproduce. It remains a user-visible completeness failure under mixed-format pressure, not a demonstrated cross-file leakage or unsafe acceptance. Keep OCA-2-R In Progress; continue mixed-format acceptance and evaluate the repair-pass miss without weakening evidence validation. Diagnostics: `.tmp/oca2-five-way-six-format-mixed/failure-diagnostic-exact-id.json` and `.tmp/oca2-five-way-six-format-mixed/failure-attempt-diagnostics-exact-id.json`.


### OCA-2-R current-deployment scanned-PDF and mixed screenshot pressure (2026-10-20 UTC)

The published alias remained on READY deployment `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` (Vercel inspection). A fresh five-request concurrent burst uploaded same-name two-page raster-only PDFs. All five returned exactly their own fasting glucose (141–145 mg/dL) from original page 1 and HbA1c (5.1–5.5%) from original page 2, with evidence and source filenames. All uploads were accounted for, with zero rejected, unreadable, or unaccounted items and no provider-key pattern. Exact-ID sanitized production logs matched all 5/5 responses on the same deployment, route, HTTP 200 status, and counters. Independent review inspected all ten source pages and passed.

A second five-request concurrent burst mixed one such scanned PDF and a separate screenshot per request under stable filenames. All five returned exactly three expected candidates: page-1 fasting glucose, page-2 HbA1c, and screenshot albumin (4.0–4.4 g/dL). Candidate filenames, locations, and evidence matched the source files; each request had one match per field, no foreign values, zero unreadable/unaccounted files, and both uploads accounted for. Exact-ID logs matched all 5/5 POSTs on the same deployment with two files, three accepted candidates, zero rejected/unreadable/unaccounted, and no provider-key pattern. Independent review inspected all five screenshots and PDFs and passed. No retries were sent. These two bursts add ten current-deployment requests; completion times were 13.1–15.6 seconds for scanned-PDF isolation and 16.1–29.7 seconds for the PDF-plus-screenshot mix.

Receipts: `.tmp/oca2-current-multipage-scan-isolation-2026-10-20.json`, its sanitized Vercel log and reconciliation files, `.tmp/oca2-current-pdf-screenshot-mixed-2026-10-20.json`, its sanitized Vercel log and reconciliation files, and the respective source directories under `.tmp/`.

This supports only clean synthetic two-page scans and this PDF-plus-screenshot mixture in two bounded five-way bursts. It does not establish noisy/handwritten scan quality, universal file compatibility, sustained reliability, or clinical readiness. The earlier 19/20 mixed-format window with one screenshot omission remains recorded and unresolved. Keep OCA-2-R In Progress; investigate that completeness miss without weakening source checks. BIOAGE-DOMAIN-1 remains open with category ages and age/sex-matched ranges withheld; E-005 remains blocked.


### OCA-2-R: bounded evidence-repair release replay (2026-10-20 UTC)

READY production deployment `dpl_McmEbXoN56VHRjmUuLqUXKS5Zjj9` serves the public alias. A five-request control burst against `dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp` and two five-request treatment bursts against the new deployment used the same six-file synthetic mixed-format case (PDF, screenshot, CSV, XLSX, DOCX, XML) that includes the previously missed screenshot candidate. All 15 requests returned HTTP 200 with the exact six expected field/value/unit/file candidates, complete upload accounting, no unreadable or unaccounted files, and no provider-key pattern. Exact-ID Vercel log reconciliation matched all 15 responses to one POST record each with matching deployment/status/candidate counters. Treatment completions all used one initial OpenCode run, had zero parser rejections and `evidenceRepairStatus: not_needed`; the new repair continuation was not exercised in these live windows.

The deployed code allows at most three total OpenCode runs, at most two evidence-repair continuations for remaining parser mismatches, and gives each repair call a timeout bounded by the remaining sandbox lifetime after requiring at least 45 seconds of headroom. It retains the source checks, accepted candidates, and fail-closed unreadable status. Local coverage exercises successful second-pass repair, preservation of unrelated candidates, unresolved-repair telemetry, and insufficient-time skipping. Node tests pass 232/232, canonical verification passes 20/20, and independent review recommends promotion.

The original 19/20 mixed-format miss remains unresolved; the production replays do not demonstrate the repair path working because no request triggered it. Keep OCA-2-R In Progress. BIOAGE-DOMAIN-1 ages/ranges remain withheld, and E-005 remains blocked. Receipts and exact-ID summaries: `.tmp/oca2-five-way-six-format-mixed/case-B-control-five-way.json`, `.tmp/oca2-five-way-six-format-mixed/case-B-treatment-five-way.json`, `.tmp/oca2-five-way-six-format-mixed/case-B-treatment-followup-five-way.json`, and `.tmp/oca2-case-b-paired-reconciliation.json`.

### Current production scan, mixed-format, and PDF acceptance (2026-10-20 UTC)

The published alias serves READY deployment `dpl_FkHahRgcKDayBFkVsAiGkrRhEHA3`. Five concurrent two-page raster-only synthetic PDFs returned their own fasting-glucose value from page 1 and HbA1c from page 2. Exact-ID production logs match all five requests. A five-way batch with PDF, screenshot, CSV, XLSX, DOCX, and XML files first had three requests exit at the 150-second sandbox limit. A repeat five-way batch passed in 15.2–17.8 seconds with six unique candidates per request, complete file accounting, zero parser rejections/unreadable/unaccounted files, and exact-ID production-log matches. The initial timeouts remain recorded; these bounded bursts do not establish sustained reliability or universal format support.

A fresh browser flow uploaded a synthetic lab PDF and portal screenshot. The agent returned two source-grounded candidates, both initially unchecked. After individual confirmation, fasting glucose 90 mg/dL and HbA1c 5.0% entered the local review. The downloaded report was eight US Letter pages (48,746 bytes); all pages were reopened and rendered without an observed layout defect. It preserves evidence and missingness, reports 2/35 fields present, and explains why category ages and age/sex-matched ranges are unavailable. Numeric domain ages remain open under BIOAGE-DOMAIN-1. The published top-header Install app control remains available. Evidence receipts and reconciled logs are in `.tmp/oca2-latest-*` acceptance files.

### Raw PPTX pass-through acceptance (Preview, 2026-10-20 UTC)

READY Preview deployment `dpl_4gzDqjfQfqiNiquoYnE4r2h9GqAV` received one
synthetic PowerPoint file through the raw workspace path. The slide contained
one explicit grip-strength measurement and had no dedicated server-side text
extractor. OpenCode returned the exact slide-1 candidate. The response had no
unreadable or unaccounted file, and no provider-key pattern. Exact request
`vwsj5-1792540651674-dbf307b34e0e` matches one same-deployment Preview POST
record: HTTP 200, one accepted candidate, zero parser rejects. The initial
OpenCode run exited 137; the timeout continuation and schema retry completed
the request successfully. This proves one recovered raw-PPTX path only. It does
not establish universal file-format support or sustained reliability. Receipt,
fixture, request, response, and exact log are in
`.tmp/oca2-pptx-preview-acceptance-2026-10-20/`.

### Browser upload follow-up (Preview, 2026-10-21 UTC)

The synthetic deck was also selected through the visible `/agent` file picker.
The page returned grip strength 31 kg with source filename
`01-synthetic-strength.pptx` and slide 1 / paragraph 2 / run 1 provenance. It
marked the file fully readable and showed no unreadable or unaccounted content.
Request `584mq-1792540973656-8e5a6078faed` is a same-deployment POST with HTTP
200, but its Vercel record has an empty message and no completion counters. The
browser result receipt is `.tmp/oca2-pptx-preview-acceptance-2026-10-20/ui-acceptance-receipt.json`.
This single agent-notes UI case did not create a measurement review or PDF and
does not prove universal-format or sustained reliability. Keep OCA-2-R In
Progress and BIOAGE-DOMAIN-1 open.

### Published endpoint deployment readback (2026-10-21 UTC)

`vercel inspect healthspan-review-gules.vercel.app` resolves the public alias to
READY production deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz`; its deployment
URL is `healthspan-review-h9n8swas8-stan-chens-projects-cb9fb50b.vercel.app`.
The public `/agent` page returned HTTP 200. This supersedes the earlier
`dpl_88yx...` alias checkpoint and did not change the alias. OCA-2-R remains In
Progress because broad file-format and sustained-load acceptance remain open.

### Published raw-PPTX browser acceptance (2026-10-21 UTC)

The published alias `healthspan-review-gules.vercel.app`, resolving to READY
deployment `dpl_TYta3n2uuHbruYmQkpKgZmEHSXuz`, accepted one synthetic PPTX
through the `/agent` file picker. The visible result returned grip strength 31
kg with slide 1 / paragraph 2 / run 1 provenance, marked the file fully
readable, and disclosed that this deliberately minimal PPTX stub might not
open in PowerPoint. It did not infer an age or reference range. Exact request
`w5klc-1792541342646-b039ef2f38bf` matches one production POST record, HTTP
200; that event has no message or completion counters. Receipt:
`.tmp/oca2-pptx-preview-acceptance-2026-10-20/production-ui-acceptance-receipt.json`.
This agent-notes run did not produce a review or PDF and represents one
synthetic fixture only. The result card displays Markdown table and heading
syntax literally; note presentation remains a user-facing polish gap. Keep
OCA-2-R In Progress.




