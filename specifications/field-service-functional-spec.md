# Field Service Management — Functional Specification

**Document status:** Proposed functional baseline  
**Product position:** Product 03 — planned, not available.

## 1. Product objective

Coordinate service jobs performed at customer premises. Connect the customer and site, work order, schedule, assigned technician, job execution evidence and completion outcome.

## 2. Navigation and screens

1. **Operations Dashboard:** today's jobs, unassigned work, delayed visits, jobs awaiting parts and completed jobs.
2. **Work Orders:** searchable list, filters, status board and create-work-order action.
3. **Work Order Detail:** customer/site, job description, priority, required skills, schedule, assigned team, checklist, parts, files, notes and event history.
4. **Schedule / Dispatch Board:** day/week view by technician, team, location or resource; assignment and rescheduling.
5. **Calendar:** individual and team schedules, working hours, leave and blocked time.
6. **Customers:** customer contacts and service history.
7. **Sites & Assets:** service addresses, access instructions, equipment and prior maintenance records.
8. **Technicians & Teams:** profiles, skills, availability and assignment eligibility.
9. **Checklists & Forms:** reusable inspection and completion forms.
10. **Parts & Materials:** job-related parts usage and replenishment flags; not a replacement for a full inventory system.
11. **Reports:** completion, overdue work, first-time fix, repeat visits, workload and utilisation.
12. **Settings:** job types, priorities, statuses, working hours, notification rules and access controls.

## 3. Work order fields

Reference, customer, service site, contact person, issue/request description, job type, priority, requested date, scheduled start/end, estimated duration, required skills, assigned team/technician, equipment/assets, parts required, safety/access notes, checklist, attachments, status, completion notes, labour time and follow-up reason.

## 4. Lifecycle and statuses

Proposed statuses: **New, Needs Review, Ready to Schedule, Scheduled, Dispatched, En Route (if supported), On Site, In Progress, On Hold, Awaiting Parts, Completed, Follow-up Required, Cancelled**. Status availability may depend on user role and configured workflow.

## 5. Core actions

- Create work order from customer request.
- Assign and reassign technician/team.
- Schedule, reschedule and block time.
- View job instructions in a mobile-friendly interface.
- Start/pause/complete work where time capture is enabled.
- Complete checklist and record readings.
- Upload photos/documents and capture customer acknowledgement if supported.
- Record materials used and follow-up requirements.
- Generate a service summary and export permitted job records.

## 6. Roles and permissions

- **Dispatcher:** create, triage, schedule and assign jobs.
- **Technician:** view assigned jobs, update permitted statuses, complete checklists and upload evidence.
- **Supervisor:** oversee teams, reassign jobs and review completion.
- **Administrator:** configure service types, users, skills, locations and policies.
- **Owner:** workspace, data, security and subscription administration.

Technicians should only access jobs and customer/site information required for their work. Sensitive site instructions and customer data need scoped access.

## 7. Notifications

Potential notifications: job assigned/reassigned, schedule changed, job approaching, technician delayed, job placed on hold, parts required, work completed and follow-up created. Customer notifications must be opt-in/configurable and sent only through implemented channels.

## 8. Reports

Jobs by status/type/period; overdue jobs; schedule utilisation; technician workload; average completion time; repeat visits; first-time fix rate; parts usage; cancellation reasons. GPS/travel analytics are not assumed.

## 9. Technical and operational requirements

- Mobile-first technician screens with large touch targets.
- Conflict detection for overlapping assignments and unavailable technicians.
- Time-zone-aware scheduling.
- Secure attachment handling and customer/site access controls.
- Auditable status and assignment history.
- If offline mode is later implemented, define local encryption, sync queues, conflict resolution and stale-data warnings.
- If location features are introduced, require clear purpose, user permission and retention controls; no continuous tracking by default.

## 10. Acceptance criteria

1. A work order can be created with required customer, site and job details.
2. Dispatcher can assign and schedule an eligible technician.
3. Conflicting schedules are detected before confirmation.
4. Technician sees assigned work and can update permitted fields.
5. Checklist and completion evidence remain linked to the work order.
6. Cancelled, delayed and follow-up jobs remain traceable.
7. Reports reflect job status and timing accurately.
8. Technician cannot access unrelated customers or jobs.
9. Mobile workflow works on supported screen sizes and degraded connectivity is handled safely.
10. Backup, attachment retention and restore procedures are tested.

## 11. Exclusions pending approval

No guaranteed route optimisation, continuous GPS tracking, payroll/timeclock, accounting, inventory valuation, offline capability or customer signature legality is implied.
