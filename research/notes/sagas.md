# Sagas and partial checkout

[García-Molina and Salem, Sagas](https://www.cs.princeton.edu/techreports/1987/070.pdf), archived as research/papers/sagas.pdf, defines recovery for a long operation split into committed transactions. For committed prefix T₁…Tₖ, choose forward completion or perform business compensations Cₖ…C₁ for a sequential dependency chain. Other transactions may have observed intermediate effects. An exact database rewind would also risk erasing intervening work.

Apply this to [checkout](../../checkout/session.md). Persist attempts with their order, currency and integer amount. After a confirmed gift debit and a definitive card refusal, restore only the consumed gift amount once. An unanswered authorization needs lookup before deciding which effects to undo. A confirmed payment awaiting local order placement is a candidate for forward recovery. Expose the pending operation and next check to support. A partial refund leaves both original receipt and credit visible.

The [order example](eventuate.md) illustrates a participant refusal. Extend its tests with failure after a successful participant response and with an unknown external outcome. A provider timeout cannot safely be treated as a business refusal.
