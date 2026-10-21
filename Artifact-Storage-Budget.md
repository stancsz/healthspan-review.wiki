# Project artifact storage budget

Date: 2026-10-21 (America/Denver)  
Status: 10 GB rule added; obsolete-file deletion blocked by execution policy.

The repository's `AGENTS.md` requires a combined maximum of **10,000,000,000
bytes** for retained project binaries, installers, release archives, build
outputs, copied environments, and generated caches, including external project
copies. Measure before and after producing artifacts; remove obsolete copies
before adding more. Keep the current working dependencies and at most one
justified rollback package. Preserve source, fixtures, user data, and evidence
supporting claims. This maintenance rule does not install an OS disk quota or a
background cleanup service.

## Initial inventory and cleanup blocker

The checkout contained approximately 1.27 GB of logical file lengths, including
source, Git history, dependencies, and acceptance evidence. Known project-named
files/folders in Downloads and temporary directories add less than 0.01 GB.
The conservative measured total is therefore below 1.29 GB and below the 10 GB
cap. The scan covered this checkout, project-named siblings in `D:\github`,
and project-named entries in Downloads, the user's local Temp folder,
`D:\CodexTemp`, `D:\temp`, and `D:\tmp`; it is not a whole-machine audit of
arbitrarily named copies. Shared caches/tools were left untouched.

Two obsolete targets were verified as untracked, within the checkout, free of
reparse points, and unused by observed running processes:

| Target relative to checkout | Logical bytes | Reason |
|---|---:|---|
| `.tmp/oca2-timeout-probe-src-2026-10-20/.venv` | 368,378,063 | Old staging environment duplicating the current root environment |
| `eng.traineddata` | 5,199,098 | Redundant OCR language cache; current runtime uses packaged data with `cacheMethod: 'none'` |
| **Total pending deletion** | **373,577,161** | Actual physical reclamation may be lower for hard-linked files |

Automatic approval review rejected both the combined cleanup operation and a
separate literal-path removal of the old staging environment as **"blocked by
policy"**. Neither target was deleted. Do not report this cleanup as complete
or retry the denied deletion through another interpreter. The preflight receipt
is `.tmp/artifact-cleanup-2026-10-21.json`; the durable summary is this page.

## Manual cleanup when execution is permitted

Recheck that the targets are still obsolete, untracked, contain no reparse
points, and have no running processes before executing these exact PowerShell
commands. Their resolved absolute paths must remain under this checkout:

```powershell
Resolve-Path -LiteralPath 'D:\github\healthspan-review\.tmp\oca2-timeout-probe-src-2026-10-20\.venv'
Resolve-Path -LiteralPath 'D:\github\healthspan-review\eng.traineddata'
Remove-Item -LiteralPath 'D:\github\healthspan-review\.tmp\oca2-timeout-probe-src-2026-10-20\.venv' -Recurse -Force
Remove-Item -LiteralPath 'D:\github\healthspan-review\eng.traineddata' -Force
```

Then verify both paths are absent, remeasure the checkout and all external
project artifacts together, and update STORAGE-1 in `ROADMAP.md` and Project
#4. Leave the current `.venv`, `node_modules`, source, fixtures, acceptance
receipts, PDFs, and screenshots intact. Downloads were inventoried but not
deleted. No standalone obsolete installer was identified outside dependencies.

This maintenance work changes no scientific or release acceptance gates:
OCA-2-R remains In Progress, BIOAGE-DOMAIN-1 remains open, and E-005 remains
blocked.
