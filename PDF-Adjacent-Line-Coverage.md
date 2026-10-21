# PDF omission detection across adjacent OCR lines

**Status:** local regression-tested; not deployed. OCA-2-R remains In Progress.

The page completeness detector checks prepared PDF text after candidate recovery. It warns about measurement-like content that has no source-validated candidate for the same field, file, and original page. It must not create or accept a measurement.

An independent audit found that requiring a field label, number, and unit on one extracted line could miss a page where PDF text extraction or OCR splits those parts. The detector now scans windows of up to three adjacent nonempty lines. A cross-line window stops at another recognized field label, while complete same-line measurements in multi-field panels remain detectable. This catches label/value/unit layouts split over two or three lines while avoiding a creatinine false-positive from an adjacent Albumin measurement. Reference-range-only text still produces no measurement warning.

Regression coverage includes:

- `Creatinine`, `1.4`, and `mg/dL` on three adjacent lines;
- `Creatinine`, `Result: 1.5`, and `mg/dL` on three adjacent lines;
- a reference-range-only creatinine block;
- a separate Albumin value on the next line;
- same-line creatinine and Albumin measurements in one panel;
- a creatinine label and unit/value more than three lines apart.

The positive pages receive manual-review completeness warnings, and the parsed candidate list remains empty. The Albumin page is flagged for Albumin only. The focused page-coverage tests pass 4/4; the full Node suite passes 290/290; `git diff --check` passes.

The published alias remains on READY deployment `dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z`; the change is not yet live. Vercel's daily deployment cap has prevented publication. The local Preview page was opened, but the browser-control tools could not target the hidden file input or open its native chooser, so this turn did not complete a browser upload. After quota availability, deploy the local PDF OCR/unit/window refinements, replay a partial-response PDF that omits page 4 creatinine, require a page-specific warning and zero creatinine candidate, then repeat the paced production matrix.

These synthetic engineering checks do not establish clinical validity or production readiness. Category ages and matched age/sex reference ranges remain unavailable; BIOAGE-DOMAIN-1 remains open and E-005 blocked.
