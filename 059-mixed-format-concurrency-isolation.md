# Mixed-format concurrent isolation and failure containment — 2026-10-21

## Acceptance scope

The local measurement endpoint now has a 24-request integration stress case
that submits same-named synthetic RTF, YAML, and log uploads concurrently.
Every request carries distinct creatinine, glucose, and HbA1c values. A barrier
holds the primary mocked OpenCode commands until all 24 have arrived, proving
overlap at that boundary rather than only overlapping sandbox lifetimes.

Each mocked sandbox reads its own prepared source bundle and returns exact
paragraph/line citations. Each response must retain only that request's three
grounded candidates. An intentionally substituted glucose value from the next
request is rejected and yields exactly one expected `glucose.yaml` source
warning. One request also receives a simulated agent-command exit 1; it returns
502 while all 23 siblings complete. The test verifies all 24 sandboxes stop,
zero remain active, no file is unaccounted, no extra unreadable status appears,
and no synthetic API-key value is echoed.

Ten fresh test-process runs passed 10/10, covering 240 simulated requests
across ten separate 24-way bursts (230 expected successes and ten injected
command failures). The full Node suite passes 376/376. Independent read-only
acceptance review found no remaining gap in the barrier, warning,
failure-isolation, or cleanup assertions.

## Limits

This test executes the local handler and real RTF/YAML/log preparation and
validation paths, but mocks Vercel Sandbox and OpenCode. It does not prove
published Vercel capacity or isolation, MiniMax extraction quality, arbitrary
format coverage, saved browser PDF delivery, or clinical validity. Production
Sandbox quota remains unavailable through 2026-11-01 00:00 UTC; do not send
agent-route pressure requests before capacity returns. OCA-2-R remains In
Progress and E-005 remains blocked.
