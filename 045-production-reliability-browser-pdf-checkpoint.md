# Production reliability and browser-to-PDF checkpoint

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_4mM93TGVQFGJchi7WzsY85VNYBkP`  
**Alias:** https://healthspan-review-gules.vercel.app  
**Status:** reliability acceptance remains In Progress.

## Paced arbitrary-format production matrix

The production run sent 20 synthetic requests in four paced windows of five across five cohorts: structured/text and XML; Office and document formats; mixed JPG/GIF/WebP/TIFF/PNG images; a six-page scanned/selectable PDF; and YAML/LOG/EML/RTF/TXT/TSV. All 20 returned HTTP 200, all request IDs matched logs from the same deployment, and all uploaded files were accounted for. The strict warning-free exact-value/unit/source criterion passed 18/20.

Two requests returned all six expected tuples, but also retained an `unreadable` warning: the WebP run contained an OCR out-of-bounds conflict for visually transcribed albumin `4.6 g/dL`, and the PDF run contained OCR ambiguity/out-of-bounds warnings despite visual candidates. The candidates remain unchecked and carry verification warnings. Those outcomes are not counted as clean passes; do not suppress warnings or relax decimal/bounds checks. There were no startup 502s in this repeat run. The bounded transient 429 sandbox-start retry is covered by local unit/integration cases, but this matrix did not confirm its live production trigger: the browser request logged one start attempt; 18 recognized matrix summaries also logged one attempt, while two matrix records lacked a recognized completion summary. The structured-output fallback was not activated by this run either.

## Same-release browser-to-PDF flow

BrowserOS uploaded the synthetic six-page mixed scanned/selectable PDF through `/agent`. The UI returned six source-page candidates, zero unreadable/incomplete/unaccounted files, and exposed four OCR disagreement warnings. After checking the generated fixture values, all six were confirmed through the handoff to the workbench. The source ledger retained each page reference and the four OCR warnings.

The user-facing report downloaded as an eight-page, 53,805-byte US Letter PDF. All eight pages were rendered and visually inspected; no clipping or overlap was observed. The report shows 6/35 canonical profile fields present, marks input completeness incomplete, states category ages are not calculated, and explains that matched age/sex reference ranges are unavailable. It retains source evidence and review notes for OCR-disagreeing values. The synthetic source PDF is not embedded in the report.

Exact production request `lphgv-1792572215723-c898d03347d0` matches deployment `dpl_4mM93TGVQFGJchi7WzsY85VNYBkP` at 2026-10-21 08:43:35 UTC: HTTP 200, one uploaded file, six candidate records, six accepted, zero rejected/unreadable/unaccounted, and one sandbox start attempt. No provider key was included in the client report or output. Report SHA-256: `1ba03279229aeb4a5e34cf1bcb9134db2fed1ef51282be5951299cc6e0c79061`.

## Scope and remaining work

This is a bounded synthetic matrix plus one browser-to-PDF flow. It does not establish universal file compatibility or sustained availability. Broad arbitrary-format reliability, repeatable image/PDF warning-free acceptance, live 429 retry exercise, and live structured-output fallback exercise remain open. Keep OCA-2-R In Progress. BIOAGE-DOMAIN-1 remains open: numeric domain ages and age/sex-matched reference ranges are withheld pending validated compatible models, reference populations, uncertainty, and review. E-005 remains blocked. No clinical or production-readiness claim follows from these engineering checks.

**Receipts and artifacts:** `.tmp/oca2-production-paced-matrix-sandbox-retry-dpl_4mM93-2026-10-21/`  
**Local checks:** Node suite 283/283; `git diff --check` passed.
