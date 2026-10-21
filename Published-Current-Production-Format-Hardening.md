# Current production format-hardening follow-up

**Checkpoint:** 2026-10-21 UTC  
**Status:** targeted hardening deployed; OCA-2-R remains In Progress  
**Latest production deployment:** `dpl_5i3SgJR9s26nhGS2oVSe812orBoz`  
**Published alias:** https://healthspan-review-gules.vercel.app/

## Why this release changed

A broader 20-request synthetic format rotation on the preceding production
release passed 8/20. The rotation exposed three classes of failure: nested
XML reference values could contaminate an observed result, an XLSX HbA1c label
alias was not recovered, and some image inputs were either misread or left
unreadable. Four mixed selectable/scanned PDF cases passed. This bounded result
showed where to harden the pipeline; it did not establish general file support.

This release adds XML subtree filtering for reference/prior markers, explicit
spreadsheet evidence-label aliases, source-frame validation for TIFF, and
resource-bounded TIFF conversion to PNG companions. Decimal marks and signs are
preserved explicitly in the image-reading instructions. A TIFF frame result
must cite its rendered frame number and still pass source-evidence validation.

## Release evidence

- The production `/api/opencode-agent` Office replay uploaded six synthetic
  DOCX, XLSX, PPTX, ODT, RTF, and CSV files. It returned six exact
  field/value/unit/file/source citations, including HbA1c `5.4 %` from
  `source-02.xlsx`, Sheet Results, Row 3, Cell B3. All files were accounted
  for; there were zero validation rejects, unreadable or unaccounted files.
  Request `flpdv-1792552773821-1dfc28d4494f` matches a same-deployment
  production POST log: HTTP 200, one initial OpenCode attempt exited 0, and
  evidence repair was not needed. Elapsed time was 28.0 seconds.
- The final-code Preview image replay returned exact values and citations for
  JPG (fasting glucose 96 mg/dL), GIF (HbA1c 5.6%), WebP (albumin 4.6 g/dL),
  and PNG (resting heart rate 66 bpm). Both TIFF inputs were explicitly marked
  unreadable for manual review. Bounded TIFF preparation succeeded, but the
  model did not provide accepted source evidence. Do not describe TIFF as
  working end-to-end.
- An earlier Preview image attempt had interpreted WebP albumin `4.6` as `46`;
  the final-code Preview image replay preserved `4.6`. This is a case-level
  regression check, not comprehensive numeric image validation.
- `npm test` passes 255/255. `npm audit --omit=dev` reports zero known
  production dependency vulnerabilities. `git diff --check` passes.
- The live `/agent` page exposes the **Install app** button at the top of its
  header. BrowserOS rendered the production agent page and its upload/consent
  controls and observed the native `beforeinstallprompt` event. The button
  entered its browser-native prompt path; installation acceptance was not
  completed during the automated check. A service-worker shell version bump
  and shared navigation asset revision update were published for existing app
  installations.

## Limits and next work

The 8/20 earlier production rotation remains material evidence; the targeted
fixes do not erase those failures. The final image replay only covers four
successful image types and a safe-abstention TIFF case. The fresh production
replay covers the six-file Office/text cohort, not compact nested XML. Verify
XML reference exclusions against production and continue varied image,
archive, office, text, malformed, and large-file cases. Exercise evidence
repair with known missing-label cases and monitor long-running workbench
timeouts. Keep OCA-2-R In Progress.

The report still does not calculate numeric domain ages or provide matched
age/sex reference ranges. BIOAGE-DOMAIN-1 remains open; this engineering
acceptance is not clinical readiness evidence.

## Evidence files

- Preview and production request receipts, headers, responses, and logs:
  `.tmp/oca2-current-arbitrary-format-stress-2026-10-21/`
- Production Office request ID: `flpdv-1792552773821-1dfc28d4494f`
- Final-code Preview image request ID: `jkw6d-1792552636411-ddac718cd10f`
