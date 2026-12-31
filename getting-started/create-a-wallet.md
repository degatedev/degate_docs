---
description: Create, import, or connect a wallet in the DeGate mobile app
---

# Create a Wallet

Install the iOS or Android app, then choose how you want to add a wallet. Check the backup and recovery requirements for the method you choose.

[![Download on the App Store](https://hub.degate.com/common/wallet-setup-img-en/Download_AppStore.png)](https://apps.apple.com/app/apple-store/id6742168343?pt=127643354\&ct=docs\&mt=8) [![Get it on Google Play](https://hub.degate.com/common/wallet-setup-img-en/Download_GooglePlay.png)](https://play.google.com/store/apps/details?id=com.app.degate\&referrer=utm_source%3Ddocs%26utm_medium%3Ddocs) [![Download APK](https://hub.degate.com/common/wallet-setup-img-en/Download_Android.png)](https://download.degate.com/apps/degate-android.apk)

## Ways to add a wallet

Choose one of the six options on the **Add Wallet** screen:

<img src="../.gitbook/assets/wallet-add-menu-green-rounded.png" alt="Add Wallet screen with Create wallet, Connect hardware wallet, Import wallet, Continue with email, Sync from DeGate Web, and Connect external wallet">

* **Create wallet:** generate a new wallet with a 12-word recovery phrase, created locally on your device. Write the phrase down and store it offline. [See how to find and back up your recovery phrase](../security/self-custody-faq.md#what-do-i-need-to-back-up).
* **Connect hardware wallet:** connect a Bluetooth-capable OneKey or Ledger model. Check the connection screen for supported models and networks. See the FAQ below.
* **Import wallet:** bring an existing 12-word recovery phrase.
* **Continue with email:** add or access a wallet with your email address and the six-digit verification code sent to it. Then choose how to unlock the app on this device, with a password or biometrics. This unlock method protects data stored on the device. On a new device, sign in with the same email address and a new code, then set up the unlock method again.
* **Sync from DeGate Web:** scan a QR code generated on DeGate Web to bring an existing web account into the mobile app. [See the steps below](#sync-an-existing-degate-web-account).
* **Connect external wallet:** connect or reconnect your external wallet directly in the app via WalletConnect (up to 10 external wallet accounts).

{% hint style="info" %}
If you permanently lose access to the email address linked to your wallet, you may be unable to recover the wallet. If you want a wallet you can recover independently of email, choose a recovery phrase wallet or a supported hardware wallet and keep your own backup.
{% endhint %}

## Sync an existing DeGate Web account

1. On a computer, open DeGate Web and connect the wallet account you originally used there.
2. Select **Sync Account to DeGate App**, then select **Generate** and sign with the connected wallet to create a QR code.
3. In the DeGate app, go to **Add Wallet → Sync from DeGate Web → Scan** and scan the code within 60 seconds.

Generate and scan the code in private. Stop any screen sharing, recording, or livestream before generating it. Do not share the QR code.

Use the iOS or Android app for swaps, transfers, and Turbo Range or Power Pair position actions.

## FAQ

**Do I need a separate wallet for each chain?**
No. One DeGate wallet gives you addresses across supported chains, generated as you enable each chain and controlled by your keys. See [Wallet Addresses & Networks](../security/wallet-address-and-networks.md).

**Who holds the keys of the wallet I just created?**
It depends on the wallet type. Recovery phrase wallets keep keys on your device; hardware wallets keep them on the hardware device. Email wallets and external-wallet connections have different key handling and recovery dependencies. Read [Security Overview](../security/security-overview.md) and [Wallet Addresses & Networks](../security/wallet-address-and-networks.md) for your chosen method.

**Does creating a wallet require identity verification?**
No. DeGate does not require identity verification to create a wallet.

**Can I use a hardware wallet?**
Yes. Connect a **Bluetooth-capable OneKey or Ledger model** in the DeGate app. You can receive, send, trade, and transfer assets across supported networks. For supported trades and to open or manage [Turbo Range](../features/turbo-range.md) and [Power Pair](../features/power-pair.md) positions, use [Action Wallet](../security-and-self-custody/action-wallet/README.md). Hardware-wallet accounts in DeGate currently do not support Bitcoin mainnet. Check the connection screen for supported models and networks. Confirm signatures on the hardware device and never enter its recovery phrase into your phone.

Your hardware-wallet address pays gas in the native token of the network for each transaction it sends. This includes transfers to Action Wallet and any gas top-up transactions. For supported trades and Turbo Range or Power Pair position operations that use Action Wallet, Action Wallet covers the remaining network fees from its own gas balance. If that balance runs low, top it up from your hardware wallet. Review the estimated network fees before signing. See [Fees](../fees.md).
