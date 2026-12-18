# Workflow & Approvals — Functional Specification

**Document status:** Owner-approved planning baseline (multi-user first release; private-by-default request visibility approved)  
**Product position:** Product 01 — first in development  
**Initial operating model:** One private workspace per subscription, with owner-managed members and role-based access  
**Commercial status:** Planned launch packages are defined in `/pricing.html`; applications are not yet available for purchase.

## 1. Product objective

Provide a focused request-to-decision workspace for routine internal business approvals. The initial release should cover purchase requests, expense approvals, leave requests, document sign-offs and configurable general business requests. The product must make the request, supporting information, current owner, decision and history understandable in one place.

## 2. Primary navigation and screens

1. **Dashboard** — summary cards for awaiting review, returned for information, recently decided and overdue actions; recent activity; shortcuts to create or review a request.
2. **Requests** — searchable list with filters for request type, status, submitter, date and assigned reviewer; create, open, edit draft and view details.
3. **New Request** — select request type, complete the relevant form, attach evidence, save draft or submit.
4. **Request Detail** — request summary, form answers, attachments, current stage, reviewer, comments, decision actions and complete activity timeline.
5. **Workflow Builder** — create/edit workflow name, category, form schema, stage sequence, reviewer assignment and activation state.
6. **Tasks & Assignments** — actions awaiting the owner, due dates, task status, linked request and follow-up notes.
7. **Templates** — reusable form/workflow starting points; duplicate, edit, activate or archive a template.
8. **Reports & Insights** — request volume, status distribution, ageing, completion time and stage bottlenecks.
9. **Activity History** — filterable chronological event log across the workspace.
10. **Settings** — workspace profile, categories, statuses, defaults, notification preferences, access settings and data controls.

## 3. Initial request types and fields

### Purchase request
- Request title (required)
- Requested by: authenticated workspace member
- Supplier/vendor (optional)
- Item or service description (required)
- Business justification (required)
- Estimated amount and currency (required)
- Needed-by date (optional)
- Cost centre/category (optional)
- Supporting quotation or attachment (optional)

### Expense approval
- Expense description (required)
- Expense date (required)
- Amount and currency (required)
- Expense category (required)
- Business purpose (required)
- Merchant/vendor (optional)
- Receipt or evidence attachment (recommended)
- Additional notes (optional)

### Leave request
- Leave type (required)
- Start date and end date (required)
- Partial-day indicator and time range (optional)
- Reason or note (optional, configurable)
- Handover note (optional)

### Document sign-off
- Document title (required)
- Document type/category (required)
- Document file or secure reference (required)
- Purpose/context (required)
- Requested review date (optional)
- Required reviewers (configured by workflow)

### General request
- Configurable title, description, category, required fields, dates, amount, attachments and reviewer instructions.
- Workflow administrator defines field labels, types, requiredness and help text; avoid arbitrary executable logic in the initial builder.

## 4. Core statuses

- **Draft** — saved but not submitted.
- **Submitted** — formally submitted and awaiting workflow processing.
- **Pending review** — currently awaiting a decision.
- **Returned** — sent back for clarification or correction.
- **Resubmitted** — returned request submitted again.
- **Approved** — all required approval stages completed successfully.
- **Rejected** — declined by an authorised reviewer.
- **Cancelled** — withdrawn or cancelled under permitted rules.
- **Archived** — removed from active working views while retained according to retention policy.

Status transitions must be controlled by the workflow. A request must not become Approved merely because a user edits a status field.

## 5. Key user actions

- Create, save, edit and submit a draft.
- View and download authorised attachments.
- Approve, reject or return a pending request with a recorded comment where required.
- Resubmit a returned request with a change summary.
- Assign or reassign the next reviewer where permitted.
- Add internal comments or follow-up notes.
- Search, filter, sort and export authorised records.
- Create, test, activate, deactivate and duplicate workflow templates.
- Archive records without silently deleting their audit history.

## 6. Permissions model

### First-release multi-user model
Multi-user collaboration is included from the first development release. Each subscription owns one private workspace. The owner invites members; there is no public workspace directory or unrestricted self-service joining. The owner counts toward the plan's active-member allowance.

**Approved permission and visibility model:** separate workspace roles from approval authority. Request visibility is private by default; membership in a workspace does not grant blanket access to every request. Explicit request-sharing controls are excluded from v1 to keep access rules clear and secure.
- **Owner:** full workspace control, billing authority, member management and visibility of all workspace requests; ownership cannot be transferred by an admin.
- **Workspace Admin:** available on Professional and Business; manage members, settings, templates and workflows, but does not automatically receive request-content access, transfer ownership, control billing ownership or approve requests. Admins see request content only when they are the requester or an active assigned approver.
- **Member:** create and track their own requests and manage their own drafts. They cannot browse other members' private requests.
- **Assigned approver:** a member assigned to the active workflow stage may view the request and the information necessary to decide it while that assignment is active. Approval authority comes from the stage assignment, not the workspace role.
- **Other members:** no request-content access unless they are the requester, owner or active assigned approver.

A user may be both a requester and an approver on different requests. Admin status alone never grants approval authority. Dashboard cards, request lists, search, activity history, reports, exports, task details, comments, notifications and attachment links must apply the same request-level visibility rules; aggregate metrics must not reveal another member's private request data. Enforce every visibility and action rule server-side and in RLS; never rely on hidden UI controls. No user may approve outside their assigned stage.

### Invitation and membership lifecycle (approved baseline)
1. The Owner may invite a person by email as a Member, and may grant Workspace Admin only on Professional or Business. A Workspace Admin may invite and revoke Members, but may not invite, promote or demote Workspace Admins, change the Owner, or change billing ownership. Members and approvers cannot invite people.
2. Invitations are addressed to one normalized email address. There are no public invite links, workspace discovery or open registration into a workspace.
3. An invitation is valid for 7 days, is single-use and is bound to the invited email address. Store only a cryptographic token hash. The invitee must sign in or create an account, verify that exact email address, and explicitly accept the invitation.
4. Creating or pending an invitation does not consume an active-member seat. Acceptance must re-check the current plan and available seats transactionally. If the workspace is full, acceptance is blocked with a clear explanation; no existing member is removed automatically. The invitation remains pending until it expires or is revoked, and the owner/admin can free a seat or change the plan before the invitee retries.
5. Resending an invitation invalidates the previous token and issues a new single-use token with a fresh 7-day expiry. The inviter may revoke a pending invitation at any time. Expired or revoked tokens cannot be used.
6. The inviter can cancel a pending invitation. The Owner may change any member role or remove any non-owner member. A Workspace Admin may remove Members only; they cannot remove the Owner or another Admin. Only the Owner can grant/revoke the Admin role.
7. Removing a member immediately ends workspace access, including request, task, attachment, report and activity access. Keep their authored requests, decisions and audit history; do not delete historical records. Revoke their active stage assignments and require the Owner/Admin to assign a replacement before affected workflows can proceed. A removed person can rejoin only through a new invitation and fresh acceptance.
8. The Owner cannot remove themselves or transfer ownership through the member-management screen. Ownership transfer is outside MVP.

**Invitation journey:** an authorised inviter enters the invitee's email and permitted role; the system normalizes the address, checks inviter permission and plan eligibility, then creates a pending invitation and sends a neutral invitation email containing a one-time link. The invitee opens the link, signs in or creates an account, verifies the exact invited email, reviews workspace name and offered role, and explicitly accepts. Acceptance revalidates token state, email match, inviter/workspace status and seat availability atomically; success creates active membership and consumes the token. Errors clearly distinguish expired/revoked invitation, wrong signed-in email, already accepted invite and workspace seat limit, without leaking workspace data to unauthorised visitors. The inviter can see pending/accepted/expired/revoked status and resend or revoke pending invites. The email delivery provider remains a separate launch decision; do not expose or log raw invitation tokens.

## 7. Notifications

Potential in-app and email events:
- Request submitted.
- Review assigned or reassigned.
- Request returned for clarification.
- Request resubmitted.
- Request approved or rejected.
- Due date approaching or action overdue.
- Workflow configuration changed.

Notifications must link to the correct authenticated record, avoid exposing sensitive request details in subject lines, respect user preferences and record delivery failures where applicable. Email delivery is not a launch promise until a provider and operational policy are selected.

## 8. Reports

- Requests by type and period.
- Current status distribution.
- Pending requests by age.
- Average time from submission to final decision.
- Time spent at each approval stage.
- Returned and rejected request trends.
- Workload by reviewer when multi-user support exists.

Reports must define their time zone, date range and calculation method. Do not imply that approval equals payment, reimbursement, payroll processing or document e-signature unless those capabilities are separately implemented.

## 9. Validation, security and reliability

- Validate required fields and amount/date formats on both client and server.
- Store timestamps consistently and display them in the workspace time zone.
- Keep an append-only or otherwise tamper-evident event history for material request actions.
- Restrict attachment access to authorised users; validate file type and size.
- Protect sessions, enforce active-membership and role-scoped data access, and rate-limit sensitive actions.
- Define backup, restore, export and deletion/retention procedures before customer launch.
- Prevent duplicate submissions from accidental repeated clicks.
- Use transactional updates for approval stage changes so two simultaneous actions cannot create contradictory outcomes.

## 10. Commercial entitlements and quota enforcement

The application must enforce the public Workflow & Approvals price-book limits on the server and database-backed operations. Limits are per workspace and subscription billing cycle:

| Entitlement | Starter | Professional | Business |
|---|---:|---:|---:|
| Monthly list price | $12 | $29 | $59 |
| Annual prepaid price | $120 | $290 | $590 |
| Active members (owner included) | 3 | 10 | 25 |
| Active workflows | 5 | 20 | 50 |
| Submitted requests per billing cycle | 100 | 1,000 | 5,000 |
| Sequential approval stages per workflow | 1 | 3 | 5 |
| Workspaces | 1 | 1 | 1 |

Rules:
- Count the owner as one active member. Pending invitations do not consume a seat until accepted; invitation acceptance must lock/check capacity transactionally to prevent races.
- Count active members only; revoked members do not consume a seat. Do not silently remove members when a subscription changes.
- Count active workflows only. Deactivating a workflow frees an active-workflow slot but does not alter existing request snapshots/history.
- Count successfully submitted requests, not drafts, against the cycle allowance. Failed validation and duplicate retries must not consume additional quota.
- The billing period is the subscription's authoritative period, not the user's local calendar month. Trials use the same plan entitlements but must have a clear cycle/quota start date.
- Enforce limits in trusted server-side operations and database transactions; never rely on disabled UI controls or client-supplied plan values.
- At a limit, preserve read/export access and existing records. Block only the action that would exceed the entitlement and explain the limit and reset/upgrade path. Never delete or mutate customer data because of a plan change.
- Downgrades take effect at the next paid period unless a clearly disclosed policy is approved; if existing usage exceeds the lower tier, prevent new over-limit additions while preserving existing records.
- Enterprise entitlements are individually configured and must not be assumed from Business limits.

## 11. Acceptance criteria

1. The owner can create and save each initial request type as a draft.
2. Required fields are validated before submission.
3. Submission creates a traceable request with a unique reference and timestamp.
4. The request appears in the correct pending queue.
5. An authorised reviewer can approve, reject or return it; each action records actor, time and relevant comment.
6. A returned request can be corrected and resubmitted without losing its prior history.
7. Final approval occurs only after every required stage is completed.
8. Search and filters return consistent results and do not expose unauthorised records.
9. Dashboard and reports reconcile with the underlying request records.
10. Workspace membership, role permissions, approval assignments and cross-workspace denial are verified with positive and negative tests.
11. Keyboard navigation, responsive layouts, readable validation errors and accessible labels are tested.
12. Backup/restore and attachment access controls are tested before production release.

## 12. Explicit exclusions until separately approved

No payment execution, payroll processing, legally binding e-signature, accounting ledger, public API, AI approval decisions, complex BPMN engine or multi-tenant enterprise administration is implied by this baseline.

## 14. Authentication, files and data lifecycle — planning baseline

Recommended initial authentication: Supabase Auth email/password, verified email required before workspace access, secure password reset, neutral authentication errors, and protected server routes. MFA is optional for initial development but encouraged; assess mandatory MFA before commercial launch after recovery and usability testing.

Supporting attachments are recommended for v1 because purchase, expense and document review need evidence. Use private storage only, initially allow PDF, JPG/JPEG, PNG, DOCX and XLSX, with a 10 MB per-file limit. Validate size and allowed file type server-side, check access against the parent request's permission rules, and issue authorised short-lived downloads rather than public URLs. File-count and total workspace storage quotas must be defined and enforced before implementation. No executable files or public upload links.

Submitted request records, decisions and security-relevant activity history should remain preserved while the workspace exists. Ordinary users must not modify or erase decision/audit records. Audit entries should not contain passwords, raw invitation tokens, unnecessary sensitive data or attachment contents. Draft deletion, archival and record-level retention need explicit UX and policy rules.

Workspace owner export should provide structured business records and an attachment manifest, with export permissions and event logging. Workspace/account deletion must require confirmation, offer export, revoke access/invitations, and follow a documented deletion and retention schedule. Exact retention periods and legal obligations remain launch decisions. Do not promise instant deletion from provider backups unless verified.

Free-tier backup and recovery capabilities must be verified before accepting customer business data. A documented export and restore test is required; no RPO/RTO or backup guarantee should be advertised without provider verification.

## 15. Recommended request lifecycle and reporting defaults

- Workspace-scoped reference format: `REQ-YYYY-000001`, year based on workspace timezone, allocated atomically to avoid duplicate numbers under concurrent submissions.
- Requester may edit/delete own drafts. Submitted requests are not hard-deleted in normal product flows.
- Returned requests remain in Returned status during correction; resubmission records a new submission/version event and returns them to the active approval queue while preserving earlier decisions and comments.
- Requester and authorised owner may archive terminal requests. Archive hides records from default active views but retains data and history.
- Tasks may be standalone or linked to a request. Task access never grants access to private linked request contents.
- Owner reports show workspace-wide operational metrics. Members see their own metrics. Admins may see non-identifying aggregate metrics and workspace usage, not private request titles, amounts, identities or drill-down unless they are requester or assigned approver. Avoid aggregate views that reveal individual private records.
- Initial forms use typed fields for the five request types and controlled general-request fields. No arbitrary scripts, formulas, external API hooks or complex conditional logic in v1.
- Reject and Return require a reason; Approve allows an optional comment. Store actor, stage, timestamp and decision in protected history.
- Requester may cancel an in-flight request before a final decision. Owner may administratively cancel an in-flight request with a reason and audited event. Final approved/rejected requests cannot be cancelled.
- In-app notifications for assignments, submissions, returns and final decisions are MVP. Email notifications depend on selecting a provider and verifying sender/domain setup; no provider or paid service is selected yet.
