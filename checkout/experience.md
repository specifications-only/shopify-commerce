---
id: checkout.experience
domain: checkout
depends_on: [contracts.commands, screens.buyer]
produces: [buyer checkout interactions, account and terms recovery, receipt and aftercare]
---

# Checkout and customer account interaction contracts

The [session machine](session.md) owns transaction progress. Screens render only server-confirmed capability, quote and action status. A final payment return URL, successful animation or local storage flag does not produce an order. All views retain valid non-sensitive input through recoverable errors. Never reconstruct a card, security response or customer secret in a merchant-controlled field.

## Cart review

```text
Cart 3                                          [Continue shopping]
Item / option / plan    Quantity    Unit price   Reduction   Amount
[Edit options] [−] [2] [+] [Remove]              [Offer detail]
[Add code] [Apply]        Delivery estimate [Country] [Postal code]
Subtotal            Discounts        Estimated total       Currency
[Account pricing] [Checkout] [Available express methods]
```

Show each product image and accessible title, variant selections, selling plan recurrence and any gift information the current account may view. Treat a bundle as one visible purchase with expandable components, price allocation explanation where relevant and any substitution restrictions. When an item is unavailable show item-specific issue, remove, lower quantity or contact support. Disabling the checkout button must be paired with a navigable explanation and first unresolved item.

Quantity control accepts configured minimum and step and permits typed input. On blur or explicit commit validate against latest server state. Do not silently clamp a wholesale minimum or stock limit. An invalid edit stays visible with current accepted quantity and allowed alternatives. A second edit before response supersedes the older editable value but preserves server revision. Resolve conflicting writes by explicit refresh and reapplication. Flush all pending changes before leaving cart. Screen reader announces each material total change once.

A discount section shows submitted code, current applied benefit, affected lines, incompatible choices and removal. Do not display another customer's eligibility. Shipping estimate states destination and validity, clearly distinguishes estimate from final charge and permits changing country. If delivery data is insufficient, show pending instead of an artificial zero. A cart containing only nonshipping services offers the appropriate continuation without a fake address step.

## Contact and buyer mode

```text
[Guest checkout] [Sign in] [Company purchase]
Email or phone [                     ]    [Verify where required]
[ ] Receive approved promotional updates      [Preference details]
Company site [Select]   Purchase reference [ ]   Terms [Preview]
[Back to cart]                           [Continue]
```

Visitor checkout is a merchant policy. A buyer entering a known account email is offered a blind authentication route without disclosure of order history or profile. Distinguish operational receipt delivery from optional marketing permission. A deliberately unchecked marketing choice cannot be inferred as consent because the buyer continued. Display communication channel requirements and policies under the correct locale.

Company mode requires explicit selection of enrolled location and buyer role. A saved company quote opens with company banner and authorized price context. Switching to personal mode never retains invoicing instructions, private terms, restricted SKU details or company credit. A customer losing permission during checkout returns safely to authorized account scope and a private pending order remains visible only to authorized company personnel.

## Address and delivery

```text
Ship to [Saved address v] [Use another]
[Country]   [Name] [Organization] [Address] [Unit]
[Postal code] [City] [Region] [Contact for delivery]
Suggested address      | Entered address       [Choose]
[Use for billing]   [Billing details]            [Continue]
```

Only request fields necessary under approved market and provider profile. Country controls determine labels and validation. Preserve entered formatting and distinguish normalized transport representation. Suggestions require explicit acceptance when potentially material. Changing destination refreshes all delivery, tax, customs and market context. If a variant is now unavailable, display its reason and return to editable cart. Never switch destination to regain stock automatically.

```text
Delivery 1 of 2     Shirt ×2                Estimated dispatch ...
( ) Standard       Arrives Wed–Fri      Amount
( ) Express        Arrives Tue          Amount
Delivery 2 of 2     Mug ×1                  Separate package
[Ship] [Pickup locations] [Local window]          [Check capacity]
Import charges     Payer      Amount / estimate      [Details]
```

For split delivery show exact group items and promised windows. Service selection updates summary without placing order. A method considered unavailable after response is shown with refreshed alternatives and explicit selection. A restricted route displays approved help, not hidden carrier diagnostics. A bound pickup site shows location, contact, available hours, latest collection policy and permitted pickup person. Local delivery window shows remaining eligibility without exposing other customers.

## Payment and final acceptance

```text
Payment                         Due today 31.59 [Currency]
[Gift reference] [Apply]             Applied 5.00   [Remove]
[Stored credit] [Use approved balance]      Available ...
Remaining 26.59           [Hosted method] [Wallet] [Invoice terms]
Bill to ... [Edit]          [Review recurring authority]
```

Gift application uses approved protected collection and displays masked last reference only. A failed balance lookup preserves cart and offers retry or another method. When a currency switch disallows credit, present its removal and revised amount before final confirmation. Account credit and unrestricted gift value have different authority. An unauthenticated visitor cannot discover personal credit through email entry.

In an approved hosted method, move focus to provider-controlled input and place accessible assistance outside it. A provider setup error offers an approved alternative. Do not replicate provider controls in merchant code. For deferred payment terms show immediate deposit, remaining balance, anchor and due conditions. For a recurring contract show next order date, price basis, renewal authority, cancellation policy and independent confirmation where required.

```text
Review your order                        [Show all items]
Items         Quantity        Adjustments         Line totals
Address [Edit]     Deliveries [Edit]       Payment [Change]
Merchandise   Shipping   Taxes included / added   Duties   Fees
Order total   Paid by gift   Payment due now     Due later
[Policies] [Required choices]       [Place order for amount]
```

Display material price, quantity, currency, payer, date, duty treatment and recurrence differences side by side when recalculation occurs. Reject a stale confirmation. A quote expiring while the buyer reads resets final acceptance and offers refresh without resetting safe address input. If the refreshed result is unchanged but the applicable terms revision differs, display the changed terms before approval. The submit control always names the actual obligation, such as pay now, submit for approval or complete zero-charge order.

## Waiting, rejection and compensation

| Server status | Primary view | Safe action |
|---|---|---|
| Reserved | order request received, processing | check status, avoid another checkout |
| Action required | verified provider or identity challenge | complete action, request accessible alternative or cancel through controlled path |
| Awaiting purchase approval | reference, expected owner scope and pending amount | view authorized request or withdraw while eligible |
| Risk review | order review with customer-safe timeline | support and status link without exposing controls |
| Definitive payment refusal | amount uncollected or prior separate successful tender clearly listed | retry eligible amount or choose another method |
| Unknown provider result | reconciliation with existing operation reference | check status and leave safely |
| Compensating | approved funds or holds being reversed, separate by tender | inspect current releases and support case |
| Cancelled or expired | no live placement under this attempt | reprice in cart after confirmed disposition |
| Placed | order number and canonical next actions | receipt, track, account access and aftercare |

During active processing, poll at 2, 5, 10, 20 and 30 seconds, then show an authorized status link and let event subscription or explicit refresh continue. Polling never initiates another money operation. On network recovery query canonical status before enabling another attempt. A user closing the waiting page does not cancel a submitted operation. On session expiry require re-verification before displaying amounts and private addresses.

## Receipts, account and returns

```text
Order #104        Payment authorized       Preparing two deliveries
[Receipt] [Invoice status] [Track packages] [Contact merchant]
Shipment A  Shirt ×2  [Tracking]        Shipment B  Mug ×1 [Pickup]
[Eligible returns] [Report a problem]   [Reorder with current prices]
```

Receipt distinguishes order accepted from payment captured, delivery prepared from dispatched and invoice issued from payment received. If the customer has no registered account, offer a scoped verified order route. An account order list shows separate status filters and accessible dates. A customer address edit is for future orders unless a distinct change request is explicitly initiated for qualifying open units.

```text
Return request [Select items] [Reason] [Remedy] [Review]
Item / fulfilled units / available to return / price entitlement
[Refund method] [Exchange variant] [Drop-off or label]
Estimated credit    Shipping adjustment    New amount due
[Confirm request]         [View existing request]
```

A unit already reserved for another return links to that case when authorized. Display eligibility deadline and unavailability without unsupported legal generalizations. If exchange stock changes before confirmation, preserve source selection and offer refund or alternative. A label being issued is not confirmation of merchant receipt. Service progress shows authorized, received, inspection, financial approval and credit by tender. A partly successful refund shows each successful and unresolved amount. Issued customer credit must show value, currency and applicable use policy.

Account privacy and preference routes separate identity, saved addresses, configured payment references, company membership, recurring contracts, subscriptions to marketing and data requests. Show per-purpose withdrawal with receipt, verified profile changes, existing service commitments and limits on retained records. On shared devices clear account-specific products, checkout contact, invoice downloads, customer balances and account previews after session end.

## Design acceptance

Exercise the same checkout task on a narrow phone, wide desktop, keyboard-only browser, screen reader, long locale and high zoom. Require coherent focus after provider return and field validation. No essential amount hidden behind tooltips. Public rendering never shows private supplier or company costs. A buyer can recover from each checkout branch without creating another order by accident. For a customer requiring assistance, a staff operator can find the permitted canonical checkout status by approved reference without requesting raw payment secrets.
