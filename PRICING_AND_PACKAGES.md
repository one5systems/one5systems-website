# ONE5 Systems — Launch Pricing & Package Specification

**Status:** Recommended launch price book approved for product planning by the business owner on 17 December 2026. Prices are public list-price recommendations; checkout is not yet live.  
**Business:** ONE5 Systems, Pakistan-based sole proprietorship; customers worldwide.  
**Commercial model:** Five independently subscribed SaaS products. No mandatory bundle.

## 1. Portfolio-wide commercial rules

- Currency: USD list prices. Any local-currency display or conversion is controlled by the eventual payment provider and shown before payment.
- Billing: monthly, or annual prepaid at the equivalent of 10 monthly payments (16.67% saving / two months free).
- Trial: 14 calendar days on Professional-level functionality, no payment card required, one trial per business/workspace per product. Trial ends without an automatic charge; the customer must actively choose a paid plan.
- No permanent free tier at launch.
- No setup fee for standard self-service subscriptions.
- No platform overage charges at launch. Product quotas are hard limits per subscription billing cycle. Show usage and warnings in-product; at 100%, prevent new quota-consuming actions while preserving read access and existing records. Offer upgrade or wait for the next cycle.
- A quota is measured per product workspace unless the product section explicitly states per-agent billing.
- Helpdesk is billed per named support agent per month; minimum one paid agent. Customer/requester portal users are not paid agent seats.
- Plan changes: upgrades take effect immediately with any applicable prorated charge shown before confirmation; downgrades take effect at the next renewal. Final billing-provider behavior must be tested before checkout launch.
- Cancellation: monthly plans can be cancelled before the next renewal and remain accessible through the paid period. Annual plans can be set not to renew and remain accessible through the prepaid term.
- Refunds: no prorated refund for unused time or a voluntary cancellation, except where required by applicable law, a duplicate charge, or a verified billing error. The final terms must be legally reviewed for applicable consumer rights.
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

**Business adds:** up to five sequential approval stages; advanced role/permission controls; approval delegation only if implemented and tested; advanced audit/report filters; higher limits.

**Enterprise:** negotiated user and volume limits, migration/onboarding only if separately scoped, and additional governance only where implemented.

**Important implementation change:** the earlier owner-only MVP blueprint is not sufficient for these packages. Before commercial launch, build multi-user workspace membership, invitations, requester/reviewer roles, secure access control, and multi-actor audit history. The first internal prototype may remain owner-only, but it must not be sold as a multi-user paid product.

## 3. Helpdesk & Support

**Billing unit:** per named agent/month. One agent minimum. Requesters/customers using the portal do not consume agent seats.

| Plan | Monthly per agent | Annual per agent | Monthly ticket allowance / workspace | Shared inboxes |
|---|---:|---:|---:|---:|
| Starter | $15 | $150/year | 500 | 1 |
| Professional | $39 | $390/year | 3,000 | 5 |
| Business | $69 | $690/year | 10,000 | 15 |
| Enterprise | Custom | Custom | Custom | Custom |

**Starter includes:** email and web-form ticket intake; shared inbox; ticket assignment and status lifecycle; customer/contact records; basic canned responses; standard ticket reports; one knowledge base.

**Professional adds:** customer portal; automation rules; SLA timers and business hours; custom ticket fields; advanced reports; multiple inboxes.

**Business adds:** advanced routing and queues; custom agent roles; audit history; advanced automation; multi-brand support only if implemented; higher ticket and inbox limits.

**Excluded from launch pricing:** paid voice, SMS, WhatsApp, social messaging, AI usage charges and third-party channel costs unless a separate product add-on is later approved and priced. No AI feature should be promised by this price book.

## 4. Field Service Management

**Billing unit:** per workspace/month. Technician seats and work orders are capped by plan.

| Plan | Monthly | Annual prepaid | Technicians | Work orders / billing month | Locations |
|---|---:|---:|---:|---:|---:|
| Starter | $19 | $190/year | 1 | 100 | 1 |
| Professional | $49 | $490/year | 5 | 500 | 3 |
| Business | $99 | $990/year | 15 | 2,000 | 10 |
| Enterprise | Custom | Custom | Custom | Custom | Custom |

**Starter includes:** customer and service-site records; work order creation; basic job calendar; technician assignment; work order statuses; notes and standard activity history.

**Professional adds:** dispatch board; technician schedules; job checklists; recurring work orders; customer and site history; operational reports.

**Business adds:** asset/service history; parts usage records; multi-location coordination; team permissions; advanced scheduling and reports.

**Not included unless separately developed and costed:** route optimisation, live GPS tracking, offline mobile application, payment collection, SMS messaging, payroll, accounting and external map/API fees.

## 5. Inventory & Orders

**Billing unit:** per workspace/month. Users, locations, SKUs and order volume are capped.

| Plan | Monthly | Annual prepaid | Users | Locations | Orders / billing month | Active SKUs |
|---|---:|---:|---:|---:|---:|---:|
| Starter | $19 | $190/year | 2 | 1 | 500 | 1,000 |
| Professional | $49 | $490/year | 5 | 3 | 2,000 | 5,000 |
| Business | $99 | $990/year | 10 | 5 | 7,500 | 20,000 |
| Enterprise | Custom | Custom | Custom | Custom | Custom | Custom |

**Starter includes:** product catalogue; stock-on-hand; stock movement ledger; basic purchase and sales orders; low-stock thresholds and alerts; standard reports.

**Professional adds:** multi-location transfers; supplier records; CSV import/export; reorder controls; expanded order and stock reporting.

**Business adds:** advanced permissions; audit history; bulk stock operations; expanded inventory reports; higher product, user, location and order limits.

**Not included unless separately developed and costed:** accounting, tax invoicing, ecommerce storefront, shipping carrier fees, warehouse automation hardware, advanced serial/batch traceability and external marketplace connector fees.

## 6. Booking & Appointments

**Billing unit:** per workspace/month. Staff, locations and bookings are capped.

| Plan | Monthly | Annual prepaid | Staff / providers | Bookings / billing month | Locations |
|---|---:|---:|---:|---:|---:|
| Starter | $9 | $90/year | 1 | 100 | 1 |
| Professional | $19 | $190/year | 5 | 500 | 3 |
| Business | $39 | $390/year | 15 | 2,000 | 5 |
| Enterprise | Custom | Custom | Custom | Custom | Custom |

**Starter includes:** public booking page; service catalogue; staff availability; appointment creation and management; customer records; basic calendar and reports.

**Professional adds:** team calendars; configurable cancellation and rescheduling rules; automated email confirmations/reminders where email delivery is configured; multiple locations; expanded reports.

**Business adds:** advanced scheduling and resource management; staff permissions; multi-location oversight; appointment history and advanced reports.

**Not included unless separately developed and costed:** payment collection/deposits, SMS reminders, video meetings, marketing automation, waitlist automation and external calendar/SMS provider fees.

## 7. Entitlement and quota behavior

- Usage counters reset at the start of each subscription billing cycle, not necessarily on the first day of a calendar month.
- The product must show current usage, included allowance, reset date and a warning before the limit is reached.
- At 80% usage, show a non-blocking warning. At 100%, block new quota-consuming actions, preserve all existing records and allow read/export access where safe.
- Never silently delete records or charge an overage.
- Upgrade screens must show the new price, billing period, proration and effective date before confirmation.
- Seat increases for Helpdesk are billed at the published per-agent price. Other products require an upgrade when their included seat limit is reached; no unlisted seat add-on at launch.
- Enterprise custom limits must be recorded in the subscription entitlement record and written order.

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

**Document control:** This price book is the source of truth for product scope, entitlements and website pricing. Any change must be reflected in this document, the public pricing page, product-specific plan disclosures, billing implementation, tests and applicable legal terms.
