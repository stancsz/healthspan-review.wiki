# Evidence and Validation

> Current review, 2026-09-10: research prototype. Latest release verification and Pages failed; E-005 remains blocked. [[Industry-Readiness]] supersedes historical completion and sequencing claims below. Numeric system ages remain withheld. The IR0-IR7 plan prioritizes a useful measurement workflow, reproducible release and independent evidence.

## Verified engineering surface

The repository currently verifies the feature/MVV contract, FI denominator
behavior, BIA plumbing, native XGBoost adapter contract, training-quality and
split receipts, external-validation harness, SECA parser parity, Pages demo,
typed handoffs, package installation, security headers, runtime provenance,
release preflight, and real loopback HTTP behavior.

Run the non-writing gate with:

```powershell
uv run python scripts/verify_project.py --json
```

The checked-in `EVAL.md` contains criterion-level receipts. Synthetic fixtures
are explicitly forbidden for clinical use.

## What is not proven

`E-005` is blocked because the repository does not contain:

- an approved held-out CLSA or equivalent external cohort;
- clinically reviewed FI cutoffs and modern SECA reference-panel approval;
- approved uncertainty and calibration analysis for the target population;
- outcome-level clinical utility evidence where the intended workflow requires
  it;
- independent clinical/statistical sign-off and production model approval.

The validation protocol and training manifest in `docs/` are templates. They
make the future evidence package reproducible; they are not evidence by
themselves.

## Scientific boundary

The engine uses accumulated-deficit and Gompertz age-equivalent concepts with
sources listed in [`docs/SOURCES.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/SOURCES.md).
Those citations support the method or a review starting point. They do not
validate this model for a particular clinic, device, population, or use case.

There is no accepted universal biological-age test. A future system-specific
age must be presented as a named age-equivalent estimate tied to its own
construct, measurement protocol, target, reference population, uncertainty,
repeatability, external validation, subgroup support, and human approval. A
single biomarker, z-score, commercial vendor score, or the overall age output
cannot be relabeled as a muscle, heart, metabolic, immune, brain, or other
system age. See [[System-Specific Age Report]] for the complete target format.

Until `E-005` is approved, call the output a development age-equivalent
healthspan estimate, not biological age in a clinically validated sense.
