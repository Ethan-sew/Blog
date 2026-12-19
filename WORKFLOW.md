# How this blog is built and deployed

A static site: Markdown in, plain HTML out, served from a CDN. No server, no database.

```
 laptop            GitHub               GitHub Actions            Azure Static Web Apps        reader
 -------           ------               --------------            ---------------------        ------
 write .md  --->   git push  --->   install Hugo, build  --->   upload public/ to CDN   --->   browser
 hugo server       main branch       (hugo --minify)             HTTPS + security headers       (HTTPS)
```

## Do I develop locally first? Yes, 10 minutes, then deploy "hello world"

1. **Install Hugo (extended)** on Windows: `winget install Hugo.Hugo.Extended`, then check with `hugo version`.
2. **Preview locally:** in this folder run `hugo server -D`, open http://localhost:1313. Edit a `.md` file and the page reloads.
3. **Deploy the scaffold as-is first.** It already contains two posts, so it is the "hello world". Prove the pipeline works before writing more content.
4. Then write real posts and push.

New post: `hugo new content learning-log/my-note.md`. It starts as `draft: true`. Change it to `false` to publish.

## First deployment, step by step

1. **GitHub:** create a public repo (for example `blog`). In this folder: `git init -b main`, `git add .`, `git commit -m "Initial site"`, add the remote, `git push -u origin main`. (The first workflow run will fail until step 3. That is expected.)
2. **Azure portal:** create a resource group `rg-blog-prod`, then a **Static Web App**, plan **Free**, deployment source **Other**, region the closest offered (for example East Asia).
3. In the Static Web App open **Manage deployment token**, copy it. In GitHub go to repo **Settings > Secrets and variables > Actions > Secrets** and create `AZURE_STATIC_WEB_APPS_API_TOKEN`.
4. Re-run the failed workflow from the Actions tab (or push a small change). The site goes live at `https://<name>.azurestaticapps.net`.
5. In GitHub **Variables** add `SITE_URL` = that URL with a trailing slash, then re-run once, so canonical links, sitemap and RSS use the right address.
6. Hardening: enable 2FA everywhere, turn on branch protection for `main`, and check the headers at https://securityheaders.com.

## What each file does

| File | Purpose |
|---|---|
| `content/` | Your posts and pages in Markdown, one folder per section |
| `hugo.toml` | Site settings: title, menu, theme options |
| `themes/PaperMod/` | The theme (copied in, no submodule to manage) |
| `static/staticwebapp.config.json` | Azure settings: security headers and the 404 page |
| `.github/workflows/azure-static-web-apps.yml` | The pipeline: build with Hugo and deploy to Azure |
| `.github/workflows/github-pages-fallback.yml` | Manual backup deploy to GitHub Pages |
| `.github/dependabot.yml` | Keeps GitHub Actions versions current |

## Custom domain (later)

Domain from Namecheap, DNS at Cloudflare, `www` CNAME pointing to the `*.azurestaticapps.net` host. Keep the record **DNS only (grey cloud)** until Azure validates the domain and issues the certificate. Then enable DNSSEC and a CAA record.

## Rollback and recovery

- **Bad post or bad change:** `git revert <commit>` and push. The pipeline redeploys the previous state in about a minute.
- **Azure unavailable or subscription lapsed:** run the *Fallback deploy to GitHub Pages* workflow, or connect the repo to Cloudflare Pages (build command `hugo --minify`, output folder `public`).
