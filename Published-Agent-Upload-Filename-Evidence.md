# Published agent upload and filename evidence

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_m5pAogriaes2oEwX5UZwy7kZHBXZ`  
**Alias:** https://healthspan-review-gules.vercel.app  
**Status:** updated server prompt deployed; broad-format acceptance remains In Progress.

## Change and verification

The OpenCode system prompt now tells the agent to report only the exact original uploaded filename and never expose server-generated numeric workspace prefixes or helper filenames. This addresses a browser upload where internal workspace aliases appeared in the research notes and confused the user. The change does not weaken source, page, row, or evidence checks.

The READY Preview deployment `dpl_FnuQQp15VRG8h7rkJiSdZdTwqk6j` received the synthetic `02-portal-screenshot.png` and `03-lab-table.csv` as base64 uploads through the protected API. It returned HbA1c `5.0 %` from the screenshot and albumin `4.0 g/dL` from CSV line 2, citing the exact original filenames and locations; no generated workspace prefix was returned. It excluded the screenshot's printed reference-range text from the measurements. The malformed-looking interval was left uninterpreted.

The production alias serves `/agent` with HTTP 200. The same two-file synthetic request to production returned the same two source-grounded values and original filenames, with no workspace prefix. It likewise did not treat the reference text as an observed result. Production response: 200.

The live browser upload flow had already been exercised on the preceding Preview build with those same synthetic files; consent gating and both uploads were confirmed in the UI. This replay verifies the updated server prompt over the API on Preview and production. It is not a new browser UI run on the final build. The full Node suite passes 278/278 and `git diff --check` passes.

## Remaining limits

This two-file synthetic sample is a narrow filename and mixed image/CSV regression. It does not establish reliable handling of arbitrary uploads. The latest paced image/PDF production matrix remains 4/8 exact passes (images 2/4, scanned PDFs 2/4), including an intermittent 502, and stays the acceptance baseline; see [production visual OCR recovery replay](043-production-visual-ocr-recovery-replay.md). Keep OCA-2-R In Progress. Domain ages and age/sex reference intervals remain unavailable; BIOAGE-DOMAIN-1 is open and E-005 remains blocked. No clinical or production-readiness claim follows from these synthetic checks.
