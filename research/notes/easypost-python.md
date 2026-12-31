# EasyPost · rates, labels and refund requests

[Shipment service](https://github.com/EasyPost/easypost-python/blob/a974c06a537210d14ebf88fdcb505fa90a9cbd55/easypost/services/shipment_service.py) and [shipment fixtures](https://github.com/EasyPost/easypost-python/blob/a974c06a537210d14ebf88fdcb505fa90a9cbd55/tests/test_shipment.py)

The client separates creation, refreshing rates, buying a selected rate, requesting a refund and obtaining a label. A rate fixture compares the lowest eligible charge with the lowest charge under an explicit service constraint. Prices arrive as decimal strings. The refund fixture expects submitted, which cannot prove money was returned.

Use a frozen package generation, merchant account and matched quote. Keep printing separate from buying. Track carrier credit, label eligibility, physical custody and customer remedy as four different decisions. Expose the original and revised rate together before another purchase.
