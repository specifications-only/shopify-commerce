---
id: fulfillment.execution
domain: fulfillment
depends_on: [orders.lifecycle]
produces: [pick and pack, carrier handoff, pickup, returns, exchange]
---

# Warehouse and service execution

Placement creates one fulfillment order per source, delivery type and compatible promise with remaining unit ids, address revision, service selection and earliest release time. Stock in C remains physically on site until handoff. A third-party service must accept its assigned scope before acting. Rejection returns assignment to shop review without losing original commitment. The customer sees the expected package groups independently of internal warehouse assignment.

## Pick, pack and dispatch

| From | Action | Guard and resulting evidence |
|---|---|---|
| Scheduled or held | release | effective release reached, financial release condition satisfied and no risk or compliance block. Create pick task |
| Ready | claim | active operator and authorized location. Assign lease with renewable expiry |
| Picking | scan item and bin | match item key, requested unit, unpicked remainder and site. Append scan receipt |
| Picking | report short or damaged | isolate disputed unit, freeze affected task, request alternate inventory, split or cancellation |
| Picked | pack subset | assign each unit to one open parcel, weights and contents confirmed, remaining units available for another parcel |
| Packed | buy label | valid address and service, approved charge. Issue one carrier operation per package generation |
| Labeled | void label | carrier confirms unused before handoff. Remove active label, preserve prior cost and void receipt |
| Packed or labeled | hand to carrier | applicable label active, pickup evidence and exact packed units. Move C outside once and create tracking history |
| In transit | carrier observation | update route, delivery exception, failed delivery or delivered with provider timestamp |
| Delivered | discrepancy | open service incident against package without reversing physical handoff |

Lease expiry returns unstarted work to queue, preserving scans and physical station assignment. A replacement operator confirms counted staged items before taking over. A duplicate barcode scan must include unique scan attempt id. Repeated transport event is a no-op, distinct scans can consume multiple identical units up to remaining requested quantity. Disallow overpick. Unknown barcode offers item lookup and supervisor-verified override. Never silently map to a same-named variant.

A move between sites before handoff reacquires the full target commitment before releasing the source. Require return of picked units to stock, cancel existing label, reserve target shipping method and recompute promises. Require buyer acceptance when commitments materially change. A third-party service cancellation request is pending until acknowledged. An already shipped response wins over an unconfirmed cancellation and opens service review.

Carrier events may arrive out of order. Preserve all observations, deduplicate provider id and derive strongest confirmed delivery facts per package. A delivery correction needs explicit provider reference or approved review. Never reduce fulfilled quantity on a tracking gap. Pull status every six hours during active transit when supported. Alert after 24 hours without update past expected delivery. A reshipment creates replacement demand and financial allocation, never a second move from already consumed C.

**Pickup.** Pick and label collection bag with public reference. Mark ready after staging scan. Notify verified pickup contact. Require approved proof, location and matching manifest before handoff. Capture stored payment when required before releasing goods. Partial collection records exact units and remaining balance. Expired collection window opens a human decision. Record reminder, reschedule or cancellation with verified return to stock.

**Digital.** For a paid entitlement issue a single grant per unit and buyer. Store entitlement reference, download limit and expiry. Deliver a scoped link after confirmation. A provider timeout requires lookup before regeneration. Revoke when approved under the applicable return policy and distinguish revocation from usage already consumed.

## Returns and exchanges

A return request names original order, unit ids, fulfilled source package, reason, desired remedy, contact and policy version. Eligible quantity = fulfilled − already returned − actively reserved for return. Check delivery date window, item exceptions, condition rules, prior adjustment, channel and current provider eligibility. Show exact eligible units and reasons for refusal. A supervisor exception requires scope, reason and explicit policy authority. Return rights are configured by the merchant under applicable obligations, never inferred from this example.

Requested → reviewed → authorized or denied. Authorized → label issued, drop-off expected or no shipment required. Receive against one authorization with separate quantities accepted, unexpected, missing and rejected. Physical units enter quarantine U, never directly available. Inspect and assign sellable, repair, supplier return, discard or send back to buyer. A refund decision can precede physical receipt only by explicit advance-credit authority. Record separately whether a physical item was received, credited and restocked.

| Decision | Financial action | Stock action |
|---|---|---|
| Return accepted | exact booked unit shares, approved tax credit, eligible delivery credit minus disclosed allowed fees | receive U then dispose or restock after inspection |
| Goodwill adjustment | approved amount bounded by remaining refundable balance, reason required | none |
| Lost shipment | approved credit or replacement order, retain incident evidence | no fictitious return |
| Equal exchange | linked reversal and replacement price, zero net only after tax and shipping | reserve replacement before promising |
| Higher replacement | positive difference requires accepted payment or approved terms | hold until funded |
| Lower replacement | refund verified difference according to tender policy | release replacement under approved exchange rules |

Return review shows item allocations, tax provider adjustment, shipping refundability, label treatment and total due. Freeze before submitting payment. Approval reserves remaining refundable amount and unit entitlement. A rejected provider response returns financial claim to review, never duplicates physical receipt. Keep an active case until both disposition and financial outcomes settle. Refund receipt shows tender-level amounts, processing state and reference. Exchange lacking stock offers waitlist, alternate item at revised price or ordinary return.

**Trace.** A package contains units 1 and 2, another contains 3. Customer requests 2 and 3. Second request for 2 is denied while reserved. Unit 2 arrives damaged, enters U and is discarded. Unit 3 arrives sellable, enters U then A. A duplicate carrier update produces no extra stock. A completed refund for 2 is unaffected by a failed refund for 3. Retrying 3 uses its existing case and fresh authorized operation only after definitive provider failure.
