# Production roadmap
2026-09-29 LOCAL-REVIEW-1 update: the MiniMax PDF feature is deployed at
[healthspan-review-gules.vercel.app](https://healthspan-review-gules.vercel.app/).
Latest production deployment: `dpl_3w1E8orAprPUKZc2cV2MRoLGBqYZ` (Ready).
Live selectable-text and scanned-image PDFs completed candidate review, source
preview, edit/confirmation, and packet export; malformed, encrypted, and
oversized files were rejected locally. Multi-value live verification confirmed
supported unit conversions and explicit same-date conflict selection; export
retained printed and normalized values with provenance. The live API flags and
preserves an ambiguous date; deterministic tests cover duplicate classification
and date-correction guards. The current production API also returned equivalent
converted glucose candidates as duplicates and flagged/preserved an ambiguous
HbA1c date. The deployed workbench and review-helper assets return HTTP 200. The
focused local suite passes 49 tests and the canonical verifier passes 20/20
with E-005 blocked. The browser completed date correction, conflict
recalculation, confirmation, and packet-ready state; its download status
reported local completion, but browser integration did not expose the JSON
bytes for independent readback.
Vercel rejected assignment of `healthspan-review.vercel.app` because the alias
is in use by another page outside the accessible team. Exact-hostname
assignment, E-005, and IR1 remain open. See [[Local-Measurement-Review-Pack]].

2026-09-10: the dirty-checkout software gate passes locally, but the current
release remains blocked and clinical E-005 remains blocked.

## Current ordered plan, reviewed 2026-09-10

This table is the canonical execution order. It supersedes the historical
showcase tranche and P0-P8 sequencing below, which remain background context.
No IR implementation gate was complete at the planning review. IR0 now has a
fresh local verification result, but remains open until its clean-candidate,
cross-platform, publication, and licensing/visibility evidence is complete.

| ID | Priority | Status | Owner role | Depends on | Exit evidence |
|---|---|---|---|---|---|
| IR0 | 0 | In Progress, local gate passes; release blocked | Maintainer | none | Clean candidate SHA passes full Linux/Windows tests, wheel HTTP smokes and publication gate; live identity verified; licensing/visibility wording reconciled. |
| IR1 | 1 | Todo | Product owner and clinician | IR0 | One workflow and five-user task study meet GOAL thresholds against current manual workflow. |
| IR2 | 1 | In Progress, local contract implemented; reviewer sign-off absent | Engineering and statistician | IR0, IR1 contract | Changing measurement coverage alone cannot imply health improvement; provenance and comparison eligibility tests pass and receive statistical review. |
| IR3 | 1 | In Progress, report/static boundary and partial Chrome QA delivered; full matrix/user evidence absent | Design and documentation | IR1, IR2 | Focused site/report, real browser and accessibility evidence, network privacy checks and user comprehension pass. |
| IR4 | 2 | Todo, qualified owners/data needed | Clinical/data lead and statistician | IR1 | One domain protocol, permitted data, baselines, independent split and prespecified acceptance thresholds approved before fitting. |
| IR5 | 2 | Blocked | ML lead and independent reviewers | IR4 | Reproducible candidate and independent comparative validation; E-005 qualified review remains blocked until approved. |
| IR6 | 2 | Todo, synthetic staging only initially | Security/operations and governance | IR2; parallel IR4/IR5 | Staging auth, capacity, monitoring, supply-chain and rollback evidence; real use additionally requires applicable approvals. |
| IR7 | 3 | Blocked | Product, clinical and operations | IR3, IR5/E-005, IR6 | Governed pilot meets frozen utility/safety thresholds and release approval, then monitored release. |

The full executable acceptance contract is in [[Industry-Readiness]]
and the [[Industry-Readiness-Review]].
Named owners remain unassigned; no clinical/statistical sign-off is implied.


Acceptance criteria: [[Industry-Readiness]].

P0/P1 remain In Progress under IR0. P2 remains historical contract completion only; P3/J1 remain planning, P4/P5 and P7/P8 blocked. R-087 is unfinished under IR0/IR3.
