---
id: channels.pos
domain: channels
depends_on: [fulfillment.execution]
produces: [locations, shifts, omnichannel sales, bounded offline work]
---

# Retail point of sale

## Register and shift

A register binds shop, location, trusted device id, currency, payment terminal, receipt methods, configured denominations, offline policy and current shift. Staff signs in individually with authorized location and cashier role. Supervisor approval records a separate identity and intent. Pair a terminal through its approved provider, run connectivity check and confirm account, location and currency before enabling live payments. Pairing and deactivation require manager grant. A lost device is revoked at the authority and quarantined on reconnect.

Shift closed → opening count → open → closing count → reconciled or variance review. Require one active shift per drawer, named responsible staff, opening float and proof of prior close. Cash events are sale, refund, paid-in, paid-out, safe drop and change. Each has operation key, amount, cashier, time and reason. Expected close = opening + cash tender received − change given − cash refunds + paid-in − paid-out − safe drops. If recording net cash tender, do not also subtract change. Count by denomination without showing expected amount until submitted. Compare exact difference. Require supervisor sign-off above authorized tolerance. Never edit accepted drawer events. Post corrections under a referenced reversal.

## Sell and serve

Scan barcode or search catalog by current store availability. Show precise variant, price, on-hand status, approved discounts and stock elsewhere. Unknown or ambiguous lookup offers explicit selection and prevents automatic addition. Allow customer attachment with verified identity for account credit, company pricing or loyalty eligibility. Add custom sale only with authorized amount, tax category and fulfillment declaration. Store customer-facing receipt with staff name per policy, shop identity, item text, discounts, taxes, tender split, change and return terms.

Hold cart under a staff-visible label. Resume at another authorized register with revision claim and full reprice. A suspended cart takes no physical stock unless a timed hold is explicitly created. Split an order between carry-out, store pickup and ship-to-customer. Use separate fulfillment groups. Hand over carry-out units only after compatible payment. Store pickup verification and online-order returns use the same central unit and tender rights. Cross-location returns enter quarantine at receiving location with explicit transfer back if required.

Accept approved terminal tender, cash, eligible stored value, account terms or allowed split. Present exact amount remaining and irreversible tender approvals. For cash overpayment show received and change before recording. Never manufacture change for a card. If second tender fails after cash was recorded, either resume remaining amount or record cancellation with cash returned and reservation reversal. A lost printer connection never recreates a sale. Reprint clearly indicates duplicate receipt and logs access.

## Offline mode

Default offline permissions allow local cart editing and no live authorizations. A merchant may enable limited offline cash sales under these conditions only.

- Before disconnect, allocate an explicit stock quota per register from A to U tagged by register and quota generation. Cache signed-in staff entitlement expiry, currency, product snapshot, approved offline tax policy, price versions, receipt number range and monetary limit. Missing prerequisites disable offline posting.
- Permit only physical carry-out goods from the assigned quota, one currency and permitted local cash prices. No live coupon lookup, credits, gift balances, customer identity changes, remote fulfillment, account terms, online returns or card collection. A separate certified terminal offline capability requires independent provider approval and reconciliation contract. Keep disabled by default.
- Each sale durably appends an immutable operation with device generation, increasing sequence, local receipt reference, quantities, exact cash, change and effective policy ids before printing. Stop on quota, receipt, monetary, entitlement, storage or time limit. Show outstanding sync count and visible offline receipt label.
- Reconnect by authenticating the device and uploading consecutive batches. Match receipt and sequence. Apply each once as U to external sale, create canonical order and drawer event, then acknowledge highest contiguous sequence. A gap requests missing operations. Changed payload under an accepted sequence enters restricted review. Preserve local evidence until acknowledged.
- A revoked device, expired policy or conflicting supervisor count requires reviewed reconciliation of physical goods and accepted cash. Never discard a real sale merely because a policy changed. Return unused quota only after device settlement or approved physical reconciliation. An offline quota cannot expire into A while unreported sales remain possible.

**Example.** Starting float 10,000. Cash received 5,000, change 1,200, cash refund 500 and drop 2,000 imply expected close 11,300. Count 11,250 gives variance −50. An offline register granted four units can sell three and report one remaining. Central A excludes all four until settlement. Sync three confirmed sales consumes three U and returns one to A on close.
