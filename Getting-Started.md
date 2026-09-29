# Getting Started

## Install

From a fresh checkout, use the locked development environment:

```powershell
uv sync --locked --extra dev --extra ml
```

The package requires Python 3.10 or newer. The optional `ml` extra installs
XGBoost for the survival adapter; the default predictor remains a deterministic
development surrogate.

## Run a safe sample

```powershell
uv run frailty-engine sample
uv run python scripts/verify_project.py --json
```

The canonical verifier is a non-writing software gate. A passing result proves
reproducible software behavior only and must still report `clinical_gate:
E-005 blocked` until clinical review is complete.

## Use as an agent skill

The skill is [`skills/frailty-engine/SKILL.md`](https://github.com/stancsz/healthspan-review/blob/main/skills/frailty-engine/SKILL.md).
Install the repository/package in the agent's runtime, then ask the agent to
use `$frailty-engine` for assessment, SECA import, serving, or validation work.

The supported local command is:

```powershell
Get-Content assessment.json | uv run frailty-engine assess
```

The assessment must satisfy the MVV: age, sex, BMI, phase angle, ECW/TBW, at
least six blood variables including glucose or HbA1c, and at least four history
variables. Missing values are not invented. MVV failures are expected typed
errors, not partial forecasts.

## SECA workflow

SECA TableView exports are parsed locally and never uploaded by the repository
workflow:

```powershell
uv run frailty-engine seca path\\to\\seca-export.csv
uv run frailty-engine assess-overlay path\\to\\seca-export.csv --overlay frailty-assessment-overlay.json
```

A SECA-only scan is a preview, not a complete assessment. The workflow never
infers demographics, laboratories, history, or function from body-composition
data. Use the synthetic fixture in `examples/` for smoke tests; do not commit a
patient export.

## Read the output correctly

The response includes the age-equivalent wellness estimate, current FI,
homeostatic deviation, data quality, uncertainty state, reference-panel state,
and a range-based wellness report. The development response is not a lifespan,
mortality, diagnostic, or treatment-effect prediction. A numeric uncertainty
interval is withheld unless an approved predictor supplies validated uncertainty.
## Deployed clinician workspace

The Vercel-hosted [clinician measurement review workspace](https://healthspan-review-gules.vercel.app/) includes the existing local CSV/manual paths and optional MiniMax-assisted PDF entry. The source PDF is inspected in the browser; after disclosure and explicit consent, selected text and page images are sent to MiniMax. Review each value and source citation before confirming it into the local review packet. See [[Local-Measurement-Review-Pack]] for limits and current acceptance status.

The PDF workflow requires a de-identified document. Do not use patient-identifying material; this app is not a governed clinical data service. The Vercel function needs a server-side `MINIMAX_API_KEY`. A current deployment uses an IP rate limit; it still does not authenticate users or establish clinical readiness.
