# Published Production 45 MP and Workbench Timeout

## Updated prompt and latest production replay (2026-10-21 UTC)

The workbench and file-agent measurement prompts now treat `synthetic`,
`demo`, `test`, and `not a patient` banners as descriptive metadata, and
explicitly exclude reference/test-range placeholders when extracting visible
current/prior results. Prompt regression checks were added; the full Node suite
passes 247/247.

Preview deployment `dpl_JBFLT24mtgcnoQ3udjFyK7UqRUD8` returned 70/70 expected
field/value/unit/date/file tuples from the same six 3000×2500 synthetic JPEGs
(45 MP total, 1,036,271 uploaded bytes) in 97.3 seconds on one successful
initial attempt. All files were accounted for; unreadable/unaccounted and
parser-rejected counts were zero; no range distractors or provider-key pattern
appeared. Strict date-role citations passed. This reused the manifest-derived
oracle and did not re-read the pixels independently.

The updated build is live as Production deployment
`dpl_9tDxYb2ChYwHvaw8eCHDwhthQa17`. An exact-prompt production API replay
passed 70/70 in 100.7 seconds on one initial attempt. The first actual
workbench replay still failed at the processing deadline: request
`v9frq-1792547850645-cc94f6d4c2aa` returned HTTP 502 after both the 120-second
initial attempt and 144.9-second continuation exited 137.

A second production workbench replay succeeded following timeout
continuation. Request `czhk8-1792548300781-27e1a825fa4c` returned HTTP 200 in
233.5 seconds with 70 accepted candidates, zero parser/source-validation
rejects, zero unreadable/unaccounted files, and `evidenceRepairStatus:
not_needed`. The initial attempt exited 137 after 120.1 seconds and
continuation exited 0 after 110.9 seconds. The operator confirmed only the 35
current-dated values, creating a 35/35 local packet. A 23-page, 140,529-byte
US Letter PDF was downloaded and visually reviewed; no clipping or overlap
was observed. SHA-256:
`5c0a33f4c4f1c6736faca4c81fb4b86182a32bcf4a544a621fcc07ea2a399bd2`.
Category ages remain uncalculated and age/sex-matched ranges unavailable.

This repeat demonstrates a working production upload-to-PDF path for one
bounded synthetic fixture, but it does not erase the failed attempt or prove
sustained completion. The expected tuples are still based on a manifest-derived
oracle; universal file support and sustained reliability remain open. Evidence
receipts, exact runtime logs, downloaded PDF, text extraction, and rendered
pages are in `.tmp/oca2-production-45mp-current-prior-2026-10-21/`.

## Direct API pass (2026-10-21 UTC)

The production alias resolved to READY deployment `dpl_7S5TwB3buek9xpd5WAD672zU6Lk2`. A direct same-origin API request sent six synthetic JPEGs, 3000×2500 pixels each (45 MP total; 1,036,271 uploaded bytes). It returned HTTP 200 in 100.4 seconds and matched all 70 expected current/prior tuples. All six files were accounted for; no unreadable or unaccounted files, range distractors, or provider-key patterns were observed.

Request `4hljv-1792544137857-3d53324ad3b5` matches one same-deployment production `POST /api/opencode-agent` record, with 70 accepted candidates, zero parser/source validation rejects, and a single initial OpenCode attempt exiting 0. Strict role/date, exact-log, distractor, and key-exposure checks passed. The candidate oracle used a manifest and hardcoded value map rather than independent pixel-level extraction.

## Browser workbench timeout and recovery failure

The same file set uploaded through the published `/workbench` reached the API but returned HTTP 502 after 268.5 seconds. Request `4hljv-1792544330407-258663d6dbb6` records an initial attempt capped at 210 seconds and exiting 137, then a same-session timeout continuation with 53.8 seconds remaining that also exited 137 without usable output. The UI showed an error and no candidates; no confirmation or PDF was produced. This is a production timeout-recovery failure for the workbench request. A later duplicate browser attempt was stopped by withdrawing consent and produced no additional scoped production record.

The two prompts differed: the direct API request used a narrower prompt naming the current/prior dates and excluding range distractors, while `/workbench` uses its general all-supported-measurements prompt. The route path and prompt therefore confound this comparison; it does not isolate whether timeout allocation or prompt complexity caused the failure. A successful direct API run does not show that the UI prompt or its recovery path works. This bounded synthetic test does not establish universal file support, sustained reliability, or clinical readiness. Missing-label evidence repair remains untested; numeric category ages and matched age/sex ranges remain withheld. OCA-2-R and BIOAGE-DOMAIN-1 remain In Progress.

## Preview timeout-split follow-up (2026-10-21 UTC)

READY Preview `dpl_DSGNUDk6cc3rp73xA8rHsug4Xv3u` contains a timeout allocation change to 150 seconds for the initial OpenCode attempt and up to 120 seconds for same-session recovery, still bounded by the existing 270-second Sandbox deadline. The focused handler suite passes 122/122. Browser replay `qv6nd-1792545687852-1189f8a76522` used the same six synthetic JPEG byte sequences as the production workbench failure, through the general workbench prompt. It returned HTTP 200 after 229.8 seconds: the first attempt exited 137 at 150.3 seconds, and same-session continuation exited 0 at 75.9 seconds. Logs report 70 accepted candidates, zero source-validation rejects, zero unreadable or unaccounted files, and no evidence repair needed. UI verification matched all 70 tuples to the existing synthetic oracle, checked current/prior role/date citations, represented all six files, and found no range distractors or provider-key pattern. The oracle was not independently reconstructed from pixels.

The browser flow confirmed 35 current dated values and produced a complete local packet plus a 23-page, 132,981-byte PDF. The PDF withholds numeric domain ages and says matched age/sex ranges are unavailable. All pages were rendered and inspected as a 90-dpi contact sheet; pages 3, 6, 14, and 23 were also inspected at full render resolution with no obvious clipping or overlap. Poppler reported missing display fonts and substituted, so cross-viewer font fidelity remains unverified. Production had not yet been updated at this Preview checkpoint. This is one bounded Preview recovery pass and does not erase the production 502 or establish sustained reliability; keep OCA-2-R In Progress and BIOAGE-DOMAIN-1 open.

An independent acceptance audit matched the request, runtime log, candidate counts and validation counters, retry exit codes, PDF metadata/hash, date-role citations, and withheld age/range claims. It passed with the same documented limits: one Preview recovery, a reused manifest-derived oracle, and substituted fonts. The audit does not establish production recovery or broad reliability.

## Evidence

- Repository evidence folder: `.tmp/oca2-production-45mp-current-prior-2026-10-21/`
- Preview acceptance receipt and exact runtime log: `preview-ui-acceptance.json` and `preview-exact-request-log.txt`
- Preview UI PDF and renders: `preview-workbench-report.pdf` and `preview-workbench-render/`
- [Repository roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md)
- [Production app](https://healthspan-review-gules.vercel.app/workbench)
