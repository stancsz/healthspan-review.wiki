# Operations and Safety

> Current review, 2026-09-29: research-use-only prototype. The optional PDF feature is deployed at [healthspan-review-gules.vercel.app](https://healthspan-review-gules.vercel.app/) as Ready deployment `dpl_1ouEib2kDnGuxcG4amcGyxeY7Gjb`. Live synthetic checks cover selectable/scanned/multi-value candidate review and export, local rejection of malformed/encrypted/oversized inputs, supported unit conversions, and same-date conflict choice. The live browser completed date correction, warning removal, conflict recomputation, human confirmation, and packet-ready state. A read-only parse of the exact 15,281-byte downloaded JSON confirmed corrected and printed dates, confirmed provenance, and no PDF/image payloads. Visual review confirmed no horizontal overflow. The 49-test focused suite and 20/20 canonical verifier pass with E-005 blocked. Exact hostname, patient-data governance, IR1, and E-005 remain open.

The detailed runbook is
[`docs/OPERATIONS.md`](https://github.com/stancsz/healthspan-review/blob/main/docs/OPERATIONS.md).

## Runtime boundaries

- `/health` is liveness and may be HTTP 200 for the development fixture.
- `/readyz` is deployment readiness and must remain blocked for a development
  model/panel or incomplete provenance.
- Strict production admission requires an installed distribution, valid model
  and panel hashes, a matching approval sidecar, validated uncertainty, and an
  API-key boundary where configured.
- `FRAILTY_REQUIRE_PRODUCTION=true` makes startup fail closed when those gates
  are not satisfied.

## Privacy

SECA and clinical CSV files remain in the browser. The optional PDF AI feature
also keeps the source PDF in the browser, but after disclosure and explicit
per-file de-identification confirmation it sends bounded extracted text and
rendered page images through Vercel to MiniMax. The app does not persist PDF
content. Do not send direct identifiers or documents without authorization;
the app cannot guarantee automatic de-identification. MiniMax's API privacy
policy governs provider processing and retention. The MiniMax key is held only
in a sensitive server-side Vercel environment variable.

The PDF endpoint validates same-origin requests, limits source size/pages and
request size, validates canonical fields, and uses a Vercel Firewall rate limit
of five POST requests per minute per IP. This is an abuse/cost control, not user
authentication or patient-data governance. Application code must never log
request or response bodies, filenames, raw measurements, identifiers,
credentials, or free-text notes.

## Monitoring and rollback

Metrics are bounded aggregate process-local counters and reset on restart; they
are not clinical monitoring evidence. Production operators must add approved
availability, latency, error, missingness, drift, subgroup, and readiness
monitoring at the deployment boundary.

Model artifact, approval sidecar, and reference panel are an immutable trio.
Rollback selects a previously verified trio, checks its hashes, starts with
production admission enabled, requires `/readyz` HTTP 200, runs a non-patient
smoke, and only then restores traffic.

## Claims boundary

The wellness report gives reference ranges and conservative discussion prompts.
It does not estimate action effects or promise changes in biological age,
lifespan, diagnosis, treatment, or clinical outcome. PDF extraction proposes
measurements; it does not assess a patient's health.
