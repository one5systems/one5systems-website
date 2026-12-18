# ONE5 Systems — Launch Pricing & Package Specification

**Status:** Recommended launch price book approved for product planning by the business owner on 17 December 2026. Prices are public list-price recommendations; checkout is not yet live.  
**Business:** ONE5 Systems; legal contracting entity and jurisdiction to be confirmed before customer accounts or payments open.  
**Commercial model:** Five independently subscribed SaaS products. No mandatory bundle.

## 1. Portfolio-wide commercial rules

- Currency: USD list prices. Any local-currency display or conversion is controlled by the eventual payment provider and shown before payment.
- Billing: monthly, or annual prepaid at the equivalent of 10 monthly payments (16.67% saving / two months free).
- Trial: 14 calendar days on Professional-level functionality, no payment card required. Trial ends without an automatic charge; the customer must actively choose a paid plan. Eligibility and repeat-trial rules must be disclosed before activation.
- No permanent free tier is currently planned.
- Setup fees, overage policies and non-Workflow product quotas are not yet confirmed; do not promise that they are zero or included.
- Workflow & Approvals uses the specific package quotas defined in Section 2. Its enforcement must preserve existing records and read access when a quota is reached.
- A quota is measured per product workspace unless the product section explicitly states per-agent billing.
- Helpdesk is billed per named support agent per month; minimum one paid agent. Customer/requester portal users are not paid agent seats.
- Plan changes, cancellation, renewal, access after cancellation and refund rules are not yet finalized. Publish the applicable terms and show them before checkout; do not imply a policy that has not been approved and implemented.
- Taxes: shown/calculated at checkout as required by the customer's location and payment-provider arrangement. Public list prices are before any checkout tax unless explicitly stated otherwise.
- No transaction fee is charged by ONE5 on the listed subscription prices. External payment processing, messaging, maps, email delivery or other third-party services must not be represented as included unless their cost and allowance are explicitly listed.
- Support: standard support through the published contact channel. Do not promise 24/7 coverage, guaranteed response times, or an SLA. Any enhanced enterprise service requires a separate written agreement.
- Enterprise: custom quotation only after capability and support requirements are reviewed. Do not advertise SSO, private cloud, dedicated infrastructure, custom integrations, data residency or SLA as included unless actually built and contracted.

## 2. Workflow & Approvals

**Billing unit:** per workspace/month.  
**Trial:** 14 days, Professional features.

| Plan | Monthly | Annual prepaid | Members | Active workflows | Requests submitted / billing month |
|---|---:|---:|---:|---:|---:|
| Starter | $12 | $120/year | 3 | 5 | 100 |
| Professional | $29 | $290/year | 10 | 20 | 1,000 |
| Business | $59 | $590/year | 25 | 50 | 5,000 |
| Enterprise | Custom | Custom | 25+ by agreement | Custom | Custom |

**Starter includes:** one workspace; purchase, expense, leave, document sign-off and general request types; request templates; single-stage approval; request queue; tasks; activity history; dashboard and standard reports.

**Professional adds:** up to three sequential approval stages; configurable form fields; due dates and reminders; CSV report export; expanded filters and reporting.

**Business adds:** up to five sequential approval stages; expanded audit history and reporting filters; higher limits. The defined Owner/Admin/Member roles and private-by-default request access remain the role model. Delegated approvals, custom permission matrices and parallel/conditional routing are excluded from v1.

**Enterprise:** negotiated user and volume limits, migration/onboarding only if separately scoped, and additional governance only where implemented.

**Implementation baseline:** Multi-user workspace membership, owner-managed invitations, requester/reviewer roles, private-by-default access control and multi-actor audit history are required from the first development release. This aligns the approved product scope with the published package model; no owner-only prototype is the implementation target.

## 3. Helpdesk & Support

**Billing unit:** per agent/month, as shown on the public pricing page. The detailed feature inclusions, agent definitions, capacity allowances and limits for each tier remain to be confirmed and published before subscriptions open.

**Excluded from launch pricing:** paid voice, SMS, WhatsApp, social messaging, AI usage charges and third-party channel costs unless a separate product add-on is later approved and priced. No AI feature should be promised by this price book.

## 4. Field Service Management

**Billing unit:** per workspace/month. The detailed feature inclusions, capacity allowances and limits for each tier remain to be confirmed and published before subscriptions open.

**Not included unless separately developed and costed:** route optimisation, live GPS tracking, offline mobile application, payment collection, SMS messaging, payroll, accounting and external map/API fees.

## 5. Inventory & Orders

**Billing unit:** per workspace/month. The detailed feature inclusions, capacity allowances and limits for each tier remain to be confirmed and published before subscriptions open.

**Not included unless separately developed and costed:** accounting, tax invoicing, ecommerce storefront, shipping carrier fees, warehouse automation hardware, advanced serial/batch traceability and external marketplace connector fees.

## 6. Booking & Appointments

**Billing unit:** per workspace/month. The detailed feature inclusions, capacity allowances and limits for each tier remain to be confirmed and published before subscriptions open.

**Not included unless separately developed and costed:** payment collection/deposits, SMS reminders, video meetings, marketing automation, waitlist automation and external calendar/SMS provider fees.

## 7. Entitlement and quota behavior

- The confirmed numerical entitlement model in this document applies to Workflow & Approvals only.
- Do not invent quotas, seats, capacity, feature gates, overage fees or add-on prices for Helpdesk, Field Service, Inventory & Orders or Booking & Appointments.
- Before those products open for subscription, publish their tier inclusions, measurable capacity allowances, enforcement behavior and any paid add-ons in both product documentation and the application.
- For Workflow & Approvals, enforce the defined package limits authoritatively on the server/database. At a limit, block only the new over-limit action and preserve existing records and safe read/export access.
- Never silently delete customer records or charge an unapproved overage.
- Any Enterprise limits must be recorded in the subscription entitlement record and written order.

## 8. Launch and payment readiness

- Display the approved list prices on the public website before product checkout is available.
- Build plan entitlements into each product's server-side authorization and quota enforcement; hiding a button is not sufficient.
- Store subscription state and provider identifiers securely; validate signed webhooks and make webhook processing idempotent.
- Never store raw card data.
- A payment provider is not yet contracted or approved. Paddle is a candidate worth applying to: its official Pakistan page markets merchant-of-record services to Pakistani businesses and its supported-country documentation lists broad global coverage. Approval, fees, payout currency, settlement route, product eligibility and contract terms must be confirmed before integration.
- Stripe's current global availability page does not list Pakistan as a supported merchant country; do not design the launch around a Pakistan Stripe account.
- Do not select Lemon Squeezy for a new implementation: its official migration notice says it stopped accepting new users on 16 November 2026 and plans to stop processing transactions on 31 March 2027.
- No payment provider decision, account approval or tax outcome is implied by this document.

## 9. Commercial assumptions to validate before launch

1. Estimate infrastructure, storage, email, monitoring and support costs for each quota.
2. Load-test quota enforcement and measure real resource consumption.
3. Confirm provider fees and payout costs, including FX conversion.
4. Review Pakistani business, income-tax and any applicable sales-tax obligations with a qualified accountant.
5. Obtain legal review of subscription, refund, renewal and consumer-law terms for target markets.
6. Reassess list prices after first 10–20 paying customers or meaningful usage data; do not change existing prepaid annual terms retroactively.

## 10. Competitor reference points (research snapshot: 17 December 2026)

These are market reference points, not claims of feature parity:
- SimplyBook.me publishes Basic at $13.90/month, Standard at $29.90/month and Premium at $59.90/month on monthly billing.
- Zoho Inventory lists Standard at $29, Premium at $79, Plus at $129 and Enterprise at $249 per organisation/month on annual billing.
- Jobber lists Core from $29/month, Connect from $99/month and Grow from $149/month on annual billing for its one-user view; team size changes pricing.
- Calendly lists Standard at $10/seat/month and Teams at $16/seat/month on annual billing.
- Freshdesk lists Growth at $19, Pro at $55 and Enterprise at $89 per agent/month billed annually.

Sources:
- https://simplybook.me/en/pricing
- https://www.zoho.com/us/inventory/pricing/
- https://www.getjobber.com/pricing/
- https://calendly.com/pricing/
- https://www.freshworks.com/freshdesk/pricing/
- https://www.paddle.com/billing/pakistan
- https://www.paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle
- https://stripe.com/global
- https://docs.lemonsqueezy.com/migration

**Document control:** This price book is the source of truth for approved list prices and the confirmed Workflow & Approvals entitlement model. The other four products' detailed package entitlements remain intentionally unspecified until approved. Any future change must be reflected in this document, the public pricing page, product-specific plan disclosures, billing implementation, tests and applicable legal terms.
