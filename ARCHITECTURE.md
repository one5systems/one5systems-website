# ONE5 Systems — Shared Product Architecture

**Status:** Proposed baseline for review; not a deployed system or a promise of current product functionality.  
**Purpose:** Establish consistent, secure, low-cost engineering standards for five independently deployable and independently subscribable SaaS products.

## 1. Product portfolio and independence

ONE5 Systems will develop products one at a time. Each product must be able to:
- Deploy, release, operate, and be rolled back independently.
- Maintain its own application data and product-specific schema.
- Offer its own plans, trials, subscriptions, entitlements, and lifecycle.
- Have product-specific roadmap priorities and support documentation.
- Continue operating if another ONE5 product is unavailable.

Products may share engineering patterns, design tokens, documentation conventions, and carefully reviewed utility code. They must not require a shared runtime or central suite database to function.

Products:
1. Workflow & Approvals
2. Helpdesk & Support
3. Field Service Management
4. Inventory & Orders
5. Booking & Appointments

The public website is a marketing and information site. It is not an application backend, account portal, billing checkout, or product login service.

## 2. Initial infrastructure direction

Use the existing low-cost/free ONE5 Systems accounts and select services only when needed:
- **GitHub:** source control, issues, code review, specification history.
- **Vercel:** frontend hosting and supported server-side functions, where required.
- **Supabase:** PostgreSQL database, authentication, row-level security, and object storage where appropriate.

This is a proposed baseline, not confirmation that each product's infrastructure has been provisioned. Free-tier limits, regional availability, current pricing, security requirements, and service terms must be checked before launch. Avoid paid add-ons until a documented need and approval exist.

Each product should have its own GitHub repository, Vercel project, and Supabase project when it enters implementation. Do not create these resources before the website and product architecture receive signoff.

## 3. Application architecture

Prefer a small, understandable application over premature microservices:
- Responsive web frontend.
- Server-side endpoints/functions for privileged actions and integrations.
- Product-specific PostgreSQL database.
- Authentication provider and database authorization.
- Object storage only for actual user file needs.
- External providers behind narrow, documented adapters.

Keep the system modular within the product codebase. Do not introduce microservices, message brokers, complex workflow engines, or additional paid infrastructure without demonstrated requirements.

### Trust boundaries
- Browser code is public and untrusted. It must never contain service-role keys, provider secrets, or privileged credentials.
- User-controlled input must be validated server-side and constrained in database operations.
- Privileged server actions must verify the authenticated user, product workspace, role, and record-level access before changing data.
- Database RLS is a required defense-in-depth layer, not a substitute for application validation.
- Provider webhooks must be authenticated or cryptographically verified where supported, validated, rate-limited, and made safe against duplicate delivery.

## 4. Authentication and workspace model

### Initial release
The first product may begin with a single owner account and owner-only access, as stated in its functional specification. Do not add invitations, team administration, or complex roles unless the user approves the feature scope.

### Extensible model
Design data ownership so future multi-user workspaces can be added without rewriting every business table:
- profiles: user profile associated with auth identity.
- workspaces: business/account container.
- workspace_members: user-to-workspace membership and role.
- Product records: carry a workspace_id and created/updated metadata.
- Membership and ownership checks are enforced by server code and RLS.

A single-user workspace is still a workspace. Never treat a user ID alone as a sufficient long-term business data boundary.

### Account lifecycle
Future account management should support verified email, secure sign-in, password reset, session revocation, account deactivation, workspace ownership protection, and documented deletion/export processes. Avoid promising SSO, MFA enforcement, social login, or enterprise identity controls until implemented and tested.

## 5. Database and data integrity

- Use PostgreSQL with explicit, version-controlled migrations.
- Prefer normalized relational tables for core business records; use JSONB only for flexible settings or genuinely variable structured payloads.
- Use UUID primary keys unless a specific domain requires another key.
- Add workspace_id to workspace-owned records and index it alongside common filters.
- Use foreign keys, check constraints, uniqueness rules, and transactions to protect integrity.
- Store timestamps in UTC (timestamptz); display them in the user's selected timezone.
- Use explicit status values and validated state transitions; do not rely on arbitrary free-text statuses.
- Keep historical business records stable. Prefer archive/soft-delete where the functional specification requires retention; document permanent deletion separately.
- Track schema changes through migrations. Never reset production databases to apply an update.
- Avoid storing secrets, payment card data, or unnecessary sensitive personal data in application tables or logs.

### Common metadata pattern
Where useful and consistent with the product's data model:
- id
- workspace_id
- created_at
- created_by
- updated_at
- updated_by
- archived_at / archived_by only for records with an archive lifecycle

Do not add metadata fields indiscriminately to every table; choose based on auditability and product needs.

## 6. Authorization and Row-Level Security

- Enable RLS on every table exposed through Supabase APIs.
- Default to deny; create explicit policies for permitted reads and writes.
- Policies must scope records to the user's authorized workspace and role.
- Validate role and ownership changes in trusted server code; users must not self-assign privileged roles.
- Test unauthorized access across users and workspaces, including guessed record IDs and direct API requests.
- Keep service-role credentials server-only and narrowly used.
- Do not expose broad database views or functions without reviewing their security behavior.

## 7. File storage

Use object storage only when a product requires attachments, images, exports, or documents:
- Store file metadata in the database and bytes in private buckets by default.
- Use workspace/product-scoped paths and storage policies.
- Restrict file size, MIME type, and allowed extensions; do not trust client-provided content type alone.
- Use short-lived signed URLs for authorized access to private files.
- Avoid public buckets for customer, employee, inventory, support, or business documents.
- Define retention, deletion, and backup expectations before shipping upload functionality.
- File scanning or advanced content inspection may be required based on risk and provider capability; do not claim scanning exists unless implemented.

## 8. Notifications and background work

Start with the simplest reliable mechanism:
- In-app notification records for important product events.
- Email notifications only after selecting and configuring an approved provider.
- Store notification intent/status where reliable retry and troubleshooting are needed.
- Make sending idempotent; avoid duplicate messages when requests or webhooks retry.
- Use bounded retries, failure logging, and a visible failure state for important notifications.
- Do not send sensitive record contents in email by default; link users to authenticated product pages.
- Scheduled jobs, queues, SMS, push, and real-time delivery are optional extensions, not assumed initial features.

Never claim a notification was delivered merely because it was queued or an API request was accepted.

## 9. Audit history and operational logs

Distinguish:
- **Business activity history:** user-visible events such as submitted, approved, assigned, resolved, dispatched, received, booked, or cancelled.
- **Security/diagnostic logs:** technical events for troubleshooting and abuse detection.

For important business transitions, record actor, workspace, entity, action, timestamp, and appropriate before/after details. Avoid copying full sensitive records into audit payloads. Audit history should be append-oriented and protected from ordinary user editing/deletion.

Logs must not contain passwords, access tokens, service-role keys, full payment details, or unnecessary personal data. Define retention and access controls before launch.

## 10. Security baseline

Before public launch, each product must have:
- HTTPS and secure deployment configuration.
- Server-side validation for every write and privileged action.
- RLS and negative authorization tests.
- Secret management through environment configuration, never committed to source.
- Dependency review and routine security updates.
- Rate limits and abuse controls on authentication, public forms, uploads, and sensitive endpoints.
- Safe error messages that do not reveal credentials, internal stack traces, or database details.
- Secure session and account-recovery behavior.
- Appropriate security headers and protection against common web vulnerabilities.
- A documented incident response and contact route.
- Privacy notice and terms reviewed against actual product behavior and business/legal requirements.

This baseline is a target checklist. It is not a certification or assertion that a future product already meets it.

## 11. Backups, recovery, and data portability

Before accepting real customer data:
- Confirm the database and storage backup options available on the selected plan.
- Understand provider backup retention and point-in-time recovery limits.
- Document how to export important business records.
- Define recovery objectives appropriate to the product and its risk.
- Test restoration to a separate environment; a backup that has never been restored is unverified.
- Keep migration history and recovery instructions in version control.
- Do not promise a particular recovery time, backup frequency, or retention period until the actual plan and process are verified.

Free-tier services may have limitations or require manual recovery steps. These must be disclosed and revisited before commercial launch.

## 12. Billing, plans, and entitlements

Each product has separate commercial plans. The shared architecture may eventually provide common patterns, but each product remains independently subscribable.

Before implementing paid access, decide and document:
- Product-specific plan definitions and prices.
- Trial duration and conversion behavior.
- Seat, record, storage, and usage limits.
- Entitlement checks and grace-period behavior.
- Payment provider, supported countries/currencies, taxes, invoices, refunds, and cancellation rules.
- Webhook validation, reconciliation, duplicate-event handling, and account recovery after payment failures.

Until these decisions and integrations are complete, the website must not imply that checkout or paid subscriptions are live. Never store raw card data. Do not hard-code plan entitlements across UI components; centralize and test access checks.

## 13. UX, accessibility, and frontend standards

- Follow the approved ONE5 website visual identity without automatically copying marketing-site layout into product screens.
- Use responsive layouts that work on mobile, tablet, and desktop.
- Support keyboard navigation, visible focus, semantic labels, accessible errors, and sensible screen-reader structure.
- Respect reduced-motion preferences.
- Use consistent loading, empty, success, error, confirmation, and disabled states.
- Confirm destructive actions and make archive/delete behavior explicit.
- Keep forms understandable; validate fields inline and preserve entered data after recoverable errors.
- Do not use fake buttons, nonfunctional integrations, or placeholder login/checkout flows in production.

## 14. Testing and release quality

Every product should use a layered test strategy:
- Unit tests for validation, status transitions, permission logic, and calculations.
- Integration tests for database operations, RLS, authentication, storage, and provider adapters.
- End-to-end tests for essential user journeys.
- Negative security tests for unauthorized access and cross-workspace leakage.
- Migration tests against a clean database and an upgrade path.
- Responsive and accessibility checks.
- Production smoke tests after deployment.

Release acceptance requires:
1. Functional-spec acceptance criteria pass.
2. No known critical/high-severity security issue remains unresolved.
3. Production data migrations are reviewed and reversible where practical.
4. Secrets and environment variables are verified.
5. Error handling, monitoring, and recovery instructions are in place.
6. User-facing policies match the actual features and data practices.
7. A rollback path is understood and tested where feasible.

## 15. Deployment and environment standards

Each product should have separate development/test and production environments when feasible and affordable. Production must not use test credentials or test customer data.

- Use GitHub branches and reviewed commits for source changes.
- Use environment-specific Vercel configuration.
- Apply database migrations deliberately and in order.
- Avoid running destructive migrations automatically without review.
- Verify the deployment URL, health, critical journeys, and logs after release.
- Document the exact release and rollback process per product.
- Never claim deployment or production readiness based solely on a successful source commit.

## 16. Cost and complexity controls

- Prefer existing free tiers for prototyping and internal testing.
- Monitor limits, cold starts, storage, bandwidth, email quotas, and database compute.
- Avoid paid services, custom domains, extra databases, and third-party integrations before they are necessary and approved.
- Make provider choices replaceable where realistic, but do not build a generic abstraction layer for hypothetical providers.
- Reassess costs before onboarding paying customers or storing substantial customer data.
- Keep a clear record of any service that can incur charges and the reason it is needed.

## 17. Product-specific architecture boundaries

Shared standards do not make product data interchangeable. Each product owns its business model and tables:
- Workflow & Approvals: requests, workflow definitions, steps, assignments, decisions, and activity history.
- Helpdesk & Support: tickets, messages, customers, queues, knowledge articles, and ticket events.
- Field Service Management: work orders, sites, assets, visits, technician assignments, checklists, and parts usage.
- Inventory & Orders: products, locations, stock ledger, purchasing, orders, fulfillment, and adjustments.
- Booking & Appointments: services, availability, staff/resources, appointments, customers, booking rules, and notification history.

Cross-product integrations require explicit user value, permission design, data mapping, and approval. They are not a launch dependency.

## 18. Decisions still requiring approval before implementation

The following are not silently decided by this document:
- Final framework, language, and repository template for each product.
- Single-owner versus multi-user scope for the first commercial release.
- Workspace/account creation and invitation flow.
- Authentication methods and MFA requirements.
- Database schema details and migration conventions.
- Notification provider and email sending domain.
- File upload requirements, quotas, and retention.
- Audit event retention and export format.
- Backup plan, recovery targets, and customer data export/deletion policy.
- Product pricing, trials, plan entitlements, and payment provider.
- Hosting regions and any data residency obligations.
- Legal entity, privacy/terms review, and launch support commitments.

## 19. Implementation sequence

1. Complete and sign off the corporate website and its live deployment verification.
2. Review this shared architecture and the five product functional specifications.
3. Confirm Workflow & Approvals first-release scope and unresolved decisions.
4. Create its dedicated repository and infrastructure only after approval.
5. Build in small, testable increments against acceptance criteria.
6. Test, review security and operational readiness, then launch a controlled first release.
7. Use evidence from the first product and customer feedback to plan the next product; do not start all five simultaneously.

---
**Document control:** Update this architecture when a decision is approved or an actual implementation diverges. Clearly distinguish proposed standards, approved decisions, implemented behavior, and verified production capability.
