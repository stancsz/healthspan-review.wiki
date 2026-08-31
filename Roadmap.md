# Production Roadmap

The full ordered roadmap is maintained in
[`ROADMAP.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/ROADMAP.md).

## Sequence

1. Publish a clean repository baseline and keep transient files, raw exports,
   credentials, and patient data out of GitHub.
2. Keep the complete software gate green: locked dependencies, lint/format,
   Python and Node tests, synthetic receipts, Pages checks, and real loopback
   serving.
3. Freeze the agent-skill and full-body reporting contract, including JSON
   input/output, MVV failures, uncertainty semantics, versioning, local-only
   SECA behavior, and the [[System-Specific Age Report]] target shape. The
   current release shows category coverage and withholds unvalidated numeric
   system ages.
4. Freeze scientific and data provenance: exact source files, linkage,
   endpoint/censoring, missingness, survey design, BIA transfer panel, cutoffs,
   mapper, split, recipe, hashes, and the measurement/target protocol for each
   future system-age model.
5. Train and package one immutable candidate model/panel/sidecar release.
6. Complete external validation and clinical review (`E-005`): discrimination,
   calibration, uncertainty, missingness/FI sensitivity, clinical utility,
   subgroup support, cutoff review, and human sign-off.
7. Add deployment-boundary controls: TLS, authenticated access, secret
   management, rate limiting, network policy, retention, and immutable release
   admission.
8. Run a controlled pilot with an SOP, monitoring, support escalation, and
   rollback drills.
9. Launch with change control, drift review, periodic revalidation, and security
   maintenance.

Production is not reached by passing tests alone. It requires `E-005` approval
and deployment controls after the engineering gates.

## Current status — 2026-08-31

The repository already has the core engineering prototype: deterministic FI
and MVV/API behavior, SECA and Pages workflows, wellness/progress reports,
agent-skill and serving contracts, reproducibility checks, CI, and a synthetic
validation harness.

The remaining gates are reviewed scientific/data provenance, an approved and
hash-bound candidate model release, external validation and clinical review
under `E-005`, then deployment hardening, a controlled pilot, and ongoing
release maintenance. The development predictor and synthetic reference panel
remain forbidden for clinical or real-person longevity decisions.

The intended work tracker is [GitHub Project #4 — longevity](https://github.com/users/stancsz/projects/4/views/1).
As of this review, its P0–P8 cards are all in `Todo`; that board state is stale
relative to the detailed repository roadmap, which records P0/P1 as complete,
P2/P3 as partially complete, P4/P5 as blocked, and P6–P8 as not started.
Project #5 is the unrelated `hgrid` board.
