---
id: contracts.ports
domain: contracts
depends_on: [contracts.records]
produces: [command boundary, query snapshots, provider contracts, event delivery]
---

# Commands, reads and external effects

## Application boundary

Mutation input contains authenticated principal, selected shop, command kind, target key or create, expected revision per touched root supplied by caller, opaque request id, canonical arguments and optional causation position. Request id is unique per shop and stable principal. A replay after provider or browser timeout uses the same request id and arguments. Internally generated commands use a stable key derived from the business action identity. Automatic retries must never allocate a fresh payment or shipment operation.

1. Authenticate principal, select scope, verify permission and normalize typed shape. Validate origin of public sessions. Reject unknown fields, duplicate map keys and out-of-bound lists.
2. Read receipt under unique key. An identical request returns the original outcome with data filtered under current rights. Changed arguments conflict. Failed authentication never reveals a prior result.
3. Load affected roots in canonical key order, recheck authority, revisions and current time within the same serialization boundary. Include global constraints such as last available stock, remaining capture amount, code redemption limits and per-location shift membership.
4. Evaluate named guards in the owning domain. Commit all changed revisions, inventory and monetary journal entries, increasing shop event positions, timer generations, effect intents, audit and receipt atomically. One aggregate revision per commit even when several facts are emitted.
5. Return accepted keys, revisions, last position, referenced jobs, external pending state and any safe next actions. Never treat dispatch as success until required confirmation. Notify subscribers after durability.

Failures are missing or inaccessible, denied known action, malformed with field paths, stale revision with permitted current snapshot, policy rejection with recovery code, rate limited with delay, external uncertainty with operation key, and temporary unavailable. A rejected transition cannot leave a stock change, currency posting, coupon use or pending contact behind. A committed decline is a durable outcome with its own receipt.

Queries select projection, typed filters, sort ending in immutable id, page size 1–100 and opaque continuation. Return visible rows, snapshot position, server instant, next cursor, visibility-safe counts and freshness. Bind cursor to principal, scope, filter and snapshot for 15 minutes. Re-authorize on each page and restart if access changes. Change subscriptions return authorized ordered events and a watermark without exposing hidden payloads. On gap or expired watermark fetch a fresh snapshot then resume from that position.

## Adapter contracts

| Capability | Request | Required result |
|---|---|---|
| Tax | taxable units, discounts, taxability, source and destination, buyer exemption evidence, currency, price-inclusive flags | quote id, currency, jurisdiction components, unit/line allocation, rounding convention, expiry and total |
| Shipping | origin, destination, parcel dimensions, mass, contents restrictions and time | eligible service ids, promised windows, charges, currency, validity and exclusions |
| Payment | intent key, amount, currency, permitted method reference, approved return destination and operation kind | action required, authorized, captured, rejected or uncertain with correlation id and expiry |
| Payment lookup | merchant account, intent or provider reference | authoritative current state, transaction ids, cumulative amounts and settlement references, or explicitly unknown |
| Carrier | fulfillment key, package, service, shipping documents and idempotency key | label reference, cost, tracking and cancellation status |
| FX | source/target currencies, instant and approved source | positive rational rate, source id and effective interval |
| Content | media reference, approved transformations and access class | immutable derivative id, exact dimensions, type, byte count and scan state |
| Communications | template revision, authorized recipient snapshot, purpose, substitutions and operation key | accepted provider reference, delivery observation or failure |
| Platform app | resource scope, action, input projection and deadline | typed bounded result, generation and reason, never unrestricted mutation |

## Effect ledger

Queued → attempting → accepted or definitively rejected or uncertain. Store operation key, business key, provider account, normalized payload reference, authorization generation, attempt, lease generation, last observation, next check and terminal reason. A worker locks queued intent and rechecks current policy. Persist intent before network call. Renew 60-second lease every 20 seconds. Reject late worker checkpoints after lease change. Provider observations can still be ingested independently.

Retry confirmed transient failures after 5, 30, 120, 600 and 3,600 seconds or longer requested delay. Permanent rejection ends the attempt and exposes an editable recovery path. Timeout after dispatch, process crash or contradictory receipts produce uncertainty. Query by stable operation id on retry schedule. Resubmit only under provider-guaranteed idempotency or after authoritative absence. Unknown after final lookup opens manual reconciliation with amount, account, original intent, attempted times and evidence. Block colliding actions on unresolved quantities and amounts. Preserve incoming customer communications and allow unrelated work.

For provider callbacks verify authenticity using approved provider library and account binding. Deduplicate event id per provider account and shop. Resolve object by previously recorded reference, never arbitrary callback-supplied shop id. Store observations with occurred and received instants. Out-of-order status never regresses confirmed work. Unknown references enter restricted quarantine for correlation. Acknowledge receipt after durable capture. Subscription notifications use minimal projections, versioned event types, stable ids and independently tracked retry state per destination. Consumers must tolerate duplicates and gaps.
