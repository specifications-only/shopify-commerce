# django-oscar — Priority and bounded benefits

[src/oscar/apps/offer/applicator.py](https://github.com/django-oscar/django-oscar/blob/b2231ba8e6a8c3161515ccf4ec9e59ffc0439da5/src/oscar/apps/offer/applicator.py)

The offer loop counts applications up to the buyer-specific maximum, stops on failure or finality and stores applications for rendering. Priority determines traversal.

**Design consequence.** Consume finite eligibility and expose each applied benefit so a repeatable free offer cannot loop or apply twice.
