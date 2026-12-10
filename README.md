# Forivon Sanitation & Environmental Services

Website for Forivon, a waste collection and environmental sanitation company based at 13 Wolfberry Street, Achimota, Accra, Ghana.

Live site: https://forivon.com (once DNS and GitHub Pages are configured)

## Overview

A static, single-page website (plain HTML, CSS and a small amount of JavaScript, with no build step). It covers services, the GH¢50 per bin lift special rate, collection schedule, areas served, FAQ and a quote form that sends the customer's details to WhatsApp.

## Structure

| Path | Purpose |
|---|---|
| `index.html` | The whole site: markup, styles, scripts and JSON-LD structured data |
| `img/` | Logo, favicon, hero photo, service photos and the flyer |
| `404.html` | Not-found page |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `llms.txt` | Plain-text business summary for AI assistants |
| `CNAME` | Custom domain for GitHub Pages (`forivon.com`) |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages

1. Go to **Settings → Pages**.
2. Set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Under **Custom domain**, confirm `forivon.com` and tick **Enforce HTTPS** once DNS verifies.

DNS records (set to *DNS only* if the domain is on Cloudflare):

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `atoforivongh.github.io` |

## Updating content

Business details (phone numbers, prices, areas, schedule) appear in several places. When one changes, update all of these:

- the visible text in `index.html`
- the two JSON-LD blocks at the top of `index.html`
- `llms.txt`

## Contact

Phone / WhatsApp: 053 727 5176 · 059 643 6305 · forivongh@gmail.com
