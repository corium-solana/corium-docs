# Trading

<p class="lede">Trade tokenized stocks, the big coins and every Solana token from one table: Corium Trade. Corium's own coins trade on their bonding curve; everything else goes through Jupiter's best route. You can also buy straight from a post on the Feed.</p>

## Corium Trade: any Solana token

**Corium Trade** is **Trade** in the top bar, the **Trade** tab on a phone, and [corium.so/trade](https://corium.so/trade). It is one table of every coin on Solana with a market, Corium's own among them, marked with a star and **Corium**. It trades **any Solana token**, each on Jupiter's best route, or straight on its bonding curve while it's still on one.

<figure class="pic phone"><img src="/shots/ui-live-charts.webp" alt="A live Corium chart: 1-second candles, with each trade landing in the table below" /><figcaption>A live chart: 1-second candles, and every trade lands in the table. Example figures.</figcaption></figure>

### The table

- **Lists:** **Trending**, **Movers** (the biggest moves among what trends and trades most), **New**, **Final stretch** (coins near the end of their bonding curve) and **Corium** (every coin launched here). Under **More**: **Just migrated**, **Big coins** (SOL, BTC, ETH and the coins worth $50M or more), **Stocks**, **Most traded** and **Organic**. And your **Watchlist**.
- **The window** (5m, 1h, 6h or 24h) sets every figure a row shows.
- **Each row:** its price line over the window, market cap, change, **ATH** (its all-time high, with a bar for how close it is now), age, volume, liquidity, traders, holders and a **Quick buy**. Click a column to sort by it: highest first, again for lowest first, a third time for the list's own order.
- **Live lines.** Every row on screen draws its own line as its trades land, and its market cap flashes up or down with each one.
- **Filter:** market cap from and up to, volume, liquidity, holders and age; **Hide risky coins** (mint or freeze left on, the top 10 holding over half, a heavy dev or bundle share); **Only Corium's coins**.
- **Corium's coins** show their curve, their bounty, and **Supernova** once they graduate. One opens on its own Corium page, with its curve, bounty and chat.
- **Search** any coin by name or ticker, or paste its address. Corium's own coins come first.
- **Watchlist:** star a coin (★) on its row or its page. Signed in, your account keeps the list, so it's the same on every device.
- On a wide screen, this week's [Rewards](/earn/dust) board sits on the left and new coins arrive live on the right.

### Quick buy

The **Quick buy** amount sits above the table (**0.1 SOL** until you change it), and every row's buy button spends it.

- **One-tap trades** are on by default in the trade settings: a quick buy or a preset trades as you tap it. Turn them off and the button opens the coin with the amount filled in instead.
- With [Cori's wallet](/guide/wallet#two-taps), which signs inside Corium, the first tap arms the button and builds the trade; a second within 3 seconds sends it. Any other wallet asks you itself.
- A quick buy of a Corium coin goes to its own curve or pool, the same as on its page, so its bounty and the week's board count it.

### Fees and settings

- **Fee: 0.25% a trade**, nothing else on top from Corium. It is a plain SOL transfer to Corium's treasury inside the same transaction, so anyone can see it. A buy of 1 SOL spends 1 SOL in all; a sale's fee comes out of the SOL it returns.
- **Trade settings** (the gear): your four buy buttons (SOL) and four sell buttons (% of what you hold), the quick buy, **max slippage** (5% until you change it; past it the trade is cancelled and nothing is spent), one-tap trades, and the **speed**, which sets the network's priority fee: **Fast** up to 0.001 SOL, **Turbo** up to 0.004 SOL, **Ultra** up to 0.01 SOL. The priority fee goes to the network, not Corium.

### Stocks

**Stocks** lists tokenized stocks from issuers like **xStocks**, **Backpack** and **Ondo**: Nvidia, Tesla, the S&P 500, and Pre-IPO names such as OpenAI and Anthropic before they list. Each row names its issuer and shows the price. They trade around the clock like any token, at the same 0.25%.

Corium doesn't issue them. Tokenized stocks aren't shares bought on an exchange and aren't offered everywhere: read the issuer's terms and your local rules before you trade.

### A token's page

A token's page is laid out like every coin page on Corium: the chart, its trades (filter the ones of 1 SOL or more, the dev's, yours), holders, your trades, and beside them the trade panel, your position, the [screen](/guide/screen), the audit and the token's facts. The trade panel has your preset amounts, a live quote (what you get, the price impact, Corium's fee and the route), and your position with its profit and average entry. <kbd>B</kbd> and <kbd>S</kbd> switch buy and sell.

The chart and the trades table take each trade **as it lands**: see [the chart](#the-chart-and-terminal-mode).

### Rewards and the apps

- Trades in Corium Trade earn trading DUST and [SPARK](/earn/dust#spark), and count for the trade quests. A buy of another launchpad's coin in its final stretch counts as a stretch attempt, the same as one made from its page on Bounties.
- **In the [apps](/guide/apps)**, Trade has its own tab at the foot of the screen: the lists, search, a quick buy on every row, and every token's page with its chart, screen, your position and a live quote before you sign.

## From the Feed

Every coin on the Feed has **Ape in**: a small buy sheet with the coin's price, your preset amounts and any amount you type. A Corium coin on its curve is bought there; anything else through Corium Trade. When it lands, Corium offers to post it, and a post made then is a [call](/guide/posting#calls) scored from that price. [Buying from a post →](/guide/feed#buying-from-a-post)

Your first trade on Corium, of any size and anywhere, is one of the [three steps](/guide/posting#the-three-steps) that open posting.

## On the bonding curve

Until it graduates, every Corium coin trades against its own **bonding curve** (Meteora DBC). There is no order book and no counterparty: you buy from the curve and sell back into it.

- **Buying** puts SOL into the curve and pushes the price up.
- **Selling** takes SOL out and pushes it down.
- The **market cap** shown is price × total supply, in dollars at the live SOL price.
- The **curve bar** shows how much SOL is in the curve out of the 85 SOL it takes to graduate.

Every trade pays a **1% fee** (50% in the first 60 seconds after launch, decaying to 1%). [Where it goes →](/rules/fees)

## The trade panel

On a Corium coin's page:

| | |
|---|---|
| Buy | Enter SOL (or dollars: tap **SOL ⇄**), or tap a buy button: 0.1, 0.5, 1 or 5 SOL until you change them (✎) |
| Sell | Enter tokens, or tap 25%, 50%, 75% or Max of your bag |
| You receive | The quote, after fees and price impact |
| Price impact | How far your own trade moves the price |
| Trading fee | The fee on this trade: 1%, more in the launch window, the pool's own fee after graduation |
| Max slippage | 1%, 5% or 10% (tap to change). If the price moves more than this before your trade lands, it fails instead of filling at a worse price. |

Selling Max sells your exact balance, so nothing is left behind as dust.

**Limit** sets a buy or a sale for when the market cap reaches a figure you pick, for 1 hour up to 30 days. Jupiter fills it when the price gets there, even while you're offline. Until then your SOL or tokens wait in your Jupiter vault (custodial, run by Jupiter), and cancelling sends them straight back. The minimum is $10, and a limit buy that fills in the final stretch counts toward the bounty like any other buy.

## The chart and terminal mode

Every coin on Corium (its own coins, coins from other launchpads on Bounties, and any token in Corium Trade) has the same chart, **Corium Charts**:

- **Market cap or price**, in **USD or SOL**, on a linear, log or % scale. Candles from **1 second to 4 hours** on Corium's own coins, and to **1 week** for every other coin.
- **Live.** Each trade moves its candle the moment it lands, down to the 1-second candle, and joins the trades table (marked **Live**). When a token's trades can't be followed live, its page reads the market every couple of seconds instead.
- **Chart types:** candles, hollow candles, Heikin Ashi, bars, line or area.
- **Indicators** (the **ƒx** button): volume, moving averages (simple, exponential, weighted), VWAP, Bollinger Bands, Donchian Channels, Supertrend, Parabolic SAR, RSI, MACD, Stochastic, Stochastic RSI, ATR, OBV, MFI, CCI, Williams %R and the volume profile of what is on screen. Add as many as you like; each has its own settings and color, hides or comes off from its line in the legend, and oscillators get a pane of their own.
- **Drawing tools** (the rail on the left; on a phone, the ✎ button): trend line, ray, extended line, arrow, horizontal line and ray, vertical line, parallel channel, rectangle, Fibonacci retracement, long and short positions (target, stop and risk:reward), measure, text and a brush. Click to place the points, or drag. Click a drawing to select it: drag it or its handles, change its color, width and style, lock, clone or delete it. The **magnet** snaps points to the candles' open, high, low or close. Drawings are kept per coin in your browser and show on every page that charts that coin.
- **Price alerts** (the bell, <kbd>Alt</kbd>+<kbd>A</kbd>, or right-click a price): an alert rings once when the price crosses it, while Corium is open in a tab.
- **Shortcuts:** <kbd>Alt</kbd>+<kbd>T</kbd> trend line, <kbd>Alt</kbd>+<kbd>H</kbd> horizontal line, <kbd>Alt</kbd>+<kbd>J</kbd> horizontal ray, <kbd>Alt</kbd>+<kbd>V</kbd> vertical line, <kbd>Alt</kbd>+<kbd>R</kbd> rectangle, <kbd>Alt</kbd>+<kbd>F</kbd> Fibonacci, <kbd>Alt</kbd>+<kbd>L</kbd> long position, <kbd>Alt</kbd>+<kbd>M</kbd> measure, <kbd>Shift</kbd>+click a quick measure, <kbd>Ctrl/Cmd</kbd>+<kbd>Z</kbd> undo, <kbd>Ctrl/Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> redo, <kbd>Delete</kbd> removes the selected drawing, <kbd>Esc</kbd> cancels.
- Arrows mark the **dev's** trades and **yours**, dashed lines the **final stretch** and **supernova** levels, and your **average entry** in Corium Trade. A countdown under the price shows when the candle closes. The camera button saves a picture of the chart to share; the ⛶ button makes it full screen.

The chart is drawn with TradingView's open-source [Lightweight Charts](https://www.tradingview.com/lightweight-charts/) engine; the tools on it are Corium's.

**Terminal mode** (the layout button beside full screen, or <kbd>F</kbd>) turns a coin's page into a full-screen trading terminal: a big chart, the star small beside the trade panel, trades (and the chat, on Corium's coins) underneath, and a strip of coins across the top (your watchlists, what you opened lately, then the hottest), Corium's coins and Corium Trade's tokens side by side. Switch coins with <kbd>[</kbd> and <kbd>]</kbd>, search any token with <kbd>/</kbd>, leave with <kbd>Esc</kbd>. Every coin page has it: a Corium coin's, a coin's page from Bounties and a token's in Corium Trade, laid out the same way, and it stays on, across all of them, until you turn it off. A token's page in Corium Trade opens in it the first time. It needs a screen at least 1000 pixels wide; on a phone, a coin's page shows one section at a time and the trade panel slides up from **Buy** and **Sell**.

## Trading from Telegram

The [Corium bot](/guide/telegram) puts **Buy** and **Sell** buttons on its alerts, and `/buy HDOG 0.5` or `/sell HDOG 50` makes one for any Corium coin. A button opens the coin in Phantom or Solflare with the trade already filled in; you check it and approve it in your wallet. The bot never trades by itself and never has your keys.

## Near the top of the curve

A buy bigger than the room left before 85 SOL is **filled partially**: you get tokens up to the graduation price, and the rest of your SOL stays in your wallet. The trade panel tells you in advance when this will happen and how much comes back.

## Graduation

When the curve reaches 85 SOL, the coin **graduates**:

1. Its star goes **supernova**, live on every screen that shows it.
2. Its liquidity (the SOL in the curve and 20% of the supply) moves into a **Meteora DAMM v2** pool, **locked forever**: nobody can pull it.
3. The final-stretch buyers who hold through the next 10 minutes split the [supernova bounty](/rules/bounty).

Migration usually lands within moments of graduation. While it runs, the coin page shows *Moving to Meteora*.

## After graduation

You keep trading the coin on Corium, now against its DAMM v2 pool. The trade panel says which venue you are on. The pool's fee starts at 1% and steps down to 0.25% as the coin grows, so a coin that runs gets cheaper to trade ([the steps](/rules/fees#after-graduation)). After Meteora's protocol share, a fifth of it stays in the pool, deepening its liquidity; the liquidity belongs 75% to the creator and 25% to Corium, and neither can ever withdraw it.

## Your positions

Your [profile](/guide/profiles) opens on its **Portfolio**: what your wallets are worth if you sold everything now, what's open, what you sold over 24 hours to all time, and the fees you paid; a P&L calendar; and **Open** and **Closed** positions, your **Trades** and **Stats**, each with its price line, entries and exits. When bounties or creator fees are waiting, a bar above the tabs adds them up with **Claim all**. On a phone, the **⚡ Zap** tab opens with your positions first, each with **Sell**. [The quick sheet →](/guide/wallet#the-quick-sheet-and-the-you-menu)

::: warning Know what you're buying
Anyone can launch a coin. A coin on Corium is not endorsed by Corium, and most memecoins go to zero. Check the creator's trades, the holder list and the [screen](/guide/screen) before you buy.
:::

**Next:** [Stars →](/guide/stars)
