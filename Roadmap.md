# Production Roadmap

The full ordered roadmap is maintained in
[`ROADMAP.md`](https://github.com/stancsz/frailty-index-deficit-accumulation-model/blob/main/ROADMAP.md).

## Sequence

1. Publish a clean repository baseline and keep transient files, raw exports,
   credentials, and patient data out of GitHub.
2. Keep the complete software gate green: locked dependencies, lint/format,
   Python and Node tests, synthetic receipts, Pages checks, and real loopback
   serving.
3. Freeze the agent-skill contract, including JSON input/output, MVV failures,
   uncertainty semantics, versioning, and local-only SECA behavior.
4. Freeze scientific and data provenance: exact source files, linkage,
   endpoint/censoring, missingness, survey design, BIA transfer panel, cutoffs,
   mapper, split, recipe, and hashes.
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
