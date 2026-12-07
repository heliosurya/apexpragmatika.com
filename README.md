# Apex Pragmatika

> Fractional CMO (Build · Operate · Transfer) & Growth Transformation — powered by Surya Narayanan.

**Live site:** https://apexpragmatika.com/
**Mirror:** https://heliosurya.github.io/

This repository publishes the public website for [Apex Pragmatika](https://apexpragmatika.com), the fractional CMO practice built for business owners and second-generation entrepreneurs who measure success in multi-decade cash flow and EBITDA.

## What's inside

Multi-page static site (one folder per route, each with its own `index.html`):

- **Home** (`index.html`) — BOT model, founder pedigree, engagement paths, direct answers
- **Fractional CMO Services** (`fractional-cmo-services/`)
- **Corporate Training & Startup Workshops** (`corporate-training-startup-workshops/`)
- **Book Free Consultation** (`book-free-consultation/`)
- **Free Marketing Tools** (`free-marketing-tools/`)
- **Insights** (`insights/`)
- **Privacy Policy / Terms** (`apex-privacy-policy.html`, `apex-terms-of-service.html`)

Canonical URLs all point to `https://www.apexpragmatika.com/...`; `www` redirects to the apex domain.

## How it's hosted — read this before deploying

There are **two** GitHub Pages repos for this site. They must stay in sync:

| Repo | Serves | Custom domain |
|---|---|---|
| `heliosurya/apexpragmatika.com` (this repo) | `apexpragmatika.com` | Yes — via `CNAME` at root |
| `heliosurya/heliosurya.github.io` | `heliosurya.github.io` | No |

**Deploy rule:** every content change must land in **both** repos, or the live domain will show an older build. (This happened on 2026-12-02: the v3 multi-page deploy went only to `heliosurya.github.io`, so `apexpragmatika.com` kept serving the 2026-11-29 build until it was re-synced.)

- **Repo:** `heliosurya/apexpragmatika.com` (GitHub Pages site repo)
- **Custom domain:** `apexpragmatika.com` (via `CNAME` at repo root)
- **Pages source:** `main` branch, root directory
- **Source of new builds:** `heliosurya/heliosurya.github.io` (local: `C:\Users\sunny\pkg-deploy-heliosurya`)
- **This repo's local checkout:** `C:\Users\sunny\Work\apexpragmatika-website`
- **To mirror:** copy the HTML folders from the source checkout into this repo, keep `CNAME`, `apex-privacy-policy.html`, and `apex-terms-of-service.html`, then commit and push `main`. No build step.

## Notes

- Pure static HTML/CSS/JS — no backend, nothing persisted to a server.
- Email: `surya@apexpragmatika.com`. Do not touch `apexpragmatika.substack.com` references.
