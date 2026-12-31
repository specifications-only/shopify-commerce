---
id: platform.extensions
domain: platform
depends_on: [growth.customers, channels.subscriptions, channels.pos]
produces: [app installation, channel synchronization, extensibility, platform operations]
---

# Merchant platform

## Apps and delegated access

An installation binds developer identity, application revision, verified redirects, permitted shop, named scopes, installation principal, data-use policy, granted feature areas, billing agreement, authorizing staff and lifecycle. Discovery page exposes provider, required capabilities, pricing, support contact and deletion commitments. Request only required read/write scopes by resource and purpose. Require shop-authorized grant for initial installation and any scope expansion. New versions with broader rights remain disabled until approved. Re-evaluate granted access after staff, organization or plan change.

Lifecycle proposed → authorized → provisioning → active ↔ suspended → revoked. Provisioning verifies endpoint ownership, scoped credential exchange, required integration configuration and isolation tests. A failed activation leaves no live extensions. Suspend immediately on privacy incident, invalid credential, excess failures or merchant request. Revoke credentials and subscriptions on uninstall, disable storefront blocks and background jobs, cancel future billing as contracted and record data deletion request. Keep fulfilled customer obligations visible. Provide rollback theme fallback and an owner for unresolved orders.

Scoped reads return only declared fields. Customer-sensitive fields require explicit access and purpose. Writes always invoke normal command guards. Never give an app a direct path to inventory balances, paid status or customer sessions. Separate capability grants for read customer, modify customer, read order, fulfill, initiate refund, edit catalog, reserve inventory, publish content, subscribe events, export data and modify checkout configuration.

## Extension points

| Surface | Allowed contribution | Failure behavior |
|---|---|---|
| Theme | declarative block settings, approved presentation assets and public projection | isolate failed block, display theme fallback |
| Product and order admin | authorized contextual panel and suggested mutation | show unavailable card, never block base editor |
| Checkout | approved input schema, delivery rule, eligibility constraint or informational block | required policy fails closed, optional block disappears with telemetry |
| Pricing | versioned declarative promotion returning candidate allocations | recompute against core bounds. Reject inconsistent or nonconserving proposal |
| Fulfillment | rate, label, pickup or tracking adapter with defined supported regions | offer verified alternatives, preserve affected work as pending |
| Customer account | scoped order action and authorized product-service card | revoke access on account change and restore native action |

A synchronous rule receives frozen projections and an explicit time value. It must be deterministic, bounded by configured execution and memory limits and free of external writes. Bind result to input revision and rule version. Test identical input twice, malformed output, timeout and unavailable dependency before activation. Keep external lookup separate with freshness and fallback policy.

## Channels, feeds and conflicts

Listings map one internal variant to one external listing per channel and market. Track desired state, last acknowledged remote version, last synchronized field values, publish generation, remote availability and status. Publication states draft, queued, live, rejected, paused and retired. Channel capability validation catches unsupported option count, image, selling plan, currency, category and product restriction before dispatch. Expose rejection per variant, never mark a product fully live when a required variant failed.

Subscribe to stock, price and publication facts and coalesce updates by listing with latest desired revision. Reserve safety stock or explicit channel quota for channels that cannot synchronize at checkout. Deduct quota from public A. Acknowledged external sale consumes exactly its quota and normalizes to a shop order. Excess or out-of-order external demand becomes shortage review, never invented stock. If a sale arrives before listing correlation, store in quarantine with original payload and merchant-visible obligation. Retrying ingress uses provider order id and revision.

For a two-way field compare local L and remote R with last acknowledged shared B. If L=R, update baseline only. If L=B, import R. If R=B, push L. Otherwise present conflict. Unidirectional fields reject updates from the non-authoritative side. Missing input is not deletion. A confirmed authoritative withdrawal removes listing visibility immediately. A lost acknowledgement queries provider before overwriting. Run reconciliation hourly for active listings and after credential recovery.

## Platform billing and shop lifecycle

Plan version includes included staff, location and channel caps, app usage terms, price currency, interval and effective date. Display estimated plan and app charges before acceptance. Deduplicate metered usage by source operation. Downgrade requires preview and explicit resolution of excess active seats or features. Never discard order or customer records on downgrade. Payment failure enters billing review with visible due date and owner notification. Restrict new sales after configured grace expiry while retaining customer service, refunds, privacy and exports.

Store onboarding verifies merchant entity through selected provider, shop name, region, reporting currency, checkout policy, real payment account, return contacts, shipping profiles, stock and publication. Ownership transfer requires current owner confirmation and verified new owner acceptance. Domain changes require ownership validation and secure delivery before activation. Pause switches storefront to closed with order support links, stops new sales and schedules handling of ongoing subscriptions. Deactivation requires export, open financial exposure review, recurring mandate plan, domain and app revocation, retention instructions and verified operator approval.
