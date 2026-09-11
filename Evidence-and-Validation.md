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

## 2015-2016 real-data intake extension

The local evidence package includes a separate official NHANES 2015-2016
receipt with 15 source files covering 15 categories. It records source URLs,
file hashes, dimensions, field-level non-missing counts, and unique participant
counts without publishing raw rows, measurements, or identifiers. The cycle
adds direct body, muscle, bone, joint-history, skin, blood, cardiovascular,
cardiorespiratory, immune, metabolic, kidney, laboratory liver, sleep,
lifestyle/function, and mental-health fields.

The receipt also records what was not collected in the mapped cycle: no BIA
fluid source, no CFQ cognitive source, and no direct liver elastography. The
full CDC codebook receipt now covers 99 official documentation/layout sources
across eight source cycles. These are reproducibility and provenance receipts,
not a harmonized all-category cohort or clinical validation. The latest local
verifier passes all 20 engineering checks with 172 Python tests and 28 Node
tests, while `E-005` remains blocked.

The separate 2017-2018 category receipt adds 18 official files covering 15
categories. It records body, muscle, bone, joint-history, skin, blood,
cardiovascular, cardiorespiratory, immune, metabolic, kidney, laboratory liver,
sleep, lifestyle/function, and mental-health fields, including alcohol,
physical-activity, and smoking fields. BIA fluid and CFQ cognition are
explicitly absent from this mapped intake, while direct liver elastography
remains separately represented by `LUX_J.XPT`.

The current 2021-2023 category receipt adds 15 official files covering 12
categories, including current body, joint-history, skin, blood, lipid
cardiovascular, immune, metabolic, kidney, liver laboratory, sleep,
mental-health, alcohol, physical-activity, and smoking fields. It explicitly
records absent BIA, grip/DXA muscle, DXA bone, CFQ cognition, BPX/spirometry,
PFQ, and objective activity-monitor sources.

## Real-data intake and reproducibility receipts

The current local evidence package now includes official CDC NHANES intake
receipts for five cycles and all 17 project categories. The receipts record
source URLs, file hashes, dimensions, participant counts, field mappings,
missingness audits, and same-cycle participant overlap without publishing raw
participant identifiers or measurements:

- the primary intake covers 17 categories from 2003-2004, 2009-2010,
  2011-2012, and 2017-March 2020 pre-pandemic sources;
- an additional 2013-2014 receipt covers 17 official files and 15 categories;
- a second direct liver source is recorded for 2017-2018;
- the full CDC codebook receipt covers 51 official codebook/layout sources,
  each with HTTP status, byte count, and SHA-256.

These are data-provenance and software-verification receipts, not clinical
validation. The latest local verifier passes all 20 engineering checks with
166 Python tests and 28 Node tests, while `E-005` remains blocked. The local
repository artifacts are the detailed source for this summary:
[`REAL_DATA_INTAKE_2026-09-11.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/REAL_DATA_INTAKE_2026-09-11.md),
[`PRODUCTION_VALUE_EVIDENCE_2026-09-11.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/PRODUCTION_VALUE_EVIDENCE_2026-09-11.md),
and [`NHANES_CODEBOOK_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/NHANES_CODEBOOK_RECEIPT_2026-09-11.json).

## Recent same-cycle participant overlap

The privacy-safe recent-cycle overlap receipt reports mapped all-category
participant intersections of 0 across 15 categories for 2013-2014, 1,095 for
2015-2016, 873 for 2017-2018, and 1,360 for 2021-2023. It emits no participant identifiers, raw rows, or
measurements and performs no cross-cycle joins. This proves joinability and
missingness behavior only. It does not prove a harmonized longitudinal cohort,
clinical validity, or E-005 approval. See
[`RECENT_CATEGORY_OVERLAP_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/RECENT_CATEGORY_OVERLAP_RECEIPT_2026-09-11.json).

The category numeric coverage receipt verifies that all 17 current categories
have at least one non-missing real numeric source field and a positive
unique-participant count. It records per-category minimum and maximum field
counts, keeping sparse cognitive and skin fields visible. It emits no
identifiers, raw rows, or measurements and remains source coverage only, not a
harmonized cohort or clinical validation. See
[`CATEGORY_NUMERIC_COVERAGE_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/CATEGORY_NUMERIC_COVERAGE_RECEIPT_2026-09-11.json).

The cycle-separated category matrix reconciles the source boundary by cycle:
the primary multi-cycle package covers 17 of 17 categories, 2005-2006,
2013-2014, 2015-2016, and 2017-2018 cover 15 of 17 each, 2007-2008 covers 13 of 17,
and 2021-2023 covers 12 of 17. Declared
absences remain explicit, and the matrix performs no cross-cycle joins. See
[`CATEGORY_CYCLE_MATRIX_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/CATEGORY_CYCLE_MATRIX_2026-09-11.json).

The category quality summary reports per-category field counts, missingness
ranges, unique-participant bounds, and candidate special-code counts for all
17 categories. It does not filter or classify values and emits no identifiers,
raw rows, or measurements. Observed maximum missingness is 100% for some skin
fields, 98.5% for some joint fields, and 96.5% for some cognitive fields. See
[`CATEGORY_QUALITY_SUMMARY_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/CATEGORY_QUALITY_SUMMARY_2026-09-11.json).

The independently receipted 2005-2006 cycle adds 15 official XPT files with
positive non-missing and unique-participant counts across 15 categories.
Cognitive CFQ and BIA fluid sources are explicitly unavailable in that cycle.
See
[`REAL_DATA_INTAKE_2005_2006_CATEGORY_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/REAL_DATA_INTAKE_2005_2006_CATEGORY_RECEIPT_2026-09-11.json).

The independently receipted 2007-2008 cycle adds 13 official XPT files with
positive non-missing counts across 13 categories. Bone, cognitive, BIA fluid,
and skin sources are explicitly unavailable in that cycle. See
[`REAL_DATA_INTAKE_2007_2008_CATEGORY_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/REAL_DATA_INTAKE_2007_2008_CATEGORY_RECEIPT_2026-09-11.json).

The runtime category catalog now exposes explicit cycle states for each
category: `real_source_present` or `not_collected_in_cycle` with a reason.
This keeps application metadata aligned with the receipts and prevents an
omitted source key from being mistaken for unknown data. It remains provenance
metadata, not clinical validation.
The category distribution receipt adds q05, q25, median, q75, q95, and
unique-participant counts for one representative real field in each of the 17
categories. Coded public-use fields remain labeled as source distributions,
not clinical reference intervals. See
[`CATEGORY_DISTRIBUTION_RECEIPT_2026-09-11.json`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/docs/CATEGORY_DISTRIBUTION_RECEIPT_2026-09-11.json).

The runtime category catalog now exposes the receipt, source file, and field
for each representative distribution without embedding participant values.
