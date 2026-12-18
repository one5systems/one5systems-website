# ONE5 Systems Website Documentation

## Project overview

The ONE5 Systems website is the public marketing site for the ONE5 Systems product family.

**Tagline:** ONE COMPANY. FIVE PRODUCTS. GLOBAL REACH.

The site introduces the company, explains its product direction, presents the five planned SaaS products, communicates the staged roadmap, and provides a contact route.

## Product portfolio

The company plans five independent products:

1. **Workflow & Approvals** — the first product planned for development.
2. **Helpdesk & Support Ticket Management** — coming soon.
3. **Field Service Management** — coming soon.
4. **Inventory & Orders** — coming soon.
5. **Booking & Appointments** — coming soon.

The products are intended to be developed and released one at a time. Work on the next product is not to begin until the first product has achieved a sale.

## Website technology

- Static HTML for page structure.
- CSS for layout, visual design, responsive behavior, and product illustrations.
- Google Fonts: DM Sans and Space Grotesk.
- No application database or server-side runtime is required for the current marketing website.
- No environment variables are currently required.

## Repository structure

```text
one5systems-website/
├── assets/
│   ├── one5-logo.webp
│   └── one5-favicon.webp
├── index.html
├── products.html
├── pricing.html
├── pricing/ (15 individual product/plan detail pages)
├── solutions.html
├── about.html
├── resources.html
├── contact.html
├── customer-support.html
├── subscription-billing.html
├── cookie-policy.html
├── faq.html
├── privacy.html
├── terms.html
├── products/
│   ├── workflow-approvals.html
│   ├── helpdesk-support.html
│   ├── field-service.html
│   ├── inventory-orders.html
│   └── booking-appointments.html
├── styles.css
├── 404.html
├── favicon.svg  (legacy file; not referenced by the page)
├── robots.txt
├── sitemap.xml
├── vercel.json
├── README.md
└── WEBSITE_DOCUMENTATION.md
```

## Visual direction

The current design uses an editorial, expressive visual style with:

- Warm off-white page background.
- Electric blue, acid lime, coral, and lavender accents.
- Large typographic headlines and modular content sections.
- A hero composition representing the five-product ecosystem.
- Individual CSS illustrations for the product cards.
- Responsive layouts for smaller screens.
- Reduced-motion handling for visitors who request reduced animation.
- Visible keyboard focus states and a skip-to-content link.
- A branded 404 page for unknown routes.

## Product detail pages

Each of the five products has a dedicated detail page under `products/`. Pages describe the intended product direction and clearly label products that are not yet available. The primary navigation, including the Home link, is consistent across the product pages.

## Pricing plan detail pages

The pricing overview contains 15 package cards: Starter, Professional and Business for each of the five independent products. Every card links to a dedicated static page under `pricing/`. Each page presents monthly and annual pricing, the billing unit, plan-specific inclusions or the current definition status, usage/limit information where confirmed, exclusions and an enquiry route. Workflow & Approvals has defined package entitlements. For Helpdesk & Support, Field Service Management, Inventory & Orders, and Booking & Appointments, feature allocations and capacity limits remain unconfirmed and are explicitly labelled as such; proposed product-level scope is not presented as a confirmed tier entitlement.



## Solutions and resources

The Solutions page describes five operational problem areas mapped to the independent product portfolio: internal requests and approvals, customer support, field service, inventory and orders, and appointments. It includes illustrative examples for professional services, retail and online services, installation and maintenance, inventory-led businesses, and time-based services. These are use-case examples, not customer case studies, testimonials, measured outcomes, or claims of deployed results.

The Resources page includes practical, product-independent planning guides covering:
- Mapping a workflow before automating it.
- Establishing a consistent customer support process.
- Preparing a reliable field service visit.
- Improving inventory record discipline.
- Reducing appointment scheduling friction.
- Evaluating business software before purchase.

Each guide links to the relevant product information where appropriate. Product-specific help documentation will be added as each product approaches release. The pages distinguish current guidance from future product functionality and do not imply that unreleased features are available.


## Company and FAQ content

The About page explains the company's purpose, independent-product philosophy, operating principles, five-product vision and staged development approach. It avoids publishing unverified corporate details such as a registered address, founding date, customer count or customer results.

The FAQ page groups current answers into company information, products and roadmap, pricing and subscriptions, and support/security/account access. It distinguishes planned commercial terms from confirmed availability, makes clear that the marketing site does not currently offer customer sign-in or checkout, and directs visitors to the relevant policy and information pages. Product-specific privacy and security details must be reviewed and published before customer business data is collected.

## Customer and policy information

The website includes separate information pages for customer support, subscription and billing expectations, and cookies. General enquiries can be made through the published email, telephone and WhatsApp channels; dedicated product support, live chat, guaranteed response times and a support SLA have not been launched. Public list prices and annual totals have been approved for launch planning. Workflow & Approvals has a defined package entitlement model; detailed feature inclusions and capacity allowances for the other four products will be published before subscriptions open. These pages describe the current pre-launch state and do not represent an active checkout or paid subscription. Privacy, cookie and subscription information describe the current pre-launch website. Terms and Privacy require final legal review and confirmation of the contracting entity, address, jurisdiction, providers, product data practices and commercial terms before customer accounts or payments open.

## Main page sections

1. Navigation and brand identity.
2. Hero statement and five-product visual.
3. Company manifesto.
4. Product family overview.
5. Company principles.
6. Staged product roadmap.
7. Contact section and footer.

## Source control

- GitHub account: `one5systems`
- Repository: https://github.com/one5systems/one5systems-website
- Production source branch: `main`

Changes pushed to `main` are intended to trigger the connected Vercel deployment automatically.

## Hosting

- Hosting platform: Vercel
- Project: `one5systems-website`
- Intended public URL: https://one5systems-website.vercel.app
- Plan: Vercel Hobby

The public URL is the configured deployment address. Confirm the latest deployment status in the ONE5 Systems Vercel account before treating a specific commit as live.

## Backend and database

The marketing website is static and does not currently need Supabase. A separate Supabase project should be created when the first SaaS application, Workflow & Approvals, requires backend services.

## Search, sharing and browser metadata

- Descriptive page title and meta description on public content pages.
- Individual plan-detail pages are included in the XML sitemap.
- Canonical URL currently points to the Vercel preview domain and must be changed when a custom domain is selected.
- Open Graph and X/Twitter summary metadata.
- PNG/WebP-compatible favicon reference using `assets/one5-favicon.webp`.
- Original full logo artwork in `assets/one5-logo.webp`, used in the header and footer; the supplied white background is retained.
- `robots.txt` and an XML sitemap, both currently referencing the Vercel preview domain.
- Baseline Vercel response headers: content-type sniffing protection, clickjacking protection, referrer policy, and disabled camera/microphone/location permissions.

## Final acceptance checklist

- Confirm the latest production deployment and verify all public routes return the expected page.
- Test responsive layouts at desktop, tablet and narrow mobile widths.
- Complete keyboard-only navigation and screen-reader review.
- Verify contact forms and all external contact links in a real browser.
- Confirm legal contracting entity, registered/business address and governing jurisdiction before commercial launch.
- Update canonical URLs, Open Graph URLs, sitemap and robots sitemap reference only after a custom domain is approved.
- Confirm no product is described as available before its release and no unapproved feature allowance, usage limit, SLA or billing policy is promised.

## Accessibility

- Semantic page landmarks and a labelled primary navigation.
- Skip-to-content link.
- Visible keyboard focus treatment.
- Responsive layouts and reduced-motion support.
- Manual keyboard and screen-reader review remains part of final acceptance.

## Contact

Public contact details:
- Email: operations@one5systems.com
- Telephone: +92 333 8211011
- WhatsApp: +92 312 8211011

## Operating principles

- Keep ONE5 Systems infrastructure and credentials separate from all Dispatch Foundry projects.
- Prefer free tiers and existing included capabilities where practical.
- Do not add paid services without a clear requirement and approval.
- Do not put credentials, API keys, or other secrets in source control.
- Keep the five products independent; do not turn the portfolio into one combined application.
- Build and validate one product at a time.

## Current status and verification checklist

- [x] Static website source committed to the `main` branch.
- [x] Website documentation added to the repository.
- [ ] Confirm the latest Vercel deployment is successful in the ONE5 Systems Vercel account.
- [ ] Review the live site on desktop, tablet and mobile.
- [ ] Test all navigation, email links, keyboard focus and skip link.
- [ ] Confirm the logo, favicon and all visual assets load correctly.
- [ ] Validate metadata, robots.txt, sitemap.xml and security response headers.
- [ ] Review accessibility with keyboard-only navigation and a screen reader.
- [ ] Replace the temporary Vercel canonical, sitemap and robots URLs after a domain is selected.

This document describes the website implementation and intended deployment configuration. Update it when the source structure, product lineup, hosting configuration, or public URL changes.

## Technical source audit — 17 December 2026

The following source-level checks were completed against the GitHub `main` branch:

- All 18 indexable HTML pages have a page title, meta description, canonical URL, Open Graph title/description/URL, and X/Twitter summary metadata.
- The homepage and all 17 secondary pages include a Home navigation link, including the five product detail pages.
- The five homepage product cards now link to their corresponding dedicated product detail pages rather than opening pre-filled email drafts.
- Local navigation, stylesheet, favicon and logo references were reviewed against the repository file structure; no missing local target was identified in the reviewed pages.
- The XML sitemap lists the 18 intended public pages, including the five product detail pages and the customer information pages. The 404 page is correctly excluded.
- `robots.txt` points to the current Vercel preview sitemap. Canonical URLs and social-sharing URLs remain on the preview domain until a custom domain is selected.
- Responsive breakpoints, keyboard focus styling, skip links, semantic landmarks and reduced-motion rules are present in the source CSS/HTML.
- The public contact details were checked for consistency. The private account-registration Gmail address was not found in the public HTML pages reviewed.

**Not yet independently verified:** the latest Vercel deployment status and live HTTP response headers, actual visual rendering at desktop/tablet/mobile widths, keyboard-only and screen-reader behavior, and real-device image/font loading. The Vercel dashboard must be checked while signed in to the separate ONE5 Systems account. A live URL fetch from this audit environment was unavailable, so this document does not claim that the latest commits are already deployed.

Privacy and Terms remain pre-launch legal drafts and still require review before commercial launch or collection of customer data.


## Final error-page QA

- The custom `404.html` page uses the approved WebP favicon asset.
- The 404 page includes `noindex,follow` so it is not indexed as a standard content page.
- The 404 page remains excluded from the XML sitemap.


## Expanded product blueprints

The five dedicated product pages now include detailed proposed product scope covering purpose, modules, feature descriptions, representative workflows, administration and trust controls, intended users, and possible future extensions.

- **Workflow & Approvals:** purchase requests, expense approvals, leave requests, document sign-offs and configurable general business requests; workflow builder, forms, dashboard, approvals, tasks, templates, activity history, reporting and settings. Initial direction is single-owner, with multi-user roles considered as a staged extension.
- **Helpdesk & Support:** ticket intake, inbox, ticket workspace, queues, assignment, priorities, service targets, customer records, knowledge base, templates, escalation, automation, reporting and administration.
- **Field Service Management:** customer/site records, work orders, scheduling and dispatch, technician workspace, job status, checklists, job evidence, materials, time records and operational reporting.
- **Inventory & Orders:** product catalogue, locations, stock ledger, purchasing, sales orders, reservations, fulfilment, returns, replenishment, barcode possibilities, reporting and stock controls.
- **Booking & Appointments:** public booking pages, service catalogue, availability, calendars, staff/resources, customer booking journey, booking rules, reminders, cancellations, waitlists, possible payments, attendance and utilisation reporting.

All detailed feature lists are explicitly presented as proposed direction, not live functionality, confirmed launch commitments, or plan entitlements. Future enhancements are subject to customer demand, security, reliability, implementation complexity and operating cost. The five products remain independent offerings, not a required bundle.


## Functional specification documents

A `specifications/` directory now contains a specification index and one detailed Markdown functional baseline per product:

- `specifications/README.md`
- `specifications/workflow-approvals-functional-spec.md`
- `specifications/helpdesk-support-functional-spec.md`
- `specifications/field-service-functional-spec.md`
- `specifications/inventory-orders-functional-spec.md`
- `specifications/booking-appointments-functional-spec.md`

Each product detail page links to its matching specification. The documents cover proposed navigation/screens, data fields, lifecycle statuses, user actions, role/permission models, notification events, reports, security and reliability requirements, acceptance criteria and exclusions. They remain planning baselines and must be validated before implementation.


## Shared SaaS architecture baseline

The repository now includes [ARCHITECTURE.md](ARCHITECTURE.md), a proposed shared engineering baseline for all five independent products. It covers product isolation and deployment, authentication/workspaces, database migrations and integrity, RLS authorization, file storage, notifications, business audit history, diagnostic logs, security, backups and recovery, separate subscriptions and entitlements, accessibility, testing, deployment/release practices, cost controls, product data boundaries, unresolved decisions, and the staged implementation sequence.

The architecture is a planning document, not evidence that these controls or services have been implemented. Review and approve it alongside the product functional specifications before creating the first product's dedicated infrastructure.


## Technical decision register

The repository includes [DECISION_REGISTER.md](DECISION_REGISTER.md), a proposed technical decision register covering the application stack, backend, product isolation, initial workspace model, authentication, MFA, authorization, file uploads, notifications, audit history, backups, billing, support commitments, hosting region, testing/release quality, data retention, and legal/privacy readiness. It separates recommendations from open owner decisions and identifies the approval gates before the first product's implementation.


## Workflow & Approvals implementation blueprint

The repository now includes [specifications/workflow-approvals-implementation-blueprint.md](specifications/workflow-approvals-implementation-blueprint.md). This planning document translates the first product's functional scope into a screen build order, request form fields, proposed database entities, status lifecycle, owner-only permission matrix, security requirements, notification plan, test strategy, incremental development phases, and unresolved approval decisions. It does not indicate that the product or its infrastructure has been built.


## Workflow & Approvals database design and migration plan

The repository now includes [specifications/workflow-approvals-database-design.md](specifications/workflow-approvals-database-design.md), a proposed PostgreSQL/Supabase schema and migration plan for the first product. It outlines core tables and relationships, typed request data, constraints and indexes, RLS/authorization requirements, request lifecycle, migration order, test/acceptance matrix, rollback and recovery safeguards, and decisions still requiring approval. It is a design proposal only; no Supabase project or migration has been created or applied.


## Workflow & Approvals MVP decision and setup checklist

[specifications/workflow-approvals-mvp-setup-checklist.md](specifications/workflow-approvals-mvp-setup-checklist.md) records the approved planning baseline for the first product: owner-only private workspace, five request types, one-step review, core tasks/templates/history, product-isolated infrastructure, RLS and test requirements, lifecycle rules, and a staged build checklist. Approval of the baseline does not itself authorize creating repositories, cloud projects, services, or application code; those remain explicit execution gates.
