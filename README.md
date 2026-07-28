# API Insights

**The browser's network tab, upgraded.**

A Chrome side-panel extension that captures every `fetch` and `XHR` your app
makes — plus most other HTTP(S) traffic Chrome exposes — then lets you inspect
it, replay it, load-test it, and hand it to an AI for a performance opinion.
Without ever leaving the tab you're debugging.

This repository holds two deliverables:

| Part | Path | What it is |
| --- | --- | --- |
| **Chrome extension** | [`api-insights-extension/`](api-insights-extension/) | The Manifest V3 extension itself. Plain JS, no build step. |
| **Marketing + docs site** | [`web/`](web/) | Next.js 15 site that presents the extension and serves the download. |

---

## Overview

Chrome DevTools shows you requests. Postman replays them. JMeter load-tests
them. API Insights does all three in one side panel that lives next to your app,
and adds an AI layer that explains *why* something is slow.

Everything runs locally in your browser. Captured traffic is held in
`chrome.storage.session` and never leaves the machine — the only outbound calls
are the ones you explicitly trigger by clicking **Analyze with AI**, which go
straight from your browser to the provider you configured.

---

## Features

### Capture
- Wraps `fetch` and `XMLHttpRequest` in the **page** context, across **all
  frames and iframes**.
- Also records broad `webRequest` traffic — document navigations, scripts,
  images — the same buckets DevTools shows.
- **Navigation-safe capture:** an early report fires *before* the `await`, so
  submit-then-redirect flows (login forms, "Go" buttons) still get captured
  even when the page tears down before the response lands.
- **Form POST bodies** via a three-tier fallback: `webRequest.requestBody`, then
  a content-script `submit` snapshot, then a `chrome.storage.session` mirror.
- Rows keyed by `METHOD + origin + path`, so `GET /login` and `POST /login`
  never collapse into one row.
- Splits **All Captured Requests** (seen once) from **Repeated Requests**
  (count > 1), with type and status-family filter pills.

### Analyse
- AI-powered performance analysis against **OpenAI**, **Anthropic**, or
  **Gemini**, with markdown-rendered output and follow-up questions.
- Sensitive headers (`Authorization`, `Cookie`) are never sent; response samples
  are redacted before leaving the browser.

### Replay and load-test
- Per-row **Replay** modal — a mini-Postman for editing method, URL, headers and
  body, then firing one request and inspecting the response inline.
- Built-in **load tester** with real percentile metrics: p50 / p95 / p99, avg,
  min, max, std dev, throughput, error counts.
- Browser-forbidden headers are stripped automatically before replay.

### Export
- **HAR 1.2** — drop into DevTools, Charles, or any HAR-aware tool.
- **JMeter `.jmx`** — a full test plan honouring your configured threads and
  iterations.
- **cURL** — per-row copy, symmetric with cURL import.

### The website
- Animated landing page walking through capture → analyse → replay → load-test.
- Documentation section with sidebar navigation and prev/next paging.
- Serves the packaged extension as a direct download.
- Static-rendered, no database, no runtime environment variables required.

---

## Screenshots

> Replace these placeholders with real captures. The site also renders
> placeholder frames in its docs pages — see `Placeholder` in
> [`web/src/components/docs/prose.tsx`](web/src/components/docs/prose.tsx).

| | |
| --- | --- |
| **Landing page** <br> `docs/screenshots/landing.png` | **Side panel — APIs tab** <br> `docs/screenshots/panel-apis.png` |
| **AI analysis** <br> `docs/screenshots/panel-ai.png` | **Load testing results** <br> `docs/screenshots/panel-load.png` |
| **Replay modal** <br> `docs/screenshots/replay.png` | **JMeter export** <br> `docs/screenshots/jmeter.png` |

---

## Folder structure

```
.
├── api-insights-extension/         Chrome extension (Manifest V3, no build step)
│   ├── manifest.json               MV3 manifest — permissions, scripts, side panel
│   ├── README.md                   Deep-dive extension docs (behaviour, troubleshooting)
│   └── src/
│       ├── background/             Service worker: webRequest merge, AI calls, load tester
│       ├── content/                inject.js (MAIN world fetch/XHR hooks) + content.js bridge
│       ├── options/                Settings page — provider, API key, thresholds
│       └── popup/                  Side panel UI (APIs / AI Analysis / Load Testing)
│
├── web/                            Next.js 15 website — THIS is the Vercel root directory
│   ├── public/
│   │   ├── api-insights-extension.zip   The download the site serves
│   │   └── og.png                       Social preview card (1200×630)
│   ├── src/
│   │   ├── app/                    App Router: landing, docs, sitemap, robots, 404, icon
│   │   ├── components/             Sections, docs shell, animated previews, layout
│   │   └── lib/site.ts             Central site config — URLs, version, download path
│   ├── next.config.mjs
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── package.json
│
├── README.md                       This file
├── DEPLOYMENT.md                   Step-by-step GitHub upload + Vercel deploy
├── LICENSE                         MIT
└── .gitignore
```

---

## Development setup

**Prerequisites:** Node.js **18.18+** (20 LTS or newer recommended) and npm.
The extension needs no toolchain — it is plain JavaScript loaded unpacked.

```bash
git clone https://github.com/gauravvv1211/<your-repo-name>.git
cd <your-repo-name>/web
npm install
```

---

## Running the website

```bash
cd web

npm run dev        # dev server with hot reload  → http://localhost:3000
npm run build      # production build
npm start          # serve the production build  → http://localhost:3000
npm run lint       # ESLint (next/core-web-vitals + next/typescript)
npm run typecheck  # tsc --noEmit
```

Run `npm run build` before pushing — it is the same command Vercel runs, so a
green build locally means a green deploy.

### Environment variables

None are required; the site builds and runs with an empty environment. One
optional variable improves SEO once you have a real domain:

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | No | Canonical origin, e.g. `https://apiinsights.dev`. Used for `<link rel="canonical">`, OpenGraph URLs, `sitemap.xml` and `robots.txt`. |

If it is unset, [`web/src/lib/site.ts`](web/src/lib/site.ts) falls back to
Vercel's `VERCEL_PROJECT_PRODUCTION_URL`, then `VERCEL_URL`, then
`http://localhost:3000` — so deployments are always self-consistent even with no
configuration.

### Dependency security

Pinned to **Next 15.1.12**, the patched release of the 15.1 line. Do not drop
back to 15.1.4: that version carries a remote-code-execution advisory in the
React flight protocol ([GHSA-9qr9-h5gf-34mp](https://github.com/advisories/GHSA-9qr9-h5gf-34mp))
along with Server Actions source-code exposure and a cache-poisoning race, all
fixed by 15.1.12.

`npm audit` will still report Next as vulnerable, because the advisory database
lists ranges extending through every currently released version. The residual
entries target features **this site does not use** — there is no `next/image`,
no middleware, no Server Actions, no i18n, no rewrites, and no custom server.
Every route is prerendered static. Before acting on a future audit warning,
check whether the advisory touches a feature actually present here.

The remaining `npm audit` findings (`brace-expansion` → `minimatch` → `eslint`)
are **devDependencies only** and never reach the browser. `npm audit fix --force`
would pull in ESLint 10, a breaking change, for no production benefit.

Upgrading to Next 16 is a reasonable future step, but it is a major version with
behavioural changes — treat it as its own task with a full re-test, not a
routine bump.

---

## Building the extension

There is no compile step. "Building" means loading the folder, or zipping it.

### Load it for development

1. Open `chrome://extensions`.
2. Enable **Developer mode** (top-right).
3. Click **Load unpacked**.
4. Select the **`api-insights-extension/`** folder — the one that *directly*
   contains `manifest.json`.

After editing any source file, hit the reload icon on the extension card, then
refresh the page you are debugging so `inject.js` runs again at
`document_start`.

### Package it for distribution

The website serves `web/public/api-insights-extension.zip`. That file is a
**committed copy** of the extension folder — it does not rebuild itself. After
changing extension source, refresh it so the download is not stale:

**PowerShell (Windows):**
```powershell
Compress-Archive -Path api-insights-extension `
                 -DestinationPath web/public/api-insights-extension.zip -Force
```

**Bash (macOS / Linux):**
```bash
zip -r web/public/api-insights-extension.zip api-insights-extension \
    -x '*/.claude/*' '*/.DS_Store'
```

> Windows note: `Compress-Archive` writes backslash path separators, which some
> macOS and Linux unzip tools mishandle. If you expect non-Windows users, prefer
> the `zip` command, WSL, or 7-Zip.

Keep the version in `manifest.json` and `extensionVersion` in
[`web/src/lib/site.ts`](web/src/lib/site.ts) in step, since the site displays it.

---

## Deploying the website

Vercel, with **Root Directory set to `web`**. That one setting is the only
non-default part of the whole deploy.

Full walkthrough — including uploading through the GitHub website when you
cannot authenticate Git locally — is in **[DEPLOYMENT.md](DEPLOYMENT.md)**.

Short version:

1. Push this repository to GitHub.
2. Vercel → **Add New → Project** → import the repository.
3. Set **Root Directory** to `web`. Leave build command, install command and
   output directory at their defaults.
4. **Deploy.**

The site is fully static — every route prerenders at build time, so there are no
serverless functions to configure and no cold starts.

---

## Deploying the extension

The extension is distributed two ways.

### Direct download (what the site does today)

Users click **Download**, get the zip, unzip it, and load it unpacked via
`chrome://extensions`. No store review, no signing key, works immediately.
This is what [`/docs/installation`](web/src/app/docs/installation/page.tsx)
documents.

### Chrome Web Store (when you are ready to publish)

1. Register at the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole)
   (one-time US$5 fee).
2. Add extension **icons** to `manifest.json` — 16, 32, 48 and 128 px. The store
   requires them, and the current manifest has none.
3. Zip the `api-insights-extension/` folder and upload it as a new item.
4. Fill in listing copy, a 128 px icon, at least one 1280×800 screenshot, and a
   privacy policy.
5. Justify each permission in the review form. `<all_urls>` and `webRequest` are
   broad, so expect scrutiny — lead with "the extension is a local network
   debugger; captured data stays in the browser."
6. Submit for review.

> **Keep your signing key out of Git.** `*.pem` is the private key that proves
> updates genuinely come from you; anyone holding it can ship an update Chrome
> accepts as yours. `.gitignore` excludes `*.pem` and `*.crx`, but note that
> GitHub's *web* uploader does not read `.gitignore` — never drag those files
> into the browser upload page.

---

## Future roadmap

**Docs.** Twelve pages are stubbed in the sidebar and marked *Soon* —
load testing, AI analysis, request filtering, the three export formats,
settings, privacy & security, troubleshooting, FAQ, release notes, and
architecture. Add a page under `web/src/app/docs/`, then clear the `soon` flag
in [`web/src/components/docs/nav.ts`](web/src/components/docs/nav.ts) and it
joins the sidebar and prev/next chain automatically.

**Extension.**
- Extension icons (also a Web Store prerequisite).
- Firefox support, once its MV3 side-panel story stabilises.
- Capture traffic from Web Workers and Service Workers, which do not share the
  page's `window.fetch`.
- Persist sessions across browser restarts, beyond `chrome.storage.session`.
- Export a load-test run as a shareable report.

**Site.**
- Real screenshots and a short demo video in place of the placeholder frames.
- Changelog page driven by extension releases.
- Serve the download from a GitHub Release rather than a committed zip, so it
  cannot drift from the source.

---

## License

[MIT](LICENSE) — do what you like, no warranty.
