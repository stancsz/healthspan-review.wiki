# Latest production PDF export

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_AWKwyPSVHEqbMHWgodCEe7XSWY2G`  
**Alias:** `https://healthspan-review-gules.vercel.app`  
**Status:** PDF source-text rendering fix is live; broad image/PDF extraction remains below acceptance.

## Change

The PDF encoder now converts tabs and line breaks into visible `|` separators before its ASCII-safe character handling. The workbench script and service-worker precache use `report-pdf.js?v=report-pdf-v6`, so the updated code is fetched by the installed browser shell instead of reusing the older PDF script cache entry.

The full Node suite passes 270/270. The READY production deployment is `dpl_AWKwyPSVHEqbMHWgodCEe7XSWY2G`.

## Same-release browser-to-PDF check

On the published alias, the synthetic TSV upload produced one fasting-glucose candidate (`92 mg/dL`) with `source-01.tsv` line-2 provenance. It remained outside the report until explicitly confirmed in the workbench. The report then downloaded as a seven-page, 46,734-byte US Letter PDF.

Exact production request `tzwk4-1792564501485-4edb92e0cdb9` matches a same-deployment POST log with HTTP 200, one candidate, one accepted, zero rejected, zero unreadable, and zero unaccounted files. The rendered source evidence now reads `Glucose | Fasting glucose | 92 | mg/dL`; no question-mark replacements remain. All pages were visually inspected; no clipping or overlap was found. Poppler reports unavailable display-font names and substitutes fonts, which remain legible. The PDF and page-7 render are in `.tmp/oca2-production-report-dpl_AWKwy-2026-10-21/`.

## Acceptance boundary

This narrow same-release report check does not constitute a new image/PDF stress matrix. The latest 20-request matrix was run on the immediately preceding agent deployment `dpl_BesrSmce3XCfH2chQjYvjw7NAvhs`: strict acceptance 12/20; text/document cohorts 12/12, image cohort 0/4, six-page PDF cohort 0/4. See [Current Production Final Paced Matrix](Current-Production-Final-Paced-Matrix).

Keep OCA-2-R In Progress. Continue investigating image/PDF candidate omissions and rerun strict pressure testing after the extraction fix. Numeric domain ages and age/sex-matched ranges remain withheld; BIOAGE-DOMAIN-1 is open and E-005 remains blocked. These synthetic engineering checks do not establish clinical readiness.
