# saleor — Locked stock allocation

[saleor/warehouse/management.py](https://github.com/saleor/saleor/blob/30e96205b5ec2045a8f298aea62f831a296eecfe/saleor/warehouse/management.py)

allocate_stocks groups positive allocated quantities per stock and selects stock rows under lock. Channel strategy orders candidates. The operation targets tracked variants and can distribute a requested integer quantity across stocks.

**Design consequence.** Serialize reservations against the same item and location key, including pre-existing commitments, to avoid double-selling the final unit.
