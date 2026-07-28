# Deployment guide

How to get this repository onto GitHub **through the website** (no Git CLI, no
VS Code authentication) and deployed on Vercel.

Total time: about ten minutes.

---

## Part 0 — Before you upload

### Upload this folder, not the working folder

Use the prepared folder:

```
Documents\api-insights-upload\
```

It is a clean copy of the project containing **only** what belongs in Git —
**62 files, 890 KB**. The working folder still has `node_modules` (481 MB),
`.next` (126 MB) and local editor state, none of which should ever be uploaded.

> **Why this matters.** GitHub's web uploader **does not read `.gitignore`.**
> It uploads whatever you drag in. The `.gitignore` in this repo protects you
> later, once you or a teammate use Git properly — it cannot protect a
> drag-and-drop upload. So the safety has to come from dragging the right
> folder.

### Two files were deliberately moved out of the project

```
Documents\api-insights-private-DO-NOT-UPLOAD\
├── api-insights-extension.pem     ← private signing key — keep secret, keep safe
└── api-insights-extension.crx     ← signed build artifact — regenerable
```

`api-insights-extension.pem` is the key that proves extension updates genuinely
come from you. If it leaks, someone else can publish an update Chrome accepts as
authentically yours. If you lose it, you cannot update an extension already
published under it. **Back it up somewhere private** (password manager, private
encrypted storage) and never put it in a public repository.

---

## Part 1 — Upload to GitHub

GitHub's web uploader handles **100 files per drag**. This project is 62 files,
so it goes in one pass.

1. Open your empty repository on **github.com**.

2. On the landing screen, click **uploading an existing file**
   (or go to `https://github.com/<you>/<repo>/upload/main`).

3. Open `Documents\api-insights-upload\` in File Explorer.

4. Select **everything inside it** — press `Ctrl+A`. You should have:

   ```
   api-insights-extension    (folder)
   web                       (folder)
   .gitignore
   DEPLOYMENT.md
   LICENSE
   README.md
   ```

   Drag that selection onto the GitHub upload area.

   > Select the folder *contents*, not the `api-insights-upload` folder itself —
   > otherwise everything lands nested one level too deep and Vercel will not
   > find `web/`.

5. Wait for every file to finish uploading. Folder structure is preserved
   automatically; nested paths like `web/src/app/page.tsx` are recreated for you.

6. Scroll down, enter a commit message:

   ```
   Initial commit — API Insights extension and website
   ```

7. Click **Commit changes**.

### Verify before moving on

On the repository home page you should see `README.md` rendered, and:

- [ ] `api-insights-extension/` exists, and `manifest.json` is **directly**
      inside it (not nested in another folder of the same name)
- [ ] `web/` exists and contains `package.json`
- [ ] `web/public/api-insights-extension.zip` is present — the Download button
      is broken without it
- [ ] `web/public/og.png` is present
- [ ] **No** `node_modules` folder anywhere
- [ ] **No** `.next` folder
- [ ] **No** `.pem` or `.crx` file

If a file is missing, use **Add file → Upload files** again; re-uploading is
safe and simply overwrites.

### If a `.gitignore`d file sneaks in

Since the uploader ignores `.gitignore`, you may spot something that shouldn't
be there. Delete it in the browser: open the file → the **⋯** menu →
**Delete file** → commit.

---

## Part 2 — Deploy to Vercel

1. Go to **[vercel.com](https://vercel.com)** and sign in with GitHub.

2. **Add New → Project**.

3. Find your repository and click **Import**. Grant repository access if Vercel
   asks.

4. Now the one setting that actually matters. On the configuration screen, find
   **Root Directory**, click **Edit**, and select **`web`**.

   ```
   Root Directory:  web
   ```

   Vercel looks for `package.json` at the repository root by default. This
   repository keeps the site in `web/`, so without this the build fails
   immediately with "No package.json found" or "No Next.js version detected".

5. Confirm the rest — every value below is Vercel's **default**. Leave them
   alone; they are listed so you can check them, not change them.

   | Setting | Value | Notes |
   | --- | --- | --- |
   | **Framework Preset** | `Next.js` | Auto-detected once Root Directory is `web` |
   | **Build Command** | `next build` | Leave blank / default |
   | **Install Command** | `npm install` | Leave blank / default |
   | **Output Directory** | `.next` | Leave blank / default — do **not** type `out`, this site is not `next export` |
   | **Node.js Version** | 20.x or 22.x | `package.json` requires `>=18.18.0` |

6. **Environment Variables** — none required. The site builds and runs with an
   empty environment. Skip this section entirely for now; see
   [Part 4](#part-4--optional-custom-domain-and-seo) if you attach a domain later.

7. Click **Deploy**, and wait one to two minutes.

You will land on a success screen with a URL like
`https://your-repo-name.vercel.app`.

### Verify the deployment

Open the deployed URL and check:

- [ ] Landing page loads, hero animates in
- [ ] **Download** button downloads `api-insights-extension.zip` (~71 KB)
- [ ] The downloaded zip unzips to a folder containing `manifest.json`
- [ ] **GitHub** links in the navbar, CTA and footer open your profile
- [ ] `/docs` loads; sidebar shows 5 live pages and 12 dimmed *Soon* entries
- [ ] Prev/next at the bottom of a docs page only links to real pages
- [ ] `/sitemap.xml` and `/robots.txt` return content with your real domain
- [ ] A nonsense URL like `/nope` shows the styled 404, not a crash

---

## Part 3 — Updating the website later

### Small edits — entirely in the browser

Best for copy tweaks and link changes.

1. Navigate to the file on GitHub, e.g. `web/src/lib/site.ts`.
2. Click the **pencil** icon.
3. Edit, then **Commit changes**.

Vercel redeploys automatically on every commit to the default branch. Watch it
under **Deployments** in your Vercel dashboard; a failed build leaves the
previous deployment live, so a bad commit cannot take the site down.

### Larger changes — edit locally, upload the changed files

1. Make and test changes in your local folder:
   ```powershell
   cd web
   npm run dev        # check it looks right
   npm run build      # must pass — this is exactly what Vercel runs
   ```
2. On GitHub: **Add file → Upload files**.
3. Drag only the files you changed, preserving their paths. Same-path uploads
   overwrite cleanly.
4. Commit.

> Always run `npm run build` locally before uploading. It catches TypeScript
> errors, ESLint failures and prerender problems in seconds, instead of you
> waiting on a red Vercel build.

### After changing extension source

The download is a committed zip; it does not regenerate itself. Re-zip and
re-upload `web/public/api-insights-extension.zip`, or the Download button will
keep serving the old build. See
[README → Package it for distribution](README.md#package-it-for-distribution).

---

## Part 4 — Optional: custom domain and SEO

Skip unless you own a domain.

1. Vercel → your project → **Settings → Domains → Add**, then follow the DNS
   instructions.

2. Then set the canonical URL so `sitemap.xml`, `robots.txt`,
   `<link rel="canonical">` and the OpenGraph tags all agree:

   **Settings → Environment Variables → Add**

   | Key | Value | Environments |
   | --- | --- | --- |
   | `NEXT_PUBLIC_SITE_URL` | `https://your-domain.com` | Production |

   No trailing slash.

3. **Redeploy** — environment variables are read at build time, so an existing
   deployment will not pick this up. Go to **Deployments → ⋯ on the latest →
   Redeploy**.

Without this variable the site falls back to Vercel's own
`VERCEL_PROJECT_PRODUCTION_URL`, so metadata stays correct and self-consistent —
it just points at `*.vercel.app` instead of your domain.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| "No `package.json` found" | Root Directory not set | Settings → General → Root Directory → `web` |
| "No Next.js version detected" | Same as above | As above |
| Build fails on `npm install` | `package-lock.json` missing from upload | Confirm `web/package-lock.json` is in the repo |
| Download button 404s | `web/public/api-insights-extension.zip` not uploaded | Upload it to that exact path |
| Social preview blank | `web/public/og.png` not uploaded | Upload it; re-check with Facebook Sharing Debugger |
| Site deployed but styling broken | Partial upload — missing `tailwind.config.ts` or `postcss.config.mjs` | Verify both are in `web/` |
| Sitemap shows `localhost:3000` | Built with no Vercel env available | Normal for local builds; on Vercel it resolves automatically |
| Sitemap shows `*.vercel.app`, you wanted your domain | `NEXT_PUBLIC_SITE_URL` unset | Part 4, then **redeploy** |
| Changes committed but site unchanged | Deployment failed, or wrong branch | Vercel → Deployments → read the build log |

---

## Quick reference

```
Repository root      →  api-insights-extension/  web/  README.md  DEPLOYMENT.md  LICENSE  .gitignore

Vercel
  Root Directory     →  web
  Framework          →  Next.js          (auto)
  Build Command      →  next build       (default)
  Install Command    →  npm install      (default)
  Output Directory   →  .next            (default)
  Env vars           →  none required
                        NEXT_PUBLIC_SITE_URL — optional, only with a custom domain

Never upload         →  node_modules/  .next/  *.pem  *.crx
```
