# Clinician Flow Prototype

The owner-private Healthspan Review interaction prototype exists to discuss a
single clinician workflow, not to serve patients or make clinical claims. It
uses a fixed synthetic record only.

1. Start with an observed measurement ledger that retains values, units and
   provenance.
2. Make missing inputs visible before score interpretation.
3. Show the FI numerator and denominator together with the missing-item caveat.
4. Let the clinician request a concise documentation draft, then review and
   edit it before any use.

The MiniMax M3 drafting route accepts only the fixed synthetic demo payload and
rejects every other payload. It must not receive identifiers or patient data.
The draft is not diagnosis, prognosis, treatment advice, or validated clinical
decision support.

The prototype is implementation evidence only. It does not satisfy the IR1
five-user study, clinical validation, governance, patient-data hosting, or
E-005 approval. The canonical acceptance criteria remain in
[`GOAL.md`](https://github.com/stancsz/healthspan-review/blob/main/GOAL.md) and
the active LOCAL-REVIEW-1 contract.
