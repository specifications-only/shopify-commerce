---
id: verification.acceptance
domain: verification
depends_on: [contracts.formal-invariants, screens.merchant, screens.buyer, logistics.parcels, verification.journeys]
produces: [headless oracles, concurrency traces, end-to-end and human gates]
---

# Acceptance protocol

Start with the [numerical and property oracles](oracles.md) and the [multi-actor journeys](journeys.md). Apply the following release checks across all enabled capabilities.

Build a deterministic driver accepting initial shop data, frozen policy revisions, virtual clock steps, actor commands, provider observations, lease faults and expected reads. Run isolated fixtures only in tests. Reject production boot with mock payment, tax, inventory, carrier or identity adapters. Every test witnesses at least one meaningful transition and checks forbidden side effects. Record seed, minimized failing trace, assertion counts and executed coverage. Empty cohorts, disabled mandatory assertions or blanket success responses fail the release gate.

## Numeric witnesses

| Input | Exact expected result |
|---|---|
| 101 minor units over 100,100,50 | 41,40,20 in stable key order even after visible reorder |
| One unit over three identical weights | first stable key receives one. Reverse returns exact stored entitlement |
| Zero amount over zero weights | all zero. Positive amount over zero weights rejects |
| 1,999 cents at 9/10 into two decimals | 1,799. Conversion 1,250 cents into zero decimals at rate 1 gives 13 |
| 3 × 1,000, 10% off, order discount 101, shipping 300, 10% exclusive goods tax | remaining 866,866,867. Tax 87,86,87. Payable 3,159 |
| Gift 500 and capture 2,659 against that sale | refund first unit 953 restores gift 500 and provider 453. Remaining captured refundable 2,206 |
| Company min 5, step 3, max 12 | 5,8,11 pass. 4,6,10,13 fail before quote |
| Bundle demands X=2 and Y=1, site has X=5, Y=8 | two bundles. Selling one additionally leaves X=3, Y=7 and capacity one |
| Shift opening 10,000, tender 5,000, change 1,200, refund 500, drop 2,000 | expected 11,300. Count 11,250 produces −50 |
| Monthly January 31 anchor in leap year | February 29, March 31 and April 30. Skip February leaves March 31 |

Differential oracles independently enumerate allocations for small weights, uncompressed unit entitlements and all return permutations. Compare with compact quantity ranges. Compare available stock against independent opening-plus-movements fold after every generated step. Enumerate tiny fulfillment plans to detect false claims of unavailability. A bounded solver may explicitly report search exhaustion. Rebuild reporting snapshots from the raw immutable event prefix, compare every count and currency amount.

## Adversarial schedules

- Simultaneous final-unit and last-promo-slot submissions. Require one complete reservation and one clean refusal. Swap lock arrival order and repeat. Assert zero partial reservations after injected transaction failure.
- Timeout after confirmed capture before checkout commit. Retry browser and deliver webhook twice. Expect one order or one explicit compensating case, one capture and no second stock decrement. Deliver accepted observation after explicit cancellation and verify reconciliation.
- Challenge past hold expiry. Advance timer twice. Protected H survives until verified final outcome. An old generation after extension never moves current H.
- Edit and label pickup concurrently. One succeeds and one receives conflict or subsequent return path. Never count shipped stock as cancelled on hand. Duplicate carrier receipt cannot double decrement.
- Split shipment, partial return, one damaged and one sellable. Return same unit concurrently, retry partial credit after lost acknowledgement and contest remaining provider amount. Assert exact physical and credit rights after each prefix.
- Marketplace sale arrives before listing, register sells final offline quota, network returns with out-of-order sequences. Preserve original references, quarantine unmatched sale and apply register operations once in contiguous order.
- Company member removed during invoice acceptance. No customer catalog leakage or order creation. Newly admitted personal session receives public prices only.
- Reprice on changed address, revoked tax exemption and stale carrier rate. Require explicit changed total before creating payment intent. Provider outage cannot become zero tax.
- Pause subscription just before worker claim. Run two workers, lose acknowledgement and revoke mandate. At most one authorized order for the occurrence. No later automatic retry under revoked mandate.
- Restrict theme app, roll back storefront and replay anonymous cached requests for another market. No protected SKU, staff cost or customer metadata appears. Withdraw promotional consent during abandoned session recovery and expect zero send.
- Restore snapshot missing later refunds and erasures. Confirm disabled dispatch, revocation replay, authoritative provider matching and one unresolved exception when evidence is unavailable.

Inject failure before intent, after intent, after external call, after confirmed response and after commit before client receipt. Require the proper evidence at every boundary. Generate legal and denied examples for every role and state edge, including stale revision, wrong shop, expired token, hidden customer and unauthorized export. Repeat calculations with maximum quantities and mixed currency to exercise overflow and rejection.

## Human and release review

Create a localized product with multiple variants, publish an alternate theme, buy through a mobile guest session, authenticate at payment, hand off a split order, return one item and match provider statement. Run company purchase approval at a threshold, POS shift and offline settlement, renewal failure and catalog withdrawal. Compare customer and merchant receipts. Test keyboard, screen reader, touch, narrow screen, long locale text, disconnected recovery and provider-return focus. Confirm warehouse scanner and manual alternative work.

Release evidence lists enabled capabilities, deployed revisions, real controlled integration receipts, peak-load percentile measurements, rollback drill and named unresolved exceptions. No launch with unresolved unauthorized access, duplicate charge, incorrect credit, lost transaction, oversold tracked stock without visible exception or ignored buyer withdrawal.

## Parcel evidence

Exercise the [parcel desk](../logistics/parcels.md) packing, carrier, dispatch, return and statement cases with a scanner, typed manual fallback and independently injected provider observations. Verify one shipment charge per confirmed label operation, one physical movement per transferred unit and one credit per approved financial action. A carrier status cannot independently mark a buyer refund successful or change quarantine to sellable.
