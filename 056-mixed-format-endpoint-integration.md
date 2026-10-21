# Mixed-format endpoint integration acceptance

## Scope

The measurement endpoint now has an integration regression that uploads real synthetic bytes for three different source formats in the same request: RTF, YAML, and a log file. The test passes the bytes through the endpoint's normal preparation and candidate-validation flow while mocking the OpenCode/Sandbox boundary. It runs 12 requests with changing measurement values so assertions verify per-request values instead of repeating a static fixture result.

## What the test establishes

- Original filenames and extracted formats appear in the combined source-text bundle, with RTF paragraph and YAML/log line citations.
- Accepted candidates retain their exact field, value, unit, source filename, location, and evidence tuple.
- A recoverable but partial RTF source stays available and receives a completeness warning.
- A candidate claiming HbA1c from the YAML upload is rejected when that tuple belongs to the log upload.
- A glucose candidate that combines the label from one YAML measurement block with the value from another is rejected.
- All uploaded files are accounted for; the successful synthetic response does not silently drop a source.

The cross-file and cross-record claims are injected alongside valid candidates. The test confirms that valid candidates from the other sources survive while the unsupported claims do not.

## Verification and limits

- Focused mixed-format endpoint integration: passed.
- Full Node suite: **373/373**.
- `python scripts/verify_docs.py`: passed.
- `uv run python scripts/verify_project.py --json`: passed; E-005 remains blocked.
- `git diff --check`: passed.

This is local synthetic integration coverage with a mocked OpenCode/Sandbox boundary. It is not evidence that MiniMax M3 or a live OpenCode runtime accepts the same requests, and it does not verify a published browser-to-PDF handoff. The latest production request stopped during Sandbox startup with internal HTTP 402 before file preparation. Vercel Hobby Sandbox capacity is unavailable until **2026-11-01 00:00 UTC**; no additional production Sandbox request was sent. After capacity returns, deploy the reviewed revision and repeat same-release browser-to-PDF and source-grounded mixed-format pressure acceptance. Category ages and age/sex reference ranges remain withheld, and E-005 remains blocked. This does not establish clinical or production readiness.
