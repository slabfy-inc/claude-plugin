# Slabfy for Claude

This plugin connects Claude to Slabfy. Ask Claude what a card is worth, then have it work with your own inventory, sales, shows, consignments, listings, and orders.

You need a Slabfy account on a paid plan. Card research works on every paid plan. Tools that read or change your own account need a Shop or Enterprise plan.

## Install in Claude Code

1. Add the Slabfy marketplace:

   ```bash
   claude plugin marketplace add slabfy-inc/claude-plugin
   ```

2. Install the plugin:

   ```bash
   claude plugin install slabfy@slabfy
   ```

3. Start Claude Code and run `/mcp`. Select **slabfy**, then sign in to Slabfy in the browser window that opens. Review what Claude can do and select **Allow**.

## Use it in Claude on the web or desktop

You don't need this plugin. Open **Settings**, then **Connectors**, select **Add custom connector**, and enter `https://slabfy.com/mcp`.

## What you get

| Piece | What it does |
|---|---|
| Slabfy connector | 47 tools: card research, plus your cards, sales, shows, contacts, consignments, listings, and orders |
| `/slabfy:card-price-check` | Prices a card and judges an asking price or a grading decision |
| `/slabfy:show-recap` | Recaps a card show with sales, profit, and take-home |
| `/slabfy:dealer-desk` | Gives a short briefing and handles everyday changes |

Claude also uses each skill by itself when your question matches it.

## What Claude can't do

Claude can't delete cards, list on eBay, message anyone, move money, or change your plan. Slabfy gives Claude its own limited key, never your password.

## Disconnect

Run `/mcp` in Claude Code, select **slabfy**, and clear the authentication. To remove the plugin, run `claude plugin uninstall slabfy@slabfy`.

## Help

Read the [setup guide](https://slabfy.com/mcp/docs), or email `support@slabfy.com`.
