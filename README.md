# Trellis for Claude Code

Trellis is a household budgeting app that connects to your bank, builds a budget from your spending, and plans meals and grocery trips around it. This plugin connects Claude Code to your Trellis account through the Trellis MCP server at `https://mcp.trelliss.app/mcp`.

The plugin contains no code. It is a manifest and one MCP server entry.

## What Claude can read

- Transactions, spending by category, and month-by-month history
- Your budget and how much of each category is spent this month
- Net worth, account balances, investment holdings, loans and credit cards
- Saving goals, spending reports, and your connected banks and grocery stores
- Recipes, the weekly meal plan with nutrition, pantry items, the shopping list, and local grocery deals

## What Claude can change

- Budget categories and amounts
- A transaction's category or merchant name, and the rules that categorize future transactions
- Manual assets and debts that count toward net worth
- Recipes, planned meals, pantry items, shopping list items, and dietary preferences

Claude cannot move money, pay bills, or place trades. Bank data comes from Plaid and is view only.

## Requirements

A Trellis account created in the iOS or Android app, with a Family+ subscription or an active free trial.

## Install

Add this repository as a marketplace, then install the plugin:

```bash
claude plugin marketplace add Big-Boy-Apps/trellis-claude-plugin
claude plugin install trellis-budget@big-boy-apps
```

Start Claude Code and run `/mcp`. Choose `trellis` and sign in with the same Google, Apple, or email login you use in the app.

## Things to ask

- How much have I spent on groceries this month, and how much of that budget is left?
- Plan dinners for next week using what is in my pantry, then add what is missing to my shopping list.
- What is my net worth today, and how has it changed over the last 90 days?

## Data

Requests go from Claude Code to `mcp.trelliss.app` and nowhere else. The plugin stores nothing on your machine beyond the sign-in token Claude Code keeps for the server. See the [privacy policy](https://trelliss.app/privacy).

## Support

Questions go to support@trelliss.app. Setup help is at https://trelliss.app/connect.
