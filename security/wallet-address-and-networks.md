# Wallet Addresses & Networks

Use the address for the network where you want to receive assets. How the addresses are created and restored depends on your wallet type. Check the method below before adding funds or replacing a device.

## Your addresses across chains

When you receive assets, use your DeGate address for the network the sender is on: tap **Receive** in the app, pick the chain, and copy the address or share the QR code. Your DeGate address is the same across all EVM chains (Ethereum, Base, Arbitrum, Optimism, Polygon, BNB and so on): these chains share a single underlying key, rather than being independently generated per chain. Solana, Aptos, and Bitcoin use their own address formats. Supported assets appear in your balance after the deposit is detected. Check the address, network, and token if an asset does not appear.

You authorize transactions from the wallet you selected. The key handling and recovery requirements for each wallet type are described below.

## How your wallet is created

### Mnemonic wallets (created or imported)

**Create wallet** generates a random 12-word BIP39 recovery phrase locally on your device; **Import wallet** accepts an existing 12-word phrase. Per-chain private keys are derived from the phrase using BIP44, the standard framework for hierarchical deterministic wallets. To restore the same addresses in another wallet application, it must support the recovery phrase, network, derivation path, and account settings used for that address. BIP39/BIP44 support alone does not guarantee that an application will display the same account. Check the restored address before receiving or sending assets.

### Hardware wallets

Your private key stays on the hardware device. Connect a Bluetooth-capable OneKey or Ledger model to receive, send, trade, and transfer assets across supported networks. Use [Action Wallet](../security-and-self-custody/action-wallet/README.md) for supported trades and to open and manage [Turbo Range](../features/turbo-range.md) and [Power Pair](../features/power-pair.md) positions. Hardware-wallet accounts in DeGate currently do not support Bitcoin mainnet. Check the app for supported models and networks, and confirm signatures on your device.

Your hardware-wallet address pays gas in the native token of the network for each transaction it sends. This includes transfers to Action Wallet and any gas top-up transactions. For supported trades and Turbo Range or Power Pair position operations that use Action Wallet, Action Wallet covers the remaining network fees from its own gas balance. If that balance runs low, top it up from your hardware wallet. Review the estimated network fees before signing. See [Fees](../fees.md) for details.

### Email sign-in

DeGate derives an operating wallet from the email-linked embedded wallet through a signature-based process in the app.

### External wallet connected in the app

DeGate uses a signature from your external wallet to derive a separate set of addresses. To check that your wallet signs consistently, the app asks it to sign the same message twice. The app continues only if the signatures match. You sign off-chain, so there’s no gas fee. Signing this message gives no permission to spend your tokens.

To see your DeGate balances again, choose **Connect external wallet** in the app and reconnect the same account. If you restored your external wallet from a backup, select the original account before reconnecting.

### DeGate Web sync

If you used DeGate Web, connect the original wallet account on DeGate Web, then sign to generate a QR code. Scan it using **Sync from DeGate Web** in the app. Compare the synced account's DeGate address with the DeGate address you used before. [See the web sync steps](../getting-started/create-a-wallet.md#sync-an-existing-degate-web-account).

## Supported networks

The current list of supported networks appears in [What is DeGate](../README.md#supported-networks), with per-network fee tiers on the [Fees](../fees.md) page. An address for a newly supported chain is generated when you first enable it. Hardware-wallet accounts cover a subset of networks; check the app for current coverage.

## What this means for recovery

* **Mnemonic wallet:** [back up its 12-word recovery phrase](self-custody-faq.md#what-do-i-need-to-back-up). Use **Add Wallet → Import wallet** to restore in DeGate, or in wallet software with the same network, derivation path, and account settings, then verify the address. If you created several wallets, back up each phrase separately.
* **Hardware wallet:** keep the device and the recovery backup created during its setup. Reconnect it to DeGate, or use wallet software that supports the same device, network, and derivation path. Check that the address matches. A pool position may require an interface that supports the underlying protocol.
* **Email sign-in:** sign in to the DeGate app with the same email address and the six-digit verification code sent to it. Then set up a password or biometric unlock to protect data stored on the new device.
* **External wallet connected in the app:** keep access to the original external wallet account. Reconnect it in the DeGate app and check that the DeGate-derived address matches the one you previously used.
* **DeGate Web sync:** keep access to the original wallet account you used on DeGate Web. Generate a new QR code on DeGate Web and scan it in the DeGate app. Check that the synced DeGate address matches the one you previously used.

For email sign-in, external-wallet connections, and DeGate Web sync, access to the DeGate wallet can be restored only in the DeGate app. Web sync starts on DeGate Web and finishes in the app.

### If you lose access to your email

If you permanently lose access to the email address linked to your wallet, you may be unable to recover the wallet. If you want a wallet you can recover independently of email, choose a recovery phrase wallet or a supported hardware wallet and keep your own backup.

## FAQ

**Can I send any token to my DeGate address?**
Send tokens on their matching network to your address for that network. Supported assets appear after the deposit is detected. Check that both the token and its network are supported before sending.

**Why is my address the same on Ethereum and Base?**
All EVM chains share a single underlying key in your DeGate wallet, so they share one address. That makes receiving simpler: any EVM network's deposit goes to the same address, and you pick the network when sharing it. Solana, Aptos, and Bitcoin use their own address formats.
