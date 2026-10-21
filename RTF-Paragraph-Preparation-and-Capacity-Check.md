# Bounded RTF paragraph preparation and the current capacity gate

**Checkpoint:** 2026-10-21 UTC  
**Acceptance:** OCA-2-R remains In Progress.

## RTF text preparation

The server now extracts bounded text from `.rtf` uploads before OpenCode reads the workspace. Supported material is emitted as `Paragraph N` text and candidates are reconciled against the cited paragraph. The parser handles ANSI Windows-1252 bytes, hex escapes, escaped braces/backslashes, `\uN` Unicode with bounded fallback skipping, paragraph/line/tab/cell controls, and common metadata destinations. It rejects malformed structure, unsupported code pages, and invalid binary lengths. It caps source size at 5 MiB and group nesting at 100 levels.

Recognized embedded-content destinations and unknown starred destinations are omitted from extracted text. Their originals remain in the agent workspace, and the response receives a partial-coverage warning. If preparation fails, the original remains available and the coverage manifest says bounded RTF extraction was not prepared. This is a conservative text path, not a full RTF renderer: layout, images, objects, tracked changes, fields, and unsupported codepages do not have comprehensive support.

The synthetic test checks a title paragraph, a paragraph-2 creatinine result, previous and reference values, Windows-1252 escaped text, Unicode dash, escaped braces, correction of a wrong paragraph citation, partial-content retention, and malformed-input rejection. It does not establish compatibility with arbitrary RTF producers or real documents.

## Published browser attempt and environment result

After the user enabled Chrome file-URL access, the browser file chooser selected `synthetic-adjacent-reference-hybrid.pdf` (12 KB) from the local synthetic fixture. The published page accepted the selection and submission. Exact production request `w6g49-1792594121109-7169bca23be9` maps to deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`; the request returned HTTP 502 while Sandbox startup returned HTTP 402. PDF/text preparation arrays were empty and OpenCode did not start. This confirms the known capacity failure for this request and provides no evidence about the latest local implementation.

The current Vercel Hobby Sandbox limit is exhausted until 2026-11-01 00:00 UTC. Do not send more production Sandbox requests before reset or authorized paid capacity. The new RTF code and prior PDF geometry fixes remain local and undeployed. After capacity is restored, deploy the verified release and rerun the same-release browser-to-PDF flow and source-grounded pressure matrix.

## Verification and remaining gates

- Full Node suite: **368/368**.
- Documentation verifier: **179 Python + 29 Node checks passed**.
- `uv run python scripts/verify_project.py --json`: passed; clinical gate E-005 remains blocked.
- `git diff --check`: passed before this Wiki update; rerun after documentation sync.
- Domain ages and age/sex-matched reference ranges remain withheld.
- No clinical or production-readiness conclusion follows from these synthetic engineering checks.
