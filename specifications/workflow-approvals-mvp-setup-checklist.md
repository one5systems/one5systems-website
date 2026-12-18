# Workflow & Approvals — MVP Decisions and Setup Checklist

**Status:** Owner-approved multi-user first-release planning baseline; setup and implementation checklist  
**Product:** ONE5 Systems Workflow & Approvals  
**Scope:** First independently sold ONE5 SaaS product  
**Important:** This approval establishes the planning baseline. It does not authorize creating external infrastructure, deploying code, purchasing services, or collecting customer data. Those actions remain separate execution steps.

## 1. MVP decisions recorded

| Topic | MVP baseline |
|---|---|
| Product strategy | Workflow & Approvals is the first product; build and validate it before starting another product |
| Product isolation | Dedicated repository, Vercel project, and Supabase project; no shared customer database with other ONE5 products |
| First release user model | Multi-user from first development release; one private workspace per subscription; owner-managed invitations; no public workspace directory or unrestricted joining |
| Authentication | Supabase Auth; owner signs in to a private application |
| Authorization | PostgreSQL RLS plus trusted server/database logic; never UI-only security |
| Request categories | Purchase, expense, leave, document, and general business requests |
| Workflow | Sequential approval stages assigned to active members; Starter 1 stage, Professional 3, Business 5. Conditional, parallel, delegated and automated escalation are deferred |
| Request history | Submitted requests, decisions, and activity history are preserved; ordinary product actions do not erase audit history |
| Tasks | Basic task/follow-up records assignable to authorised workspace members |
| Templates | Basic request templates; deactivate rather than delete when historical references exist |
| Attachments | Recommended for v1 business use cases; private storage, allowlist and 10 MB/file cap planned, with quota, retention and provider/security verification required before implementation |
| Notifications | In-app status/activity first; email notification provider and launch scope remain a later decision |
| Billing | Separate product subscription; no bundled suite. Price book and Workflow & Approvals numerical entitlements approved for planning; checkout/provider/legal terms remain open |
| Hosting | GitHub + Vercel + Supabase direction; use free tiers where feasible and avoid paid add-ons without approval |
| Data handling | Minimal data collection, private-by-default request visibility, invitation-only membership, no ad-hoc request sharing in v1, export/retention/deletion policy to be decided before customer launch |
| Release quality | Migrations, automated tests, authorization tests, accessibility checks, and documented release/rollback required |
| Launch readiness | Legal, privacy, security, support, billing, backup/recovery and customer-facing terms must be reviewed before accepting customer business data or payment |

## 2. Request data baseline

### Common fields
- Request title (required)
- Description/details
- Request type
- Priority: low, normal, high, urgent
- Status
- Creator/owner
- Created, updated, submitted, due, and closed timestamps as applicable
- Request number allocated safely by the database, unique within workspace

### Type-specific fields
- **Purchase:** vendor/supplier, item or purpose, amount, currency, needed-by date, justification
- **Expense:** merchant/vendor, amount, currency, expense date, purpose, supporting details
- **Leave:** leave category, start date, end date, reason, optional coverage note
- **Document:** document type, purpose, needed-by date, reference or description
- **General:** title, description, priority, due date, and relevant supporting information

Amounts use fixed-precision numeric storage plus currency code, not floating point. Date ranges must be validated. Do not collect payment-card credentials or unnecessary sensitive personal information in free-text fields.

Exact required/optional fields and validation messages must be confirmed during form UX review before implementation.

## 3. Lifecycle baseline

Proposed MVP statuses:
- Draft
- Submitted
- In review
- Returned
- Approved
- Rejected
- Cancelled
- Completed

Rules:
- Draft may be edited or cancelled by its creator.
- Submitted requests enter review through a validated transition.
- A request may be returned for correction, approved, or rejected only by the member assigned to the active approval stage; preserve the configured sequential approval order.
- Returned requests may be corrected and resubmitted; preserve previous submission and decision history.
- Approved requests may be marked completed.
- Rejected, cancelled, and completed requests are terminal in MVP unless an explicit audited reopening feature is later approved.
- Status changes must use trusted logic and create history events; clients must not directly set arbitrary statuses.

## 4. Initial database scope

First migration set should contain:
1. Workspaces
2. Request types
3. Request templates
4. Minimal workflow configuration
5. Requests with approved typed fields
6. Request decisions
7. Tasks
8. Activity events
9. Constraints, indexes, RLS, and controlled request-number allocation

Attachments and email delivery should be separate additions if approved. Use additive migrations and avoid destructive schema changes after user data exists.

## 5. Implementation readiness checklist

### Product and UX
- [ ] Confirm one-workspace-per-subscription ownership and secure first-workspace creation
- [x] Confirm private-by-default request visibility and separate workspace roles from approval-stage authority
- [x] Define owner/admin invitation permissions, verified-email acceptance, 7-day single-use invitations, revocation, and removal behavior
- [x] Define invitation acceptance journey, token rotation, seat-capacity failure, and privacy-safe errors
- [x] Confirm ad-hoc request sharing is excluded from v1; requester/owner/active approver visibility only
- [ ] Review each request form's fields, required inputs, and validation
- [ ] Confirm request number display format
- [ ] Confirm returned-request edit/resubmission behavior
- [ ] Confirm draft deletion and submitted-request archive policy
- [ ] Review dashboard, request list, detail/review, tasks, templates, activity, reports, and settings screens
- [ ] Ensure empty, loading, error, success, and confirmation states are designed

### Security and data
- [ ] Confirm auth recovery and MFA direction
- [ ] Confirm workspace creation is tied to authenticated identity
- [ ] Define RLS policies and cross-workspace, cross-member, role-escalation and approval-assignment test cases
- [ ] Prevent client spoofing of owner, member, creator, decision actor, workspace ID, and audit actor
- [ ] Test invitation expiry, exact-email verification, single-use token replay, resend token rotation, revocation, role escalation denial, member removal, approval reassignment and concurrent seat-limit enforcement
- [ ] Confirm sensitive-data warnings and data minimization
- [ ] Decide export, retention, account deletion, and audit retention behavior
- [ ] Confirm backup/restore expectations before production data

### Engineering
- [ ] Create a dedicated product repository only after explicit infrastructure/setup go-ahead
- [ ] Create Supabase project only after explicit go-ahead; keep service-role secrets server-side
- [ ] Create versioned SQL migration files and test on a disposable environment
- [ ] Create app environments and secrets without committing credentials
- [ ] Add unit, integration, RLS, and end-to-end tests
- [ ] Add automated lint/type/build checks and release notes
- [ ] Validate rollback/recovery and deployment procedure

### Commercial and launch readiness
- [x] Record 14-day Professional trial recommendation: no card, no auto-charge; user must actively subscribe; repeat-trial eligibility disclosure remains open
- [x] Record approved Workflow & Approvals prices, annual prepay and member/workflow/request/stage limits in PRICING_AND_PACKAGES.md
- [ ] Approve payment provider, subscription state/renewal/cancellation/refund/failure rules and implement billing
- [ ] Choose checkout and subscription provider only after pricing/launch needs are known
- [ ] Review privacy policy, terms, refund/cancellation terms, and legal entity details
- [ ] Define support channel, hours, and any response commitments
- [ ] Confirm product support and operational costs are sustainable

## 6. Suggested build sequence

1. Approve UX and form data baseline.
2. Create dedicated repo and Supabase/Vercel setup when explicitly authorized.
3. Implement authentication and private workspace bootstrap.
4. Implement and test schema, migrations, RLS, and request numbering.
5. Build request forms, list, detail, and lifecycle transitions.
6. Build review/decision flow and append-only history.
7. Build tasks, templates, dashboard, activity, and basic reports.
8. Harden validation, permissions, error states, accessibility, and recovery.
9. Run internal acceptance tests using non-customer test data.
10. Review launch/legal/commercial requirements before any public customer onboarding.

## 7. Approved commercial planning baseline

Workflow & Approvals planned price book: Starter $12/month or $120 annual prepaid; Professional $29/month or $290 annual prepaid; Business $59/month or $590 annual prepaid. Annual prepay is 10 monthly payments for 12 months of access (16.67% savings). Capacity limits: Starter 3 active members (owner included), 5 active workflows, 100 successfully submitted requests per billing cycle, 1 sequential stage; Professional 10 members, 20 workflows, 1,000 requests, 3 stages; Business 25 members, 50 workflows, 5,000 requests, 5 stages. One workspace per subscription. These are planned packages; checkout is not open and prices are not currently purchasable.

Trial planning baseline: 14-day Professional-level trial, no payment card required, no automatic paid conversion; the customer must actively subscribe. Repeat-trial eligibility, trial activation and subscription-state handling remain open. Other four products' prices and limits are not approved.

## 8. Approval boundary

The multi-user product direction is approved for the first development release. Before infrastructure creation and implementation, the owner must separately authorize whether to:
- create the dedicated Workflow & Approvals GitHub repository;
- create its Supabase project;
- create its Vercel project;
- begin application code and database migrations.

No accounts, projects, services, production data, or app code are created merely by approving this document.

## 7. Authentication and data-handling planning recommendations

- [x] Set recommended Supabase email/password authentication with verified email and secure password reset
- [x] Recommend optional MFA in initial development and review mandatory MFA before commercial launch
- [x] Recommend private v1 attachments, allowlist PDF/JPG/JPEG/PNG/DOCX/XLSX and 10 MB per file
- [ ] Define per-request file count and workspace storage quotas
- [x] Define append-oriented decision and activity history; prevent ordinary client edits/deletes
- [x] Recommend owner-authorised structured export and attachment manifest
- [ ] Approve exact workspace/account deletion, grace period and retention schedule
- [ ] Verify Supabase backup capabilities and complete a tested export/restore exercise
- [ ] Verify provider-supported MFA, auth settings, private Storage policies and download URL behavior
- [ ] Review sensitive-data minimisation, privacy notice, data processing terms and legal retention before commercial launch

These checklist recommendations do not authorise creating infrastructure or accepting customer data. Provider-specific capabilities and legal retention obligations must be verified before launch.
