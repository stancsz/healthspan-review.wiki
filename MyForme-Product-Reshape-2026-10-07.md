# 026 — MyForme comparison and recommended product reshape

Reviewed: 2026-10-07. Source baseline: `5c505e9e319f1f1dd50230fb5d6b84264e649526`.
Status: completed strategy study and ordered implementation proposal; no product behavior changed.
Author/decision integrator: Codex. Product owner: repository owner.
Execution authority: LOCAL-REVIEW-1 remains the single active goal. The current
research/wellness boundary and E-005 blocker remain in force.

## Recommendation

Develop a clinic companion that connects **traceable measurement review,
clinician-owned wellness plans, patient follow-through, and next-visit review**.
Start with our musculoskeletal measurement workflow. Preserve the measurement
engine as the foundation; make the product's value the completion of a useful
clinic workflow. Our defensible differentiator is inspectable source values,
units, dates, missingness and comparison limits connected to a versioned plan.
Whether clinics value and pay for this remains a hypothesis.

The first deliverable should be a complete synthetic/local workflow prototype.
This proposal is not approval to host patient data, coach actual patients,
generate treatment recommendations, deploy a new service, or change intended use.
Any material intended-use expansion requires the corresponding steward-approved
product/architecture/goal update and scope-specific review.

## What MyForme publicly describes

Its [methodology](https://www.myforme.ai/how-it-works) describes intake into
structured values, clinician approval of plans and protocol rules, deterministic
rule execution, daily coaching, and practitioner corrections. It claims a
reviewed library of over 600 studies. These are vendor descriptions, not audited
capabilities or independently verified efficacy.

The [clinic offer](https://www.myforme.ai/clinics) lists CAD $349/month for
30 patients, CAD $5 per additional patient, and unlimited practitioners/staff.
Walkthrough-led acquisition and clinic invitation position the clinic as buyer
and supervising operator. Its staffing-savings claim is not measured ROI for us.

The [patient page](https://www.myforme.ai/patients) presents daily goals,
wearables and follow-up through a clinic. Biological-age displays include an
illustrative example. Its RLHF and intervention-attribution language does not
establish model-training methods or causal effects.

The [privacy policy](https://www.myforme.ai/privacy), dated March 2026, describes
retained account/coaching data, AI processing of summaries by two named providers,
and wearable integration through Vital. Deleting uploaded originals does not
mean deleting structured health information; account deletion allows up to
30 days and legal exceptions. Processor behavior was not independently tested.

We directly read the rendered home, clinic, patient, methodology and privacy
pages. Search initially returned an older homepage; several new routes failed
in the web reader but loaded in the browser. The live clinic/methodology pages
take precedence. We did not create an account, access the portal, submit forms,
contact the company, inspect private implementation, or verify integrations.

## Our actual starting point

| Equivalent capability | What exists here | What we need |
|---|---|---|
| Structured intake | 35 canonical fields; SECA/clinical CSV and manual entry; bounded PDF extraction with source-page review and explicit confirmation | Broader documents require explicit schemas and validation; current PDF extraction does not interpret arbitrary imaging/genetics |
| Measurement baseline | Source/unit/date/missingness review, local JSON/print; canonical Python FI engine | Browser workbench does not compute FI; preserve the distinction between preview, complete assessment and validated output |
| Plan review | Measurement packet and wellness discussion context | Clinician-authored plan, draft/review/approval states, approved versions, expiry/revocation and review ownership |
| Between-visit work | No patient coaching or check-in workflow evidenced | Approved-plan explanation, bounded actions, check-ins and escalation ownership |
| Follow-up | Stateless descriptive two-scan SECA deltas | Versioned plan/check-in history and comparable measurement timeline; no causal attribution |
| Evidence-backed advice | Scientific methodology/evidence records | A separately reviewed intervention catalog with study applicability, quality, provenance and review dates |
| Clinic service | Browser-local review and a bounded extraction endpoint | Authentication, clinic isolation, role authorization, consent, retention/deletion, auditable approval and operations |
| Wearables | No live connectors evidenced | One consented connector with units, timezone, freshness, gaps and disconnect/deletion behavior after workflow value is established |

Source anchors: [product intent](https://github.com/stancsz/healthspan-review/blob/main/docs/product-specs/PRODUCT_INTENT.md),
[architecture](https://github.com/stancsz/healthspan-review/blob/main/ARCHITECTURE.md), [packet implementation](https://github.com/stancsz/healthspan-review/blob/main/docs/workbench.js),
[clinical parser](https://github.com/stancsz/healthspan-review/blob/main/docs/clinical-parser.js), and
[active contract](https://github.com/stancsz/healthspan-review/blob/main/goals/active/local-measurement-review-pack/GOAL.md).
The external AI feature extracts candidate fields; it is not a plan generator.
The firewall is an abuse control, not patient authentication or governance.

## First equivalent workflow

Use one fixed synthetic case and a clinician-entered wellness plan. Demonstrate
four screens and an exportable end-to-end result:

1. **Review measurements.** Reuse import, source-page confirmation, ledger and
   missingness. Show observed values first. Surface data conflicts and avoid
   invented measurements, scores or ages.
2. **Review a plan.** A practitioner enters a three-month goal, a weekly action,
   limits, patient instructions and a review date. Optional later AI drafting
   must cite approved material and remain a draft. Approval binds the reviewed
   measurement snapshot, plan version and reviewer; editing invalidates it.
3. **Follow today's approved actions.** A synthetic patient sees only the
   approved plan and its explanation, then records completion or difficulty.
   Start with structured check-ins and clinic-authored FAQs. New symptoms,
   contraindications and medication/supplement changes require the clinician;
   unsupported questions produce an explicit handoff, never invented advice.
4. **Prepare the next review.** The practitioner sees missed actions, questions,
   descriptive comparable measurements and any unresolved review requests.
   Separate reported adherence from observed measurements. Export the same
   plan version, approvals, check-ins and provenance for independent readback.

Prototype approvals demonstrate software state transitions only. A synthetic
reviewer name is not actual qualified approval. Until a hosted service is
governed, use local synthetic packets; no automatic reminders or communications.

An initial plan record needs the measurement snapshot identity, plan ID/version,
author, reviewer, status, approved scope, dates, expiry/revocation, source
instructions/evidence and action limits. A check-in needs its plan version,
time, action, reported result and unresolved question. A rule needs approved
conditions, permitted effect, precedence, version and reviewer. The language
model may explain approved content; deterministic code enforces eligibility
and state. Clinical corrections should become reviewed, scoped versioned rules,
not silently retrain a model or change other clinics' behavior.

## Ordered implementation proposal

The canonical status/dependency/owner table is in [ROADMAP.md](https://github.com/stancsz/healthspan-review/wiki/Roadmap).
Project #4 mirrors FRM-0 through FRM-4. Role owners are proposed; named human
owners and review dates are unassigned until explicitly accepted.

| Item | Deliverable and acceptance |
|---|---|
| FRM-0 | This evidence-backed study and recommendation; source uncertainty, current capability, gates and next steps are explicit. Completion covers planning only. |
| FRM-1 | Restore the withholding boundary across browser, manual, export and MCP output. Withhold unsupported numeric system ages and remove missing-age substitution; retain measured values and missingness. Reconcile active L7, Wiki 025 and public claims. Independent checks cover missing age and absent domain measurements, with no fabricated values. |
| FRM-2 | Synthetic four-screen loop above, with version-bound approval, edit/revocation handling, bounded check-ins, explicit handoff and independent export readback. No patient storage or clinical coaching. |
| FRM-3 | Complete the existing IR1 five-user measurement study against its unchanged manual comparison and comprehension targets. Separately preregister a plan-loop study measuring practitioner review time, corrections, missed approvals and scope comprehension against a manual plan/check-in packet. Define pass/stop rules before sessions; report actual results, not synthetic success. |
| FRM-4 | Only after useful workflow evidence, decide the hosted wellness scope, named reviewers/operators and permitted data use. Prove clinic isolation, consent/withdrawal, approval audit, retention/deletion including processors/backups, failure handling and escalation ownership. Run a governed limited pilot under applicable IR6/IR7 requirements. Add one wearable integration after these prerequisites; wider modalities and native mobile apps follow demonstrated need. |

E-005 and domain validation remain required for the existing age/model claims.
A future measurement-only coaching scope needs its own qualified clinical,
intended-use and jurisdiction review; it must not borrow approval from either
our model tests or the vendor's educational disclaimer.

## Commercial and positioning changes

Recommended future message: **Review the measurements. Approve the plan. See
what happened between visits.** Current public copy must still describe the
research prototype and available measurement-review functions. A future clinic
page should address review burden, source traceability and follow-up; a patient
page should explain clinician oversight and what the approved plan permits.
Use a synthetic walkthrough as the current primary action.

Sell to longevity/wellness clinics already collecting body composition and
functional measurements. The clinic should own the plan and patient invitation;
the patient should get comprehensible actions and control over optional data.
This buying motion fits our existing clinician-first audience better than a
general consumer health chatbot. Research/investor evidence remains a supporting
surface.

Test a clinic subscription with an included patient allowance and a transparent
incremental fee. MyForme's price is a competitor anchor, not our chosen price.
Before pricing, measure extraction, model, connector and support costs plus
practitioner review burden. Interviews should test willingness to pay against
their actual manual workflow. We have no measured demand, retention, staffing
savings or unit economics. Do not promise age reversal, treatment effects,
replacement staffing, broad integration parity or a graded clinical library we
have not built and reviewed.

## Known contradictions and remaining evidence

The inspected source still emits 17 heuristic `estimated_ages` in the browser
packet. `estimateAgeSignals` substitutes age 45 when age is missing; bone, skin
and cognitive rules have no domain adjustment fields. This contradicts the
root goal/product-intent/architecture withholding policy. Active L7 and Wiki
025 document the heuristic feature; they are not evidence of domain validation.
FRM-1 is open. This documentation update does not repair runtime behavior.

Wiki 008 retains older distribution and P0/P1 completion language; its new
notice marks that baseline as historical. Root GOAL and ROADMAP also retain
dated release narratives predating September 30. Do not treat those earlier
release states as current; the latest dated publication checkpoint and active
contract govern that slice. No full historical-document audit or new release
verification was performed in this strategy task.

All new strategy surfaces must agree that LOCAL-REVIEW-1 is active, FRM-1 through
FRM-4 are unimplemented, intended-user value remains unverified, actual patient
processing/coaching is not approved, and E-005 is blocked. No claim of complete
runtime/documentation reconciliation is warranted while FRM-1 remains open.

## Skill learning and acceptance record

Reusable method: verify a competitor's rendered current methodology and buying
page before using search snippets; separate marketing, policy and audited
behavior. Compare the actual code output with our intent before mapping parity.
The cached homepage and blanket 'unsupported ages are withheld' summary were
insufficient for this review. Reopen those assumptions only with current live
or runtime evidence. Applied here: use the clinic approval loop as the product
direction and put heuristic-age reconciliation first.

Next owner/check: implementation owner takes FRM-1 before prototyping the plan
loop; independent reviewer exercises browser/manual/export/MCP missing-input
cases. The source study cannot certify clinical readiness or commercial value.
Independent nonauthor strategy review on 2026-10-07 returned READY for content:
capability distinctions, scope, concrete workflow and ordered gates were checked;
66 local links resolved at that checkpoint. The documentation verifier and
`git diff --check` passed after the Wiki 025 warning was added. This was a
documentation check, not a rerun of the application test suites or user study.
Project #4 readback verified LOCAL-REVIEW-1 In Progress first, followed by
FRM-0 Done and FRM-1 through FRM-4 Todo in order. The Wiki publishes this study,
the ordered roadmap and current boundary notices; main-repository edits remain
local for review. No UI deployment or new release verification was performed.

Tracker learning: the CLI draft-body-only edit failed with a blank-title error.
Passing the existing title with the body succeeded; use that form for draft
updates and verify content/status/order by readback. No item was duplicated.
