# spree — Separate order projections

[spree/core/app/models/spree/order.rb](https://github.com/spree/spree/blob/6d733fa2acd1413815509ef90604669517515e52/spree/core/app/models/spree/order.rb)

Shipment and payment aliases expose distinct fulfillment and payment statuses. Amount due, fees, payment totals and refunded values participate in order detail independently.

**Design consequence.** A shipment confirmation must never mark a balance paid or a partial refund cancel an unshipped line.
