# Helpdesk & Support — Functional Specification

**Document status:** Proposed functional baseline  
**Product position:** Product 02 — planned, not available  
**Subscription:** Independent product; no final price or plan limits established.

## 1. Product objective

Provide a central case-management workspace for customer and internal support. Every request should have a reference, requester, category, priority, owner, status, conversation history and resolution record.

## 2. Navigation and screens

1. **Support Dashboard:** new, unassigned, open, waiting, overdue and recently resolved ticket counts; workload and trend summaries.
2. **Inbox / All Tickets:** searchable queue with filters for status, priority, channel, category, team, assignee, requester and date.
3. **Ticket Detail:** requester profile, subject, description, messages, attachments, internal notes, assignment, priority, status, linked records and event history.
4. **New Ticket:** agent-created case form; public intake form may be a separate configurable entry point.
5. **Customers & Organisations:** contact directory, organisation records and linked ticket history.
6. **Teams & Queues:** team membership, queue rules, assignment and workload views.
7. **Knowledge Base:** article list, editor, categories, draft/published state and public visibility settings.
8. **Canned Responses:** approved reusable reply snippets.
9. **Automation Rules:** condition/action rules for routing, tagging, assignment and reminders; changes require validation and test mode.
10. **Reports:** volume, backlog, first response, resolution, reopen and satisfaction metrics.
11. **Admin Settings:** business hours, holidays, priorities, categories, statuses, roles, notification templates and channel configuration.

## 3. Ticket fields

- Ticket reference (system generated).
- Subject (required).
- Description/body (required).
- Requester name and contact (required for external ticket).
- Organisation (optional).
- Category and subcategory.
- Priority (for example low, normal, high, urgent; final labels configurable).
- Status.
- Assigned team and agent.
- Source/channel (only channels actually integrated).
- Tags.
- Attachments.
- Related ticket or asset (optional).
- Created, first-response, updated and resolved timestamps.
- Resolution summary and closure reason.

## 4. Ticket lifecycle

Proposed statuses: **New, Open, In Progress, Waiting on Customer, Waiting on Internal Team, Escalated, Resolved, Closed, Reopened**. The product must define allowed transitions and who can perform them. Closed tickets should retain history; reopening should preserve previous resolution details.

## 5. Core actions

- Create tickets manually or through enabled intake channels.
- Assign, reassign, prioritise, categorise and tag.
- Reply publicly or add internal-only notes.
- Attach files and associate a customer/organisation.
- Merge duplicates with a preserved reference trail, if included.
- Escalate to a team or specialist.
- Link and reuse knowledge articles.
- Resolve, close and reopen within policy.
- Search and export authorised records.

## 6. Roles and permissions

- **Requester:** submit and view own cases through an enabled portal or intake channel.
- **Agent:** view assigned/queue tickets, reply, add internal notes and update permitted fields.
- **Team lead:** manage queue assignments, escalations and team-level reporting.
- **Administrator:** configure users, roles, categories, channels, business hours and rules.
- **Owner:** control workspace, security, exports and subscription settings.

All access must be enforced on the server. Internal notes, private attachments and customer data must not leak through public endpoints or notifications.

## 7. Notifications and service targets

Potential events: ticket received, assignment, public reply, internal escalation, waiting-on-customer reminder, service-target warning, resolution and reopen. Configurable business hours and holidays must govern any response-time target. A target is not a contractual SLA unless separately defined and sold.

## 8. Reporting

Ticket volume by period/category/channel; backlog ageing; unassigned queue; first response time; resolution time; reopen rate; tickets per agent/team; escalation rate; customer feedback. Define whether metrics use calendar or business hours and exclude test/spam records transparently.

## 9. Security and reliability requirements

- Strict separation of public replies and internal notes.
- Server-side role and ticket-scope checks.
- Safe attachment upload, download and retention.
- Rate limits and spam/abuse controls for public intake.
- Idempotent channel webhooks and duplicate-message handling.
- Message delivery/error status where integrations provide it.
- Auditable assignment, status and priority changes.
- Data export, retention, backup and deletion procedures.

## 10. Acceptance criteria

1. A ticket can be created and receives a unique reference.
2. Tickets appear in the correct queue and can be searched/filtered.
3. Assignment and status changes are recorded in history.
4. Public replies and internal notes are clearly separated in UI, storage and API responses.
5. Unauthorised users cannot read tickets, notes or attachments.
6. Reopened cases preserve previous conversation and resolution context.
7. Service metrics match defined business-hour calculations.
8. Failed channel delivery is visible and does not silently mark a message as delivered.
9. Reports reconcile to ticket records.
10. Responsive and keyboard-accessible agent workflows pass testing.

## 11. Exclusions pending approval

No 24/7 support service, guaranteed response SLA, specific messaging channel, AI-generated customer response, telephony system, social-media integration or customer portal is promised until designed, connected and tested.
