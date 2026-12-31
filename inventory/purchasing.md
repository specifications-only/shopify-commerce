---
id: inventory.purchasing
domain: inventory
depends_on: [inventory.ledger, fulfillment.execution]
produces: [supplier catalogue, purchase and receiving controls, cost layers, reconciliation]
---

# Purchasing, receiving and item costing

Inventory quantity and inventory value answer different questions. A purchase line authorizes an expected delivery. A physical receipt changes on-hand stock. A supplier bill and landed-cost adjustment change the merchant's operational valuation. A buyer return may reverse a portion of cost without creating a new purchase. Keep separate references and named counterparties at every step.

## Supplier records and ordering units

Supplier record stores stable key, contact destinations, permitted currencies, active sites, approved payment terms reference, lead-time estimate, catalog mappings, ordering calendars and current restrictions. A supplier mapping identifies shop stock item, external part number, pack quantity, minimum packs, order increment, quote currency, unit cost basis, effective interval and supplying account. Retain original manufacturer or supplier part number as text with leading zeros. A product can have several approved suppliers. An inactive supplier cannot receive new orders but remains available for open reconciliation.

Ordering a case of 12 creates inbound demand for 12 selling units, not one. A pack cannot be broken for supplier ordering unless mapping explicitly permits a different conversion. For positive unit requirement q, pack units b, minimum packs m and step k, choose smallest pack count p = m + k × ceil(max(0,ceil(q/b)−m)/k). If q=0 propose no order absent explicit manual override. Require b,m,k positive integers. Show both order units and selling units on purchase proposal and receipt.

**Example.** A shortage of 47 pieces, pack size 12, minimum two packs and increment two packs gives four packs or 48 units. A shortage of 49 needs six packs, 72 units. If the supplier changes to pack size 10 after approval, the old purchase retains 12. A revised order requires reviewed conversion of outstanding quantities and price.

## Replenishment worksheet

Per item and site configure target stock, reorder threshold, preferred supplier, expected lead days, minimum lead buffer and optional maximum storage. Suggested quantities are guidance. No unattended supplier purchase unless explicitly authorized by a separate reviewed workflow. A simple deterministic reorder rule compares available plus confirmed inbound due inside the planning horizon minus open backorder demand to the configured threshold. Do not subtract committed and held units again because they are already excluded from available.

Let P = A + confirmed due inbound − B. If P exceeds reorder threshold, suggested units zero. Otherwise q = max(0,target − P). Round q using current pack rule, show excess and warn above capacity. Exclude disputed inbound and late shipments without verified revised arrival. Default planning horizon = approved lead days plus buffer, interpreted as supplier workdays where configured. Expose exact inclusion by expected item and date. A missing due date or inaccessible supplier cost yields a warning and manual review, not a zero requirement.

A transfer proposal can substitute existing available stock at another authorized site. Show resulting source A, target projected availability and expected receipt date. Do not count a proposed transfer as confirmed inbound and a supplier order simultaneously for the same requirement. Mark worksheet as stale whenever relevant balance, supplier or expected date changes. Confirm against latest data before creating any document.

## Purchase order lifecycle

Draft includes supplier, billing currency, destination, expected receipt date, supplier lines, pack snapshot, item costs, optional freight and allowance, buyer contact and instructions. Every external-facing line has durable id and merchant reference. Approval evaluates active supplier, authorized amount, currency, positive quantities, confirmed destination and submitted documents. Above configured thresholds require an approver other than preparer. A purchase order approved for dispatch becomes ordered and contributes incoming commitments once. A supplier email or integration response can confirm receipt, propose changes or reject. An unresolved supplier decision remains visible separately from the order's local state.

| Action | Preconditions | Posted changes |
|---|---|---|
| Approve and place | latest draft journal, successful validation and approval | create purchase commitments and I per line. Persist one supplier notification |
| Confirm delivery change | unreceived balance, approved supplier revision | update expected date. Current inventory unchanged |
| Increase order | reviewed amendment and current supplier terms | add I for approved delta, preserve previous line evidence |
| Reduce order | unreceived and undispatched units only | remove I for approved delta and record change communication |
| Receive | verified arrival, source line, site and current remaining balance | decrease I and add physical A or U under [inventory ledger](ledger.md) |
| Reject on dock | document supplier discrepancy and actual custody | retain or close expected replacement explicitly. No A for rejected item |
| Close short | supplier-approved or exception-authorized remainder | remove residual I and retain short quantity and reason |
| Cancel order | no final receipt or approved partial closure | cancel unreceived quantities only. Do not reverse actual receipts |

If supplier delivery quantity exceeds remaining authority, quarantine the discrepancy outside ordinary sale until separately approved. Preserve evidence of actual physical custody. A validated overage enters approved unavailable stock, linked to its own authorized purchase adjustment, before release to A. Unknown stock at dock must never be counted as customer-purchasable. A shipment addressed to another location requires a reviewed redirect or transfer, not a destination overwrite after receipt.

## Receiving station

A receiving session identifies purchase order, supplier delivery reference, receiving location, operator, physical arrival instant, handling unit and ordered lines. Scan or enter supplier SKU, mapped inventory item, good quantity, inspection quantity, damage or discrepancy. Include serial or lot when item policy requires it. A serial-tracked unit uses a unique active serial binding per shop and item; re-entry after return links prior history. A lot can have expiry and release status. Unapproved, expired or quarantined lots may not satisfy ordinary customer reservations.

At commit validate accepted quantities against unreceived quantities and observed purchase revision. Repeated scanning events use distinct scan ids for different physical units. A repeated submission of the same receiving session returns original result. Duplicate supplier delivery reference with divergent contents opens discrepancy. A simultaneous receipt by another worker returns current remaining quantities and the operator's retained observations.

After receiving produce a report of approved ordered, previously received, new good, quarantined, rejected, short, supplier replacement due and remaining. For each accepted receipt line retain original pack conversion, actual selling quantity, currency and provisional unit-cost allocation. If the merchant requires inspection, place all goods in U and release to A only after approved review. A vendor return removes the correct physical bucket with a separate supplier credit reference.

## Landed cost and inventory layers

The following optional operational costing profile supports merchant margin and stock valuation. It does not establish statutory accounting. A reviewed accounting adapter may supply authoritative cost instead. Choose one profile per reporting ledger and do not mix unlike methods in a period silently.

For an accepted receipt line calculate booked merchandise cost from approved order quantity and price basis, less directly attributable supplier discounts. Add approved shared inbound charges using one declared allocation basis per charge: received physical quantity, positive merchandise value, approved weight or explicit ratios. Allocate integer minor units with the [residual rule](../pricing/engine.md). Reject a nonzero charge with all-zero weights unless a new reviewed allocation basis is supplied. Do not automatically include recoverable tax, refunds or unrelated supplier expenses. Show each component and decision.

Convert purchase currency to reporting currency using the approved acquisition event rate and record original amount, rate and effective instant. A later settlement conversion is separate. Store acquired layer id, location, item, receipt time, quantity, total cost, split per-unit cost and unconsumed ordinal ranges. Under the first-in-first-out profile consume earliest eligible receipt, then layer id, then unit ordinal. A transfer carries origin layer identity and booked basis to destination. A return references the original consumed cost where known, not the latest catalog cost. Quarantine has physical quantity even when valuation awaits inspection.

A provisional cost is not a known zero. A late freight invoice can allocate additional cost to prior receipt. Split correction across remaining and already consumed unit ordinals. Update current stock valuation through adjustment entries, and create historical margin adjustment for consumed units under posting-period policy. A finalized statement must be corrected by linked reversal or adjustment, not overwritten. Negative corrections cannot give a physical layer negative cost unless an explicitly reviewed external accounting policy handles the exception.

### Worked acquisition

Receive six units of item X costing 1,800 total and four of item Y costing 1,200 total. Freight 101 allocated by merchandise value gives X 61 and Y 40. X layer 1,861 splits into 311 for first unit and 310 for each of five others. Y layer 1,240 splits into four of 310. A sale of the first two X units consumes 621. Remaining X value 1,240. Returning the first X unit under sellable inspection restores 311. A transfer of one original remaining X to a second shop location moves cost with the unit and creates no sale or gross margin.

If a later invoice adds 60 to the X layer, allocate ten per original unit under quantity weighting. Previously consumed second unit creates a ten-unit historical cost adjustment. The returned and remaining inventory receive the corresponding remaining adjustments. Reconcile acquisition total against remaining plus realized and recorded loss amounts after every correction.

## Supplier matching and controls

Match supplier invoice lines to purchase order and receipt quantities using explicit source keys. Compute invoiced quantity, approved quantity, received quantity, documented rejects and net cost variance. Display partial invoices and backorders separately. A three-way match can be exact, within approved tolerance, missing receipt, price discrepancy, excess quantity, unmatched or disputed. Do not approve a money transfer merely because matching succeeded. A payment approval belongs to the selected accounting or banking service.

```text
Replenishment [Site] [Supplier] [Horizon]       Data current at ...
Item    A    Eligible inbound   Backorder    Target    Packs    Excess
[Propose transfer] [Create draft PO] [Review supplier]
Purchase order [Lines] [History] [Receive] [Amend] [Close short]
Dock [Scan]   Ordered | Remaining | Good | Inspection | Rejected
Cost [Provisional] [Allocate freight] [Compare supplier bill] [Approve]
```

Empty supplier map opens setup. Stale suggestion links to refreshed inventory. A disputed receipt retains physical evidence and shows whether additional supply is expected. The cost view includes original supplier currency, reporting amount, current available-layer value, realized adjustments and unknown quantities. Cost and supplier payment details require restricted grants.

## Acceptance checks

Purchase a pack multiple, approve one partial shipment, record damaged and good units, retry the same supplier delivery and close the short remainder. Confirm I reaches zero exactly once, A and U match inspection and current pack edits cannot change received history. Race two receiving terminals for the final expected unit. Reconcile count journal, cost layers and supplier statement independently. Run a transfer followed by sale and original-unit return. Verify no cost disappears on inter-site movement and no previously consumed unit is consumed again.
