# 017 - Which remaining validation inputs can be obtained from public sources?

- **scope:** 2026-09-10 evidence intake for this repository's IR4-IR7 and remaining T1 review requirements. This records source availability and what each source can support. It does not validate the repository's model or authorize clinical use.
- **status:** draft
- **verified:** 2026-09-10
- **decision it feeds:** which remaining checks can begin with public material, and which need owner decisions, controlled access, primary data collection, or qualified human review.

## Answer

Public sources can support a reproducible data-intake and protocol package now: NHANES public files, their component documentation, survey-design guidance and public linked-mortality documentation are available. They can establish a versioned research data source, variable mapping, public-use restrictions, survey-design handling and disclosure limitations. They cannot establish that the resulting model is clinically valid, transportable, fair, calibrated for a chosen use, or approved.

The CLSA is a possible independent-cohort route, but it is not a public download. It requires an eligible primary applicant, Research Ethics Board approval, an approved application and a signed data-access agreement before release. It is therefore an IR4/IR5 input to pursue, not evidence already available to this repository.

Public guidance can also make the outstanding protocol and review work more concrete. ISCD positions give a defensible starting point for DXA precision and least-significant-change procedures. TRIPOD+AI gives a reporting checklist; PROBAST+AI gives a structured quality, bias and applicability appraisal. None of these standards substitutes for the frozen construct, local measurement repeatability evidence, independent evaluation, five-user study, accessibility review, security controls, or E-005 sign-off.

The repository now retains a non-approving protocol at
`docs/IR4_MUSCULOSKELETAL_PROTOCOL_2026-09-10.md` and a machine-checkable
planning manifest at `docs/IR4_PUBLIC_DATA_MANIFEST_2026-09-10.json`.
`scripts/validate_ir4_manifest.py` passes the manifest shape. The files keep
source hashes, sentinels, survey variance, reviewers, and approval unresolved;
this is preparation evidence only and does not authorize data acquisition or
fitting.

## Immediate, bounded next actions

1. Create an IR4 protocol skeleton before downloading or fitting anything. It should name the construct, intended use, population, predictors, target, comparators, cohort eligibility, missingness rule, survey-design handling, split boundary, metrics, confidence-interval target and stop rule.
2. Build a versioned NHANES intake manifest from selected component documentation and record file URLs, release date, SHA-256, units, sentinel values and the matching analysis weights. Keep raw data outside the repository unless its terms and privacy review permit redistribution.
3. Ask an eligible institution-based investigator whether a CLSA application is justified after the construct and external-validation protocol are frozen. Do not represent the CLSA as available data until approval and agreement are complete.
4. Have the statistician use the TRIPOD+AI map and PROBAST+AI as independent review worksheets. Record every unanswerable item as open instead of treating checklist completion as a pass.
5. Assign clinician, accessibility and user-study reviewers for the existing synthetic T1 package. These checks require observed human work and cannot be filled with public research.

## Receipts

- NHANES datasets and documentation: https://wwwn.cdc.gov/nchs/nhanes/tutorials/datasets.aspx, accessed 2026-09-10.
- Continuous NHANES: https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/, accessed 2026-09-10.
- CDC data user agreement: https://www.cdc.gov/nchs/policy/data-user-agreement.html, accessed 2026-09-10.
- CDC analytic guidance: https://wwwn.cdc.gov/nchs/nhanes/analyticguidelines.aspx, accessed 2026-09-10.
- CLSA data access: https://www.clsa-elcv.ca/data-access/, accessed 2026-09-10.
- ISCD official positions: https://iscd.org/official-positions-2023/, accessed 2026-09-10.
- TRIPOD+AI: https://www.equator-network.org/reporting-guidelines/tripod-statement/, accessed 2026-09-10.
- PROBAST+AI: https://www.bmj.com/content/388/bmj-2024-082505, accessed 2026-09-10.
- WCAG 2.2: https://www.w3.org/TR/WCAG22/, accessed 2026-09-10.
