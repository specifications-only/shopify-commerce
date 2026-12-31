# shopizer — Quantity-based cart merge

[sm-core/src/main/java/com/salesmanager/core/business/services/shoppingcart/ShoppingCartServiceImpl.java](https://github.com/shopizer-ecommerce/shopizer/blob/6a4a0a65a3408ee8f62597b51d1b3aac24b77dee/sm-core/src/main/java/com/salesmanager/core/business/services/shoppingcart/ShoppingCartServiceImpl.java)

The service multiplies decimal price by quantity for subtotal, transfers quantity into shipping calculations and adds quantities when a session duplicate is found.

**Design consequence.** Require complete line identity, including selling plan and personalization, and revalidate merged quantity before charging.
