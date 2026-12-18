# Workflow & Approvals — Authoritative Entitlements and Enforcement

**Status:** Planning baseline derived from the approved price book (17 December 2026). Implementation, checkout and provider integration are not started.
**Source of truth:** `PRICING_AND_PACKAGES.md`. If the public pages or older notes conflict, update them to match this document and the price book; do not silently change a published limit.

## 1. Approved plan matrix

| Entitlement | Starter | Professional | Business | Enterprise |
|---|---:|---:|---:|---|
| Monthly list price | $12 | $29 | $59 | Custom written quote |
| Annual prepaid | $120 | $290 | $590 | Custom |
| Active members (owner included) | 3 | 10 | 25 | Explicit contract value |
| Active workflows | 5 | 20 | 50 | Explicit contract value |
| Successfully submitted requests per subscription billing period | 100 | 1,000 | 5,000 | Explicit contract value |
| Sequential approval stages per workflow | 1 | 3 | 5 | Explicit contract value |
| Workspaces per subscription | 1 | 1 | 1 | Explicit contract value |
| Workspace Admin role | No | Yes | Yes | Only if contracted and implemented |
| Trial | 14 days, Professional feature/limit set, no card, no auto-charge | Same trial behavior | Same trial behavior | By written agreement |

Annual subscription is prepaid at ten times the monthly list price for twelve months of access (16.67% less than twelve monthly payments). Prices are USD before applicable checkout taxes. Trial eligibility and repeat-trial rules require disclosure before activation. A trial must end without an automatic paid conversion; the user must actively subscribe.

## 2. Authoritative entitlement storage

- Keep a server-controlled entitlement definition for each plan and a subscription/workspace entitlement snapshot for the currently effective subscription.
- Suggested subscription fields: workspace, product key, plan key, status, billing interval, current period start/end, trial end, provider identifiers, entitlement snapshot, created/updated timestamps.
- Entitlement snapshot stores member cap, active workflow cap, successful submission quota, approval-stage cap and workspace cap; it must be written only by trusted subscription/admin operations.
- Browser/client input may request an action but may never supply or override the effective plan, quotas, subscription status, billing-period boundaries or actor identity.
- Enterprise uses individually configured values tied to a written agreement; never default it to Business limits.
- Provider events must be signature-verified, idempotent, logged safely and reconciled against the subscription record. Provider integration is not yet selected or authorized.

## 3. Counting rules and enforcement points

### Members
- Count active workspace members, including the owner, toward the cap.
- Pending invitations do not reserve seats.
- Revoked/removed members no longer consume seats, but authored requests, decisions and audit history remain.
- Invitation acceptance rechecks verified invited email, token validity, role authorization, subscription status and available seats inside one transaction. Concurrent acceptances must not exceed the cap.
- If full, acceptance fails safely; do not revoke or remove another user automatically.

### Workflows
- Count active workflows only. Deactivated/archived workflows free a slot for a new activation.
- Enforce activation server-side in a transaction. A workflow cannot be activated if it would exceed the plan.
- Each workflow's configured sequential stage count must fit its plan limit. Reject save/activation if over cap.
- Conditional branching, parallel approvals, delegated approvals, automated escalation and custom enterprise routing are not included unless separately specified and implemented.

### Submitted requests
- Count successful submissions within the exact subscription billing-period start/end timestamps, not a guessed calendar month or local timezone.
- Drafts, failed validation, cancelled-before-submit records and idempotent retry attempts do not count. A successful submit counts once; resubmitting a returned request should count as a new successful submission only if the final product UX records it as a new submission event—this rule must be explicitly implemented and tested.
- Use a transactional or database-backed quota check so simultaneous submissions cannot overrun the cap.
- Show usage and authoritative reset date to users; do not claim quota reset at local month start.

### Workspace
- One workspace per subscription for all listed tiers.
- Multi-workspace billing, workspace transfer and owner transfer are excluded from v1 unless later designed and approved.

## 4. At-limit, downgrade and subscription states

- At a limit, block only the action that would exceed it. Keep existing requests, decisions, attachments, history and safe read/export access available.
- Do not silently delete records, deactivate users, remove workflow stages, or charge unapproved overage fees.
- A downgrade takes effect on its approved effective date (recommended: next renewal boundary, subject to final billing terms). Preserve existing data and membership even if the workspace is temporarily above the new cap; prevent new member acceptance, workflow activation or request submission that would exceed the lower entitlement until usage is brought within limit.
- Do not automatically force a destructive configuration change to fit a lower stage limit. Existing submitted requests must retain the workflow version/configuration used when submitted; block creation or activation of over-limit new workflows and provide a guided owner action for future configurations.
- Subscription statuses and access rules (trialing, active, past_due, cancelled, expired, grace period, read-only state) remain to be approved with payment provider and legal terms. Do not invent billing grace periods or claim uninterrupted service.
- Trial inherits Professional entitlements for the 14-day period. Trial expiration stops trial-only new actions unless the user actively subscribes; preserve safe read/export access according to final policy and never charge automatically.
- Enterprise values are contract-specific; validate limits against the stored written entitlement configuration.

## 5. Required acceptance and security tests

- Starter, Professional and Business caps match the matrix in server/database enforcement, UI usage indicators, public plan details and pricing documents.
- Owner counts as one seat; pending invitation is not a seat; revocation frees seat.
- Concurrent invite acceptance and workflow activation cannot overshoot caps.
- Concurrent submissions cannot exceed the billing-period request quota.
- Drafts and failed validation do not count; duplicate/idempotent submit does not double count.
- Period boundaries are honored when billing cycles are not calendar months.
- A reached limit blocks only the over-limit action; existing read, audit, archive and authorized export paths remain available.
- Downgrade preserves data and users and prevents only new over-limit actions after the effective date.
- Trial expires without automatic charge or silent conversion.
- Browser tampering with plan, quota, status, period, workspace or actor is rejected.
- Enterprise never inherits unconfigured Business values.
- All denial paths return clear, privacy-safe messages and create no partial records.

## 6. Commercial items still open

- Payment provider selection, account approval, fee/payout/FX route and supported payment methods.
- Subscription creation, renewal, cancellation, failed payment, grace period, refund and access-after-cancellation rules.
- Tax and invoicing obligations; legal review for target countries.
- Trial eligibility, repeat trial prevention and end-of-trial access policy.
- Effective timing for upgrades/downgrades and proration/refund behavior.
- Final package feature gates and implementation acceptance tests.
- Customer-facing billing terms and policy alignment.

**No checkout, paid integration, payment credentials or customer billing data should be implemented until these items are approved.**
