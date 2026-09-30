# Frailty Engine

> Current review, 2026-09-30: research-use-only prototype. LOCAL-REVIEW-1 allows consent-gated, source-cited PDF entry for files up to 24 pages / 12 MiB using sequential six-page requests. Synthetic 24-page API verification completed four batches with candidates on original pages 1, 7, 13, and 19; the full 24-page browser picker-to-export flow remains unverified (prior live interactive evidence covers single-page PDFs). Source commit `b03b5fc`, docs commit `74e91af`, and CI repair commit `f56dba8` are on `main`. Local checks: 56/56 Node tests, 20/20 canonical checks, and six tests across the three affected receipt modules. Remote verification for `f56dba8` failed because NHANES receipt tests could not find required XPT inputs; PDF checks were skipped, and the Pages verification failed before deployment (deploy job skipped). No remote pass is established. Vercel remains manually deployed with no connected Git repository, so this source checkpoint is not same-SHA live verification. IR1, patient-data governance, and E-005 remain open; the requested exact hostname remains in use.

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

[LOCAL-REVIEW-1](Local-Measurement-Review-Pack) is the active execution goal.
VALUE-TOKEN-1 is completed as a bounded measurement apparatus; its receipt
verifies mechanics only and reports real paired runs as unavailable.

The [2026-09-11 work log](021-work-log-2026-09-11) records earlier engineering
changes and verification evidence; the active contract/roadmap contain newer
PDF and deployment state.
