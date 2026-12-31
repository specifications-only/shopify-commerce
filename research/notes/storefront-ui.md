# storefront-ui — Bounded stepper

[apps/preview/next/pages/showcases/QuantitySelector/QuantitySelector.tsx](https://github.com/vuestorefront/storefront-ui/blob/2e293b752be5c18b441aa6817d8ee47598a92b7f/apps/preview/next/pages/showcases/QuantitySelector/QuantitySelector.tsx)

The showcase uses plus and minus controls and clamps parsed numeric input to a sample range from one to ten. Parsing as floating point does not enforce an integral selling unit.

**Design consequence.** Validate integer and increment rules independently of the visual clamp. Expose a separate remove action.
