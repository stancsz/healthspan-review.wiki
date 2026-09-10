# 012 - IR0 local release verification follow-up

- **scope:** the 2026-09-10 local repair and verification of the IR0 release gate
- **status:** current, local evidence only

## Observed result

After formatting `scripts/verify_docs.py`, regenerating the checked-in test
receipt, and synchronizing the visible current test counts, the dirty checkout
passes:

```powershell
uv run python scripts/verify_project.py --json
```

The verifier reports `status: passed` for all 20 checks, with 141 collected
Python tests, 25 Node Pages/parser tests, and `clinical_gate: E-005 blocked`.
The passing checks include documentation, generated synthetic artifacts,
manifests, external-validation and training-split smokes, and the real loopback
serving contract.

## Limits of this evidence

This is fresh engineering evidence for the current local working tree. It is
not a candidate release. The checkout contains pre-existing modified and
untracked files, and no candidate commit, fresh-clone run, cross-platform run,
isolated failing-publication test, remote CI/Pages success, live deployment
identity, or licensing/visibility reconciliation has been established.

The latest remote CI and Pages failures remain attached to commit
`2f1218b9d20b61ee9682cdae0a5a74dd79a7f653`. No deployment was authorized or
performed in this follow-up. E-005 remains blocked, and the project remains
research-use-only and not a clinical decision-support release.

See [[Industry-Readiness]], [[Roadmap]], and [[Industry-Readiness-Review]].
