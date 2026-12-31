---
id: operations.release
domain: operations
depends_on: [analytics.reports]
produces: [production controls, migration, privacy, restoration]
---

# Deploy and operate

The core requires durable multi-record transactions or equivalent serialized coordination for stock, coupon, credit, order and receipt transitions. Keep provider integrations, communications, projection builders, media processing, search and storefront caches replaceable. Publish events after commit through a durable outbox. Read and write paths must enforce tenant scope independently. Separate live, staging, preview and test credentials and destinations. A production instance must refuse any configured mock currency, provider or inventory source.

## Background schedule

| Job | Cadence and control | Failure action |
|---|---|---|
| Effect dispatch | after commit and every second, fair batches by shop | replay safely under [effect protocol](../contracts/ports.md), protect pending resources |
| Hold and quote expiry | every five seconds, authoritative guard at command time | skip protected or superseded generations |
| Scheduled publication, recurrence, campaigns and deadlines | every minute and on relevant state changes | honor original business deadline, never blindly catch up charges |
| Event projection | continuous, watermark check every minute | restart from checkpoint, shadow rebuild when counts differ |
| Listings and provider reconciliation | hourly plus on uncertain callbacks and reconnection | flag drift, pause conflicting writes and isolate shortage |
| Stock and monetary controls | hourly incremental, nightly complete independent fold | freeze affected key, compare journal and projection, record corrective entry |
| Retention and export cleanup | hourly expirations, daily subject sweep | record per-adapter completion and retry exceptions |

Reserve delivery capacity for order, payment and security operations during batch campaigns. Limit batch to 100 per shop before rotating. Public and integration quotas use tenant, principal, action and rolling-minute counters with retry instant. Default public read 300, write 60 per verified session per minute, installed app 600 per minute. Configure provider-safe limits independently. Never drop provider acknowledgements to service a campaign.

## Privacy and subject requests

Encrypt transport and persistent data with maintained platform services. Isolate credentials by shop and provider. Keep only opaque references and mask sensitive identifiers. Exclude payment secrets, session tokens, contact addresses and raw callback bodies from routine logs. Separate admin diagnostics by consented support grant and bounded duration. Audit approvals, role changes, refunds, exports, corrections, credential rotations, app installations and data access.

Require policy per region and merchant for invoices, tax evidence, refunds, disputes and personal data. Do not invent a universal retention period. Default abandoned staged media and export links expire in 24 hours, operational diagnostics after 30 days, subject to approved policy. Erasure workflow verify subject → inventory aliases and data → identify retention holds → approve scope → revoke sessions and pending outreach → erase or pseudonymize eligible payloads → verify downstream deletion. Account for media, search, marketing, apps, support and backups. Retained financial evidence is isolated with reason, reviewer and next review date. Never claim deletion from a processor without its confirmation. Export reads only authorized subject records and excludes internal notes, other company contacts and payment credentials.

## Release and recovery

Validate domain ownership, sample authorized product publication, regional price and tax response, terminal configuration, carrier quote, production email sender, identity redirects and webhook authenticity before public activation. Perform reversible approved real-provider smoke operations using designated accounts and safe amounts. Use controlled staging fixtures for failure injection. Reject demo data in live stores.

Before migration record opening inventory partitions, unresolved operations, outstanding credits, subscription occurrences and financial totals by currency. Verify external key mappings and run dry import in isolation. Freeze legacy writes or capture ordered delta. Reconcile after final delta. Switch intake ownership once and keep historical references. Rollback must not reactivate two independent payment schedulers. Use additive schema changes, shadow reads and reversible feature activation before removing old readers.

Target durable callback acknowledgement p95 under two seconds, catalog reads p95 under 500 ms and cart writes p95 under one second at agreed peak excluding external calls. Alert immediately on negative inventory, duplicated business origin, currency imbalance, tenant visibility error or lost provider correlation. Alert at five-minute job lag and unresolved high-value operations per configured threshold. Catalog outage offers cached permitted information with stale indicator, never an unchecked checkout. Payment outage preserves carts. Inventory outage blocks tracked checkout. Database outage acknowledges no unwritten order.

Default recovery point five minutes, recovery time four hours. Maintain encrypted continuous recovery logs, daily snapshots for 30 days and quarterly isolated restoration. Restore with writes, dispatch and billing disabled. Reapply erasure and grant revocations from independent ledger. Reconcile charges, refunds, fulfillment labels, offline registers and sales around restore boundary with providers. Rebuild stock, credit and report projections, check active holds and external scheduled obligations before resuming. Do not resend all notifications or repeat all subscriptions after a restore. Publish reconciliation exceptions and assign staff owners.
