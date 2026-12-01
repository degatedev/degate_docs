# Stock Token Quotes

In **Trade**, DeGate requests quotes from providers available for your token, network, and order size. These can include CoW Swap, LI.FI, OKX DEX, 1inch, and Jupiter. DeGate compares the amounts you would receive after provider and DeGate fees, then shows the selected quote and its fees before you confirm.

## Where Ondo stock-token quotes come from

For eligible Ondo stock-token orders, DeGate considers the issuer route among its preferred options when it is available. A solver partner integrated with DeGate requests the quote through Ondo's official API, drawing on the price and available liquidity of the underlying U.S. stock. This can reduce the price impact of larger orders when on-chain pools are shallow. Availability and executable amounts depend on the token, trading session, and order size.

Some Ondo stock tokens can still receive quotes during Ondo's off-hours session. The live quote in **Trade** shows what is available for your amount. See [Tokenized Stock Trading Hours](https://degate.com/guides/stocks/tokenized-stock-trading-hours/) for how issuer quotes and on-chain pools operate across trading sessions.

## What to check before confirming

* **Expected output.** Check how much of the stock token or USDC you would receive for the amount entered. The asset page's reference price can differ from your live quote.
* **Price impact and spread.** Price impact is the effect of your order size on its quoted price. The spread is the difference between the prices to buy and sell. Check a fresh quote when you change the amount.
* **Fees and execution.** Review the fees shown in **Trade**. Slippage is the difference between the quoted and executed prices.

## Automatic swaps when funding a stock LP

[Turbo Range](turbo-range.md) and [Power Pair](power-pair.md) may swap part of your deposit to prepare the two assets needed for your position. The deposit flow checks for a live quote for the amount it needs to swap. When the automatic swap receives an Ondo quote, it can draw on the liquidity of the underlying U.S. stock market. This can reduce the price impact of larger swaps when on-chain pools are shallow. If a quote is available, review the expected amounts of both assets before confirming.

If the app shows “U.S. stock market liquidity is currently unavailable,” the required swap cannot be quoted at that time. You can try again later.
