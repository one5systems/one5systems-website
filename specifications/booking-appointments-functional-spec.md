# Booking & Appointments — Functional Specification

**Document status:** Proposed functional baseline  
**Product position:** Product 05 — planned, not available.

## 1. Product objective

Help appointment-led businesses publish services and availability, accept bookings, manage schedule changes and maintain reliable customer and appointment records.

## 2. Navigation and screens

1. **Booking Dashboard:** today's appointments, upcoming bookings, cancellations, no-shows and capacity summary.
2. **Calendar:** day/week/month views, filters by staff, service, location and resource.
3. **Appointments:** searchable list with status, customer, service, time, assigned staff and booking source.
4. **Appointment Detail:** customer, service, time, assigned resource, answers, notes, status, communication history and event timeline.
5. **Services:** service name, description, duration, buffers, price display, location and booking requirements.
6. **Availability & Hours:** opening hours, staff hours, breaks, holidays, blocked periods and advance-booking rules.
7. **Staff & Resources:** staff profiles, working patterns, skills, rooms/equipment and resource availability.
8. **Customers:** customer contact information, booking history and permitted notes.
9. **Public Booking Page:** customer-facing service selection, slot selection and booking form.
10. **Booking Rules:** notice periods, cancellation window, rescheduling policy, slot intervals and maximum advance booking.
11. **Notifications:** confirmation, reminder, reschedule and cancellation templates for implemented channels.
12. **Waitlist:** optional list of customers interested in unavailable time slots.
13. **Reports:** bookings, utilisation, cancellation, no-show, service popularity and lead time.
14. **Settings:** locations, time zones, language, branding, access and integrations.

## 3. Appointment fields

Booking reference, customer name, email/phone as required, service, service duration, start/end time, time zone, location, staff/resource, booking answers, customer notes, internal notes, booking source, status, payment/deposit state only if payment is implemented, notification status and event history.

## 4. Lifecycle and statuses

Proposed statuses: **Requested, Pending Confirmation, Confirmed, Checked In, In Progress, Completed, Cancelled, Rescheduled, No-show**. The product must distinguish a booking request awaiting approval from a confirmed reservation. Payment status, if later added, must remain separate from appointment status.

## 5. Core actions

- Create and publish services.
- Set working hours and bookable availability.
- Create a staff or resource calendar.
- Accept customer bookings through the public page.
- Create bookings manually for phone/in-person requests.
- Confirm, reschedule, cancel and mark attendance.
- Block time for holidays, breaks and maintenance.
- Configure reminders and customer booking policies.
- Manage waitlist entries if enabled.
- Export appointment schedules and reports.

## 6. Roles and permissions

- **Customer:** create and manage own booking through permitted public/customer flows.
- **Receptionist:** create and change appointments, manage customer contact details.
- **Staff member:** view own schedule and relevant appointment details.
- **Manager:** manage staff schedules, services and operational reports.
- **Administrator/owner:** configure workspace, locations, policies, access, data and subscription.

A customer must not view another customer's booking. Staff should only access information needed for assigned appointments.

## 7. Notifications

Potential events: booking received, booking confirmed, reminder due, appointment changed, appointment cancelled, waitlist slot available and staff assignment changed. Support only channels actually connected and tested. Failed reminders should be visible to administrators and must not change booking state.

## 8. Reports

Bookings by day/week/month; service popularity; utilisation by staff/resource; cancellation rate; no-show rate; booking lead time; peak demand; repeat customer bookings. Define treatment of cancelled and rescheduled appointments so metrics remain consistent.

## 9. Scheduling and security requirements

- Re-check availability transactionally at booking confirmation to prevent double booking.
- Handle time zones and daylight-saving transitions correctly.
- Apply service duration and buffer rules consistently.
- Use rate limits and abuse protection on public booking forms.
- Validate contact data and protect customer notes.
- Collect only necessary customer information.
- Separate appointment state from any future payment state.
- If calendar sync is introduced, define conflict resolution and external event ownership.

## 10. Acceptance criteria

1. Admin can define services, durations, resources and availability.
2. Public booking flow shows only eligible available slots.
3. Simultaneous booking attempts cannot confirm the same exclusive slot twice.
4. Booking records store time zone and render consistently.
5. Staff can view only permitted schedule/customer information.
6. Rescheduling and cancellation update availability and preserve history.
7. Notification failures are observable and do not corrupt booking state.
8. Reports reconcile to appointment records and documented calculation rules.
9. Public forms resist spam and validate inputs.
10. Mobile booking and calendar experiences pass accessibility and responsive testing.

## 11. Exclusions pending approval

No online payments, deposits, video meeting service, medical records, regulated clinical workflow, guaranteed calendar synchronisation, automated marketing campaigns or customer mobile app is implied.
