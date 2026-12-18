# Workflow & Approvals — Implementation Blueprint

**Status:** Owner-approved multi-user first-release planning baseline; implementation not started.  
**Purpose:** Convert the product functional specification and shared architecture into a practical first-release build plan.

## 1. First-release scope

Build a private multi-user business request and approval application supporting:
- Purchase requests
- Expense approvals
- Leave requests
- Document sign-offs
- General business requests

The owner can create, submit, review, approve, reject, return, resubmit, track, and archive requests; configure basic templates/workflows; manage tasks; and view activity and reports.

Initial commercial release:
- One private workspace owned by a verified account, with owner-invited members.
- Multi-user collaboration is required from the first development release, not deferred until paid launch. Starter includes 3 active members, Professional 10, and Business 25.
- Approved private-by-default request visibility: Owner can view all workspace requests; a Member can view their own requests; an assigned approver can view requests assigned to their active approval stage and the information needed to decide. Explicit ad-hoc request sharing is excluded from v1; other members cannot browse private requests.
- Workspace Admin (Professional and Business) can manage members, settings, templates and workflows, but admin status alone grants neither request-content access nor approval authority. Admins see request contents only if they are the requester or active assigned approver; approval authority is granted by assignment to a workflow stage.
- A person may submit requests and approve different requests assigned to them. Workspace role and approval assignment are separate permissions.
- No open public workspace directory, cross-customer access, or unrestricted self-service invitations. Owner controls all invitations and Admin-role changes; Workspace Admin may invite/remove Members only, subject to the approved invitation lifecycle.
- Enforce the active-member entitlement server-side. A workspace cannot activate more members than its plan allows.
- Preserve workspace-scoped records, actor identity and append-only decision history.

Explicit exclusions: payment execution, payroll, accounting ledger, legally binding e-signature, complex BPMN, AI decision-making, public API, native mobile app, and enterprise SSO.

## 2. Navigation

1. Dashboard
2. My Requests
3. Approval Queue
4. Tasks
5. Templates
6. Workflow Builder
7. Activity History
8. Reports
9. Settings

Show a prominent New Request action. Do not display nonfunctional controls or fake login/billing pages.

## 3. Screen-by-screen build plan

### Authentication
Sign-in, verified-email state, password reset, secure recovery, clear errors, protected routes and API endpoints. Do not reveal whether arbitrary email addresses are registered.

### Invitations and membership
Inviter chooses an email and permitted role; normalized email and inviter authority are checked before creating a pending invite. Send a neutral one-time link; invitee authenticates or creates an account, verifies the exact invited email, reviews workspace and role, then explicitly accepts. Acceptance atomically revalidates token, email, workspace/inviter status and plan seat capacity, activates membership and consumes the token. Show pending/accepted/expired/revoked states; support resend with token rotation and revoke. Handle wrong account, expired/revoked link, duplicate acceptance and full workspace safely without exposing workspace details to outsiders. See the approved 7-day invitation lifecycle in the functional specification.

### Workspace and Settings
Workspace name, timezone, locale/date format, notification preferences, profile/security links, member list, invitations, role assignment and seat usage. Show the current plan, member/workflow/request usage, cycle reset date and upgrade path only after billing/entitlement services exist.

### Invitations and membership
Inviter chooses an email and permitted role; normalize the address and validate inviter authority before creating a pending invitation. Send a neutral one-time link. Invitee authenticates or creates an account, verifies the exact invited email, reviews workspace and role, then explicitly accepts. Acceptance atomically revalidates token, email, workspace/inviter status and plan seat capacity, activates membership and consumes the token. Show pending/accepted/expired/revoked states; support resend with token rotation and revoke. Handle wrong account, expired/revoked link, duplicate acceptance and full workspace safely without exposing workspace details to outsiders. See the approved 7-day invitation lifecycle in the functional specification.

### Dashboard
Show real counts for requests needing review, pending action, drafts, recent updates, and overdue tasks if due dates are enabled. Include quick-create action and meaningful loading/empty/error states.

### Request list
Columns: reference, type, title, requester, amount/currency where applicable, status, submitted/updated date, next action.
Filters: status, type, date range, title/reference search.
Actions: view, edit draft, cancel eligible request, archive completed request. Server validates every action.

### New Request forms
Shared fields: request type, title, description/justification, needed-by date if relevant, optional priority if approved, draft/save and submit.

**Purchase:** vendor, item/service, quantity, unit cost, currency, total estimate, needed-by date, justification, optional quote if private uploads are approved.

**Expense:** category, merchant, expense date, amount, currency, purpose, optional receipt if uploads are approved. No reimbursement payment processing.

**Leave:** leave category, start/end dates, optional partial-day behavior only if defined, optional reason and coverage note. Avoid unnecessary sensitive details; no payroll or HR compliance calculations.

**Document sign-off:** document title/version/reference, summary or review instructions, due date, private attachment/link if supported, decision and comment. Not a legally binding signature.

**General request:** category, title, description, desired completion date, optional controlled custom fields.

Drafts may be incomplete; submitted requests must pass server-side validation. Typed fields should be used for data requiring reporting or integrity checks.

### Request detail and review
Show request information, status/current step, requester, timestamps, form values, approved attachments/links, decision panel, comments/reasons, activity timeline, and related tasks.

Actions: edit draft, submit, approve, reject, return, resubmit, cancel, archive. All transitions must be status-aware, workspace-scoped, permission-checked, and transactional. Decision actions should require confirmation and a reason where appropriate. Handle concurrent or stale decisions safely.

### Approval Queue
Only actionable pending requests; show reference, title/type, requester, submitted date, due date, amount if relevant. Open, approve, reject with reason, or return with instructions. Exclude bulk approval in v1.

### Tasks
Fields: title, description, related request, due date, status, optional priority, assignee, completion timestamp.
Statuses: Open, In Progress, Completed, Cancelled.
Tasks can be assigned to authorised workspace members according to role and plan. Record creator, assignee and task state changes in activity history.

### Templates
List/search, name, request type, supported field configuration, instructions, optional default due-date behavior, active/inactive, preview.
Use a controlled schema of supported field types; no arbitrary scripts/formulas. Version templates so existing requests retain their original form definition.

### Workflow Builder
Use a guided configuration form rather than a drag-and-drop BPMN/BPM engine:
- Workflow name and request type
- Active/inactive state and template selection
- Sequential approval stages with named workspace-member approvers
- Stage order, required decision and return/reject behavior
- Plan-aware validation: Starter permits 1 stage, Professional 3, Business 5
- Validate stage count, approver membership and permissions before activation; snapshot the workflow version on each submitted request

Conditional, parallel, delegated and automated escalation routing remain outside v1. Enforce the plan's active-workflow count separately from stage count.

### Activity History
Record draft creation, edits, submission, review, approval, rejection, return, resubmission, cancellation, archive, task changes, and template/workflow changes.
Each event: timestamp, actor, entity, event key, summary, and limited safe details. Append-oriented, workspace-scoped, and not editable through ordinary UI. Do not copy entire sensitive request contents into event records.

### Reports
First-release reports: requests by status/type, submissions and decisions over time, average decision duration only when meaningful, pending/overdue review list. CSV export only after authorization and data exposure tests. Counts must reconcile with authorized records; report empty/insufficient data honestly.

## 4. Proposed database entities

Use UUID keys, UTC timestamps, foreign keys, constraints, migrations, and indexes. Schema details must be reviewed before writing migrations.

| Entity | Purpose / core fields |
|---|---|
| workspaces | id, name, owner auth user, timezone, locale, created/updated |
| workspace_members | workspace, user, role, invitation/activation state, joined/removed timestamps |
| request_types | workspace, key, name, description, enabled |
| templates | workspace, request type, name, version, validated definition, active |
| workflows | workspace, request type, name, version, validated definition, active |
| requests | workspace, reference, type, template/workflow version, title, description, validated form data, status, requester, current step, submitted/decided/due timestamps, created/updated, archive metadata |
| request_decisions | workspace, request, step, decision, reason, actor, timestamp, workflow version |
| tasks | workspace, related request, title, description, status, assignee, due/completed, created/updated |
| activity_events | workspace, entity type/id, event key, actor, safe summary/details, timestamp |\n| workspace_subscriptions | workspace, plan key, subscription status, billing period, entitlement snapshot, provider reference (no card data) |

Optional later entities: request comments, private attachments, notifications, report exports, workspace settings.

Use typed columns for frequently filtered or integrity-sensitive values. JSON fields must follow an approved schema and be validated server-side. Do not put all request data into unrestricted JSON.

## 5. Status lifecycle

Request statuses:
Draft, Submitted, Pending Review, Returned, Resubmitted, Approved, Rejected, Cancelled, Archived.

Expected transitions:
- Draft → Submitted
- Submitted → Pending Review
- Pending Review → Approved / Rejected / Returned
- Returned → Resubmitted → Pending Review
- Draft → Cancelled
- Submitted/Pending Review → Cancelled only if product rules allow
- Completed states → Archived where permitted

Enforce transitions on the server. Update request status, decision record, and activity event consistently. Reject stale or repeated decisions safely. Preserve prior decision and workflow/template versions.

## 6. First-release role and permission baseline

| Action | Owner | Workspace Admin | Member | Assigned approver |
|---|---|---|---|---|
| View all workspace requests | Allowed | Denied by role alone | Denied | Denied |
| View own/explicitly shared requests | Allowed | If requester/shared | Allowed | If requester/shared |
| View request assigned to active stage | Allowed | Only if separately assigned | Only if assigned | Allowed |
| Create and submit requests | Allowed | Allowed | Allowed | If also a member |
| Edit own drafts | Allowed | Allowed | Allowed | If also requester |
| Approve/reject/return | If assigned or owner-authorised by workflow | Only if assigned | Only if assigned | Assigned stage only |
| Configure workflows/templates | Allowed | Professional+ | Denied | Denied |
| Manage tasks | All workspace tasks | Only tasks linked to requests they can access, plus their own/assigned tasks | Own/assigned | Assigned or explicitly authorised |
| View activity/reports | All workspace data | No private request details by role alone | Own/authorised only | Assigned/authorised only |
| Invite Members | Allowed | Professional+ | Denied | Denied |
| Invite/promote/demote Admins | Allowed | Denied | Denied | Denied |
| Remove Members | Allowed | Professional+ | Denied | Denied |
| Remove Admins/change Owner | Owner only | Denied | Denied | Denied |
| Change billing/transfer owner | Owner only | Denied | Denied | Denied |
| Access another workspace | Denied | Denied | Denied | Denied |
| Edit decision/activity history | Denied | Denied | Denied | Denied |

Approval authority is separate from workspace role and must come from the active workflow-stage assignment. An Owner does not bypass configured approval stages merely by being Owner; if an Owner is to decide a stage, they must be assigned to it.

**Invitation and membership flow**
1. Owner invites by email as Member; only Owner can invite or promote an Admin, and only on Professional/Business. Workspace Admin can invite or remove Members only.
2. Invitation is private, email-bound, single-use, expires after 7 days, and stores only a token hash. No public workspace discovery or open invite links.
3. Invitee signs in or registers, verifies the exact invited email, and explicitly accepts.
4. Pending invitations do not consume seats. Acceptance checks the current entitlement and available seat inside a transaction. If full, block acceptance without removing anyone; the invitation remains pending until expiry/revocation.
5. Resend rotates the token and resets the 7-day expiry; revoke invalidates it immediately.
6. Removal immediately revokes workspace access but preserves authored requests and audit history. Remove the person's active approval assignments and require reassignment before affected requests can progress. Rejoining requires a fresh invitation.
7. Owner cannot be removed or transferred in MVP. Admin cannot remove Owner/Admin or change billing ownership.

Email delivery provider remains unselected. Do not implement a provider or send real invitations until that decision is approved. The invite record, token validation and acceptance workflow must still be designed and tested in the first-release foundation.

The owner counts toward the plan's active-member allowance. Starter supports 3 total active members, Professional 10 and Business 25. Workspace Admin functionality is available on Professional and Business; Starter remains owner-managed.

## 7. Plan entitlements and quota enforcement

The server and database must enforce the public price-book entitlements, independently of UI state:

| Entitlement | Starter | Professional | Business |
|---|---:|---:|---:|
| Active members, owner included | 3 | 10 | 25 |
| Active workflows | 5 | 20 | 50 |
| Submitted requests per billing cycle | 100 | 1,000 | 5,000 |
| Sequential stages per workflow | 1 | 3 | 5 |
| Workspaces per subscription | 1 | 1 | 1 |

Use the subscription's trusted billing-period boundaries. Drafts do not count as submitted requests; validation failures and idempotent retries do not consume quota. Invitation acceptance and request submission require transactional capacity checks to prevent concurrent overages. At limits, block only new over-limit actions; preserve existing data and read/export access. Downgrade behavior must never delete members, workflows or requests; apply lower limits at the next paid period and prevent new additions above the lower limit. Trials inherit the selected plan's entitlements, with no automatic paid conversion at trial end unless separately and explicitly approved. Enterprise is individually configured.

## 8. Security requirements

- RLS enabled on all API-exposed tables; default deny.
- Workspace membership/ownership enforced in RLS and trusted server logic.
- Service-role keys kept server-side and never committed or exposed in browser bundles.
- Validate request type, status transition, workflow/template version, and business field values on server.
- Test guessed record IDs, direct API access, cross-workspace reads/writes, and actor spoofing.
- Sanitize free text and protect against script/HTML injection.
- Private file uploads are out of scope until storage policies, type/size validation, retention, and access tests are approved.
- Avoid logging credentials or sensitive form contents.
- Add appropriate abuse controls and safe error handling.

## 9. Notification plan

Potential events: submitted, returned, approved/rejected, resubmitted, task due/assigned, workflow deactivated.
Initial reliable source of truth is the app's request queue and activity history. Email can be added after provider/domain selection. Keep sensitive content out of email; link to authenticated records. Track delivery state and retry idempotently if email is enabled. No SMS, push, or realtime promises in v1.

## 9. Test plan

**Unit:** request validation by type, date/amount rules, status transition matrix, template/workflow activation, report calculations.

**Database/security:** unauthenticated denial, member workspace scope, cross-workspace denial, status transition enforcement, invitation token replay/expiry tests, seat-limit enforcement, actor/role spoofing denial, RLS tests against real policies, FK/unique constraints.

**Integration:** draft create/edit, submit, approve/reject/return/resubmit, atomic activity creation, template/workflow version snapshot, task lifecycle, recovery/session behavior, clean migration and upgrade migration.

**End-to-end journeys:**
1. Owner signs in and configures workspace.
2. Creates purchase request draft, submits it, sees it in queue, approves it.
3. Views activity history and verifies the event sequence.
4. Creates leave request, returns it for changes, edits and resubmits.
5. Filters reports and reconciles counts to records.
6. Signs out; private routes and APIs deny access.

Release gates: acceptance criteria pass, RLS/security tests pass, no unresolved critical/high issues, migration/recovery reviewed, secrets verified, responsive/accessibility checks pass, public policies match real behavior, production smoke tests pass.

## 10. Incremental development sequence

**Phase 0 — Approval and setup:** confirm stack, multi-user workspace scope, role matrix, auth/invitations, region, backups, email, uploads, billing provider and retention. Create repo and infrastructure only after approval.

**Phase 1 — Secure foundation:** app shell, responsive navigation, authentication/recovery, workspace creation, owner/admin invitations, member acceptance/revocation, role and stage-assignment permissions, transactional seat enforcement, migrations, RLS and security tests.

**Phase 2 — Request engine:** types/forms, validation, draft save/edit, reference generation, submit/status lifecycle, list/detail, activity events.

**Phase 3 — Review and tasks:** approval queue, approve/reject/return/resubmit, task lifecycle, workflow version validation.

**Phase 4 — Templates/workflows:** supported template schema, simple workflow editor, safe activation/versioning.

**Phase 5 — Dashboard/reports:** real counts, queues, status/type/time reports, reviewed CSV export if approved.

**Phase 6 — Hardening:** end-to-end/security tests, accessibility/responsive review, backup/export/recovery validation, error handling/logging, policy/support review, staged deployment and smoke tests.

Do not begin the other four products in parallel before the first product milestone and customer feedback.

## 12. Decisions required before implementation

- Confirm stack and project template.
- Multi-user, one private workspace per subscription, role separation and private-by-default request visibility are approved planning decisions; preserve them in implementation.
- Confirm email/password and verified-email policy.
- Decide MFA requirement.
- Select hosting/database region after target-market and provider review.
- Decide whether attachments are essential in v1.
- Select email notification provider or defer email.
- Confirm audit events and export scope.
- Confirm backup, recovery, retention, and deletion process.
- Approve final v1 request types and fields.
- Build the guided sequential Workflow Builder in v1; enforce stage limits by plan and assign each stage to an active member.
- Invitation and membership lifecycle is approved; trial activation, subscription-state handling and public self-service checkout remain open.

**Document control:** This blueprint is a planning baseline. Changes affecting scope, cost, security, or data handling require approval and should be recorded before implementation.

## 13. Recommended lifecycle, reports and notifications

- Allocate workspace/year request numbers transactionally; proposed display format `REQ-YYYY-000001`, using workspace timezone for year.
- Permit requester draft edit/delete; retain submitted records. Returned requests are corrected and resubmitted with a new version/submission event, retaining previous decisions and comments.
- Archive terminal requests as a reversible visibility change, not a hard delete.
- Support standalone and request-linked tasks; linked request content remains protected by request-level access.
- Owner reports are workspace-wide; members see their own data; Admin sees safe non-identifying aggregates only. No private request drill-down without requester/active approver access.
- Use typed request forms and controlled general fields; defer arbitrary logic, branching, scripting and external hooks.
- Reject/Return require decision reasons; approval comment optional. Requester can cancel in-flight request; Owner may cancel in-flight request with a recorded reason. Final decisions are terminal.
- In-app notification events are in MVP; email provider choice and sender verification are deferred until launch planning.
