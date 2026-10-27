# Cloudflare deployment and acceptance

Date: 2026-10-27. Status: app deployed; basic workflows pass; broad batch
acceptance remains open. CF-1 and OCA-2-R are In Progress. E-005 is blocked.

## Current PDF repair and acceptance checkpoint

Current repair release `f817372976fd`, Worker `63c0839c-ab32-480a-ab4d-3a7538a267c5`, reuses
completed session reads during schema repair and enables the existing bounded
timeout continuation without changing model, isolation, source checks or warnings.
Root tests383/383, focused3/3, adapter5/5 and TypeScript pass; the built image
passes a network-disabled native timeout/continuation test with a loopback stub.
Independent read-only review accepted the focused source repair.

The previously failing six-page PDF completed under five concurrent requests:
HTTP200, six correct values/pages,158s, two model attempts,13 tools, zero tool
errors/timeouts. This is one observed timeout-free replay, not proof of general
reliability. Strict PDF acceptance still fails evidence-text/uncertainty checks.
The matrix stopped after its failed first window: text passed; Office/image/PDF/
misc strict checks failed. All five returned200 with correlated runtime activity.
Same-release filename-isolation/mixed-text checks pass3/3. Browser research and
handoff passed; direct workbench failed before analysis because the runtime
version check exceeded its existing5s limit. The failed receipt is retained;
a separate isolated workbench recheck passed confirmation and PDF export on the same release, without erasing the initial failure. That startup follow-up is recorded in TECH_DEBT.md. Four-page generic UI,
metadata, consent and navigation checks pass. CF-1/OCA-2-R remain In Progress;
full20-request pressure acceptance is false. E-005 stays blocked.

Exactly one required write-enabled CLI worker was dispatched through LiteLLM
4000/default and executed native reads. The parent's monitor mistakenly stopped
it on a quoted error literal; no current gateway failure or permission restriction
was verified, and no worker write occurred. The parent repaired the source and
obtained independent review. No extra worker or alternate provider was used.
Corrected dispatch receipt and all version-linked evidence are under
`.tmp/pdf-timeout-worker-20261027/`; matrix receipt:
`.tmp/cloudflare-matrix-1793143590808/receipt.json`. The pending OCR-policy question
does not excuse the remaining evidence or startup failures. Keep all warnings.

Current image `sha256:788f9bc680cf48432eeebb3fa80f340c8324a0cdcac85c3287384cc257442828`; conservative known-root/image/cache inventory
4,786,485,042 bytes, including current plus one rollback image, below10GB.
No shared cache cleanup or plan upgrade. Inventory scope remains qualified.

## Current app and presentation

Use [the app](https://healthspan-review.stancsz.workers.dev/agent).
Application copy uses generic AI-service wording. It omits model, provider,
coding-harness and Linux-environment names from file-review metadata and upload
explanations while retaining consent, external-processing and privacy notices.
The offline shell cache is v14. Technical implementation details belong here.
Prior UI-only/static-route checkpoint: `c83fab2a912f8a496cb72fe29cfce57e58c05204a6062f94c2e93c955e5b9591`,
Worker `73a2533f-dd33-4d29-bc47-f7827881682e`. All four application pages pass
served UI/metadata, consent and app-navigation checks. The evidence archive path
alias was corrected after readback caught its 404. Receipt:
`.tmp/cloudflare-ui-published-check.json`; compare with `/api/version`.

## Runtime and credentials

A trusted Worker serves the app and allocates a fresh Cloudflare microVM per
accepted request. Inside it, the existing Node handler performs PDF/OCR/text
preparation, source reconciliation and OpenCode 1.15.10 local-server sessions.
Adapter records are API-derived session parts, not native CLI stdout receipts.
The runtime image is pinned to
`sha256:788f9bc680cf48432eeebb3fa80f340c8324a0cdcac85c3287384cc257442828`.

Only the Worker holds the real OpenRouter secret. The container receives a
placeholder key and has general Internet access disabled. The broker permits
OpenRouter model-list and exact M3.1 Flash chat requests, replaces authorization
and refuses redirects. Primary and auxiliary models are pinned to M3.1 Flash.
The image contains required packages and the model catalog. Container destruction
runs in finally, with a cleanup alarm. Uploaded contents are not saved to Durable
Object storage; fixed metadata, not uploaded source contents, is logged. Consent,
upload limits, per-IP rate limits and the original source validator remain.

At the earlier adapter checkpoint, the required LiteLLM :4000 CLI builder and Advisor failed before useful execution
with HTTP 503 Durable usage storage unavailable. The integrator built the adapter
and disclosed a built-in read-only reviewer fallback. That reviewer checked the
implementation and focused repairs; live gates remain independently necessary.

## Version-linked observed results

| Release | Observation |
| --- | --- |
| `0454058dd039` | All3 real browser journeys and3 isolation/mixed-text requests pass. First pressure window: text/Office strict pass; image/misc strict failure; PDF command timeout. Further 15 requests not sent. |
| `b0591ee8173e` | Source-free timeout diagnostics added. Browser3/3 pass. Standalone six-page PDF returns six exact values/pages in 151s. Repeated five-request diagnostic window passes only text; Office/misc citation or coverage failures and image warnings remain; PDF schema-repair timeout. |
| `949d135f9dd8` | Native structured-output experiment passes offline, but real measurement requests return provider HTTP 404. Rolled back; root cause of that parameter-specific provider rejection is unverified. This experiment is removed from active code. |
| `348754ef327c` | Working runtime restored byte-for-byte from pinned image62d. Browser3/3 and isolation/mixed-text3/3 pass; six requests reconcile to Worker `d458973a-bf85-44d1-bb21-9c1dd8f2655c`, actual model/tools and zero tool errors. |

At the prior UI-only checkpoint, the copy change retained that same image and request behavior;
its served-version/readback receipt is separate. Prior passes are not relabeled
as new same-release inference tests.

Browser checks exercise real controls, exact research text/download, file-review
handoff, direct workbench, unchecked suggestions, explicit confirmation and actual
PDF downloads. Restored handoff PDF: 46,813 bytes, SHA256
`06c86ceb090db29f87477155d6cb2c6fea6394e4f571294d9848df5818409057`;
workbench PDF: 46,724 bytes, SHA256
`3cc119f3a75e0d2578d96cea35eaae61028b850208c6d7ac947dafd2d5bf60a0`.
The source filename, line 2, HbA1c 5.6% and evidence are retained. New handoff
pages 1/7 were visually inspected; rendered pages 2–6 are byte-identical to the
previously inspected report. Workbench PDF bytes match the fully inspected copy.

The concurrent PDF diagnostics show real completed tool/model work, no pending
permission or question, then a schema-repair timeout. Preparation completed in
seconds. Increasing PDF-render budgets would not address that evidence.
Images deliberately retain OCR/pixel-verification warnings, conflicting with the
strict zero-uncertainty gate. The parser also loses specific visual provenance by
using generic locators. Keep these failures open. Do not remove warnings to green
the gate. The owner was asked whether disclosed uncertainty plus explicit human
confirmation can satisfy acceptance; no answer is assumed. A narrow row/line
oracle fix requires proven simple delimited records and rejects conflicting
citations, blank-line offsets and quoted multiline records (51 tests pass).

## Receipts and repeatable checks

- Current release manifests: `.tmp/cloudflare-releases/`; latest pointer:
  `.tmp/cloudflare-release.json`. Original045 manifest was replaced before
  versioned retention existed; its Worker/image IDs, deploy logs and live receipts
  remain. Current manifests must not be used as that older source snapshot.
- Restored browser: `.tmp/web-agent-2026-10-27T22-56-30-480Z-65264/summary.json`.
- Restored isolation: `.tmp/cloudflare-acceptance-1793141936279/summary.json`.
- Six-request runtime match: `.tmp/cloudflare-restored-runtime-reconciliation.json`.
- Failed windows: `.tmp/cloudflare-matrix-1793139463430/receipt.json` and
  `.tmp/cloudflare-matrix-1793140455272/receipt.json`.
- PDF: `.tmp/cloudflare-pdf-diagnostic-receipt.json`,
  `.tmp/cloudflare-pdf-concurrent-diagnostic-runtime.json`,
  `.tmp/cloudflare-pdf-visual-review.json`.
- Restored runtime source match: `.tmp/cloudflare-runtime-restore-check.json`.
- Removed experiment source/evidence: `.tmp/cloudflare-structured-experiment-source.json`.

Local root 381/381, browser 14/14, adapter 5/5 and TypeScript pass; current copy
checks 17/17 and browser 14/14 pass. Canonical project verification passes with
E-005 blocked. Offline native tests use explicit loopback stubs; they are
packaging/session proof, never live model quality.

See `cloudflare/README.md` for build/deploy and acceptance commands. Capture a
fresh Worker tail after every deployment; the earlier long-lived stream stopped
receiving new-version events. The full pressure gate is four windows of five
simultaneous text/Office/image/PDF/misc requests against exact fixture hashes.
A one-window diagnostic is a subset. Stop failing windows and preserve receipts;
space suites at least 60s to respect the public limit. No plan upgrade is authorized.

## Credential and storage scope

The configured key was absent from 385 tracked working files, checked GitHub
Pages HTML/JS, image history/config, nine served Cloudflare pages/scripts and 270
local public files. It was also absent across fetched GitHub main commit
`65d92e6ce08670b633ca45f74fa6cc7ae8a12c4c`, including binary blobs. `.env` is
ignored. Selected generic credential patterns were checked in release assets and
logs. No secret was printed. This does not audit all historical commits, branches,
credential formats, image layers or provider retention. Receipts:
`.tmp/cloudflare-credential-scan.json`, `.tmp/cloudflare-key-publication-check.json`,
`.tmp/cloudflare-remote-source-key-check.json` and secret-name-only metadata.

At the prior UI-only checkpoint, retained artifacts were under 10,000,000,000 bytes in the known-root,
project-image and task-era cache inventory `.tmp/cloudflare-storage-final.json`:
3,477,852,866 conservative bytes, one retained project image, zero inaccessible
known file locations. That inventory is superseded by the current PDF-repair
inventory above: 4,786,485,042 conservative bytes, current plus one rollback image
(`.tmp/pdf-timeout-worker-20261027/storage-after.json`).
An expanded inventory found two older registry-tagged task images omitted by an
earlier current-tag-only count; both were unused and removed after compact ID/size
receipts (`.tmp/cloudflare-obsolete-image-receipts.json`). Their reported sizes
sum 2,280,369,049 bytes; physical reclamation was not measured. No shared cache was
cleared. Unknown arbitrarily named copies remain outside the inventory scope.

Engineering acceptance does not establish clinical readiness. Numeric domain ages,
matched reference ranges, E-005 and real-patient governance remain separate gates.
