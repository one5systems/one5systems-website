# ONE5 Systems — Product Functional Specifications

These documents define proposed screen-by-screen functional baselines for the five independent ONE5 products. They are planning artifacts, not claims of current availability or final commercial commitments.

## Specifications

1. [Workflow & Approvals](workflow-approvals-functional-spec.md) — first product in development.
2. [Helpdesk & Support](helpdesk-support-functional-spec.md) — planned.
3. [Field Service Management](field-service-functional-spec.md) — planned.
4. [Inventory & Orders](inventory-orders-functional-spec.md) — planned.
5. [Booking & Appointments](booking-appointments-functional-spec.md) — planned.

## How to use these documents

Each specification outlines the product objective, navigation and screens, core data fields, lifecycle statuses, user actions, permission model, notifications, reports, security/reliability requirements, acceptance criteria and explicit exclusions.

Before implementation, each product specification must be reviewed against customer discovery, technical feasibility, security/privacy requirements, accessibility, hosting and operating costs, and the independent product's pricing model. Decisions should be versioned rather than silently changing scope.

## Shared product principles

- Each product is independently usable and independently subscribed to; there is no mandatory bundle.
- Build only what the product's defined operational problem requires.
- Enforce authorization on the server, not only in the interface.
- Keep important state changes traceable.
- Make data export, retention, backup and recovery part of launch readiness.
- Do not advertise integrations, notifications, automation or advanced features until they are implemented and tested.
- Keep future capabilities clearly separate from the initial release scope.
