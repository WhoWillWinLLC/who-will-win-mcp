<p align="center"><img src="assets/banner.gif" alt="Who Will Win MCP server: an agent asks who wins Lakers vs Celtics, calls get_prediction and compare_venues, and gets the pick with prices from three venues" width="100%"></p>

# Who Will Win MCP server

**Ask your agent who will win.** Predictions with reasons, and live prices from Kalshi, Polymarket, Polymarket US, Crypto.com and Novig, in sports, politics, the economy, crypto, weather and more. One hosted MCP server, 17 tools, every one read-only.

```
https://developer.who-will-win.com/mcp
```

## Connect in a minute

**Claude Code**

```bash
claude mcp add --transport http who-will-win https://developer.who-will-win.com/mcp
```

Then run `/mcp`, choose **who-will-win** and press **Authenticate**. You sign in with your Who Will Win account and choose what the agent may read.

**The Claude app:** Customize, Connectors, Add, Add custom connector. Paste the address above, press Add, then Connect.

**Cursor** (`.cursor/mcp.json`), **VS Code** (`.vscode/mcp.json`) and **Codex** (`~/.codex/config.toml`): see the [MCP server docs](https://developer.who-will-win.com/docs/mcp). Sign in when asked, or use an API key from the [Console](https://developer.who-will-win.com/console/keys).

## Things to ask

- "Who wins Lakers vs Celtics tonight, and which venue has the best price?"
- "What is the market saying about a Fed rate cut in January, and what is your read?"
- "Where is Bitcoin above $55,000 on December 31 trading on each venue?"
- "Which markets moved the most today, and what news is tied to them?"
- "How did your tennis calls turn out this month?"

## The tools

| | Tool | What it gives |
|---|---|---|
| Start | `list_coverage` | Every category and venue, with how many markets each holds |
| | `search` | Games and markets by words, in any category |
| Predictions | `get_prediction` | Our pick for a sports game: confidence, fair probability, reasons, cautions, dated news, each venue's price |
| | `get_market_call` | Our read of a yes or no market in any category, with reasons and sources |
| | `list_games` | Games we hold a prediction for |
| | `get_track_record` | How our past calls turned out, by confidence |
| | `list_results` | Finished games with the pick, the price at the time and the result |
| Markets | `list_markets` | Markets and prices, filtered by category, venue, volume or closing time |
| | `get_market` | One event in full, every outcome |
| | `compare_venues` | The same game or question on every venue, side by side |
| | `get_price_history` | Open, high, low and close by hour or day |
| | `get_order_book` | Resting bids for Yes and No on a Kalshi market |
| | `list_market_trades` | The latest trades on a Kalshi market |
| | `list_movers` | The biggest price moves in the last 24 hours |
| | `list_news` | Headlines tied to markets and games |
| Your account | `get_portfolio` | Your own Trader balance, positions and profit |
| | `get_results` | Your own Trader profit by day |

## Pricing

No monthly fee. Connect a card once, through Stripe, and pay as you go in W coins (1 W coin is 1 cent; packs from $5, and coins you buy never expire).

- 20 requests for 1 W coin
- A prediction we already hold: 10 W coins. A new Lite one: 25. A new Deep one: 300
- 60 requests a minute, a monthly limit you set, and a 7-day request log
- A free test key returns sample data, 100 requests a day, so you can build before you pay

Full prices: [developer.who-will-win.com/pricing](https://developer.who-will-win.com/pricing)

## Safe by design

- Every tool only reads: it cannot place an order or move money (each is marked `readOnlyHint`)
- Sign in with OAuth, or use a key that is shown once and stored only as a fingerprint
- Disconnect an app or revoke a key in the Console and it stops at once
- Every answer says what it cost, and your monthly limit is never passed

## Links

[Website](https://developer.who-will-win.com) · [Docs](https://developer.who-will-win.com/docs/quickstart) · [Pricing](https://developer.who-will-win.com/pricing) · [Support](https://developer.who-will-win.com/support) · [Status](https://status.who-will-win.com) · [Terms](https://developer.who-will-win.com/terms) · [Privacy](https://developer.who-will-win.com/privacy)

Predictions are information, not financial, trading or betting advice. No prediction is a guarantee. You must be 18 or older.
