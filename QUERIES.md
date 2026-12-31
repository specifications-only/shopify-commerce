# Build and publish decisions

Record separate staging and production answers. Supply secret-manager paths, never credential values in specification or client. Disable unconfigured adapters and show setup state. Never substitute mock payments, tax, carrier data, products or customers in a live shop.

## Implementation and scope

- Which application languages, web runtime, mobile and register targets, supported scanners, printers and accessibility requirements apply? Is formal proof delivery required alongside invariant specifications?
- Which legal merchant entities, countries, languages, currencies, selling restrictions, tax policies, return rules and customer disclosure texts have been reviewed? Who can approve financial controls?
- Which shop volumes, active variants, simultaneous checkouts, locations, websites, marketplace feeds and POS devices determine load and recovery requirements?

## Hosting and access

- Which provider, regions, domains, certificate service, transactional database, queue, media tier, search service, edge cache and backup destination? What monthly ceiling and per-provider spending limits apply?
- Provide references COMMERCE_DATABASE, COMMERCE_QUEUE, COMMERCE_MEDIA, COMMERCE_SEARCH and COMMERCE_BACKUP as needed. Who controls restoration and service alerts?
- Which issuer, sign-in methods, redirects, first owner, staff roles and customer identity flow? Provide STAFF_CLIENT_ID, STAFF_CLIENT_SECRET, BUYER_IDENTITY and APP_INSTALLATION references. Confirm high-risk approval thresholds by currency.

## Integrations and data

- Name authorized payment accounts, hosted collection and terminal providers, settlement currency, capture policy, retry capability, dispute handling and approved offline behavior. Supply PAYMENT_ACCOUNT, PAYMENT_ACCESS, PAYMENT_WEBHOOK, TERMINAL_PAIRING and PAYOUT_READER references.
- Which tax provider, registration configuration, carrier accounts, origin zones, pickup hours, FX feed, digital access and recurrence processor? Supply TAX_ACCESS, CARRIER_ACCESS, FX_ACCESS, ENTITLEMENT_ACCESS and MANDATE_ACCESS references by shop and region.
- Which product and inventory authority, opening counts, historical orders, gift balances, consent records and pending financial operations require migration? Provide source keys, field ownership, conflict rules, accounting mappings and approved reconciliation totals.
- Which verified marketing senders, marketplace accounts, webhook destinations, application grants and approved customer-data purposes? Supply MESSAGING_ACCESS and CHANNEL_ACCESS references. Who approves retention, deletion, consent and tracking?

## Handoff

- Local runnable environment, staging URL or live domain? Identify release approver, pilot shop, rollback authority and controlled real destinations for integration testing.
- Confirm approved smoke scope including real hosted checkout and reversal, stock reconciliation, test parcel, customer notification, account recovery, POS shift if enabled, tax response, reporting and restore drill. Record disabled capabilities and unresolved exceptions.
