---
name: dealer-desk
description: Give a card dealer a short morning briefing from Slabfy, and handle everyday changes such as recording a sale or starting a consignment.
when_to_use: The person asks what needs their attention in Slabfy, asks about their inventory, sales, orders, listings, or consignments, or asks to record a sale, add a card, add a contact, or start a show, consignment, or buying session.
---

# Dealer desk

Needs a Slabfy Shop or Enterprise plan.

## Briefing

When the person asks what needs attention, call these and report only what is actionable:

1. `slabfy_my_orders` with `shelf` set to `needs_you`: orders and offers waiting on them.
2. `slabfy_my_price_alerts`: alerts that fired.
3. `slabfy_list_events`: shows in the next two weeks.
4. `slabfy_list_consignments`: open consignments.
5. `slabfy_portfolio_summary`: total cards, cost, and value.

Keep it to a few lines. Put what is waiting on the person first.

## Changes

Slabfy changes are real. Before any tool that changes the account, state what you are about to change in one line and wait for a yes.

- **Record a sale:** find the card with `slabfy_list_cards`, confirm the card, price, date, and where it sold, then call `slabfy_record_sale`. A card on consignment can't be sold this way. Tell the person to record it from the consignment in Slabfy, so the consignor is paid.
- **Add a card:** use `slabfy_add_card_by_cert` when the person has a certificate number, otherwise `slabfy_add_card`.
- **Start a consignment:** confirm the consignor's name and the split, then call `slabfy_create_consignment`.

The connector can't delete cards, list on eBay, message anyone, or move money. If the person asks for one of those, say so and point them to the Slabfy app.
