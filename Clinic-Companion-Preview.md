> Current publication, 2026-10-08: [the complete research app](https://healthspan-review-gules.vercel.app/) is published and independently accepted for synthetic workflows. [Publication details](https://github.com/stancsz/healthspan-review/wiki/App-Revamp-2026-10-08) record source `55722fc`, Linux/Windows CI, Pages, Vercel asset readback, 85 app Node tests and 20 canonical checks. APP-REVAMP-1 and FRM-2 are Done for this bounded synthetic increment; LOCAL-REVIEW-1 remains active. Numeric system ages are withheld and browser FI is not computed. E-005, five-user value study, real-patient governance, exact requested hostname, native mobile keyboards and human screen-reader acceptance remain open. Older dated checkpoints below are retained history.

# 027 — Synthetic clinic companion preview

Updated: 2026-10-08. The local `/clinic-companion` page demonstrates a clinic workflow around the existing measurement-first product.

## Workflow

1. Inspect a small, clearly synthetic record with source and date labels; numeric system-age outputs remain withheld.
2. Enter a clinician-authored wellness action and save a private draft.
3. Explicitly approve the plan. The approved snapshot binds to case HSR-042 revision 1 and the plan version.
4. Show only the current approved version in the participant Today view; collect a bounded synthetic check-in.
5. Return the check-in and plan version to follow-up and download a small JSON summary.

Changing a field invalidates approval and closes patient access. Revocation clears access and check-in. A past review date cannot be approved. The prototype stores state only in the current tab; it imports no user records, has no service calls, and provides no automated advice.

This is a local product-research prototype. It does not authorize patient-data hosting, real patient coaching, medication/supplement recommendations, clinical use, commercial value, or deployment. E-005 and intended-user value remain open. See the ordered FRM-0–4 stages in [ROADMAP.md](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md) and the [MyForme comparison](https://github.com/stancsz/healthspan-review/blob/main/docs/wiki/026-forme-product-reshape-2026-10-07.md).

The 2026-10-08 browser checkpoint verified the visible measurement and draft screens, draft save, version-bound approval, patient check-in, follow-up state, and edit invalidation at the desktop width. Mobile overflow measurement reports no horizontal scrolling at 390 CSS pixels. Independent desktop/mobile QA, version re-approval, expiry/revocation checks, and JSON download readback passed. Mobile viewport at 390 CSS pixels measured 390 wide with no horizontal overflow.
