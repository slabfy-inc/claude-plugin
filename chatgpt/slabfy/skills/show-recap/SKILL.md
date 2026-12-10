---
name: show-recap
description: Recap a card show from the person's Slabfy account, with sales, profit, and take-home.
when_to_use: The person asks how a card show went, what the cash box should hold, or what is left on their table.
---

# Show recap

Needs a Slabfy Shop or Enterprise plan.

1. Find the show with `slabfy_list_events`. If the person didn't name one, use the most recent show and say which one you picked.
2. Call `slabfy_show_money` with the show's ID. If the person told you the table fee or other costs, pass them, so the take-home is real. If they didn't, ask once.
3. For the individual sales, call `slabfy_event_sales` and follow `nextCursor` until it is null.
4. For what is still unsold, call `slabfy_show_table`.

Report in this order: total sales, profit on what sold, take-home after costs, cash against app payments, what was spent buying, and the cards left on the table. Lead with the take-home.

Don't record, edit, or undo a sale during a recap unless the person asks.
