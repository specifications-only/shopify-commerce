---
id: channels.subscriptions
domain: channels
depends_on: [orders.lifecycle]
produces: [selling plans, recurring orders, consent, retry policies]
---

# Recurring purchases

A selling plan binds eligible variants, interval, billing anchor, shipping cadence, introductory count, ongoing price rules, cancellation cutoff, minimum commitment if applicable and approved disclosure revision. The offer shows amount due today, future charge basis, frequency, delivery timing, next renewal, customer controls, policy and required payment mandate. One-time and recurring variants remain separate cart lines even at identical prices.

Contract stores buyer, approved provider mandate reference, contact and address snapshots, market, currency, consent evidence, current plan version, effective schedule, next occurrence index, pause and cancellation instructions, retry state and revision history. Do not store raw payment details. Pending consent → active → paused or payment review → active, ending or cancelled. Cancellation stops future attempt creation. An existing confirmed order requires its own cancellation or return.

## Schedule

For a daily or weekly anchor add calendar days in the original named zone. For monthly interval m and ordinal i, compute month from original anchor plus i × m months, day = min(original day, final day of target month). Preserve local hour. On nonexistent time choose first valid instant after gap. On repeated time choose earlier occurrence and persist its UTC instant. Show adjusted dates in preview. Count planned occurrences, including skipped slots as separately recorded. A skip never shifts the original anchor. Pause requires explicit resume policy. Default resume at first future eligible anchor and mark missed slots skipped without retroactive charge.

A January 31 monthly plan bills February 28 in a non-leap year, March 31 and April 30. A skipped February occurrence leaves March 31 unchanged. A finite introductory discount measured in paid occurrences ends only after the declared count of accepted orders. An incomplete retry never consumes a second introductory slot.

## Renewal execution

1. Scan due and upcoming occurrences every minute. Generate one planned occurrence per contract and ordinal with unique key. Before configured notice lead time send a single message containing date, estimated amount, buyer action link and cutoff. Recheck consent and current address.
2. Before charging reprice under current approved limits. Require renewed buyer approval when terms, currency, amount beyond accepted change policy, delivery or mandate changed. Missing product, address or stock enters visible exception with skip, substitute-with-consent or cancel.
3. Reserve current stock, eligibility and delivery capacity. Run ordinary payment and checkout placement under occurrence origin. Do not charge if no eligible shipment unless explicitly approved pre-order terms apply. One occurrence can create only one order.
4. On definitive decline notify through permitted service channel and offer secure method update. Default retries on days 1, 3 and 7 after first attempt subject to provider rules and active mandate. Each uses new authorized attempt identity under the same occurrence. Unknown outcome blocks further attempts until reconciled. Cancel pending retries when a mandate is withdrawn.
5. Exhaustion enters payment review and suspends the next automatic cycle, never accumulates a surprise catch-up charge. Offer resume with explicit revised schedule. On successful placement link order, settle cycle and advance. If worker recovers an already-created order, finish bookkeeping without charging again.

A prepaid plan separates billing order from future deliveries. Store remaining entitled quantities and allocated consideration by occurrence. Each scheduled shipment consumes one entitlement and creates fulfillment demand without another charge. Cancellation shows delivered, unused and refundable allocations before approval. Record an approved credit for unused consideration separately from future shipment cancellation. Handle shipping or tax changes through the configured financial provider and approved terms.
