# Local browser-to-PDF Blob review — 2026-10-21

## Evidence

A synthetic lab text upload was exercised in Chrome on the local workbench. The
agent endpoint was mocked in the isolated browser tab. The candidate showed its
original filename, line locator, and exact source excerpt, and remained outside
the measurement record until it was individually selected and confirmed.

The workbench created a PDF Blob of 46,694 bytes. The PDF had seven pages and
retained the selected HbA1c value, filename, line locator, and source excerpt.
All seven pages were rendered and visually reviewed: the measurement profile,
domain status cards, age-model input gaps, source ledger, missing-input lists,
and limitations were legible, with no observed clipping or overlap. Category
ages were not calculated. This is local UI/PDF evidence, not validation of an
age algorithm.

## Limits

The Chrome automation harness canceled its file-save operation. The Blob and
PDF content were verified, but a completed browser download to disk was not.
The mocked response does not establish published OpenCode runtime behavior or
Sandbox availability. The synthetic text fixture is not broad-format or
sustained-reliability evidence. Clinical validity and readiness remain open.

## Artifacts

- `.tmp/healthspan-measurement-review-browser-blob.pdf`
- `.tmp/healthspan-report-low-1.png` through `-7.png`
- `.tmp/workbench-agent-candidate-review.png`
- `.tmp/workbench-agent-confirmed.png`
- `.tmp/workbench-agent-export.png`

The local Node suite is 375/375; the 24-request concurrency and source-grounded
PDF handoff checks pass. OCA-2-R remains In Progress, BIOAGE-DOMAIN-1 remains
open, and E-005 remains blocked. See `GOAL.md` and `ROADMAP.md` for the ordered
acceptance work.
