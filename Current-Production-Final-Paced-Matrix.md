# Current production final paced matrix

**Checkpoint:** 2026-10-21 UTC  
**Production deployment:** READY `dpl_BesrSmce3XCfH2chQjYvjw7NAvhs`  
**Alias:** `https://healthspan-review-gules.vercel.app`  
**Status:** request-level stability improved; arbitrary image/PDF acceptance still fails; OCA-2-R remains In Progress

## Production pressure matrix

One runner submitted 20 synthetic requests in four non-overlapping five-request windows, with at least 75 seconds between window starts and five concurrent requests per window. There were no client retries. All 20 requests returned HTTP 200; exact request IDs matched 20 same-deployment POST logs; all uploaded files were accounted for; and no OpenRouter key pattern appeared in responses. The strict source/value/unit oracle passed 12/20.

| Cohort | Formats | Passes | Median latency |
| --- | --- | ---: | ---: |
| A | TSV, JSON, HTML, TXT, Markdown, XML | 4/4 | 24.4 s |
| B | DOCX, XLSX, PPTX, ODT, RTF, CSV | 4/4 | 36.7 s |
| C | JPG, GIF, WebP, TIFF, TIF, PNG | 0/4 | 64.2 s |
| D | Six-page selectable/scanned PDF | 0/4 | 99.9 s |
| E | YAML, LOG, EML, RTF, TXT, TSV | 4/4 | 38.3 s |

Across all requests, latency ranged from 19.4 to 144.5 seconds. Each PDF result returned three of six expected measurements: fasting glucose 98 mg/dL, grip strength 37 kg, and resting heart rate 68 bpm. HbA1c, albumin, and creatinine did not meet the exact oracle; the PDF was marked for manual review. OCR preparation reported four PDF page images on each run. The image cohort also remained below acceptance, with visual transcription omissions/abstentions. Do not treat HTTP 200 or complete file accounting as successful extraction.

## Interpretation and next work

The latest prompt-only change reduced the earlier request-deadline failures in this matrix but did not improve PDF extraction completeness. Continue to investigate source/page evidence selection, OCR text recovery, and image decimal handling. Preserve conservative abstention when a digit or decimal is unclear. Run the next image/PDF matrix and browser confirmation-to-PDF flow against one READY deployment, and reconcile every request to same-deployment logs.

The exact synthetic receipt, request logs, and reconciliation are in `.tmp/oca2-production-paced-matrix-dpl_Besr-2026-10-21/`. These synthetic checks do not establish universal format compatibility, sustained availability, clinical validity, or production readiness. Domain-age estimates and age/sex-matched reference ranges remain withheld pending approved models and validation; BIOAGE-DOMAIN-1 remains open and E-005 remains blocked.

