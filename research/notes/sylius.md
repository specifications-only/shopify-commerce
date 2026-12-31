# Sylius — Tax strategy by zone

[src/Sylius/Component/Core/OrderProcessing/OrderTaxesProcessor.php](https://github.com/Sylius/Sylius/blob/f7e0884f1bb149ea4e3a84097ec377acbb4bad22/src/Sylius/Component/Core/OrderProcessing/OrderTaxesProcessor.php)

The processor checks processability, handles empty orders and missing zones, and selects a supporting strategy using taxation address. The result depends on destination, not product price alone.

**Design consequence.** Invalidate estimates after an address change and distinguish missing jurisdiction data from a verified zero rate.
