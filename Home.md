# Frailty Engine

> Current review, 2026-09-10: research prototype. The dirty-checkout software gate passes locally, but the latest remote release verification and Pages runs failed; E-005 remains blocked. [[Industry-Readiness]] supersedes historical completion and sequencing claims below. See [[Release-Verification-2026-09-10]] for the local evidence and its limits. Numeric system ages remain withheld. The IR0-IR7 plan prioritizes a useful measurement workflow, reproducible release and independent evidence.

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
- [[System-Specific Age Report]] — the target system-by-system report shape,
  measurement map, terminology, and numeric-age evidence gate.
- [[Operations and Safety]] — serving, readiness, privacy, rollback, and the
  SECA handoff boundary.
- [[Research Report]] — the clinician-first measurement-review narrative,
  evidence ledger, limitations, readiness gates, and practical usage.
- [[Comparison Integrity]] — how item coverage and provenance prevent an
  unsupported aggregate progress interpretation.

## Important status

The software verification surface is substantial, but `E-005` remains blocked.
There is no approved external cohort, clinically approved cutoff/reference
panel, validated uncertainty package, or human production-model approval in
this repository. The built-in predictor and BIA panel are development fixtures.

Do not use this project for diagnosis, treatment decisions, lifespan or
mortality prediction, or real-person clinical decisions.

The repository source of truth is on
[GitHub](https://github.com/stancsz/frailty-index-deficit-accumulation-model).

## Product direction

- [[North Star|North-Star]]: clinician-first measurement review, success targets, and decision principles.


## Active execution goal

[T1: trustworthy research showcase](Trustworthy-Research-Showcase-Goal) has
three milestones and five QA gates. [Baseline audit](Project-Maturity-and-Trust-Review)
records visual and source findings. Status: active, no acceptance gate passed.
