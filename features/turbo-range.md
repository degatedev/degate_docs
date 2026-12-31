# Turbo Range

Use Turbo Range to open and manage stock liquidity provision (LP) positions. Select a pool, an **Earn rate**, a price range, and a deposit amount, then review the assets and network cost before signing. Each pool has a fixed trading fee rate, shown in the app as **Earn rate**. Your position can earn a share of those trading fees when swaps use its liquidity within your selected range.

## What you can provide liquidity for

Check **Turbo Range in the mobile app** for the current pools, assets, and networks. A token available in Trade may have no Turbo Range pool. New stock LP positions currently use Ondo stock/USDC pools on Ethereum. You can find earlier xStocks positions in **My Positions**. To provide liquidity with two Ondo stock tokens, see [Power Pair](power-pair.md).

## Where it runs

Current Ethereum stock pools use [Community V3](https://communityv3.org/), a third-party protocol based on a Uniswap V3 fork. Select a pool and authorize position actions through Turbo Range. The assets you deposit enter Community V3's pool contracts, which govern the position. Community V3 is a separate protocol; its pools are distinct from Uniswap V3 pools.

In its [20 September 2026 statement](https://github.com/slowmist/Knowledge-Base/blob/master/open-report-V2/statement/STATEMENT.pdf), SlowMist reported that, at Ethereum mainnet block 26,016,048, the deployed bytecode of the seven Community V3 contracts it examined matched the executable logic of the corresponding Uniswap V3 deployments. The differences were limited to deployment-specific address constants. The statement lists the contract addresses and records the factory’s fee tiers and ownership at that block.

To open a position, check the Turbo Range pool list for pools that accept deposits and the network each one uses. To manage or close an existing position, open **My Positions** and check its pool and network.

## How you enter a position

* **Single-token entry.** Deposit USDC alone. The opening flow prepares the two pool assets in the ratio required for your selected range. You can also deposit both the stock token and USDC.
* **Cross-chain deposits.** For supported routes, fund a position with USDC from another chain. The deposit is routed to the pool's network; check the destination before signing.
* **No lock-up.** You can close a position at any time; your tokens return to your wallet and earned fees are collected.

The app requests a live quote for the amount it needs to swap. If you buy the stock token separately in **Trade**, the quote there is based on the amount you enter. Quote availability depends on the token, Ondo’s trading session, and the amount you enter. If no quote is available, you can’t submit the deposit yet. If the app shows “U.S. stock market liquidity is currently unavailable,” try again later. When a quote is available, review the expected deposit amounts before confirming. See [Stock Token Quotes](stock-token-trade-quotes.md#automatic-swaps-when-funding-a-stock-lp) for how the app checks the quote for your deposit.

## Open a position

1. Select a stock pool. Choose an **Earn rate** and open **Set Price Range** to set the lower and upper prices.
2. Under **Your investment**, choose a deposit mode and enter the amount. If an automatic swap is needed, check the quoted amounts.
3. Tap **Create Position**. In **Review Investment**, check the proposed deposit, the assets under **After auto-swap** if shown, the price range, and **Max network fee**.
4. Submit the investment. If you’re using a hardware wallet, follow the [Action Wallet signing steps](../security-and-self-custody/action-wallet/how-it-works.md#actionwallet-gitbook-openaturborangeposition).
5. When you see **Creation Successful**, check **Invested** and **Returned** for the final amounts. Tap **View Position** to open the position details.

## View positions and earnings

Open a position in **My Positions** to see its current price, range, active capital, yield, and APR. The details also show the pool, network, and initial entry price.

In **History**, use **Activity** to see entries for creating, increasing, and closing positions. Open **Earnings** to see **Total PnL**, **Yield**, and **Principal PnL**. Use the filter to switch between **All positions**, **Active positions**, and **Closed positions**.

**Principal PnL** shows how much you’ve gained or lost on the assets you invested, measured in USD. Trading fees earned by the position appear under **Yield**. Principal PnL excludes gas costs.

## Closing a position

Open the position and tap **Withdraw & Close**. Review the assets and any unclaimed fees before confirming. **Closing Position** shows the estimated amounts under **Est. receive**. When **Position Closed** appears, check the final amounts under **Received**. Tap **View Position** to see the closed position, including **Total principal** and **Total withdrawal & claim**. Closing returns the assets the position holds at that time, which may include both the stock token and USDC.

To end up with only USDC, request a separate quote in **Trade** after closing to sell any stock tokens you receive. That sale requires an executable quote and follows the ordinary swap fees and network costs. You can also keep the returned tokens in your wallet.

## Swap fees

As of 19 November 2026, automatic swaps within Turbo Range have **no DeGate platform swap fee**, including swaps that prepare the pool assets when you open or increase a position. The ordinary 0.02% swap fee does not apply to these swaps. Network costs and pool trading fees may still apply. Review the swap result and network cost before signing.

Buying tokens separately in Trade before opening, or selling returned tokens in Trade after closing, follows the [ordinary swap fees](../fees.md).

## Earnings and risks

The app calculates **Estimated APR** from price volatility over the past 7 days and your selected price range. At **100% in range**, the estimate assumes that the price stays within your range the whole time and that future volatility matches the past 7 days. Lowering the assumed time in range reduces the estimate proportionally. At 50%, it shows half the 100% value. The dashed line on the chart shows a price path simulated under this in-range assumption, not a forecast. Estimated APR does not guarantee future returns.

**Best APR** marks the earn rate with the highest yield in a 7-day backtest that uses the lowest and highest prices from those 7 days as the range. In **Select Earn Rate**, tap **View Backtest** to compare **7D APR** and **Hours with fees** by earn rate. Scroll down to see hourly fees per $100,000 in the backtest.

In **Set Price Range**, the lower and upper prices snap to the nearest tick for the selected pool. A tick is a step in the pool's price grid. Tap **View more** below the asset split to open **Assets per Tick** and see which assets the example allocates to each price interval.

Fees actually earned depend on trading volume, how trades use your liquidity, other liquidity in the pool, and whether the price remains within your range. Evaluate fees received together with the current value of both position assets.

Concentrated-liquidity positions are subject to impermanent loss and smart-contract risk. Pool activity and price movement change the amounts of both tokens in your position. If the price moves outside the selected range, the position generally holds one side of the pair and stops earning new trading fees at the current price. See the FAQ below before changing your strategy or closing.

## FAQ

**What does DeGate handle when I open an LP position?**
Select a pool, deposit one or both assets, and manage the position in the DeGate mobile app. Review the pool protocol, network, deposit assets, and costs before signing. Hardware-wallet users open and manage Turbo Range positions through [Action Wallet](../security-and-self-custody/action-wallet/README.md). Your hardware-wallet address pays gas for transfers it sends to Action Wallet, including gas top-ups. Action Wallet pays the position operation’s network fees from its own gas balance. See [Fees](../fees.md).

**Can I withdraw at any time?**
Yes. There is no lock-up period.

**What happens when the price leaves my range?**
An out-of-range position generally stops earning new trading fees at the current price and holds one side of the pair. You can keep it open or close it. Your position can lose value even after earning fees. To change the price range, close the position and open a new one. Review the new quote and network costs before confirming.
