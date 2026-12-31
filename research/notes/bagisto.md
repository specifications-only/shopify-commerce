# bagisto — Repeated totals collection

[packages/Webkul/Checkout/src/Cart.php](https://github.com/bagisto/bagisto/blob/4be81120c8b133a7732ff1cf1f28c74ea7b8d7e3/packages/Webkul/Checkout/src/Cart.php)

Cart mutations call collectTotals from several paths. Coupon code is held separately on the cart. Repeated edits require totals to be derived from the same inputs each time.

**Design consequence.** Recompute all dependent allocations from the base snapshot. Do not subtract yesterday’s discount from an already discounted amount.
