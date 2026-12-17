# Workflow & Approvals — Functional Specification

**Document status:** Proposed functional baseline  
**Product position:** Product 01 — first in development  
**Initial operating model:** Single owner workspace; extensible architecture for later multi-user roles  
**Commercial status:** Not available for purchase; this document does not define final plan entitlements.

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
- Requested by (workspace identity in initial owner-only release)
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

### Initial owner
The first release is planned for one authenticated owner. The owner can configure workflows, create and review requests, view workspace records, manage settings and export data.

### Later role model (not assumed for first release)
- **Requester:** create and view own requests; respond to returns.
- **Reviewer:** view assigned requests; approve, reject or return within authority.
- **Workflow administrator:** configure forms, stages and routing.
- **Workspace owner:** manage users, settings, data exports and retention.
- **Read-only auditor:** view authorised records and history without changing them.

Permission checks must be enforced server-side, not only by hiding buttons in the interface. A user must not approve a request outside their assigned stage or authority.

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
- Protect sessions, enforce owner-scoped data access and rate-limit sensitive actions.
- Define backup, restore, export and deletion/retention procedures before customer launch.
- Prevent duplicate submissions from accidental repeated clicks.
- Use transactional updates for approval stage changes so two simultaneous actions cannot create contradictory outcomes.

## 10. Acceptance criteria

1. The owner can create and save each initial request type as a draft.
2. Required fields are validated before submission.
3. Submission creates a traceable request with a unique reference and timestamp.
4. The request appears in the correct pending queue.
5. An authorised reviewer can approve, reject or return it; each action records actor, time and relevant comment.
6. A returned request can be corrected and resubmitted without losing its prior history.
7. Final approval occurs only after every required stage is completed.
8. Search and filters return consistent results and do not expose unauthorised records.
9. Dashboard and reports reconcile with the underlying request records.
10. Owner-scoped access is verified with negative tests, including attempts to access another workspace's records.
11. Keyboard navigation, responsive layouts, readable validation errors and accessible labels are tested.
12. Backup/restore and attachment access controls are tested before production release.

## 11. Explicit exclusions until separately approved

No payment execution, payroll processing, legally binding e-signature, accounting ledger, public API, AI approval decisions, complex BPMN engine or multi-tenant enterprise administration is implied by this baseline.
