# Workflow & Approvals — Final Readiness and Execution Gate

**Status:** Planning baseline consolidated; implementation and launch remain gated  
**Product:** ONE5 Systems Workflow & Approvals (Product 01)  
**Last reviewed:** 18 December 2026  
**Purpose:** Separate owner-approved product decisions from technical recommendations, verification work, and launch obligations. This document is not permission to create infrastructure, spend money, deploy, or onboard customers.

## 1. Approved planning baseline

These are the current approved product decisions and should be treated as the working scope unless the owner changes them:

- Workflow & Approvals is ONE5 Systems' first SaaS product; validate its first sale before starting the next product.
- Multi-user functionality is included in the first development release.
- One private workspace per subscription; dedicated product repository, Vercel project, Supabase project and database. No shared customer database with other ONE5 products.
- Five initial request categories: Purchase Requests, Expense Approvals, Leave Requests, Document Sign-offs (not legally binding e-signature), and General Business Requests.
- Sequential approval stages only. Starter permits 1 stage, Professional 3, Business 5. Conditional, parallel, delegated and automatic escalation workflows are out of v1 scope.
- Core experience: Dashboard, My Requests, Approval Queue, Tasks, Templates, Workflow Builder, Activity History, Reports and Settings.
- Private-by-default access: Owner may access workspace requests; Members see their own requests; assigned approvers see requests relevant to their active stage. Workspace Admin manages workspace configuration/members but receives no blanket access to private request contents. Admin role alone does not confer approval authority.
- Request lifecycle includes draft, submit, review, approve/reject/return with required reasons for rejection/return, requester correction/resubmission, and retained decision/activity history. In-flight cancellation and terminal archival follow the functional spec.
- Invitation baseline: authorized owner/admin invites by email; one-time neutral link valid 7 days; invited email must be verified and explicitly accept; acceptance rechecks token and seat capacity; resend rotates token; revoke/expiry/status supported.
- Approved Workflow & Approvals price book (USD, before tax): Starter $12/month, Professional $29/month, Business $59/month; annual prepay is 10× monthly price; proposed Professional trial is 14 days, no card and no automatic paid conversion. Checkout is not enabled.
- Approved tier limits:
  - Starter: 3 active members including owner; 5 active workflows; 100 successfully submitted requests per billing cycle; 1 approval stage.
  - Professional: 10 active members; 20 active workflows; 1,000 successfully submitted requests per billing cycle; 3 stages.
  - Business: 25 active members; 50 active workflows; 5,000 successfully submitted requests per billing cycle; 5 stages.
  - One workspace per subscription. Owner counts as a seat; pending invites do not; revoked members free a seat. Deactivated workflows free an active-workflow slot while historic requests remain. Drafts, failed validation and duplicate retries do not count as submitted requests.
  - Limits block new over-limit actions only. Preserve existing data/history; downgrades must not silently delete data or revoke members.
- No payment integration, checkout, subscription activation or paid customer onboarding until billing and launch decisions are approved.
- No paid services, add-ons, domains or other purchases without explicit approval.

## 2. Recommended baseline — not yet owner-approved

These are design recommendations, not commitments or public promises:

- Next.js + TypeScript, GitHub for source, Vercel for hosting, Supabase PostgreSQL/Auth/Storage as appropriate.
- Supabase email/password authentication, verified email and secure password reset; no social login initially.
- Deny-by-default PostgreSQL RLS plus trusted server-side permission checks; never rely on UI-only security.
- Private attachments if confirmed in v1: PDF, JPG/JPEG, PNG, DOCX and XLSX; 10 MB per file; actual file-type validation, private storage and short-lived authorized downloads. File-count and total workspace quota are still undecided.
- In-app notifications for assignments, submissions, returns and final decisions. Email delivery/provider is deferred until cost, domain, deliverability and sender verification are reviewed.
- Append-oriented activity history, protected export, transactional request numbering and quota checks, and a tested export/restore path before real customer data.
- MFA policy, deletion grace period, retention details and exact support/notification scope require owner decisions.

## 3. Technical verification required before production data

These items must be verified against the current provider plans and implementation—not assumed from product names or free-tier marketing:

- Supabase free-tier availability, project/region options, Auth configuration, MFA support, private Storage behavior, signed-download authorization, quotas and current backup/export capabilities.
- Data export and restore process with a documented test result; do not promise backups, recovery time or recovery point until proven.
- Workspace isolation and request/attachment/task/activity/report/export visibility tests, including negative tests for unauthorized access.
- Atomic invitation acceptance and seat checks, request numbering, approval transitions and subscription-limit enforcement.
- Safe file upload/download, input validation, rate limiting, secret handling, error/log redaction and security review.
- Responsive UI, keyboard navigation, accessibility checks, and cross-browser/device testing.
- Any plan-limit enforcement must preserve existing records and fail closed for new over-limit actions.

## 4. Owner decisions needed before app setup

No infrastructure or code should be created until the owner explicitly authorizes the setup phase. At that checkpoint, confirm:

1. Permission to create a dedicated GitHub product repository.
2. Permission to create a dedicated Supabase project.
3. Permission to create a dedicated Vercel project and connect it to that repository.
4. Permission to begin the application scaffold, database migrations and implementation.
5. Initial hosting/data region selection after reviewing intended markets, provider availability and data-policy needs.
6. Whether attachments are in first-release scope; if yes, set file-count and total workspace quotas.
7. MFA policy for initial release and commercial launch.
8. Workspace/account deletion grace period and retention policy.
9. Whether email notifications are excluded from initial development or which sender/provider will be evaluated (no paid choice without approval).
10. Approval of final form fields, screen flows and user-facing plan-limit messages before they become implementation or marketing promises.

The setup approval is separate from permission to purchase services, register a domain, enable payments, deploy a public production app, or collect customer data.

## 5. Commercial launch-only requirements

Resolve these before accepting paying customers or real business data:

- Payment provider, recurring billing lifecycle, failed-payment handling, cancellation, refund terms, taxes and jurisdictional obligations.
- Server-side entitlement source of truth and verified handling of trial, upgrade, downgrade, expiry and subscription status.
- ONE5 legal entity details, governing jurisdiction, final Terms, Privacy Policy, data-processing commitments and any required legal review.
- Product domain, verified sender email, support channel and support expectations.
- Customer onboarding, workspace ownership/recovery, account deletion/export, data retention, incident response and security contact.
- Production data protection, backup/restore evidence, operational monitoring and incident procedures.
- Confirm marketing website pricing/trial copy remains consistent with actual product capabilities and approved commercial terms.

## 6. Current gate

**Planning documents are ready for an owner review checkpoint.** Product scope, private access model, invitations and the Workflow & Approvals price/limit baseline are recorded. Recommended technical choices and launch obligations remain clearly marked as unapproved or pending verification.

**Not yet done or authorized:** product repository, product Supabase project, product Vercel project, app code, migrations, checkout/payment integration, domain purchase, paid services, production deployment or customer-data onboarding.

### Approval request

To begin the next phase, the owner must explicitly approve creation of the dedicated GitHub repository, Supabase project and Vercel project, and authorize the first application scaffold/database migrations. This approval does not authorize paid purchases, payment integration or commercial launch.
