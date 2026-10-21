# Production visual OCR recovery replay

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_FGLG1VhvHvLLvcxqKdxJAswpqjoV`  
**Alias:** `https://healthspan-review-gules.vercel.app`  
**Status:** safer OCR disagreement recovery is live; repeatable image/PDF extraction remains below acceptance.

## Recovery behavior

The server can retain a visually transcribed candidate when OCR disagrees only if the agent cites the exact image or PDF page, quotes the exact field/value pair, the field label matches the OCR label (including configured aliases), and the unit and bounds validate. Candidates stay unchecked and receive an explicit warning to verify the original pixels and decimal. Out-of-bounds readings, cross-field evidence, unsupported units, and ambiguous readings remain rejected or unreadable. Tests cover a scanned-PDF HbA1c and an image albumin decimal disagreement; the full Node suite passed 272/272 and `git diff --check` passed.

## Paced production replay

Eight requests ran without client retries in four paired windows: four mixed image batches and four six-page scanned PDFs. Strict independent acceptance passed 4/8 (image cohort 2/4; PDF cohort 2/4). All request IDs matched same-deployment logs and no provider-key pattern appeared. One PDF returned HTTP 502 after 116.961 seconds. The two failed image batches reported WebP albumin as 46 g/dL; server OCR independently read `46` although the source visibly says `4.6`, and bounds validation correctly withheld that value. One failed PDF returned three of six candidates and marked pages 2 and 4 ambiguous/unreadable. The other two PDF requests returned all six expected values.

Receipt and sanitized log reconciliation are in `.tmp/oca2-production-visual-fix-dpl_FGLG-2026-10-21/`.

## Acceptance boundary

This recovery path improves safe handling when the model can transcribe the original pixels. It does not solve recurring WebP decimal loss, PDF candidate omissions, ambiguous decimals, or the intermittent 502. Keep OCA-2-R In Progress and continue source-verified extraction work before claiming arbitrary image/PDF acceptance. Numeric domain ages and age/sex-matched ranges remain withheld; BIOAGE-DOMAIN-1 is open and E-005 is blocked. Synthetic engineering checks do not establish clinical or production readiness.
