# money — Integer share allocation

[src/Money.php](https://github.com/moneyphp/money/blob/6f282ef46b5b8b8229be6950173755e9bc5ed97e/src/Money.php)

allocate starts with the full amount as remainder, rejects negative weights and zero total ratios and subtracts each assigned share. Allocation is an accounting operation separate from display rounding.

**Design consequence.** Conserve every minor unit and break fractional ties with stable unit keys to prevent return-order artifacts.
