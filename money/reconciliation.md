---
id: money.reconciliation
domain: money
depends_on: [orders.wholesale, money.payments]
produces: [operational journals, payout matching, reconciliation controls, financial corrections]
---

# Financial operations and reconciliation

The merchant needs a trace from each checkout and order adjustment through payment activity, provider statement and bank settlement. This operational ledger does not choose statutory revenue recognition, tax treatment, chart of accounts or dispute rules. Deployment owners map approved business events into the chosen accounting system. Keep a separate original-currency ledger for every merchant account and a clearly labeled reporting translation.

## Journal vocabulary

A transaction contains shop, business event id, operation id, posting date, currency, source amount, line entries, account classification, external references, approved policy version, actor or service origin and optional reversal link. Each entry has side, nonnegative integer minor units, account and supporting references. Total debit equals total credit within each currency. Never net unlike currencies. Reject entry sets without positive effect except explicit zero-amount lifecycle facts, which are recorded outside the value journal.

Each immutable posting has a unique origin per business event, purpose and currency. A replay returns existing posting. A correction posts an equal and opposite reversal before replacement or a precise delta referencing the initial entry. Preserve original and revised reporting period. An administrative user cannot directly edit a posted payment total on an order. Reconcile projections by folding journal entries and compare authoritative tender operations.

Operational account classes include buyer balance, provider clearing, customer stored-value liability, pending approved refund, bank settlement, fee expense, withheld reserve, released reserve, unsettled conversion, cash drawer and approved review suspense. Use the merchant's approved mapping for sales, taxes, duties and cost. Distinguish a provider authorization from captured money. A reusable method reference is not funds.

| Event | Operational movement | Exclusions |
|---|---|---|
| Order amount becomes due | buyer balance against merchant-approved consideration accounts | do not duplicate on shipment unless configured accounting translation requires separate event |
| Processor confirms capture | provider clearing increases and buyer balance decreases | pending or challenged authorization produces no captured funds |
| Gift issuance funded | recognize applicable stored-value obligation through approved mapping | no second merchandise sale on issuing value |
| Gift redemption | stored-value obligation decreases, buyer balance reduced | do not add a second provider capture |
| Approved refund obligation | reduce eligible consideration and create amount due back to buyer | do not claim cash returned yet |
| Provider confirms refund | settle relevant buyer credit against clearing | duplicate observation adds no posting |
| Provider withholds funds | reduce clearing and increase restricted reserve tracking | not a buyer refund |
| Statement charges fee | reduce clearing and record fee | not a merchandise reduction |
| Bank receipt confirmed | reduce clearing or settlement-in-transit and record bank amount | provider estimated payout date is not bank receipt |

Record the source amount and settlement amount reported by the provider. For two-currency settlement create balanced entries in each currency using an approved translation bridge and explicit reference to original charge. Preserve settlement rate, fees, currency exponent and rounding. Never deduce customer entitlement from the converted bank amount. A refund denominated in buyer currency may settle at a different rate under processor policy. Present variance separately for accounting review.

## Payout matching

Statement batch holds provider account, payout id, source period, settlement currency, gross capture rows, refund rows, dispute adjustments, fees, reserves, other adjustments, advertised net and trace references. Import staged → validated → matched, partially matched or disputed → closed. Validate provider account and currency first. Check internal statement arithmetic independently before trying to match merchant orders.

1. Match by stable provider transaction or adjustment id and merchant account. Check type, currency, amount, operation direction and mapped order.
2. If a row combines several known transactions, require explicit provider breakdown. Allocate only by verified source amounts. If an order is split across payouts, record each covered part and remaining unmatched amount.
3. Where no unique id is available, present candidate matches by date, amount, customer-safe reference and account for human selection. Never infer certainty solely from equal amounts.
4. Persist matched statement relationship and residual. Reimport of identical statement does not alter reconciliation. A conflicting payload with same statement id requires a correction review.
5. Compare bank receipt reference and actual amount to expected payout. If discrepancy remains, open an exception with signed difference and supporting lines. Missing external data remains pending, not zero.

Let S be positive settled charges plus positive adjustments and released reserves. Let D be actual reported refunds, fees, dispute debits, new reserve and negative adjustments represented as positive deductions. Expected settlement = S−D. Outstanding discrepancy = actual bank receipt − expected settlement in the same currency. A discrepancy of zero is necessary but insufficient to close when components remain unmatched. Two opposite unknown rows can cancel numerically while both still need investigation.

### Settlement fixture

A payout contains accepted captures 9,000 and 4,000, refunds 1,200, processor fees 350, new reserve 500 and released reserve 100. Expected 11,050. A bank receipt of 11,000 leaves −50. A provider correction later supplies an additional 50-unit fee. After review expected becomes 11,000 with one linked adjustment posting. Customer sale and refund amounts remain unchanged. Replaying the corrected batch creates neither a second receipt nor a second fee.

A split capture of 3,000 appears 2,000 in payout P and 1,000 in Q. After P mark only 2,000 settled. An additional row for the same transaction amount 2,000 in a duplicate P is ignored. A conflicting Q of 1,500 exceeds known capture and is quarantined rather than creating a new paid order. An actual external correction requires independent provider evidence and a separate reviewed record.

## Dispute desk

Receive verified provider case reference, original transaction, affected amount, category, evidence requirements and exact response deadline. Immediately show exposure against remaining refund rights. Acknowledgement of the alert is distinct from accepting the dispute. Create an accountable owner and fallback. A dispute can cover a partial transaction and can overlap a pending refund. Preserve the full event stream while preventing duplicate payouts under conflicting actions.

Build an evidence package from authorized order, buyer confirmation, service communication, package handoff, delivery history and prior refund evidence. Present exact attachment names, selected pages, access authority and redaction history. Exclude unrelated personal information, credentials and internal risk indicators unless the approved purpose requires them. Review against provider-allowed formats and deadlines. A denied action, expired deadline or unanswered provider must never be recorded as successful evidence submission.

Actions include accept loss, prepare response, submit evidence, request clarification, reconcile provider outcome and record final decision. Require an operation receipt or provider-confirmed later lookup. A manual “sent” note cannot substitute for delivery evidence. A debit, fee and later recovery each receive separate financial entries. Winning releases the correct exposure without another buyer capture. An independent return after resolution uses current remaining rights.

## Refund operations

A refund plan stores return authorization, unit and amount entitlements, existing credits, source capture ids, proposed tender splits, tax corrections and approvals. Before execution show remaining refundable capacity by payment operation. Reserve exact monetary capacity and each source unit under the same authorization. An accepted external refund changes the corresponding tender only. Partial failure leaves successful rows settled and eligible remaining amount unchanged except for confirmed credits. Never rerun successful rows when recalculating a replacement plan.

A failed refund to an expired method requires provider-supported recovery or reviewed alternative. Require customer acceptance for any material tender change and applicable merchant authority. An uncertain external refund cannot be converted to immediate store credit merely to close a service ticket. A controlled alternative may proceed only after authoritative resolution or explicitly approved exceptional process tracking double-credit risk. Do not calculate a fresh refund from a current product discount.

## Period close and audit

Prepare close under account, settlement period and currency. Freeze input position, show opening and closing clearing balances, current reserves, pending provider operations, unresolved statements, cash variances, customer credits, unpaid invoices and late adjustments. Require reconciliation of every material discrepancy or a reviewed suspense entry with accountable owner and due date. Close records reviewer, approved exception set and export identity. An export to an accounting connector has its own receipt and must be reconciled if interrupted.

Corrections after close post to the current allowed period with original-period attribution as configured by accounting owner. Never mutate the previously issued close. A corrected historical report must disclose new as-of position. Execute Treasury-sensitive actions only after required reauthentication and dual approval where configured. Keep payout bank changes and credentials in the approved provider's protected account workflow. A commerce operator can view authorized masked destination and verification status without collecting raw bank access credentials.

```text
Settlement [Account] [Currency] [Statement] [Bank matching]
Provider id   Expected   Actual   Difference   Coverage   [Inspect]
[Match exact rows] [Select candidate] [Escalate] [Record correction]
Exposure [Chargebacks] [Pending refund] [Reserve] [Suspense]
Close [Period] [Rebuild] [Review exceptions] [Approve] [Export]
```

Empty statements show last successful retrieval and connector configuration. An unmatched row opens source candidates and remaining amount. A balanced-but-unmatched statement retains warning. Expired response deadline links to provider support and internal review, never a fabricated extension. Export failure displays original job, confirmed remote state and safe recovery.

## Verification

Replay a statement twice, add a provider correction, create equal and opposite unknown rows and withhold a partial capture in a later payout. Require exact remaining coverage. Generate a random operation sequence and compare journal fold with independent confirmed provider observation ledger. For every posting assert one currency, equal sides and immutable origin. Race refund with chargeback and ensure external evidence is preserved even when it requires manual reconciliation. A lost payment-provider acknowledgement must not create a second credit.
