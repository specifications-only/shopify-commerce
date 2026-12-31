---
id: orders.lifecycle
domain: orders
depends_on: [checkout.session]
produces: [order projections, editing, draft invoices, cancellation, buyer communications]
---

# Order workspace

An order is a durable commercial history. Keep customer-facing order number separate from internal identity, unique by shop and never reused. Retain checkout, POS, subscription, import or staff origin and a unique source reference. Timeline interleaves authorized notes, order revisions, payment observations, inventory movement references, package events, cancellation reasons, notifications and returns by commit position. Internal notes never enter buyer projection.

## Independent axes

| Axis | Facts and derived states |
|---|---|
| Commercial | placed, on hold with reason, partially cancelled or cancelled, closed. Archive is a list preference |
| Payment | unpaid, pending, authorized, partially paid, paid, partially refunded, refunded. Show dispute, overpayment and uncertainty separately |
| Fulfillment | unfulfilled, in progress, partially fulfilled, fulfilled, nothing to deliver for fully cancelled demand |
| Aftercare | no request, requested, authorized, in transit, received, inspected, credited, exchanged or denied per return |
| Billing | immediate, due on date, overdue, settled, credited or disputed per invoice |

For an original sale unit classify current outbound obligation in exactly one of open, fulfilled or cancelled. Picked and in transit before accepted handoff are open. Returned quantities remain historically fulfilled. For digital goods the entitlement grant is handoff. A replacement creates separate demand, never erases fulfilled history. Sum uncancelled booked consideration including signed edits, then subtract approved financial credits to get adjusted amount owed. Paid principal = confirmed external capture + stored-value redemption + confirmed manual receipts − successful refunds. Outstanding = max(0, adjusted amount owed − paid principal). Excess = max(0, paid principal − adjusted amount owed). Show reserved and pending amounts separately. Chargebacks remain separately disputed until merchant balance treatment is confirmed.

Close only when all fulfillment obligations settled, outstanding and excess zero or explicitly transferred to invoice management, and no active return or uncertain operation remains. Reopen automatically for authorized aftercare, dispute or payment correction. Archival never cancels jobs. Restrict bulk actions to authorized rows with preview and per-order revision check.

## Drafts and invoices

Staff creates a draft from customer, company, saved quote or independent request. Add real variants or named custom items with amount, quantity, tax classification and explicit shipping behavior. Custom physical goods require fulfillment source and inventory policy. Draft alone does not consume credit or stock. Temporary reservation uses ordinary hold generation and expiry. Record custom price, discount, tax evidence, shipping overrides and operator permissions.

Draft → shared → accepted → converted, with expired and withdrawn exits. Send invoice link scoped to one revision, verified recipient and expiry. Revision changes revoke earlier acceptance links. Recipient sees exact amount, fulfillment conditions, expiry and payment options. On acceptance follow normal checkout and credit checks. Staff recording external payment must include verified receipt, date, method, amount and currency. Restrict reconciliation overrides. One draft origin converts once. Never mark paid merely for emailing an invoice.

Generate immutable invoice number according to merchant-approved sequence. Freeze billing identity, currency, line amounts, taxes, buyer reference, due date and terms. Partial receipt allocates to named invoice or enters unapplied receipts. Reminder policy uses finite due offsets, checks open balance and suppresses after payment, credit hold or dispute. A posted invoice is corrected by linked credit or debit document, not silent replacement.

## Order edit protocol

Start an edit session from current revision. Show before and proposed lines, source commitment changes, discount eligibility, shipping, taxes, amount to collect or return, fulfillment impact and buyer notification. Allowed edits add eligible lines, reduce or cancel unfulfilled quantities, change destination before label or handoff, add approved fee or discount, and change internal metadata. Never rewrite captured provider amount, historic fulfillment facts or an original invoice. A shipped reduction requires return.

Use booked unit allocations for existing quantities. New items use a fresh price snapshot. Negative adjustments reverse original remaining unit shares. Where changed delivery or tax requires recalculation, post explicit deltas from approved provider and preserve earlier versions. Reject invalidating a promotion condition unless merchant-approved rule explicitly handles recapture or honors old price. Keep new total nonnegative.

Validate current revision, inventory availability, tax and buyer acceptance for added obligations, and capability limits. Increasing edits generate an incremental payment request or term approval. Reserve new units while pending. Commit only after approved plan, never charge a stored method on change without authority. Decreases create a linked refund obligation. If payment and edit cannot finalize together, show pending reconciliation and prevent another edit on affected lines. A competing shipment invalidates a draft edit. Rebase and request refreshed approval. Rejected proposals release only their new holds.

## Cancellation and contact

Cancel one or all open units after stopping pending warehouse work and confirming label and handoff status. Release or quarantine stock per disposition. Void unused authorizations, return confirmed consideration and post credits as separate observed operations. An unresolved provider outcome leaves cancellation marked financial follow-up. Never restock a dispatched quantity as part of cancellation. If a handoff races, route that portion to return flow.

Transactional messages use locale fallback, current authorized contact, exact order revision and immutable template version. Preview sender, destination, order link scope and attachments. Each order event and recipient pair generates at most one logical notification per purpose. Record bounce and allow corrected manual resend with visible prior attempts. Separate personal notes, fraud controls, costs and provider diagnostics from the buyer-facing timeline.
