# Operations and Safety

> Current review, 2026-09-10: research prototype. Latest release verification and Pages failed; E-005 remains blocked. [[Industry-Readiness]] supersedes historical completion and sequencing claims below. Numeric system ages remain withheld. The IR0-IR7 plan prioritizes a useful measurement workflow, reproducible release and independent evidence.

The detailed runbook is
[`docs/OPERATIONS.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/OPERATIONS.md).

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

SECA files and assessment payloads stay local unless an independently reviewed
deployment explicitly handles them. Do not log request bodies, filenames, raw
measurements, identifiers, credentials, or free-text notes. Public Pages uses
synthetic fixtures only.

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
lifespan, diagnosis, treatment, or clinical outcome.
