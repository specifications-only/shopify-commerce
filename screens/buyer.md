---
id: screens.buyer
domain: screens
depends_on: [channels.pos, channels.subscriptions, growth.customers]
produces: [public storefront, checkout, buyer account and POS interactions]
---

# Storefront, buyer account and retail register

All pages support semantic headings, focus restoration, keyboard and touch, visible validation, localization and reduced motion. Announce changed prices and quantities. On disconnect preserve non-sensitive local edits, disable checkout and show last synchronization time. Payment or identity details stay inside approved providers. Re-fetch state after returning. Hide unavailable personal content on session expiry.

## Home, search and collections

```text
[Menu] [Shop] [Search...] [Country / Language] [Account] [Cart 2]
Featured collection             [Browse]    [Offer terms]
Results [Collection] [Filters] [Sort]        23 products
[Image] Item   Price from   Availability     [Choose options]
Footer [Shipping] [Returns] [Privacy] [Contact] [Preferences]
```

Preserve filters on return from detail. Offer clear filters, alternate search or browse when empty. Market switch previews cart changes and requires confirmation. Article and page routes share navigation and accessible media. Unsupported country offers country change or contact.

## Product and cart

```text
[Gallery] [Zoom]       Item name         Price / compare
[Variant options]      [One-time | Recurring] [Terms]
[Quantity − 1 +]       [Pickup availability] [Add to cart]
Description    Components    Delivery      [Related items]
Cart [Edit]   Item / plan    Quantity    Savings    Amount
[Remove] [Code] [Estimate delivery]          [Checkout]
```

Mark sold-out and nonexistent combinations differently. Show exact plan disclosures before add. Cart drawer and full cart share canonical contents. Pending change blocks checkout. Removed product offers alternatives. Empty cart returns to shopping. Sign-in merge shows conflicts and selected context.

## Checkout and confirmation

```text
[Contact] → [Delivery] → [Payment] → [Review]
Address [Saved | New]     Shipment groups [Method] [Pickup site]
Payment [Gift] [Credit] [Hosted method] [Approved company terms]
Review  Items / reductions / shipping / taxes / fees / total
[Edit] [Accept terms]             [Place order — amount + currency]
```

Single-page and stepped display use identical guards. Show required field list, suggested address comparison, missing rates and revised quote diff. Company approvals show responsible approver and pending status. Ineligible coupon leaves cart intact.

```text
[Provider action]    Awaiting confirmation    [Check status]
Order #...    Payment status      Delivery group estimates
[Track] [View invoice] [Account] [Contact merchant]
```

On provider timeout suppress resubmit. Definitive decline offers alternate method. Status confirmation distinguishes payment review, pending fulfillment and accepted order. Expired session prompts fresh verification without payment repetition.

## Account and aftercare

```text
[Sign in] [Guest order verification] [Personal | Company location]
[Orders] [Addresses] [Payments] [Subscriptions] [Preferences]
Order [Tracking] [Invoice] [Request return] [Contact]
Return [Select items] [Reasons] [Remedy] [Preview] [Submit]
[Label] [Status] [Refund progress] [Exchange balance]
```

Show current case and exact eligible quantity. Unavailable label provides support. Company panel offers approval queue, invoice due dates and authorized payments. Subscription detail previews dates, skips, address changes, mandate update and cancellation consequences. Privacy panel separates communication choices, download and deletion requests. Empty account offers order verification and browse.

## Point of sale

```text
[Staff] [Location] [Register] [Connectivity] [Open shift]
[Scan or find]      Basket              [Customer] [Discount]
[Hold] [Retrieve]   [Carry | Ship | Pickup]         [Charge]
Due    Received    Change     [Cash] [Terminal] [Split tender]
[Receipt print | Send | None]    [New sale] [Sync status]
```

Offline mode shows remaining quota, unsynced count and disabled capabilities. An ambiguous terminal charge offers lookup and supervisor help. Duplicate barcode displays variant choices. Printer failure offers reprint.

```text
[Order lookup] [Return] [Exchange] [Pickup handoff]
Drawer [Cash in] [Cash out] [Drop] [Close shift]
Count [Denomination] [Submit] [Variance review] [Supervisor]
Device [Pair terminal] [Offline quota] [Pending uploads] [Reconcile]
```

Verify buyer proof and transferable return rights before cross-site actions. Blind count hides expected cash. A mismatch requires reason and authorized review. Missing upload sequence prevents releasing unused offline balance.
