# solidus — Per-unit transitions

[core/app/models/spree/core/state_machines/inventory_unit.rb](https://github.com/solidusio/solidus/blob/1b847ce6b1a3a27d1402e0518bd91005f2fcb21c/core/app/models/spree/core/state_machines/inventory_unit.rb)

A backordered unit can be filled to on-hand, shipment is guarded and return requires shipped. A fill can cause order fulfillment. User-visible order state therefore aggregates several distinct unit histories.

**Design consequence.** Track partial shipment and return rights by original unit. An order-wide returned flag loses the remaining entitlement.
