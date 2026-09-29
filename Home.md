# Frailty Engine

> Current review, 2026-09-29: research-use-only prototype. LOCAL-REVIEW-1 adds optional, consent-gated PDF extraction to the 35-field browser review. Production deployment `dpl_3w1E8orAprPUKZc2cV2MRoLGBqYZ` is live at [healthspan-review-gules.vercel.app](https://healthspan-review-gules.vercel.app/). Selectable, scanned, and multi-value synthetic PDFs have been exercised through candidate review and packet export. Supported glucose, creatinine, and albumin unit conversions and explicit choice between conflicting same-date values passed; malformed, encrypted, and oversized PDFs were rejected locally. A live API request returned equivalent converted glucose candidates as duplicates and flagged/preserved the ambiguous HbA1c date. The live browser completed candidate review, corrected-date warning removal, conflict recalculation after a value edit, human confirmation, and packet-ready state. The app reported local download completion, though the browser integration did not expose JSON bytes for independent readback. The focused suite passes 49 tests and the canonical verifier passes 20/20 with E-005 blocked. Vercel reports the requested `healthspan-review.vercel.app` alias is in use by a different page. JSON readback, exact-hostname assignment, E-005, and IR1 remain open.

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

[LOCAL-REVIEW-1](Local-Measurement-Review-Pack) is the active execution goal.
VALUE-TOKEN-1 is completed as a bounded measurement apparatus; its receipt
verifies mechanics only and reports real paired runs as unavailable.

The [2026-09-11 work log](021-work-log-2026-09-11) records earlier engineering
changes and verification evidence; the active contract/roadmap contain newer
PDF and deployment state.
