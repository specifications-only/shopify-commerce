---
id: operations.cutover
domain: operations
depends_on: [contracts.commands, operations.release]
produces: [migration map, opening balances, provider release gates, incident runbooks]
---

# Cutover and business continuity

## Deployment responsibility matrix

Record approved operating domains, enabled capability set, environment, accountable owner, provider account and rollback responsibility. A store can preview content while payment, tax or carrier setup is incomplete. Public checkout requires every dependency needed for the exact offered market, product mode, shipping service and buyer class. Restrict affected offers rather than inventing a missing result.

| Dependency | Activation evidence | During outage |
|---|---|---|
| Authentication | verified issuer, callbacks, staff recovery and buyer logout behavior | existing approved sessions only where allowed. No identity-dependent credit or new account access without proof |
| Product and theme | tested active release, localized critical content and visibility checks | serve current authorized presentation where safe and show degraded freshness |
| Price and FX | approved sources, expiry, market coverage and correct exponent | restrict affected currency or request fresh quote |
| Inventory | reconciled opening physical counts, holds, commitments, quotas and journal | block new tracked demand if available cannot be verified |
| Tax and trade | approved classification, valid actual quote and configured export evidence | stop affected checkout or provide approved alternate route |
| Payment | tested provider account, authentication, lookup, capture, void and refund | preserve carts, protect unresolved funds and offers |
| Carrier | verified origin, rates, label generation, lookup, cancellation and dispatch | offer verified alternate service or reviewed hold |
| POS | active drawer, location, printer and terminal, explicit offline policy | constrained quota mode or stop sales |
| Communications | verified sender and operational support | queue approved service notices. No promotional catch-up without fresh eligibility |
| Reporting | source positions, currency completeness and settlement sample | display known lag and avoid presenting incomplete totals as current |

An unresolved required provider capability is a release blocker for that route. Do not fake success in live environment. Confirm provider accounts, credentials and callback routing belong to the same environment. Stage and live may share application code but not operational effects. A staging worker cannot use production credentials or send customer receipts. A production worker cannot retrieve staged identity or settlement outcomes as real evidence.

## Migration plan

Start with a source-system inventory covering products, customers, eligibility, historical transactions, future obligations, reserves, credits, physical units and application-owned records. Name migration checkpoint, source owner, expected row counts, currency totals, historical policy mapping, import order, error review and target verification. Distinguish “imported as historical” from “live and eligible for future action.”

1. Create shop boundaries, approved roles, currencies, calendars, markets, warehouse keys, provider references and connector grants. Keep fulfillment, outreach, charging and automatic reorder disabled.
2. Import product taxonomy, stock identities, active and retired variants, bundle compositions, price rules and channel mappings. Validate no normalized SKU or option collisions. Preserve revoked variants needed by existing orders without republishing them.
3. Resolve customer, company, contact and consent histories. A missing legacy consent status does not authorize a new promotion. Verify historical subject aliases and protect unmatched guest orders.
4. Import order snapshots, invoices, paid amounts, fulfilled unit lineage, open returns, pending cancellations, current disputes and refunds. Preserve provider ids and original commercial units. Imported historical email facts never send new notifications.
5. Reconcile physical stock, active allocations, protected holds, purchase receipts, transit and offline quotas before opening any new availability. Import future deliveries and customer backorders separately.
6. Migrate stored-value balances, approved company credit, billing statements, unspent authorizations and pending payment actions under provider-supported transfer plans. An imported provider reference requires authority to act. Do not export raw payment credentials to bridge unsupported methods.
7. Migrate future subscription schedules with original anchors, consumed introductory slots, outstanding occurrence attempts and mandate coverage. Confirm which system owns the next cycle before activating.
8. Complete approved opening journals, snapshot and delta reconciliation. Compare counts and values by original currency. Enable public read, then one verified sales channel and a controlled buyer cohort before broader traffic.

Large migrations run from pinned snapshot S while collecting later source deltas by stable key and revision. Before switching active authority, freeze affected source writes or implement a reviewed one-way handoff at checkpoint F. Drain all changes through F exactly once. A stale import row never overwrites a newer target correction. An unresolved delta or contradictory provider obligation enters an exception list with clear blocking impact.

### Opening inventory example

Source physical 240 units at site A, available 180, warehouse quarantine 10, committed orders 30, checkout holds 5 and offline register quota 15. Opening ledger records A=180, H=5, C=30, U=25 and O=240. A purchase of 50 expected next week contributes I=50 and no physical change. A truck carrying 20 units that already departed is in T, not included in site A on-hand. If source inventory already deducted the truck, do not decrement origin again. Compare physical count, journal and package manifest between systems.

A legacy system reporting only “available 180” cannot justify physical 240 without independent evidence for the other partitions. Retrieve commitments and counts or freeze affected SKU. Reconstructing physical stock by assigning missing buckets zero risks oversell. An imported pending checkout with uncertain payment requires protected hold and provider lookup. A legacy hold with no attempted payment may expire only after confirming no unresolved external obligation.

### Opening money example

A completed sale has 10,000 confirmed buyer capture, 2,000 refund already confirmed and a new 1,000 refund pending. Import 10,000 capture and 2,000 confirmed reversal, plus reserved refund capacity 1,000. Remaining capacity 7,000 assuming no other blocks. A source summary showing net 8,000 is not a new capture. Importing both its net and its underlying gross would overstate authority. Preserve exact original references. If the 1,000 pending provider call later confirms, release reservation and post the 1,000 once.

## Provider readiness tests

For each active merchant account exercise approved provider test and controlled live paths in the allowed environment. Record challenge completion and cancellation, explicit rejection, late confirmation, unsupported partial capture, successful full capture, authorization release, partial refund and lookup after interrupted request. Validate a sample settlement and expected currency exponent. Confirm whether request keys are valid across retries and for how long. Without an authoritative answer avoid automatic repetition of unknown writes.

For carriers test physical origin and destination, service matching, declared mass, label preview, print, cancellation and reference lookup. Confirm that test labels cannot enter real transport. For live fulfillment use only a designated authorized parcel and handle any applicable cost explicitly. Verify external tracking statuses and customer projection. Check cutoff transition and holiday dates. For cross-border routes obtain approved trade evidence and actual provider response under selected payer model. Do not invent classification or commercial invoice terms.

For staff and customers test invitation, sign-in, scope transfer, loss of access, guest order lookup, company switching and deletion propagation. Verify application uninstall and webhook credential rotation. For each channel confirm customer communications, credit status and staff notifications survive a process restart without duplicate business actions.

## Cutover guards

A table of live responsibilities identifies who owns intake, order sequence, stock allocation, promotion redemption, payment reconciliation, carrier dispatch, recurring billing, external catalog updates, reports and support. At any instant one authoritative writer per business responsibility. External channels may accept orders independently, but each must have a scoped quota or confirmed authority path. A migration that leaves multiple schedulers able to charge the same occurrence is unsafe.

Before enabling live writes compare source and target order counts by lifecycle, tender totals by currency, credit liabilities, stock balance by SKU/site, returned and unreturned rights, future scheduled occurrences, open shipments, marketplace quotas, live stored-value and differential customer access. No unexplained difference affecting payment or availability may be treated as rounding noise. Record known noncritical formatting differences deliberately.

Release in reversible increments. Enable verified read-only storefront and order history first. Process a controlled order and approved reversal. Review all ledgers, provider observations and customer communication. Activate a limited inventory and market cohort. Monitor stock conflict, duplicate origin, stale shipping service, consent denial and settlement mismatch. Expand after operational review. Roll back by fencing new writes and reconciling already accepted external actions before restoring another authority. A rollback does not undo real money movement.

## Incident procedures

| Incident | Contain | Recover |
|---|---|---|
| Overlapping stock claims | freeze affected item, site and outbound channel quota | compare opening quantities, holds and handoff; reassign or review shortages before reopening |
| Possible duplicate payment | suspend colliding action and prevent new attempt | lookup all provider ids, reconcile exact captured amounts and use approved correction only on evidence |
| Carrier label timeout | mark package awaiting reconciliation | lookup provider shipment under original key, retrieve accepted label or confirm absence before retry |
| Missing accounting entry | preserve source records and hold period close | independent fold, approved linked correction and repeat export safely |
| Private catalog visible externally | disable offending route and cache generation | correct visibility, inspect affected requests and validate public and private personas |
| Expired credential | suspend affected connector and retain order queue | authorize replacement, reconcile missed observations and regenerate grants |
| Lost offline register | revoke device on reconnect, freeze its quota | physical count, retrieve accepted receipts and approve remaining quota release |
| Wrong promotional audience | stop campaign and pending sends | assess accepted deliveries and consent evidence, review audience logic before resuming |

Each response has named on-call owner, affected scope, first known incident time, customer-safe status, restricted operational evidence and reactivation checklist. A suspected unauthorized disclosure triggers approved incident review. No app operator may claim external recall merely because a link was disabled. A financial or inventory inconsistency is not resolved by hiding the alert. Keep original evidence and require committed reconciliation.

## Post-release verification

Immediately after launch compare actual provider identity and operation status, active sales markets, purchase and delivery total, inventory, first customer receipt and merchant notification. After one complete settlement and recurrence window, verify no duplicate payment, lost refund or skipped authorized contract. After a representative return verify original unit cost and customer consideration independently. Test backup readback against an agreed simulated restore boundary and keep unresolved incidents visible. Store release record with measured evidence, approvals and next review date.
