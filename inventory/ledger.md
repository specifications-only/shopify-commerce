---
id: inventory.ledger
domain: inventory
depends_on: [catalog.products]
produces: [stock partitions, transfers, availability, reconciliation]
---

# Inventory journal

Store integer units for each stock-item and location pair. Keep disjoint buckets A available, H temporary holds, C committed to placed orders, U unavailable including quarantine, damage, safety stock and offline-register allocations. Physical on-hand O = A + H + C + U. Incoming I is expected arrivals, excluded from O. Every bucket is nonnegative. Untracked items skip stock holds. Explicit backorder demand B lives in an order queue outside physical stock, never as negative available. Unknown balance differs from known zero and blocks tracked sale.

Journal row includes unique action key, item, source and destination buckets, quantity, location, order or transfer reference, actor, reason, occurred time, commit position and optional reversing row. A move posts one decrement and increment atomically. External receipts and removals name the counterpart outside shop inventory. Require active origin, positive quantity, sufficient source and matching revision. Never edit historical rows. An exact duplicate returns the original movement references.

| Trigger | Movement | Additional guard |
|---|---|---|
| Purchase order approved | add expected I | document destination and expected arrival |
| Receive approved purchase | I decreases and external units enter A or U | reject excess unless separately approved |
| Checkout hold | A → H | unexpired quote, unique generation, full plan validated |
| Expire or cancel hold | H → A | matching active generation and no protected payment attempt |
| Place tracked order | H → C | one current hold or authorized atomic A → C for manual order |
| Cancel unshipped unit | C → A or U | no active handoff, reverse package assignment first |
| Handoff | C → external buyer | allocated picked unit with shipment or pickup evidence |
| Return received | external buyer → U | authorized source unit and no earlier receipt |
| Inspection | U → A, retain U or U → loss | reason and condition evidence, distinguish damaged from sellable |
| Correct count | external adjustment ↔ A or U | reason, approver above configured threshold, journal reconciliation |

## Holds and contention

Acquire sorted keys for all lines, including components, site allocations, promotion usage and reserved stored value, within one transaction. Validate latest available units then either reserve all or return structured shortage with no changes. Default hold 15 minutes subject to earlier quote expiry. Generation increases on deliberate refresh, never on passive visits. Limit buyer to one extension after availability and policy recheck. At expiry release by compare-and-set on generation. While an external operation may have succeeded, convert affected H to protected H with reconciliation owner. Normal timer cannot release it. Show protected holds separately on inventory dashboard. Require provider reconciliation or proven compensation before release.

Presales can specify release date, maximum unallocated demand and compatible charge policy. Reserve B only on explicit customer acceptance. On receipt allocate eligible A to oldest B by promised date, order creation position and line id before advertising remaining A. Partial fill shrinks B and creates C for filled units. Never offer an automatic new charge without a current mandate. Late stock opens customer communication and cancellation options.

## Transfers and procurement

A purchase order has supplier, buying currency, line quantities, unit cost, destination, expected date and approved revision. Draft → ordered → partially received → received or closed short. Only approved quantities enter I. Receiving records good, inspection and rejected quantities separately. Rejected quantity either remains expected for replacement or closes short by explicit decision. A cancellation removes remaining expectations, never received stock.

A transfer requests stock at origin and destination with distinct keys. Draft → reserved → in transit → partially received → received, cancelled before departure or settled with discrepancy. On reserve move A to U tagged transfer. Departure subtracts tagged U from origin O, credits in-transit ledger T and creates destination I. Partial receipt decreases T and I and enters A or U by inspection result. A lost quantity removes T and I against documented loss. No direct cancel after departure. Redirect via new return transfer or discrepancy action. Across internal moves total ΣO + ΣT is conserved absent recorded loss.

## Counts and conflicts

Start a blind count by selection, location and journal position. Collect observed physical quantity and optional bucket breakdown without exposing expected quantity to counters. Record count instant. At reconciliation fold movements since observation or require a recount when their physical timing is unknown. Compare expected O, show delta and proposed journal. Do not subtract from H or C to force equality. If observed O falls below protected commitments, freeze the item at that site, record shortage and queue reallocation, replacement or cancellation with customer approval. Recompute until valid, then apply adjustment. Re-run physical and journal checks before unfreezing.

**Trace.** Ten units at site A start available. Hold three, commit two and release one. Then A=8, H=0, C=2, O=10. Dispatch one leaves A=8, C=1, O=9. Reserve and transfer four to B. Origin now A=4, C=1, O=5, T=4, destination I=4. Receive three good and one damaged. Destination A=3, U=1, O=4, T=I=0. The remaining committed unit is still physically at origin.
