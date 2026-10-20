# System-Specific Age Report

## Current model compatibility decision (2026-10-19)

A literature audit identified 2025/2026 NHANES studies reporting sex-stratified
Klemera–Doubal Method (KDM) estimates for whole-body, heart, liver, and kidney
age. The app's current 35-feature contract cannot run any of those panels, and
the 2026 study's fitted coefficients and analysis code are not public. Rebuilding
from NHANES would be new model work that needs independent validation.
The exact input gaps, reproducibility limitations, and uncertainty/reference
requirements are tracked in the repository's
[domain-age compatibility matrix](https://github.com/stancsz/healthspan-review/blob/main/docs/DOMAIN_AGE_MODEL_COMPATIBILITY_2026-10-19.md).

The study's cohort-level MAE is not a patient's uncertainty interval. Its
positive/negative biological-age gap is not an age/sex-matched clinical
reference range. The study's whole-body model uses blood measurements but is
not a blood-age construct, and it includes no joint-age model. Clinical
PhenoAge is a whole-person candidate, but the current schema lacks lymphocyte
percentage and MCV; it is not a blood or organ age. Keep age estimates null
until complete protocol-compatible inputs, a reproducible frozen model,
calibrated patient-level uncertainty, a separate reference distribution, and
external/subgroup validation are available.

Sources: [Zheng et al. 2026 NHANES KDM study](https://www.nature.com/articles/s41538-026-00799-3), [Levine et al. clinical PhenoAge](https://pmc.ncbi.nlm.nih.gov/articles/PMC5940111/), [BioAge toolkit paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC8602613/), [BioAge KDM implementation](https://github.com/dayoonkwon/BioAge/blob/master/R/kdm_calc.R).

> Current review, 2026-10-19: the file-to-measurement report is live, but numeric system ages and age/sex-matched category reference intervals remain withheld. The production PDF download was reopened and visually reviewed: six letter-size pages, with readable measurement and domain pages. A two-file synthetic upload-to-confirmation-to-PDF batch was verified in production. Batch-merge UI acceptance is complete; provider-backed sustained concurrency remains unverified. The 35-field contract is incompatible with candidate NHANES KDM panels. E-005 remains blocked; OCA-2 remains open. [[Industry-Readiness]] supersedes historical completion and sequencing claims below.

This is the target product shape for the finished healthspan report. It is not
evidence that the current development model can produce numeric ages for these
systems.

## Core terminology

Chronological age is calculated from date of birth and the assessment reference
date. It is context, not a biomarker.

There is no accepted universal biological-age test or gold-standard assay for
whole-person aging. The product should therefore call a displayed number a
**system-specific age-equivalent estimate**. It is the age in a specified
reference population whose modeled measurement or outcome is similar; it is
not the literal age of an organ, a diagnosis, a life-expectancy estimate, or a
treatment-effect prediction.

## Report order

1. Assessment date, chronological age, measurement dates, sources, units,
   protocol/device, and data-quality flags.
2. Overall development age-equivalent readout, FI/current deficit load,
   completeness, and homeostatic-deviation context.
3. One consistent card for every body system.
4. Prioritized measured focus areas, material missing inputs, and conservative
   next steps for discussion with a qualified professional.
5. Methods, model/panel versions, uncertainty, reference population, validation
   status, and research-use-only limitations.

Each card separates:

- `measurement_profile`: what was actually measured, when, how, and in what
  units;
- `reference_interpretation`: the declared reference-band direction and
  conservative interpretation;
- `age_report`: validated numeric estimate or typed `withheld_unvalidated` /
  `not_available` status; and
- `next_step`: a non-prescriptive follow-up that does not promise an effect.

## Recommended measurement map

| System | Stronger measurement set | Current interpretation boundary |
|---|---|---|
| Muscle/structural | DXA appendicular lean mass, standardized grip strength, five-repetition chair stand or gait speed | Body-composition and function profile; no muscle age without a separate validated model |
| Bone | DXA areal BMD with the applicable clinical reference standard, fracture-risk context | Bone measurement availability; bone age and fracture risk are different constructs |
| Cardiorespiratory | Standardized direct VO2peak/VO2max testing when appropriate, resting BP and HR | Important fitness marker; not a universal heart or whole-body age |
| Metabolic | HbA1c, fasting glucose when indicated, lipid measures, waist/visceral-fat context, BP | Metabolic reference interpretation; no metabolic age without a model |
| Immune/inflammatory | hs-CRP with infection/injury context, CBC with differential, specialized immune phenotyping only under a governed protocol | hs-CRP is nonspecific; one blood draw or T-cell ratio is not immune age |
| Brain/cognitive | Standardized, language/education-appropriate tests for executive function, memory, attention, and processing speed; MRI only for a defined question | Cognitive performance and MRI brain age are separate constructs |
| Kidney/liver/blood | eGFR/creatinine and urine albumin; liver enzymes/platelets/albumin/FIB-4; CBC | Function and risk context; these indices are not organ-age clocks |
| Sleep, mental health, and skin | Validated questionnaires or examinations, with actigraphy/PSG or specialist protocols where indicated | Context/profile only until a domain-specific model and evidence package exists |

DXA is useful for areal BMD and body-composition compartments, but it is not an
exact universal measure of muscle age or visceral fat. VO2peak is strongly
associated with health outcomes, but association does not make it a biological
age test. Commercial laboratory panels may supply measurements; proprietary
vendor scores are not validated merely because they use the phrase biological
age.

## Numeric-age evidence gate

A numeric system age is withheld unless that system has:

- a prespecified construct and target, not merely chronological age;
- a standardized, repeatable protocol and target-population reference panel;
- a patient-level leakage-controlled model evaluation;
- calibration/predictive validity, uncertainty, and measurement-error analysis;
- external validation, missingness sensitivity, and subgroup support;
- evidence that it adds useful information beyond chronological age and simpler
  clinical measures; and
- qualified clinical, statistical, data-governance, and product approval.

Passing software tests, a z-score, a copied overall age, an illustrative
example, or a vendor label cannot satisfy this gate. The current repository
must show category coverage and reference interpretation while keeping
unvalidated category ages null. It remains research-use-only and `E-005` is
blocked.

## Sources

- [CDC age definition](https://www.cdc.gov/nchs/hus/sources-definitions/age.htm)
- [Contextualizing aging clocks](https://pmc.ncbi.nlm.nih.gov/articles/PMC11634725/)
- [Validation of biomarkers of aging](https://pmc.ncbi.nlm.nih.gov/articles/PMC11090477/)
- [Methods for the assessment of biological age systematic review](https://pubmed.ncbi.nlm.nih.gov/39938306/)
- [ISCD 2023 Adult Positions](https://iscd.org/wp-content/uploads/2024/03/2023-ISCD-Adult-Positions.pdf)
- [EWGSOP2 consensus](https://doi.org/10.1093/ageing/afy169)
- [AHA cardiorespiratory fitness statement](https://doi.org/10.1161/CIR.0000000000000461)
- [NIH Toolbox cognition domain](https://nihtoolbox.org/domain/cognition/)

## Additional model candidate review (2026-10-19)

Li et al. (2026) describe CardioMetAge, a cardiometabolic disease
mortality-equivalent age. It is a research candidate only, not a blood-system,
joint, heart-organ, kidney, or liver age. Its raw formula uses 12 inputs; four
are absent from this app's current schema (lymphocyte percentage, MCV, uric
acid, and BUN). Pulse-rate equivalence, same-session pulse pressure, and CRP
assay comparability also require protocol review. The corrected age requires
reproducing a cohort regression adjustment. The supplement's sex-stratified
summaries span broad cohort ages and do not provide age/sex-matched patient
ranges or individual prediction intervals. The paper's CC BY-NC-ND license
requires rights review before adaptation. No score is calculated. See the
[paper](https://link.springer.com/article/10.1186/s12916-026-04621-5), its
[supplement](https://link.springer.com/article/10.1186/s12916-026-04621-5#Sec25),
and the repository's
[compatibility audit](https://github.com/stancsz/healthspan-review/blob/main/docs/DOMAIN_AGE_MODEL_COMPATIBILITY_2026-10-19.md).
