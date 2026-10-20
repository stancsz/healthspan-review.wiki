# Install the Healthspan Review browser app

**Status (2026-10-19):** Done for this installable-shell increment. The feature
is live in the [Vercel app](https://healthspan-review-gules.vercel.app/workbench)
and [GitHub Pages app](https://stancsz.github.io/healthspan-review/workbench.html).
Follow PWA-1 in the [repository roadmap](https://github.com/stancsz/healthspan-review/blob/main/ROADMAP.md).

The app places an **Install app** button in its header. Chromium browsers that
expose the web install prompt open it from that button. Safari on iPhone/iPad
and browsers without that prompt show instructions to use the browser's own
Add to Home Screen or Install app menu. The installed app opens at the
measurement workbench.

The web app manifest supplies the app name, standalone display mode, theme, and
192/512 pixel icons. A same-origin service worker maintains a small shell cache
for app documents and static assets. It bypasses all API requests and all
non-GET requests; uploaded files and generated reports are not cached. Offline
analysis and offline AI processing are not promised.

This installation option does not change the research-use-only boundary. Use
synthetic or de-identified content only, and follow each feature's consent and
external-processing notice. Numeric category ages remain withheld until their
models and reference evidence are approved.

## Acceptance

The header control and browser-menu fallback were exercised in-browser on both
hosts. Manifest, 192/512 PNG icons, and service-worker endpoints returned HTTP
200 with expected MIME types. Vercel serves `Service-Worker-Allowed: /` for the
root worker; Pages serves the worker within the repository prefix. Source
commit `a005515ef6dcb84782d28d9511ad4aea83f82c5b` passed Pages run
`39339457917`. Documentation sync commit
`c0b7df06fb10dfb2de1d6ad9147faa2213ebe8bb` passed Pages run `39339780834` and
is served by the latest Ready Vercel deployment
`dpl_54cikkAcqtLeVPoC7b1pxUDii4aP`. The worker bypasses API, non-GET, range,
and cross-origin requests. The embedded browser did not expose
`beforeinstallprompt`; the native prompt path was not exercised, while the
menu-instruction fallback was verified. See PWA-1 in the repository roadmap.

Current production confirmation (2026-10-20): the later report refinement
deployment `dpl_EEwRMviEPPGUG8rGryQVvuDtkxqJ` retains the app shell. The live
workbench accessibility tree exposes the top-header **Install app** button;
both `/workbench` and `/agent` load the shared navigation script. The manifest,
`app-icon-192.png`, `app-icon-512.png`, and service worker return HTTP 200 with
the expected MIME types and root worker scope. Browser-native prompt firing
remains browser-dependent; the browser-menu fallback is supported.

Source refinement (2026-10-20): every app page now links the app manifest directly in HTML. The workbench, agent, manual-entry, and clinic-companion headers declare the Install app button and accessible status node before shared navigation initializes. The shared script retains the browser-native prompt and browser-menu fallback. The live app already exposed this control; this source edit is not a new deployment and does not claim that a native install prompt fired in the embedded browser.

Current browser confirmation (2026-10-20): on the published `/agent` page, the top header exposes the **Install app** button. Clicking it in the embedded browser shows the browser-menu instructions, since that browser does not expose `beforeinstallprompt`. This confirms the button and fallback are available; it does not claim that the browser-native install prompt fired.

Current production endpoint check (2026-10-20): Vercel `/workbench`, `/agent`, the manifest, both PNG icons, and the root-scoped service worker returned HTTP 200 with the expected content types. GitHub Pages `/workbench.html`, the manifest, both icons, and the service worker returned HTTP 200. The **Install app** action remains in the product header. Native installation prompting is browser-dependent; the embedded browser used the documented browser-menu fallback.

Production fallback refinement (2026-10-20): shared navigation recognizes iPadOS Safari when it reports a desktop-style Macintosh user agent and directs users to Safari's Share → Add to Home Screen flow. The navigation script URL and app-shell cache version are bumped together so installed shells receive this change. READY deployment `dpl_CRrHZsqMRodmr6VpgNEsbmExXcQB` serves the live app alias. The embedded browser continues to use the general browser-menu fallback because it does not expose `beforeinstallprompt`; no native install prompt acceptance is claimed. Focused PWA behavior and header tests pass 7/7.


Production cache refresh (2026-10-20): after observing a stale cached workbench script in an existing installed-shell session, the release moved the shell cache to v4 and workbench script URL to v5. A new public browser session confirmed the filename now updates when a file is selected; the Install app header and PWA assets remain live. The deployed version is dpl_AjnvCrN4yzLh7r73T7Wzfu93Hknp. Native prompt behavior remains browser-dependent.

Consolidated canary receipt: .tmp/published-xml-canary-receipt.json.


### PWA-1 live installability confirmation (2026-10-20 UTC)

The production alias now serves READY deployment `dpl_McmEbXoN56VHRjmUuLqUXKS5Zjj9`. On the published `/agent` page, the top header exposes the **Install app** button. The embedded browser shows the browser-menu guidance because it does not expose `beforeinstallprompt`; the native prompt itself remains browser-dependent and unverified here. The live agent route, manifest, scoped service worker, and 192/512 PNG icons returned HTTP 200 with the expected content types. The manifest opens the installed app at the measurement workbench. PWA-1 remains Done for the installable-shell increment; offline analysis and native prompt acceptance are not claimed.

### Current production header check (2026-10-20 UTC)

READY deployment `dpl_GsrmamXcCEiPfjt8ZUE7gzXoqXBh` serves the public alias. A fresh live `/workbench` session confirms the **Install app** button remains in the top header. The embedded browser shows the browser-menu instructions; it does not expose `beforeinstallprompt`, so native prompt firing remains browser-dependent and is not claimed.

Current-release asset check: requests to `/workbench`, `/agent`, `/manifest.webmanifest`, `/service-worker.js`, `/icons/app-icon-192.png`, and `/icons/app-icon-512.png` returned HTTP 200. Content types were HTML, `application/manifest+json`, JavaScript, and PNG as expected; the worker sets `Service-Worker-Allowed: /`.
