# Power Pair

Power Pair lets you put two supported Ondo stock tokens into one concentrated-liquidity position and earn a share of pool trading fees when swaps use your liquidity. Choose the two tokens and the price range in which you want to provide liquidity.

Stock pools in [Turbo Range](turbo-range.md) pair a stock token with USDC. Power Pair pairs two stock tokens, so you set the range using their relative price, measured in units of one token per unit of the other. When the pair is shown as AAPLon/NVDAon, the range shows how many NVDAon one AAPLon is worth. Tap the switch icon next to the pair to view the same range as NVDAon/AAPLon. The lower and upper bounds become their reciprocals and trade places. The position stays the same. Its value also depends on the market prices of both tokens.

## Where it runs

Power Pair uses Ethereum pools that pair two Ondo stock tokens. The pools run on [Community V3](https://communityv3.org/), a third-party protocol based on a fork of Uniswap V3. You authorize the deposit in DeGate, and your tokens enter the Community V3 pool contracts. You can view and manage the position in **My Positions**. Check the selected pair’s network before investing.

See [what SlowMist found in its review of the specified Community V3 contracts](turbo-range.md#where-it-runs).

## Open a position

On the DeGate app’s **Home** screen, find **Power Pair** and tap **View More**. You can also open it from **Explore → Native Apps → Power Pair**. Power Pair supports Ondo stock tokens. xStocks are unavailable for Power Pair positions.

1. In **Power Pair**, tap **Invest Now**. Under **Create Power Pair**, select **Stock A** and **Stock B**, then tap **Next**.
2. Choose an **Earn rate** and a **Price range**. Before setting the range, check which token the price is quoted in. You can switch the display direction to view the same range in the inverse quote.
3. Under **Your investment**, choose an available investment mode and enter the amount. Depending on the pair and earn rate, you can deposit both stock tokens together, either stock token on its own, or USDC through **USDC Only**.

   When your deposit requires an automatic swap, the minimum swap amount is $1. The maximum depends on available liquidity and is shown in the app. The app requests a live quote for the amount it needs to swap. If you buy the stock token separately in **Trade**, the quote there is based on the amount you enter. Quote availability depends on the token, Ondo’s trading session, and the amount you enter. If no quote is available, you can’t submit the deposit yet. If the app shows “U.S. stock market liquidity is currently unavailable,” try again later. When a quote is available, review the expected deposit amounts before confirming. See [Stock Token Quotes](stock-token-trade-quotes.md#automatic-swaps-when-funding-a-stock-lp) for how the app checks the quote for your deposit.
4. Tap **Create Position**. In **Review Investment**, check the deposit assets, the amounts under **After auto-swap** if shown, the range, and **Max network fee**. If the position creates a new pool, the fee breakdown shows the one-time charge under **Pool creation cost included**. The one-time pool creation cost applies when opening the position creates a new pool.
5. Submit the investment. If you’re using a hardware wallet, follow the [Action Wallet signing steps](../security-and-self-custody/action-wallet/how-it-works.md#actionwallet-gitbook-openaturborangeposition).
6. When you see **Creation Successful**, check **Invested** and **Returned** for the final amounts. Tap **View Position** to open the details.

## Manage a position

Open **My Positions** in Power Pair to see the current price relative to your range, the capital in the position, and unclaimed yield. The position details also show the pool and network.

When there is yield to collect, tap **Claim**, review **Est. receive** and **Max network fee**, then tap **Claim** again. The position stays open. Use **Increase Investment** to add to the position or **Withdraw & Close** to exit. Check the assets and amounts shown before confirming an exit. The mix of the two stock tokens can change as the price ratio moves.

To use a different price range, close your position and open a new one with the range you want.

## View position earnings

In **History**, open **Earnings** to see **Total PnL**, **Yield**, and **Principal PnL** for your Power Pair positions.

**Principal PnL** shows how much you’ve gained or lost on the assets you invested, measured in USD. Trading fees earned by the position appear under **Yield**. Principal PnL excludes gas costs.

## Fees, earnings, and risks

Automatic swaps within Power Pair have no DeGate platform swap fee. Network costs and pool trading fees may still apply.

The **Earn rate** shown in the app is the trading fee rate for the selected pool. Traders pay this fee on swaps through the pool. Your position earns a share of those fees when swaps use its liquidity. Estimated APR uses the pair's price volatility over the past 30 days and the range you select. It assumes the price ratio stays within your range and future volatility matches the past 30 days. The earn rate labeled **Best APR** is based on a 30-day backtest that uses the period's low and high as the range. Estimated APR does not guarantee future returns.

In **Select Earn Rate**, tap **View Backtest** to compare **30D APR** and **Hours with fees** by earn rate. Scroll down to see hourly fees per $100,000 in the backtest. In **Set Price Range**, tap **View more** below the asset split to see **Assets per Tick**.

Actual fees depend on how much trading uses your liquidity and how long it stays in range. Review the network fee and any pool creation cost in the investment preview.

A position can lose value if either stock token falls in value. As the relative price changes, the position can hold more of one token and less of the other. Outside the range, it generally holds one of the two tokens and stops earning new fees at the current price. The position may be worth less than holding the two tokens separately, even after fees. Providing liquidity also exposes your assets to the pool's smart-contract risk.

## FAQ

**Can I copy a Power Pair position from the Leaderboard?**
Yes. The **Leaderboard** on the Power Pair home screen lists open positions with their APR. Open a listed position and tap **Copy** to use the same token pair, earn rate, and price range for your own position. Enter your own deposit amount and review the details before confirming. A listed position's APR reflects its own past results. Your fees and position value depend on trading and price movement after you open your position.

**Do I need to hold both stock tokens before opening a position?**
You can start with USDC alone when **USDC Only** is available for the pair and earn rate. Opening this way uses an automatic swap, which needs a live quote. If the app shows “U.S. stock market liquidity is currently unavailable,” try again later. When a quote is available, review the expected deposit amounts and estimated network fee before confirming.

**How do I collect earnings without closing my position?**
Open the position in **My Positions** and tap **Claim** when there is yield to collect. The position stays open.

**Can I open a Power Pair position with a hardware wallet?**
Yes. Select your connected hardware wallet in the app and use [Action Wallet](../security-and-self-custody/action-wallet/README.md) to open the position.

To provide liquidity with a stock token and USDC, see [Turbo Range](turbo-range.md).
