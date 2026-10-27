# Web agent browser acceptance and reproduced outage

Date: 2026-10-27 (America/Denver). Status: acceptance test added; published
agent remains unavailable. OCA-2-R remains In Progress (P0).

## Ask, acceptance, remaining

- Ask: add acceptance coverage for users reporting that the web agent is broken.
- Acceptance: real browser controls must upload a synthetic source, receive its
  actual result, and save notes or a confirmed source-cited PDF. Backend errors,
  empty candidates, wrong values, and malformed responses must fail the gate.
- Remaining: restore Sandbox capacity, deploy the verified local changes, then
  pass all three same-release published browser journeys and existing pressure
  acceptance. No runtime plan or billing change was authorized or made.

## Current published failure

Real installed Chrome submitted the 57-byte synthetic text fixture through
`https://healthspan-review-gules.vercel.app/agent`, using the file picker,
research task field, consent checkbox, and submit button. The API returned
HTTP 502; the page displayed **The agent workspace could not complete this
request. Please try again.** The acceptance runner exited 1 with
`accepted: false`. There was no retry, replacement response, or sample fallback.

Exact request ID: `pdx1::iad1::9rh79-1793121691370-8a6c8ab12c57`.
Authenticated Vercel inspection identifies READY production deployment
`dpl_BFHEXDfiLHZ7x3UQmtdKboYebw2Z` on the alias. Its exact matching POST log
records HTTP 502, phase `starting sandbox`, one Sandbox start attempt,
underlying HTTP 402, and no agent attempts. Failure occurs before extraction
or model execution. This reconfirms a Sandbox startup payment/capacity gate;
the November 1 00:00 UTC reset is the previously recorded account schedule,
not a newly queried quota-reset promise. No paid plan was changed.

Evidence directory:
`.tmp/web-agent-2026-10-27T17-21-30-007Z-260152/` contains `summary.json`,
`research-receipt.json`, `research-failure.png`, `deployment.json`, and the
sanitized exact-request `server-log.json`. The screenshot was visually checked.
The live run stopped on the first failed research submission; published
measurement handoff and workbench journeys were not run or accepted.

## Repeatable gate

`npm run test:web` serves the real local UI and mocks only the backend response.
It checks research notes/download, agent-to-workbench handoff, direct workbench
measurement review, explicit confirmation, and actual downloaded PDF bytes with
the original filename and evidence. Negative cases prove that 503 capacity
errors (research and workbench), HTML responses, empty candidate sets, and
wrong source values (all three journeys), and contradictory research answers
cannot count as operational. The confirmed value is checked in the visible
ledger before exporting, rather than inferred solely from PDF text.
The local suite passes 12/12 including the parent test; the ordinary Node suite
passes 378/378. These passing tests establish the gate and local UI behavior,
not published runtime availability or clinical validity.

Set `HEALTHSPAN_WEB_URL` and run `npm run acceptance:web` to use the real
published API with a synthetic upload. All three requested journeys must pass;
failure or an unexecuted journey keeps the run false. Fresh contexts block
service workers, so old installed-PWA cache migration remains outside coverage.
The runner records request IDs and does not claim exact server-log reconciliation
automatically; reconcile separately before naming a backend cause. See
`scripts/acceptance/web-agent/README.md` for commands and limits.

Domain ages and matched reference ranges remain withheld, BIOAGE-DOMAIN-1
remains open, and E-005 remains blocked. No production or clinical readiness
claim follows from the local suite or the reproduced outage.
