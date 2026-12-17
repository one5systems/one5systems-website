# Inventory & Orders — Functional Specification

**Document status:** Proposed functional baseline  
**Product position:** Product 04 — planned, not available.

## 1. Product objective

Provide a reliable operational record of products, stock locations, stock movements, purchasing and customer orders. Every quantity change should be explainable through a traceable transaction.

## 2. Navigation and screens

1. **Inventory Dashboard:** stock summary, low-stock items, open purchase orders, open sales orders and recent movements.
2. **Products:** catalogue list, search, filters, product detail and create/edit forms.
3. **Categories & Units:** category tree, unit definitions and conversion rules if supported.
4. **Locations:** warehouse/store/branch list and location detail.
5. **Stock on Hand:** quantity by product and location, reserved/available quantities where reservation is implemented.
6. **Stock Movements:** receipts, issues, transfers, returns, adjustments and opening balances.
7. **Purchase Orders:** supplier order list, create/edit, approval state, expected delivery and receiving.
8. **Goods Receiving:** record received quantities, shortages, overages, damaged items and receiving evidence.
9. **Sales Orders:** customer orders, line items, fulfilment status and order detail.
10. **Picking & Dispatch:** pick lists, packed quantities, dispatch references and fulfilment status.
11. **Suppliers & Customers:** contact and transaction references.
12. **Returns & Adjustments:** return authorisation, inspection outcome and stock disposition.
13. **Replenishment:** minimum thresholds and suggested purchase quantities.
14. **Reports:** stock levels, movement history, ageing, order status and supplier performance.
15. **Settings:** SKU rules, numbering, locations, roles, import/export and stock policies.

## 3. Core data fields

### Product
SKU (unique), name, description, category, unit of measure, variants, barcode (optional), image, active state, cost/selling price fields where relevant, reorder threshold and preferred supplier.

### Stock movement
Movement reference, product, quantity, unit, source/destination location, movement type, reason, linked order/return, actor, timestamp and supporting evidence.

### Purchase order
Supplier, order date, expected date, line items, quantities, unit costs, currency, status, notes and receiving history.

### Sales order
Customer, order date, line items, quantities, requested fulfilment date, status, allocation/reservation, dispatch reference and notes.

## 4. Lifecycle and statuses

Purchase order: **Draft, Submitted, Approved (if approval configured), Sent, Partially Received, Received, Cancelled, Closed**.  
Sales order: **Draft, Confirmed, Allocated, Picking, Packed, Dispatched, Delivered (only with delivery confirmation), Cancelled, Returned**.  
Stock movement: **Draft (where applicable), Posted, Reversed**. Posted movements should not be silently edited; corrections should create reversal/correction records.

## 5. Core actions

- Create and maintain product records.
- Import catalogue data with validation and duplicate detection.
- Record opening stock and physical counts.
- Receive stock against purchase orders.
- Transfer stock between locations.
- Create and fulfil sales orders.
- Reserve/release stock where enabled.
- Record returns, damage and adjustments with reasons.
- Generate reorder suggestions.
- Export authorised product, stock and order reports.

## 6. Roles and permissions

- **Inventory clerk:** view stock, record permitted receipts/issues and perform counts.
- **Purchasing user:** create and manage purchase orders.
- **Sales/order user:** create and track customer orders.
- **Supervisor:** approve defined adjustments and review exceptions.
- **Administrator:** configure products, locations, units and permissions.
- **Owner:** manage workspace, security, data and subscription.

Sensitive adjustments, write-offs, reversals and exports should require elevated permission. Enforce permissions server-side.

## 7. Notifications

Potential alerts: low stock, purchase order due, partial receipt discrepancy, order ready to pick, fulfilment delay, failed import and unusual adjustment. Threshold alerts must avoid repeated noisy notifications and support acknowledgement.

## 8. Reports

Stock on hand by location; low stock; stock movement ledger; inventory ageing; stock adjustment reasons; purchase order status; supplier lead time; sales order fulfilment; returns; product movement. Any valuation report must state its costing method and limitations.

## 9. Integrity, security and reliability

- Use transactional stock posting to prevent lost updates and negative-stock race conditions.
- Maintain a movement ledger; do not treat a manually edited balance as the source of truth.
- Validate unique SKUs, units, quantities and location references.
- Record actor, timestamp and reason for every posted movement.
- Define concurrency behaviour for simultaneous receiving and order allocation.
- Validate imports and provide row-level error reports.
- Secure product images and attachments.
- Define backups, reconciliation, retention and exports.

## 10. Acceptance criteria

1. Product SKU uniqueness is enforced.
2. Opening balances and posted movements produce correct stock-on-hand totals.
3. Every posted movement has actor, timestamp, type and reason/reference.
4. Transfers decrement source and increment destination atomically.
5. Receiving against a purchase order updates received quantities correctly.
6. Sales order allocation cannot exceed available stock unless an authorised backorder policy exists.
7. Reversals preserve the original movement history.
8. Reports reconcile to the stock ledger.
9. Unauthorised users cannot post adjustments or access restricted locations.
10. Import errors are actionable and do not partially corrupt catalogue data.
11. Backup/restore and concurrency tests pass.

## 11. Exclusions pending approval

No full accounting ledger, tax engine, payment gateway, advanced manufacturing resource planning, guaranteed ecommerce connector, automatic supplier purchasing or accounting-grade valuation is implied.
