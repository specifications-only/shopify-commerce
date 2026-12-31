---
id: platform.connectors
domain: platform
depends_on: [platform.extensions, storefront.themes]
produces: [developer lifecycle, resource ownership, webhook subscriptions and compatibility gates]
---

# Developer surface and application interoperability

An installed application contributes approved capabilities under merchant control. Describe compatibility and access through typed contracts independent of implementation. No application receives unrestricted mutation access to commercial state. A sales channel, fulfillment partner, ERP, tax provider and display extension have different delivery, authority and failure modes.

## Registration

Developer record names organization, verified support contact, application family, approved environments, privacy declaration, requested capabilities, billing terms, redirect origins and event destinations. A versioned manifest declares supported operations, required and optional grants, resource projections, public and private data classifications, localization, maximum response size, execution budget, compatibility version and fallback. Example grants include product read, price proposal, inventory adjustment request, fulfillment handoff, customer communication, order export and provider configuration. A product-read grant excludes private landed cost and raw supplier contact. An order-update grant does not imply money movement.

Validate manifest format, named operation versions, response schemas, permissions, verified callback destinations and the merchant impact of unavailable features. Disable unreviewed capabilities. New optional features must stay inactive until accepted. A release asking for greater access cannot become active through a background upgrade without merchant authorization. If an existing version retires before upgrade, enter a visible compatibility hold and keep the merchant's authoritative transaction history accessible.

### Installation flow

1. Merchant selects app, reviews operator, scopes, affected shops, data uses, charges and exit behavior. Verify merchant authority and current domain.
2. Approved identity service authenticates the installation exchange. Bind installation id to shop, granted scopes, current version and merchant principal. Keep reusable credentials server-side under managed secret reference.
3. Test connection with minimal authorized read and safe callback. Require explicit setup for channel, fulfillment source, operating region or extension location as applicable.
4. Enable supported surfaces separately. A connected app can remain unconfigured for a particular store. Record each active endpoint, health status, latest synchronization and owner.
5. On suspension revoke new actions, remove private display and stop scheduled updates. Preserve in-progress payment and shipment obligations through authorized status reconciliation. On uninstall remove routes, invalidate credentials, send approved deletion request and verify successor ownership of open work.

## Resource ownership agreement

A connector mapping explicitly chooses authoritative source for each field family. Avoid bidirectional updates without a baseline, revision comparison and conflict disposition. Price list and stock source may be distinct. An external catalog cannot set refund entitlement. A carrier observation cannot silently override approved accounting.

| Resource | Normal owner | External change |
|---|---|---|
| Product title and media | merchant catalog or approved product information source | import new typed revision and revalidate publication |
| Market price | authorized catalog or price book | propose effective interval and rounding, never rewrite accepted quote |
| Physical count | authorized location ledger | use receipt or correction with active holds and commitments rechecked |
| Order source reference | originating channel | immutable identity, updates append source revisions |
| Tracking | assigned carrier | verified observation linked to package, separate from handoff |
| Tender and payout | authorized payment and accounting services | reference-bound event, never generic field setter |
| Customer permission | verified customer consent ledger | import evidence under current policy, suppress unverified promotions |

A connector receiving stock snapshot quantity q at source version v must know whether q denotes physical on-hand, available or a channel allocation. Reject unknown semantics. If external q is physical on-hand and local H+C+U exceeds it, enter shortage review and freeze affected item. For external available quantity, never subtract H and C again unless the contract explicitly states they are absent. Carry an as-of position and verify that newer merchant movements have been accounted for. An unqualified absolute replacement can invalidate accepted customer commitments.

## Subscription delivery

Create subscription with event families, resource filter, destination, API version, projection and current credential generation. Verify destination ownership. Require authenticated transport and provider-approved event verification. Never permit a user-requested URL to receive a full unrestricted order. Every delivery has stable event id and a separate attempt id. Include event family, schema version, scoped resource id, revision, occurrence time, commit position, cause and permitted payload. Exclude raw payment data, sensitive fraud information, sign-in grants and unnecessary buyer contact.

Consumers may receive duplicate, delayed or reordered events. Acknowledge durable receipt, store deduplication marker with the update and use current authorized resource lookup to reconcile gaps. Visible global positions may skip hidden events. Support a subscription-specific resumable cursor or explicitly filtered change scan. After retention gap request fresh snapshot and restart from last snapshot position. The receiver cannot infer hidden records from absent position numbers.

| Situation | Action |
|---|---|
| Destination returns accepted receipt | mark delivery acknowledged, retain source event identity |
| Network timeout | mark uncertain and retry only under approved replay contract. Idempotent consumer expected |
| Credential revoked or permission removed | suspend and redact queued payload. Do not retransmit prior private fields |
| Unknown mandatory schema revision | pause affected consumer, preserve cursor and alert developer |
| Destination permanently removed | mark failed, notify merchant and offer revoke |
| Duplicate business event under different attempt id | no second logical customer message, order, credit or shipment |

Replays are requested by bounded interval or event ids. Preview count and current permission impact. Authorize using current scopes. Recompute allowed projection for each event. A revoked field must not reappear from a historical serialized payload. Suppress erased records entirely where required. Replayed origin does not trigger live growth journeys. A developer must not be able to bypass the application's rate limit or customer consent through repeated replay requests.

### Worked webhook history

Order opened at revision 1. Payment confirmed at revision 2. Shipment recorded at 4. A new consumer sees shipment first, duplicate shipment, then paid. It requests current authorized order and establishes revision 4. The late revision-2 fact may be used in historical reporting, but cannot regress fulfillment state. If shipment payload was delivered to the wrong installation, stop destination immediately and preserve incident metadata. Correct the installation binding, preview authorized replay and recover current state by canonical read.

## Bulk synchronization

A bulk export pins shop, granted classes, snapshot, filters, policy generation, allowed fields, file format and expiration. Produce bounded chunks with part identity, row count and cursor. Resume from last durable part. Include a manifest with expected total and revision coverage. Recheck install access before each chunk and download. Stop when consent or access conditions change. Expire output promptly. Keep private fields out of application logs and general analytics.

Import uses preview, mapping, unit verification, row-level validation and explicit confirmation. Each product group, purchase order, incoming external order or customer profile has a stable source key and independent transaction. Keep source revision and conflict status. A successful repeated import cannot create another order or apply the same absolute stock receipt twice. Interrupted jobs resume unresolved rows. Unknown source changes enter field-specific conflict review.

For large cutover establish snapshot position S before export. Collect newer accepted source changes separately. Import base rows then apply unique changes after S. Compare counts, sums and sampled record equality at a common checkpoint. Do not switch authoritative stock ownership until all outstanding commitments and source timing semantics reconcile.

## Extension sandbox requirements

Theme and admin contributions have declared settings, permitted projections and active release. They receive minimal data and cannot read unrelated account cookies, arbitrary browser storage or privileged provider credentials. Constrain communication to registered surfaces and typed host operations. Browser display can request a mutation only through ordinary current actor authorization. An app panel cannot label an order paid, substitute a payment destination or bypass checkout price presentation.

A pricing or delivery extension returns candidate data under explicit schema and identifies applied assumptions, not uncontrolled changes to totals. Validate candidate currency, bounds, allowed lines and immutable quote inputs. Enforce configured response deadline and failure policy. An optional informational panel may disappear on timeout. A required eligibility decision must block affected checkout or use an approved verified fallback. Never silently treat an unknown restriction as approved.

Test application enable, revision rollout, deactivation and uninstall against existing products, themes, quotes and active orders. A previously active block with removed permissions displays a safe fallback. A replacement extension cannot inherit another developer's grant. Switching payment integration must preserve ability to reconcile prior charges under historical account references.

## Developer console

```text
Applications [Environment] [Grants] [Versions] [Billing] [Installations]
Manifest version     Scopes requested    Current grant     [Compare]
Endpoints [Verify] [Health] [Rotate] [Pause]
Webhooks  Event  Revision  Attempts  Last result   [Replay preview]
Sync [Mapping] [Baseline] [Remote difference] [Resolve] [Resume]
```

Show test and live credentials as labeled managed references, never reveal secret values after initial secure setup. Delivery viewer masks customer data. Expired credential links to controlled reauthorization. Uninstall preview lists owned responsibilities, outstanding usage and deletion state. An inaccessible production account exposes a support path without cross-shop diagnostics.

Verification includes wrong-shop external ids, two concurrent installations, scope shrink while export is in flight, stale absolute stock snapshots, stale payment event after refund, missed webhook, disconnected connector, paused mandatory fulfillment service and duplicate supplier delivery reference. Require exact one-origin posting, no private field after revocation and availability of recovery owner for every unresolved operation.
