---
title: "Deploying this blog on Azure Static Web Apps"
date: 2026-12-20
draft: false
tags: ["azure", "static-web-apps", "github-actions", "hugo"]
summary: "How this blog goes from a Markdown file to a live HTTPS site with Hugo, GitHub Actions and Azure Static Web Apps."
---
This is the first post of my Azure Journey: how this very blog is deployed.

## Goals

- Almost no maintenance ("set and forget").
- No server or database to patch.
- Portable: the content must not be locked to one provider.
- Free to run, and a real Azure resource I can learn from.

## The design

A static site generator turns Markdown into plain HTML. Azure Static Web Apps serves those files from a global CDN with free HTTPS.

```text
Markdown post  ->  git push  ->  GitHub Actions  ->  Hugo build  ->  Azure Static Web Apps  ->  readers
   (laptop)         (GitHub)      (CI runner)        (public/)         (CDN + HTTPS)
```

I chose **Hugo** because it is a single binary and builds in milliseconds, and the **PaperMod** theme because it is clean and fast.

## The pipeline

1. I write a post as a `.md` file and preview it locally with `hugo server`.
2. `git push` to the `main` branch of my GitHub repository.
3. A GitHub Actions workflow installs Hugo, runs `hugo --minify`, and uploads the `public/` folder to Azure.
4. Azure Static Web Apps publishes the files worldwide. Pull requests get their own preview URL.

The workflow authenticates with a **deployment token** that I store as a GitHub Actions secret. It is never committed to the repository.

## Setting it up in Azure

- Resource group: `rg-blog-prod`.
- Resource: a Static Web App on the **Free** plan.
- Deployment source: **Other**, because I bring my own workflow file instead of letting the portal generate one.
- The deployment token goes into the repo secret `AZURE_STATIC_WEB_APPS_API_TOKEN`.

## Security choices

A static site has no backend to attack, so the risk moves to accounts and configuration:

- 2FA on GitHub, Azure and my DNS and domain accounts.
- Security headers (CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`) defined in `staticwebapp.config.json`.
- Dependabot keeps the GitHub Actions versions up to date.
- No secrets, IDs or personal data in posts or in the repository.

## Portability

The source is just Markdown in Git. If I ever need to leave Azure (for example when my student subscription ends), a second workflow in the repo can publish the same site to GitHub Pages, and Cloudflare Pages would work the same way.

## What's next

- Add a custom domain with DNS at Cloudflare.
- Write about the AZ-104 topics as I study them.
- Add a project write-up to the Projects section.
