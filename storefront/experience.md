---
id: storefront.experience
domain: storefront
depends_on: [catalog.markets, inventory.ledger]
produces: [theme releases, product discovery, accounts, cart continuity]
---

# Storefront and customer journey

## Versioned themes

A theme release binds layouts, route templates, nested sections, ordered blocks, design tokens, translation keys, approved media and navigation. Section schemas declare setting types, defaults, limits, supported templates and allowed app blocks. A render consumes a read-only public context and immutable assets. No access to secret values, private metafields, arbitrary network destinations or unbounded template code. Enforce maximum ten nested sections, 100 blocks per page, 250 iterations per list and configurable render budget. Reject invalid templates at draft validation. On runtime failure isolate the block and preserve usable navigation and cart.

Create, duplicate, rename and preview a draft in an isolated signed session. Autosave after one second idle by revision. Undo and redo immutable authored changes until published. Conflict presents old, local and live settings by section id. Reorder via drag or explicit move commands. Preview desktop, narrow mobile and locale variants with a test market and persona. Require usable headings, focus navigation, accessible controls, alt text and legible contrast before publication. A missing required template, unpublished required page or unresolved translation blocks release. At scheduled activation revalidate permissions and dependencies, switch one release pointer and invalidate affected page caches. Roll back to a prior compatible revision through a new release preserving audit.

Navigation contains nested links to products, collections, pages, policies, blog articles and allowlisted external destinations. Prevent parent loops and redirect chains. Moving a handle creates an exact redirect from the previous path unless it conflicts with a new live page. Canonical page and alternate locale links resolve only published public URLs. Generate marketplace feeds and sitemap from the same visibility projection. Private B2B and preview routes are never indexable. Public page caches key on shop, release, market, locale and applicable price class. Personalized and authenticated pages cannot use shared public cache entries.

## Discovery and selection

Search service processes publication changes within one minute and exposes indexed position. At query time apply channel, country, company, visibility, availability policy and locale restrictions again. Normalize text with Unicode case-fold and configured language tokenization. Match exact SKU or barcode first, exact title second, then title-prefix, all tokens across title and searchable attributes, and authorized synonyms. Within a class sort by merchant boost, in-stock preference, normalized title and id. Synonyms are reviewed locale-specific lists, one expansion pass, maximum ten expansions per term. Do not let synonym cycles recurse. Provide spelling suggestion only if an authorized result exists.

Facets count distinct eligible products with any qualifying variant. Multiple values within one facet combine by union, different facets by intersection on the same variant. Compute each facet's alternative counts with that facet removed and all others held. Price sort uses lowest eligible variant price in current currency. Return result summary, continuation and canonical filter query. On empty results offer clear filters and eligible collections. If index fails, serve authorized collection navigation and exact SKU lookup with degraded indicator.

Product detail loads selected variant images, description, price basis, compare-at, delivery and pickup availability, volume tiers, selling plan and returns policy. Accessible option controls distinguish sold out from missing tuple. Bundle detail lists selected components and split shipment possibility. Explicit selection required for changed variant or recurrence. Show related products by approved collection overlap and category, excluding current, unavailable and unentitled candidates. Recheck price and availability when adding.

## Cart semantics

Identity of a line is variant + selling plan revision + canonical buyer customization + explicit fulfillment choice + source bundle configuration. Preserve separate lines for different personalization or plan. Add positive quantity, set exact quantity or explicitly remove. Validate tier increments and stock feasibility for estimates. Never reserve inventory merely by displaying a cart. Rate-limit quantity edits, cancel stale read responses, serialize writes per cart and flush pending edits before navigating to checkout. If a write fails keep requested value beside authoritative value and offer correction.

Visitors have an anonymous cart scoped to installation and session. On sign-in with valid proof of visitor and customer sessions, compare server carts. If same market, currency and buying context, merge equal identities by summing quantities and propose a revalidated result. Show invalid quantities, removed products, changed benefits and inaccessible personalized items. For incompatible contexts offer choose cart or switch and reprice with explicit confirmation. Keep originals until merge commits once. On sign-out remove personal prices and addresses from local state and start a fresh visitor cart.

Cart estimate includes merchandise, named discounts, estimated shipping range or awaiting address, tax display mode, currency and data timestamp. A missing tax estimate is never shown as a verified zero. Updating code, quantity or shipping selection invalidates checkout quote. Default cart expiration 30 days since accepted activity. Mark abandoned checkout after 60 minutes without accepted activity or order. A recovery link restores only authorized editable cart state. Revalidate all prices, stock, discounts and permissions. Do not resurrect spent tenders or old personal details.

## Account and self-service

Support verified email/passwordless or configured identity provider, visitor checkout where allowed and customer invitation. Sessions rotate on identity or privilege changes. Account holds name, locale, addresses, communication preferences and permitted company locations. Address change after order does not rewrite shipping history. Order list includes separate payment and delivery status. Detail exposes permitted invoice downloads, tracking by package, return eligibility and subscription management. A guest uses a short-lived order-specific verification challenge, never order number alone. Revoke links after use or access change. Customers may request data export or deletion with verified scope and visible review status.
