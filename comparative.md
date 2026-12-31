# Comparative design

These are implementation observations and decisions for this product. Each note links to inspected code pinned at the research revision.

| Source | Observed mechanism | Product responsibility | Failure to prevent |
|---|---|---|---|
| [saleor](research/notes/saleor.md) | Locked stock allocation | Order reservation | Serialize reservations against the same item and location key, including pre-existing commitments, to avoid double-selling the final unit. |
| [solidus](research/notes/solidus.md) | Per-unit transitions | Fulfillment and returns | Track partial shipment and return rights by original unit. An order-wide returned flag loses the remaining entitlement. |
| [spree](research/notes/spree.md) | Separate order projections | Order lifecycle | A shipment confirmation must never mark a balance paid or a partial refund cancel an unshipped line. |
| [Sylius](research/notes/sylius.md) | Tax strategy by zone | Tax estimate | Invalidate estimates after an address change and distinguish missing jurisdiction data from a verified zero rate. |
| [bagisto](research/notes/bagisto.md) | Repeated totals collection | Cart recalculation | Recompute all dependent allocations from the base snapshot. Do not subtract yesterday’s discount from an already discounted amount. |
| [django-oscar](research/notes/django-oscar.md) | Priority and bounded benefits | Discount engine | Consume finite eligibility and expose each applied benefit so a repeatable free offer cannot loop or apply twice. |
| [medusa](research/notes/medusa.md) | Reservation records | Checkout holds | Name every hold and generation. Expiring a replaced hold must not release a new checkout reservation. |
| [vendure](research/notes/vendure.md) | Configured transition graph | State validation | Validate graph changes and reapply current resource guards before executing effects, even when the interface offers a transition. |
| [shopizer](research/notes/shopizer.md) | Quantity-based cart merge | Sign-in continuity | Require complete line identity, including selling plan and personalization, and revalidate merged quantity before charging. |
| [dawn](research/notes/dawn.md) | Pending quantity barrier | Storefront checkout | Block checkout on unresolved quantity edits and reconcile rejected quantities explicitly before navigation. |
| [storefront-ui](research/notes/storefront-ui.md) | Bounded stepper | Accessible line editor | Validate integer and increment rules independently of the visual clamp. Expose a separate remove action. |
| [liquid](research/notes/liquid.md) | Template rendering contexts | Theme execution | Bind only allowlisted data for each view and enforce resource limits so an unpublished field cannot leak through a custom block. |
| [stripe-node](research/notes/stripe-node.md) | Request correlation and retries | Provider operations | Persist one operation key across all attempts and query provider status before retrying an uncertain capture. |
| [money](research/notes/money.md) | Integer share allocation | Price arithmetic | Conserve every minor unit and break fractional ties with stable unit keys to prevent return-order artifacts. |
| [shopware](research/notes/shopware.md) | Bounded delay sequence | Webhook outbox | Add a terminal attempt limit and surface dead letters. A maximum interval alone cannot guarantee resolution. |
| [icalendar](research/notes/icalendar.md) | Recurrence validation | Subscription schedules | Validate bounded recurrence and keep the original civil anchor to prevent month-end drift. |

## Product and standards references

[Inventory states](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states), [order edits](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders) and [returns](https://help.shopify.com/en/manual/fulfillment/managing-orders/returns) inform independent stock, financial and service workflows. [Discount combinations](https://help.shopify.com/en/manual/discounts/discount-combinations), [payment authorization](https://help.shopify.com/en/manual/payments/payment-authorization) and [company catalogs](https://help.shopify.com/en/manual/b2b/markets/catalogs) establish checkout scope. [Offline POS](https://help.shopify.com/en/manual/sell-in-person/shopify-pos/selling-offline/offline-features), [theme blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks/app-blocks) and [webhooks](https://shopify.dev/docs/apps/build/webhooks) motivate channel integration.

[Provider responsibility](https://www.pcisecuritystandards.org/faqs/does-pci-dss-apply-to-merchants-who-outsource-all-payment-processing-operations-and-never-store-process-or-transmit-cardholder-data/) remains a merchant deployment decision. Contract boundaries use [payment request](research/notes/payment-request.md), [request semantics](research/notes/rfc9110.md), [timestamps](research/notes/rfc3339.md) and [recurrence](research/notes/rfc5545.md). The product defines its own pricing priorities, thresholds, state names and defaults. No vendor's proprietary engine is required.

## Parcel operations

| Source | Adopted behavior | Failure prevented |
|---|---|---|
| [EasyPost adapter and fixtures](research/notes/easypost-python.md) | Choose a rate only from compatible services and keep label retrieval separate from purchase. | A printer retry cannot buy a second label. A submitted carrier refund stays pending. |
| [Shopify package settings](https://help.shopify.com/en/manual/fulfillment/setup/packaging/packages-and-weights) and [EasyPost parcels](https://docs.easypost.com/docs/parcels) | Preserve packing material mass, parcel identity and the service used for rating. | A rate for a different box cannot silently satisfy the shipment. |
| [Reverse deliveries](https://shopify.dev/docs/apps/build/orders-fulfillment/returns-apps/manage-reverse-deliveries) | Model the authorized return separately from each reverse delivery. | Printing a return label cannot prove warehouse receipt. |

Additional workflow references cover [international checkout](https://help.shopify.com/en/manual/international/duties-and-import-taxes/charging-duties), [company payment terms](https://help.shopify.com/en/manual/b2b/checkout-and-orders/payment-terms), [purchase orders](https://help.shopify.com/en/manual/inventory-and-locations/purchase-orders), [product bundles](https://help.shopify.com/en/manual/products/bundles), [payout details](https://help.shopify.com/en/manual/payments/shopify-payments/payouts/view-details) and [abandoned checkout](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/abandoned-checkouts). Required monetary rules remain explicit merchant and provider inputs. The examples use test-only amounts.

## Recovery after partial checkout

The [Sagas paper](research/notes/sagas.md) explains why a reversal must preserve intervening work. The [Eventuate participant example](research/notes/eventuate.md) distinguishes a credit refusal from an unknown customer. Retain both distinctions at checkout. For a payment with a lost reply, find the original operation before issuing a new debit or restoring a balance. For a confirmed refusal, release each affected commitment once and keep the reason available to the appropriate operator.
