# FAQ

Find answers about on-chain stock trading, Turbo Range, Power Pair, fees, and wallet recovery. Follow the links for detailed steps.

## Product

**What is DeGate in one sentence?**
DeGate is a self-custodial multichain crypto wallet for trading on-chain stocks and managing stock LP positions through Turbo Range and Power Pair. More: [What is DeGate](../README.md).

**Is DeGate a DEX?**
No. The earlier order book DEX closed in June 2025. The current product is a self-custodial multichain crypto wallet with on-chain stock trading and stock LP management. More: [From DEX to Self-Custody Wallet](../about-degate/from-dex-to-self-custody-wallet.md).

**Which chains are supported?**
DeGate supports **16+ mainnet blockchains**, including Ethereum, Solana, Base, Arbitrum, Optimism, Polygon, BNB Smart Chain, Avalanche, Aptos, Bitcoin, Linea, Sonic, Worldchain, xLayer, HyperEVM, Monad, and Robinhood Chain. More: [Supported networks](../README.md#supported-networks).

**Is there a desktop or web version?**
The DeGate wallet runs on **iOS and Android**. Use the mobile app for swaps, transfers, and managing Turbo Range or Power Pair positions. DeGate Web is for [syncing existing web accounts](../getting-started/create-a-wallet.md#sync-an-existing-degate-web-account).

**What languages does the app support?**
The app supports 13 languages, including English, Deutsch, Français, Español, Italiano, 日本語, 한국어, and Chinese (simplified and traditional). The app uses your device language by default. To choose a different language, go to **Settings → Language**.

**Can I connect a hardware wallet?**
Yes. Connect a Bluetooth-capable OneKey or Ledger model in the DeGate mobile app. Use [Action Wallet](../security-and-self-custody/action-wallet/README.md) for supported trades and to open or manage Turbo Range and Power Pair positions. Hardware-wallet accounts in DeGate currently do not support Bitcoin mainnet. See [Create a Wallet](../getting-started/create-a-wallet.md) for connection details.

## Money

**What are the fees?**
Ordinary swaps have two platform fee tiers, based on the token traded against USDC: 0% for stablecoins, 0.02% for all other tokens, as of August 2026. Supported USDC bridging has no DeGate platform fee. Network costs still apply. Simple Earn has no DeGate platform fee. Automatic swaps within Turbo Range and Power Pair have no DeGate platform swap fee; network costs and pool trading fees may still apply. More: [Fees](../fees.md).

**How do I fund my wallet?**
Open **Receive** in the DeGate app, select a supported asset and its network, and copy your address or share its QR code. Send from another wallet or withdraw from an exchange using the same network. See [Quickstart](../getting-started/quickstart.md) for more details.

**Where can I find or withdraw my Simple Earn position?**
Open the balances screen in the DeGate app and tap **Earn** to access Simple Earn. Select your position to view it or withdraw, subject to the vault's withdrawal terms. See [Simple Earn](../features/simple-earn.md) for details.

**Does creating a wallet require identity verification?**
No. DeGate does not require identity verification to create a wallet.

## Troubleshooting

**My swap is taking longer than expected.**
Cross-chain swaps typically complete within 30 seconds to 2 minutes; the app shows an estimated completion time before you confirm. Check the status in **History**; network congestion can occasionally cause delays. If it fails or remains pending, check its status and transaction record. Before requesting a new quote, confirm the original action has settled and check the balance of the asset you paid with. Send us the transaction hash through Feedback if you need help.

**What if my hardware wallet doesn't have enough gas?**
Check which address needs gas. For a transaction sent from your hardware-wallet address, including a transfer to Action Wallet or a gas top-up, keep the network’s native token at that address. For supported trades and Turbo Range or Power Pair position operations that use Action Wallet, the remaining network fees come from Action Wallet's gas balance. If the app asks you to top up Action Wallet, follow the prompt. See [Fees](../fees.md).

**Why hasn't my deposit appeared yet?**
Deposits can take a few minutes depending on the blockchain's confirmation time. Pull down to refresh. If the balance is still missing after 10 minutes, check the transaction on a block explorer (Etherscan, Solscan) to confirm it was sent to the correct address on the correct network. Then send the transaction hash through **Feedback** in the app.

## Trust

**Is DeGate safe to use?**
With a self-custodial wallet, you control the keys. DeGate cannot sign transfers on your behalf or freeze your wallet address. Keep a secure backup and check each request before you sign it. See [Security Overview](../security/security-overview.md) for how each wallet type works and where your assets go when you use DeFi.

**Who holds my keys?**
DeGate does not hold the private keys to self-custodial wallets. A recovery phrase wallet keeps its keys on your phone, and a hardware wallet keeps them on the hardware device. Email sign-in uses an email-linked embedded wallet. External-wallet and DeGate Web sync accounts use DeGate addresses derived from the original wallet's signature. See [Security Overview](../security/security-overview.md) and the [Self-Custody FAQ](../security/self-custody-faq.md) for details and recovery steps.

**Has DeGate been audited?**
Adevar Labs audited the Solana LP Handler in March 2026. DeGate also reviews wallet components as part of its release process and runs a [bug bounty](../security/bug-bounty.md) for the live web and mobile apps. See [Audits](../security/audits.md) for the report and its scope.

**How do I verify I am on the real DeGate?**
Check every link against [Official Links](../about-degate/official-links.md).
