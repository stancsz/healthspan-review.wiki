# Concurrent endpoint isolation and PDF provenance acceptance

## Concurrent request stress

The measurement endpoint now has a local stress case that starts 24 synthetic `.log` uploads together. Each request gets its own mocked sandbox workspace and unique filename/HbA1c value. The fixture model output is derived from that request's prepared source-text bundle, then passed through normal candidate validation and completeness handling.

The check requires all 24 requests to overlap, return HTTP 200 with their own exact field/value/unit/file/location/evidence tuple, report no unreadable or unaccounted files, and stop all 24 sandbox instances. This exercises request-local preparation and cleanup under concurrency; it does not measure actual Vercel capacity or live OpenRouter/OpenCode behavior.

## Candidate confirmation through the PDF renderer

A separate integration test passes two competing HbA1c candidates through the API's source validator. It simulates the UI's explicit selection flow, carries the chosen source metadata into confirmed state, records the declined candidate as an alternative, and builds the PDF with the real local renderer.

The generated PDF bytes must show one confirmed entry with the selected value, source filename, exact line, and quoted evidence. The other value is labeled unselected and disclosed with its own source plus the chosen reading for comparison; it is not counted as confirmed or entered into calculations.

## Verification and limits

- Concurrent endpoint isolation: 24/24 synthetic mocked requests passed, overlapped, and cleaned up.
- Candidate/source provenance in rendered PDF: passed.
- Full Node suite: **375/375**.
- `python scripts/verify_docs.py`: passed.
- `uv run python scripts/verify_project.py --json`: passed; E-005 remains blocked.
- `git diff --check`: passed.

The endpoint stress case uses separate mocked sandbox instances and a mocked model response. The PDF integration produces bytes from the real local report renderer, but it does not click the browser download link or verify the saved browser file. The local revision is not deployed. Vercel Hobby Sandbox capacity is unavailable until **2026-11-01 00:00 UTC**; no production Sandbox requests were made. After capacity returns, deploy the reviewed revision and run same-release mixed-format and concurrent endpoint pressure checks, exact request-log reconciliation, and browser-to-downloaded-PDF inspection. Category ages and age/sex reference ranges remain withheld; E-005 remains blocked. No clinical or production-readiness claim.
