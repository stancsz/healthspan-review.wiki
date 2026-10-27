# Cloudflare agent deployment and acceptance

Date: 2026-10-27 (America/Denver). Status: deployed app with passing basic live
workflows; broad-format pressure acceptance still fails. CF-1 and OCA-2-R
remain In Progress; E-005 stays blocked.

## Ask and acceptance

Move the full app and file agent to Cloudflare and verify actual synthetic
file processing, research download, measurement handoff, explicit confirmation,
and source-cited PDF output. Require same-release mixed-format and concurrent
source-isolation acceptance. Page availability, infrastructure readiness and
mocked provider tests alone do not establish a working cloud agent.

## Runtime and credentials

Public origin: `https://healthspan-review.stancsz.workers.dev`.
The Worker serves the existing app and allocates a new Cloudflare microVM for
each accepted request. The existing Node PDF/OCR and source-reconciliation
handler runs inside it. OpenCode 1.15.10 runs as a loopback-only server; a local
adapter translates its real session parts into the handler's event format.
Those are API-derived records, not native CLI execution receipts.

Only the trusted Worker has the real OpenRouter key. The sandbox has a
placeholder key and general Internet access is disabled. The outbound broker
permits the OpenRouter model list and M3.1 Flash chat completions only. It
replaces authorization and refuses redirect following. Main and auxiliary
models are pinned to M3.1 Flash. Packages and the model catalog are baked into
the image, avoiding runtime npm/catalog network dependencies. The container is
destroyed in `finally` and has a cleanup alarm. No uploaded bytes are saved to
Durable Object storage. Existing source-validation and consent boundaries stay
in place; public submissions have a per-IP rate limit.

## Deployment and observed repairs

Two Docker Desktop image uploads failed with a closed connection through its
internal proxy. A verified Windows `regctl` client imported the Docker archive
successfully into the same Cloudflare registry. The deployment uses a pinned
image digest. Shared Docker settings were not changed and no plan was upgraded.

Initial live checks found and repaired a static HTML canonicalization redirect
loop. The first real browser research request then returned HTTP 502, correlated
to release `7b021940d903d3f6957347fde95e644de63ca0c1dbc8c0f725927d8f292fb512`
and request `b7b79f96-e0a5-43f0-afe0-1fc9821beae5`. Trusted outbound traces show
blocked `models.dev` and npm requests before inference. The image was updated
to include the catalog and plugin dependencies. The bounded review-agent config
is now explicit. A network-disabled test then reached a loopback model stub;
using the local server API returned the expected exact answer and completed
session parts. This is packaging/startup evidence, not live provider acceptance.

The required LiteLLM CLI builder and Advisor were attempted, but both failed
before useful execution with HTTP 503 `Durable usage storage unavailable` at
`:4000`. The integrator continued directly and disclosed a built-in read-only
reviewer fallback. That reviewer independently checked the implementation,
focused repairs, and timeout diagnostics; this does not replace live acceptance.

## Version-linked live checkpoint

Release `0454058dd0392cec32dc8b88b319af1c4633870983400162ccf284d34aac4238`,
Worker `67b6cb89-873f-472e-8bbb-4178569bec21`, image digest
`sha256:f89dcd0b125f8ef878ad7806ddc7b27ba2501d83b17ee269d33f211891e45a77`:

- Three real browser journeys passed: exact research line/download, file-agent
  measurement handoff and direct workbench. Both measurement journeys required
  explicit confirmation, then downloaded identical 46,724-byte PDFs, SHA-256
  `3cc119f3a75e0d2578d96cea35eaae61028b850208c6d7ac947dafd2d5bf60a0`.
  All seven rendered pages were visually reviewed; the confirmed HbA1c 5.6%,
  original filename, line 2 and source evidence are retained. Browser errors: zero.
- Concurrent same-filename/different-value uploads and mixed TXT/RTF/log passed
  three further real requests. All six requests reconcile to the exact Worker
  version, OpenCode 1.15.10 and real model/tool activity, with zero tool errors.
- Pressure window one: A text and B Office pass strict source acceptance;
  C images and E miscellaneous return all six expected numeric values but fail
  strict locator/uncertainty acceptance. D six-page PDF returns HTTP 502 after
  two agent command timeouts. PDF preparation took 1.4 seconds and OCR 9.5 seconds;
  this was an agent wait, not a rendering timeout. Remaining 15 requests were not sent.
- Preserve the failures. C deliberately carries human-verification warnings,
  which conflict with the zero-uncertainty gate; generic locators also lose
  provenance. E has honest date uncertainty and unnecessary model narration.
  One TSV row/line oracle inconsistency was corrected with explicit simple-record
  proof and 51 passing oracle tests; this does not green the failed matrix.

Receipts (local, synthetic):
`.tmp/web-agent-2026-10-27T22-13-33-129Z-282552/summary.json`,
`.tmp/cloudflare-acceptance-1793139328336/summary.json`,
`.tmp/cloudflare-matrix-1793139463430/receipt.json`,
`.tmp/cloudflare-runtime-reconciliation.json`,
`.tmp/cloudflare-local-test-receipt.json` and `.tmp/cloudflare-release.json`.
Local root suite passed 379/379; browser regressions 14/14; adapter 5/5 and
TypeScript passed. Native offline tests explicitly use a loopback provider stub.

Diagnostic release `b0591ee8173e204c02b03d5d6b7169cfb2e459fb436796f419d40addfe2d3a53`,
Worker `fbafe144-7c01-4c8a-bb2e-95dbae508138`, retains the same app/handler and
adds bounded source-free timeout snapshots. A targeted PDF replay is in progress.
Earlier browser passes are not claimed as same-release acceptance for this revision.

## Credential check scope

The configured key was absent from 385 tracked working files, the checked
GitHub Pages HTML/JS, current image history/configuration, nine served Cloudflare
entry points/scripts and all 270 local public files. `.env` is ignored. Generic
credential patterns were also checked in the Cloudflare sample and release
assets. No secret was printed. This does not audit every historical commit,
image layer, credential format or provider retention. Receipts:
`.tmp/cloudflare-credential-scan.json` and `.tmp/cloudflare-key-publication-check.json`.

## Repeatable checks and remaining evidence

See `cloudflare/README.md` for deployment, isolation and credential boundaries.
The release manifest is generated by `cloudflare/scripts/release.mjs` and the
served identity is `/api/version`; API responses also carry request and release
headers. Capture Worker tail logs while running:

- `npm run acceptance:web` with `HEALTHSPAN_WEB_URL` set to the Cloudflare origin.
- `node scripts/acceptance/cloudflare/run.mjs` with `HEALTHSPAN_ORIGIN` and
  `HEALTHSPAN_RELEASE` set: concurrent colliding filenames and mixed text formats.
- `node scripts/acceptance/cloudflare/matrix.mjs` with the same variables:
  exact-source text, Office, image, PDF and miscellaneous cohorts, four windows
  of five simultaneous requests by default.

Separate suites by at least 60 seconds to respect the public rate limit.
Failure stops subsequent windows rather than retrying unchanged. Record exact
source-byte oracles, request IDs, release identity, downloaded output hashes,
visually inspected PDFs/screenshots, and correlated runtime logs. Keep any
failed or unexecuted gate open. Domain-age/reference-range validation and E-005
remain separate; engineering checks do not establish clinical readiness.
