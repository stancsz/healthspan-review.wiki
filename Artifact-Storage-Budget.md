## Local build-cache cleanup attempt — 2026-10-28

User requested clearing local build caches while retaining the published Cloudflare app. Before and after the attempted cleanup, the checkout measured 1,855,436,363 logical bytes (34,120 files; errors suppressed, so not a complete aggregate inventory). A 228,653,568-byte `.tmp/healthspan-cloudflare-current.tar` (SHA-256 `872ef1b79731bf21dfbd3ba2c7dc50036be0c97d98a0b5893167f7623f9eacb6`), `.pytest_cache` (18,542 bytes) and `.ruff_cache` (11,054 bytes) were identified, resolved inside the project, and checked for reparse points and matching processes. Automatic approval review rejected the combined PowerShell deletion as `blocked by policy`; all three remain present. The previously denied old staging environment and OCR cache were not retried. Docker images, shared caches, external copies and inaccessible entries were not fully inventoried; total aggregate usage and physical space reclaimed are not established. No files were removed. Cloudflare `/api/version` reported release `8ec21ba59c33d3747ebbbb2a4cfe394c3d27957c79b0e62598452a734fb62aa4` and `minimax/minimax-m3.1-flash`; this is not functional or pressure acceptance. CF-1/OCA-2-R and STORAGE-1 remain In Progress.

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
