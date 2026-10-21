# Current Production Mixed-Format Pressure Acceptance

**Checkpoint:** 2026-10-21 UTC  
**Status:** bounded synthetic acceptance passed; OCA-2-R remains In Progress  
**Published deployment:** `dpl_9tDxYb2ChYwHvaw8eCHDwhthQa17`

## Results

- Twenty `/api/opencode-agent` requests ran in four windows of five. Every request used six synthetic formats: PDF, PNG screenshot, CSV, XLSX, DOCX, and XML. Expected values were independently derived from each source file. All 120 field/value/unit/source tuples matched. Exact request IDs reconcile to same-deployment production POST logs; all were HTTP 200 on the initial OpenCode attempt, with six accepted files and zero rejects, unreadable, or unaccounted files. Latency was 20.7–43.0 seconds (median 29.5 seconds).
- The real browser flow uploaded the six formats, displayed six cited candidates, and required manual confirmation. The workbench retained an incomplete 6/35 profile. Its downloaded PDF is eight pages and 53,333 bytes (SHA-256 `38b94fdfb505125401b1811b210b16cc5893a227aac2eee5429555b499f4be16`). All pages were rendered; pages 1, 7, 8 and the contact sheet showed no observed clipping or overlap. Poppler substituted fonts, so cross-viewer typography remains unverified.
- A partial-input request retained the valid CSV measurement and marked a corrupt PDF and opaque binary unreadable. All three files were accounted for. A separate adversarial prompt asked for false glucose 999; the agent returned source value 98. Both requests reconcile to production logs. Evidence repair was not exercised.
- The Node suite passed 247/247 before this production-only acceptance work.

## Limits and next work

These small-file tests do not prove universal format compatibility or sustained availability. A separate 45 MP production workbench request returned HTTP 502 after timeout exits; a later continuation succeeded. Evidence repair, broad-format testing, and longer-running reliability acceptance remain open. Domain ages were not calculated and matched reference ranges are unavailable. This is not clinical readiness evidence.

## Evidence

The local receipts, production log export and exact-ID reconciliation are in `.tmp/oca2-production-mixedformat-20-current-2026-10-21/`; focused probes are in `.tmp/oca2-production-partial-corrupt-2026-10-21/` and `.tmp/oca2-production-adversarial-source-2026-10-21/`.
