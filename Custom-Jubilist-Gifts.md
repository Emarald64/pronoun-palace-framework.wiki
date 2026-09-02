# Create the gift

You can have your gift extend `GiftTemplate` and either:
- Override `_get_reroll_catagory()` with the name of the category of spells to pull from.
- Override `_get_reroll_pool()` to return the pool of spells if you want to do something more custom with your gift pool.

# Add the gift to the jubilist's gift pool

Add your gift's id to the array `ClownGiftRNG.gifts`