# RTF visibility and YAML/log source grounding

## RTF parser corrections

An independent review found edge cases that could expose text hidden from the rendered document or skip the source location of Unicode fallback bytes. RTF `\ucN` fallback lengths outside the supported 0–16 range now fail closed. `\binN` inside a Unicode fallback also fails closed rather than treating binary payload as visible text. Both leave the original file available.

Direct `\v` hidden runs are omitted from extracted paragraphs; the companion is marked partial, the original remains in the workspace, and the response receives a completeness warning. `\deleted` and `\revised` groups are omitted and flagged partial. Inline revision markers fail closed. Character or paragraph style selectors fail closed because the extractor does not resolve whether a referenced style hides text. An escaped `\_` is preserved as a Unicode nonbreaking hyphen.

Regression coverage uses visible, hidden, and deleted conflicting values; long and binary Unicode fallback; a hidden character style; and an escaped nonbreaking hyphen. This remains bounded text extraction rather than a full RTF renderer. Some RTF producers that apply ordinary paragraph styles may remain readable only from the retained original file until style-aware parsing is supported.

## YAML and log evidence

`.yaml`, `.yml`, and `.log` now receive line-numbered text companions. `.log` candidates must cite the exact line containing their evidence. YAML evidence may cite a line or a bounded multiline range; a multiline range must begin at a `measurement:` record, contain no second same-level record, and include the cited evidence. This prevents a label from one YAML record from being combined with a value or unit from another. Wrong log line citations can be repaired only when exact source evidence identifies a unique real line.

Synthetic tests verify line-numbered preparation, a valid single YAML measurement block, rejection of wrong-range and cross-record YAML claims, and correction of a wrong log line. They do not establish broad compatibility with every YAML schema or arbitrary log dialect.

## Verification and release boundary

- Full Node suite: **372/372**.
- `python scripts/verify_docs.py`: passed.
- `uv run python scripts/verify_project.py --json`: passed; clinical gate E-005 remains blocked.
- `git diff --check`: passed.

The code remains local and undeployed. The current production alias reached HTTP 502 during Sandbox startup with internal HTTP 402 on request `w6g49-1792594121109-7169bca23be9`; no upload preparation or OpenCode execution began. Vercel Hobby Sandbox capacity is exhausted until **2026-11-01 00:00 UTC**. Do not issue more production Sandbox calls before reset or explicit paid-capacity authorization. After capacity returns, deploy the verified revision and repeat same-release browser-to-PDF and exact-source pressure acceptance. Category ages, age/sex reference ranges, and E-005 remain open; no clinical or production-readiness claim is made.
