# Receipt agent: no more shoebox at tax time

From the reel where you comment **RECEIPT**.

Five blocks in **n8n**. You snap a receipt, Claude reads it, and a row lands in your spreadsheet.

| # | Block | What it does | n8n node |
|---|-------|--------------|----------|
| 1 | Snap it, send it | You send a photo of the receipt to your own bot | Telegram Trigger |
| 2 | Claude reads it | Store, date, total, tax | Anthropic (or AI Agent) with the image |
| 3 | It picks a category | From your own list: Supplies, Fuel, Meals, Software, Office... | same Claude step |
| 4 | Not sure? It asks you | Two buttons in Telegram | Telegram |
| 5 | A new row in your sheet | At tax time, share one link | Google Sheets: Append Row |

**Start with block 3:** write down your 6 to 8 expense categories. That's the list Claude picks from.

Prompt for Claude:
```
Read this receipt. Return store, date, total and tax as JSON. Pick one category from my list. If you're not sure, set sure to false.
```

⚠️ Keep the paper copies your tax rules ask for.

![cheat sheet](cheatsheet.png)

---
More every day on Instagram and TikTok: **@tumaikin_ai**. Questions or ideas: open an issue in this repo.
