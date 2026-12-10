---
name: card-price-check
description: Price a sports or trading card with Slabfy and judge whether to buy, sell, hold, or grade it.
when_to_use: The person asks what a card is worth, whether an asking price is fair, whether a card is worth grading, or how fast a card sells.
---

# Card price check

Use the Slabfy tools. Never estimate a card's value from memory.

1. Find the card with `slabfy_search_cards`. Search by player, year, set, and card number. If more than one card matches, ask which one before you price anything. A parallel, a refractor, and a base card are different cards.
2. Get the value with `slabfy_card_value`. Report the value and the verdict Slabfy returns.
3. Answer the question the person asked:
   - **Asking price:** call `slabfy_evaluate_purchase` with the price. Say whether it is under, at, or over market, and by how much.
   - **Worth grading:** call `slabfy_grade_ladder`. Compare the raw value with each grade, and subtract the grading fee the person names. If they don't name one, ask.
   - **How fast it sells:** call `slabfy_liquidity`.
4. State the grade and the grading company with every number. A PSA 10 value is not a BGS 9.5 value.

If Slabfy returns no value, say so. Don't substitute a guess, and don't quote another site's price as Slabfy's.

Slabfy values come from sold sales, not asking prices. They are estimates, not an appraisal or a guarantee.
