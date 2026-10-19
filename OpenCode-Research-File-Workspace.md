# OpenCode Research File Workspace

**Current status (2026-10-19):** live on the production app for free public use. The owner authorized this feature on the condition the OpenRouter key stays private. See [the app](https://healthspan-review-gules.vercel.app/agent), [OCA-1 in the production roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md), and the [active LOCAL-REVIEW-1 contract](https://github.com/stancsz/healthspan-review/blob/main/goals/active/local-measurement-review-pack/GOAL.md).

## What it does

The separate `/agent` workspace runs the actual OpenCode CLI and agent tools inside a short-lived Vercel Sandbox. MiniMax M3 is called through OpenRouter. It can summarize documents, inspect screenshots, explain tables, compare files, and prepare research notes. It returns an answer in the browser, with a local download option.

Supported extensions: PDF, PNG, JPG/JPEG, WebP, GIF, CSV/TSV, TXT, Markdown, JSON, DOCX, XLSX, and PPTX. Limits are six files, 2 MB per file, 3 MB total, a 4,000-character task, 16,000-character answer, 55-second sandbox, and one vCPU. The shared Vercel Firewall rule limits POSTs to both AI endpoints to five per IP per 60 seconds.

The measurement workbench remains a separate path: its SECA and clinical CSV parsing stays in the browser. Files enter the agent workspace only when the user chooses them and checks the explicit per-request consent.

## Privacy and safety

Use synthetic or de-identified material only. Do not submit identifiable health information. The app sends selected files and the prompt to its Vercel function, OpenCode in the temporary sandbox, and OpenRouter for model processing. Vercel brokers the server-side OpenRouter key into outbound request headers; the key is not sent to browser code or placed in the sandbox. Egress is restricted to OpenRouter, and the non-persistent sandbox is stopped after each run. The app does not save uploaded files or log request/response bodies. OpenRouter and the underlying model providers govern their own processing and retention under their policies.

The output may be wrong or incomplete. Check it against the source. This is research-use-only software; it is not approved for identifiable health data or clinical decisions and does not diagnose, recommend treatment, or establish a validated health measure. E-005, user-value research, patient-data governance, and clinical approval remain open.

## Verification

On 2026-10-19, 14 API tests passed. A synthetic CSV with three data rows and values 10, 20, and 30 completed the OpenCode tool/model loop locally and through production; the answer correctly reported 3 rows and mean 20. Production deployment `dpl_DbCxegbybkTnSCwGVC5dMzKHGk5y` serves the workspace. Live `/agent`, CSS, and JS read back byte-identically to source and contain no OpenRouter key. A GET to the API correctly returns 405 without key exposure. The deployed interface was reviewed visually; independent behavior acceptance and repository commit/push remain pending.
