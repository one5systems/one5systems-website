# ONE5 Systems — Technical Decision Register

**Status:** Mixed: approved product planning decisions, recommended baselines, and open launch/implementation decisions.  
**Scope:** Shared decisions to make before implementing Workflow & Approvals.  
**Rule:** Recommendations below are not final approvals. Any choice affecting cost, public promises, data protection, or product scope requires explicit owner approval.

## Decision summary

| ID | Topic | Recommended starting point | Approval status |
|---|---|---|---|
| TDR-01 | Product application stack | Next.js + TypeScript, hosted on Vercel; validate current versions and requirements before scaffold | Proposed |
| TDR-02 | Database/backend | Supabase PostgreSQL, Auth, RLS; server functions for privileged operations | Proposed |
| TDR-03 | Product isolation | Separate repo, Vercel project, Supabase project and product data for each SaaS | Proposed |
| TDR-04 | First release user model and request visibility | Multi-user from first development release; one private workspace per subscription; owner-managed invitations; private-by-default request access; no ad-hoc sharing in v1 | Approved |
| TDR-05 | Authentication | Supabase email/password with verified email and password reset; no social login initially | Proposed |
| TDR-06 | MFA | Encourage or require MFA before commercial launch if supported and tested; decide exact policy | Open |
| TDR-07 | Authorization | Deny-by-default RLS plus server-side permission checks and negative tests | Proposed |
| TDR-08 | File attachments | Private storage only where first-release workflows require it; define quotas and retention | Open |
| TDR-09 | Email notifications | Choose provider after comparing cost, deliverability, domain setup and limits | Open |
| TDR-10 | In-app notifications | Store important notification events in product database; implement only where useful | Proposed |
| TDR-11 | Audit history | Append-oriented business activity history for key state changes | Proposed |
| TDR-12 | Backups | Verify provider plan, export strategy and restoration process before real customer data | Open |
| TDR-13 | Billing | No checkout until plans, provider, tax/refund/cancellation rules and entitlements are approved | Open |
| TDR-14 | Plans and Workflow & Approvals entitlements | Approved price book: Starter $12, Professional $29, Business $59 monthly; annual at 10× monthly; 14-day Professional trial, no card/no auto-charge; numerical limits below | Approved for product planning; checkout/provider/legal terms open |
| TDR-15 | Product support | Publish only support channels and response commitments actually staffed | Proposed |
| TDR-16 | Hosting region | Choose after reviewing user/customer geography, latency, data obligations and provider options | Open |
| TDR-17 | Testing | Unit, integration, RLS/security, critical end-to-end, migration and responsive/accessibility tests | Proposed |
| TDR-18 | Release process | Staged release, production smoke tests, documented migration and rollback procedure | Proposed |
| TDR-19 | Data retention/deletion | Define record-specific archive, export and permanent deletion policy before launch | Open |
| TDR-20 | Legal/privacy readiness | Review actual entity, providers, data practices, terms and customer commitments before commercial use | Open |

## TDR-01 — Application stack

**Recommendation:** Use a TypeScript-based web application framework suitable for server-rendered pages and server-side actions, with React-based UI and Vercel hosting. Next.js is a candidate, not a final commitment.

Reasons:
- One coherent codebase for UI and server-side application endpoints.
- Strong ecosystem and deployment fit with Vercel.
- TypeScript can reduce common data-shape and refactoring errors.
- Can support a responsive browser-based SaaS without requiring a mobile app.

Trade-offs and controls:
- Framework features and deployment behavior change over time; pin supported versions and verify official guidance at build time.
- Keep core business rules framework-independent where practical.
- Avoid experimental features and unnecessary libraries.
- Confirm that the app's chosen rendering, caching and server-function model is safe for private, user-specific data.

**Approval needed:** Framework, language, UI library, package manager, and initial project template.

## TDR-02 — Backend and database

**Recommendation:** Supabase PostgreSQL, Supabase Auth, and RLS for the initial product, with trusted server-side code for privileged operations.

Reasons:
- Reduces initial infrastructure burden.
- Provides relational data integrity and authentication in one managed platform.
- Fits the existing ONE5 account direction.

Trade-offs:
- Free-tier availability, pausing, backups, quotas, and production support must be checked before launch.
- Supabase-specific auth/storage/API behavior may create some vendor coupling.
- RLS policies require deliberate design and automated security testing.

**Approval needed:** Confirm Supabase as the first product backend after plan and region review.

## TDR-03 — Product isolation

**Recommendation:** Each product receives its own repository, deployment project, database project, product-specific secrets, and release cycle when development begins.

Benefits:
- Product outages and releases remain isolated.
- Product data and subscription entitlements are separated.
- Easier product-specific pricing, support, and eventual sale/retirement.

Trade-off: More separate resources to maintain. Keep shared standards and templates in documentation; avoid a runtime dependency between products.

**Decision:** Preserve product independence as a portfolio-level requirement.

## TDR-04 — First release workspace and roles

**Approved scope:** Multi-user collaboration is included from the first development release. Each subscription has one private workspace, with owner-managed invitations and server-enforced member limits. No public workspace directory or unrestricted self-service joining.

**Approved permission and visibility design:** Requests are private by default. The Owner can view all workspace requests. A Member can view their own requests. An assigned approver can view requests assigned to their active workflow stage and the information needed to decide. Ad-hoc sharing is excluded from v1. Other members cannot browse private requests. Workspace Admin, available on Professional and Business, can manage members, settings, templates and workflows, but admin status alone grants neither request-content access nor approval authority; Admins see request contents only when they are the requester or active assigned approver. Approval authority is assigned per workflow stage, independently of workspace role; a person may submit requests and approve different requests assigned to them.

**Approved invitation and membership lifecycle:** Owner invites Members and may grant Admin only on Professional/Business. Workspace Admin may invite and remove Members only; only Owner may grant/revoke Admin. Invitations are email-bound, single-use, token-hash-only and expire after 7 days. Invitees must authenticate, verify the exact invited email and explicitly accept. Pending invitations do not reserve seats; acceptance checks seat capacity transactionally. Resending rotates the token; revocation invalidates it. Member removal immediately ends access but preserves authored requests and audit history, removes active approval assignments and requires reassignment. Owner cannot be removed or transferred in MVP. Email delivery provider remains open and must be separately approved.

**Decision:** Owner-only MVP is rejected. Multi-user is a first-release requirement. Private-by-default request visibility and the invitation/membership lifecycle above are approved.

## TDR-05 — Authentication

**Recommendation:** Email/password using the chosen managed auth provider, with email verification, secure password reset, session handling, and account recovery. No social sign-in initially.

**Not assumed:** SSO, magic-link-only login, passkeys, external identity providers, or enterprise identity management.

**Approval needed:** Authentication method and whether verified email is mandatory before access.

## TDR-06 — MFA

MFA is a security improvement, especially for owner/admin accounts. The exact implementation and enforcement policy must be checked against the selected provider and user experience.

**Open decision:** Require MFA for the owner before commercial launch, offer it optionally to users, or defer it until supported and tested.

## TDR-07 — Permissions

**Recommendation:** RLS on all exposed tables, deny-by-default policies, workspace-scoped access, server-side authorization checks, and tests for cross-user/cross-workspace access attempts.

Do not trust hidden buttons, client route guards, or a user-supplied workspace ID as security controls.

**Decision:** Security baseline is mandatory; product roles are defined separately in each product spec.

## TDR-08 — File attachments

Some planned workflows may need documents or photos, but file upload increases security, storage, backup, and retention obligations.

**Recommendation:** Add uploads only where essential to the first release. Keep buckets private, scope access to workspace/record permissions, validate file type/size server-side, and use signed access URLs.

**Open decisions:** Allowed file types, size limits, quotas, retention, deletion, and whether scanning is required before launch.

## TDR-09 — Email notifications

Email notifications need a verified sending domain, SPF/DKIM/DMARC alignment, deliverability monitoring, provider limits, and a way to handle bounces or failures.

**Recommendation:** Compare a small number of providers when the product's notification needs are defined. Do not select or pay for a provider prematurely.

**Open decisions:** Provider, sending domain/subdomain, sender identity, notification types, frequency controls, and delivery/error reporting.

## TDR-10 — In-app notifications

**Recommendation:** Persist important notification events so users can see relevant workflow updates after signing in. Avoid building push notifications or real-time infrastructure unless a clear need emerges.

**Open decision:** Whether the first release needs an in-app notification centre or can use a simpler task/work queue and email.

## TDR-11 — Audit history

**Recommendation:** Record key business state changes with actor, timestamp, record reference, action, and limited change details. Protect history from normal user edits.

**Open decisions:** Which events are logged, how long history is retained, and whether export is required for the first release.

## TDR-12 — Backup and recovery

**Recommendation:** Before customer data is accepted, verify the selected service's actual backup/recovery features, export key data, and test a restoration procedure.

Do not advertise backup frequency, retention, or recovery time until the actual plan and tested procedure support those claims.

**Open decision:** Acceptable recovery objectives and any paid backup feature, if needed.

## TDR-13/14 — Billing, trials, plans, and entitlements

**Decision:** The launch price book and Workflow & Approvals numerical plan entitlements are approved for product planning. Keep checkout closed until provider, tax, renewal, cancellation, refund, failed-payment and legal terms are approved and implemented.

Before billing is built, confirm and approve implementation details:
- Payment provider and supported customer regions.
- Tax, invoice, refund, cancellation, renewal, failed-payment and grace-period rules.
- Billing webhook validation and reconciliation.
- Trial eligibility/repeat rules and subscription-state UX.
- Payment provider and supported customer regions.
- Tax, invoice, refund, cancellation, renewal, failed-payment and grace-period rules.
- Billing webhook validation and reconciliation.

Do not present planned prices as an active purchasable offer; public pages must clearly state checkout is not open. Other four products' prices and limits remain unapproved.

## TDR-15 — Support commitments

**Recommendation:** Start with a published general contact route and a realistic support process. Do not claim 24/7 support, response-time guarantees, live chat, or SLA until there is an operational service behind it.

**Open decision:** Support hours, response target, channels, and escalation process for paying customers.

## TDR-16 — Hosting region and data obligations

**Recommendation:** Choose a region based on the intended first customers, latency, available provider regions, data protection obligations, and cost. Do not assume the best region solely from the founder's location.

**Open decisions:** Target launch markets, customer data residency expectations, and legal review.

## TDR-17/18 — Quality and release process

**Recommendation:** Use automated tests for core business rules and permissions, integration tests for database/auth/storage, end-to-end tests for critical user journeys, migration tests, responsive/accessibility checks, and production smoke tests.

Release checklist:
- Functional acceptance criteria pass.
- RLS and negative access tests pass.
- Migration reviewed and tested.
- Environment variables and secrets verified.
- Error handling and basic operational visibility exist.
- Policies accurately describe the deployed product.
- Rollback/recovery path is documented.

**Decision:** Make this checklist a release gate, with risk-based exceptions documented rather than silently ignored.

## TDR-19 — Retention, export, and deletion

**Recommendation:** Define lifecycle behavior per record type. Archive is not the same as permanent deletion. Provide a practical data export and account/workspace deletion process before commercial launch.

**Open decisions:** Retention periods, legal hold needs, backup deletion timing, export format, and customer-request handling.

## TDR-20 — Legal and privacy readiness

The corporate website's privacy and terms pages are pre-launch drafts. Before collecting customer business data or charging customers, review the real business entity, hosting and email providers, data categories, access practices, retention, subprocessors, user rights, subscription terms, and support commitments.

This register is an engineering planning document and not legal advice or a compliance certification.

## Recommended next gate

Before app implementation:
1. Review and approve the shared architecture.
2. Confirm the detailed multi-user role permissions and member record-visibility policy.
3. Resolve authentication, region, email, attachment, audit, backup, and data-retention choices.
4. Confirm website live deployment and public content.
5. Then create the first product's dedicated resources and scaffold.

**Decision log:** Add a date, decision owner, selected option, rationale, and any consequence for each approved or changed decision.

## TDR-21 — Authentication and data protection baseline

**Recommended baseline for planning (not yet owner-approved):**
- Supabase Auth email/password; verified email required before workspace access; secure password reset; neutral errors that do not reveal account existence.
- MFA optional for initial development, encouraged for users; assess a mandatory MFA policy before commercial launch based on supported UX and recovery testing.
- Private request attachments may be included in v1 because purchase, expense and document review use cases need supporting evidence. Initial file allowlist: PDF, JPG/JPEG, PNG, DOCX and XLSX; 10 MB per file cap; enforce type and size server-side, inspect actual file signature where feasible, use private buckets and short-lived authorised download links. No public object URLs. Per-request file count/storage quotas remain to be set before implementation.
- Preserve submitted requests, decisions and security-relevant activity events while the workspace exists. Ordinary users cannot alter or erase decision/audit records. Audit events should avoid storing passwords, raw tokens, unnecessary sensitive data or full attachment contents.
- Provide an owner-initiated structured export of workspace records and attachment manifest; access-check export generation and download, and record the export event.
- Before workspace/account deletion, require owner confirmation, warn about irreversible deletion, offer an export, revoke sessions/invitations and define a documented grace/retention period. Exact deletion schedule and legally required retention must be reviewed before commercial launch; do not promise immediate erasure from provider backups without verified capability.
- Free-tier backups are not assumed to provide production-grade recovery. Verify Supabase plan behavior, limits and backup availability; maintain a documented owner-controlled export and test restore procedure before accepting customer business data.
- Do not claim an RPO/RTO, guaranteed backups or a data residency commitment until the chosen plan and deployment are verified.

These choices reduce exposure while keeping the MVP scope manageable. Attachment quotas, retention schedule, backup policy and commercial MFA enforcement remain open pending technical verification and owner approval.

## TDR-22 — Request lifecycle and reporting defaults

**Recommended MVP defaults:**
- Request reference: workspace-scoped sequence formatted as `REQ-YYYY-000001` (year based on workspace timezone); allocate atomically in the database so concurrent submissions cannot duplicate numbers.
- Drafts: requester may edit and permanently delete their own drafts; deletion is recorded as a minimal event where appropriate. Submitted requests cannot be hard-deleted through normal UI.
- Returned requests: keep status Returned while requester edits in a controlled correction mode; resubmission creates a new submission/version event and returns the request to the active approval queue without erasing earlier decisions or comments.
- Archive: requester and authorised workspace owner may archive terminal requests; archive hides from default active lists but preserves records and audit trail. Archive does not delete data.
- Tasks: support both request-linked and standalone workspace tasks in v1; assignment and visibility must be limited to the assignee, creator, owner, or explicitly authorised workspace task managers. Do not expose linked private request details to task viewers who lack request access.
- Reports: Owner can view workspace-wide operational metrics. Members see only their own request/task metrics. Workspace Admin may see non-identifying aggregate workspace metrics and administration/usage information, but no private request titles, amounts, identities or drill-down unless separately authorised as requester/approver. Avoid small-group aggregates that trivially identify a private request; refine aggregation thresholds during UX/security review.
- Workflow forms: use typed fields for the five initial request types and controlled general-request fields. No arbitrary scripts, formulas, external API hooks or complex branching in v1.
- Decision comments: require a reason for Reject and Return; Approve may include an optional comment. Preserve decision actor, stage, timestamp and prior status in immutable decision history.
- Cancellation: requester may cancel own request before a final decision; after approval/rejection, no cancellation. Owner may administratively cancel an in-flight request with a reason and auditable event.
- Notifications: in-app notifications for assignments, submissions, returns and final decisions are MVP; email delivery remains dependent on provider selection and verified sender/domain setup. No email provider or paid service is selected yet.
