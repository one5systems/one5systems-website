# ONE5 Systems — Corporate Website

The official marketing website for ONE5 Systems and its five independent SaaS products.

## Project

- **Live preview:** https://one5systems-website.vercel.app
- **Repository:** https://github.com/one5systems/one5systems-website
- **Hosting:** Vercel Hobby
- **Source branch:** `main`
- **Email:** operations@one5systems.com
- **Telephone:** +92 333 8211011
- **WhatsApp:** +92 312 8211011

## Technology

A lightweight static website built with semantic HTML and CSS. No database, application server, build step, or environment variables are required.

- `index.html` — corporate landing page
- `products.html` and `products/` — product catalogue and individual product pages
- `pricing.html` — subscription framework and pricing overview
- `pricing/` — 15 individual Starter, Professional and Business plan-detail pages across the five products
- `solutions.html`, `about.html`, `resources.html`, `contact.html`, `faq.html`
- `customer-support.html`, `subscription-billing.html`, and `cookie-policy.html` — pre-launch customer and policy information
- `privacy.html` and `terms.html` — pre-launch legal information requiring final review before commercial launch
- `styles.css` — visual system and responsive layouts
- `assets/one5-logo.webp` — original full ONE5 Systems logo for the header and footer
- `assets/one5-favicon.webp` — square ONE5 brand mark used as the browser favicon
- `404.html` — branded not-found page
- `robots.txt` and `sitemap.xml` — crawler discovery
- `vercel.json` — baseline security headers
- `WEBSITE_DOCUMENTATION.md` — detailed project documentation

## Product roadmap

1. Workflow & Approvals — first in development.
2. Helpdesk & Support Ticket Management — coming soon.
3. Field Service Management — coming soon.
4. Inventory & Orders — coming soon.
5. Booking & Appointments — coming soon.

Each product is intended to be an independent offering, developed sequentially.

## Commercial status

- Approved public list prices and annual totals are published on `pricing.html`; every plan card links to its individual detail page.
- Workflow & Approvals detail pages disclose the defined package entitlements. The other four product plan pages distinguish proposed product scope from tier-specific allowances that remain unconfirmed.
- Workflow & Approvals has a defined package entitlement model in `PRICING_AND_PACKAGES.md`.
- Detailed feature inclusions and capacity allowances for the other four products remain to be confirmed and will be published before subscriptions open.
- The website is informational only: customer accounts, checkout and paid subscriptions are not open.
- No product should be described as generally available until it has actually launched.

## Local preview

Open `index.html` in a browser, or serve the repository with any static file server. No package installation is required.

## Deployment

The repository is connected to Vercel. Commits to `main` are intended to trigger deployments automatically. Verify the deployment in the ONE5 Systems Vercel account before treating a commit as live.

## Launch notes

The current Vercel address is a temporary preview address. Before a custom-domain launch, update the canonical URL, Open Graph URL, sitemap location and robots sitemap reference to the approved domain. Do not purchase or connect a domain until explicitly approved.

See [WEBSITE_DOCUMENTATION.md](WEBSITE_DOCUMENTATION.md) for full implementation details and the final acceptance checklist.
