![Bitcoin Plus staking rewards guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Staking Rewards: How XBC Payouts Show in the Wallet

See each staked block and each reward inside the desktop wallet.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Staking rewards arrive on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> as ordinary transactions in the history list.

When your coins sign a block, the network pays the reward into the same wallet. The staking tab records the event and the history list shows the payout as a transaction marked as a stake, ready to spend after it confirms. The amount depends on the coins staked and the block reward rules in force.

<!-- ARTICLE-BODY-BEGIN -->

## Where a reward appears in the wallet

Open the history list in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> and look for an entry marked with the stake label. The entry carries the block height, the reward amount and the confirmations. The staking tab adds the last stake time and a running total in the staking panel.

The maturing reward follows the same rule as any new coin: it joins the wallet as a new coin group and earns stake weight in turn. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">Bitcoin Plus coin maturity guide</a> explains the wait on new groups.

## How the reward amount is set

Bitcoin Plus pays its block rewards through 20% Proof-of-Stake, and the reward follows the coin supply rules of the network. The staking tab shows the share of the network stake that your coins represent, which sets the chance of finding the next block.

A holder who stakes more coins, or keeps coins in the wallet longer, sees blocks more often. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> covers the model and the conditions a wallet must meet to stake.

## Track the reward history for your records

1. Open the history list.
2. Export the list to CSV.
3. Keep the file with your records for the date the reward arrived.
4. Check the staking tab for the running total.

A UK holder treats staking rewards as income at the value on the day they arrive, and a disposal when the coins are later sold or swapped. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md">UK tax guide for XBC staking</a> explains the records and points to HMRC guidance and a qualified adviser.

## Rewards that do not arrive

A wallet that has not staked for a long time usually has a blocker named on the staking status line: an old coin group, a locked wallet or a lost sync. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md">Bitcoin Plus staking fix guide</a> walks through the checks.

Staking with a small balance takes longer because the chance of finding a block scales with the coins staked. The status panel shows the staked amount so you can judge the wait.

## FAQ

### How often does a stake pay out?

Payouts follow the chance of finding a block, which rises with the coins staked. A small wallet can go weeks between stakes; a large wallet pays more often.

### Is the reward a separate coin from my balance?

No. The reward is a normal incoming transaction in XBC and sits in the same wallet file. The history list marks it as a stake.

### Do I have to claim staking rewards?

No. The wallet adds each reward as it confirms. There is no claim step and no separate reward address.

<!-- ARTICLE-BODY-END -->

## How to install Bitcoin Plus

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe">bitcoinplus-wallet-v2.8.4-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg">bitcoinplus-wallet-v2.8.4-mac.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz && tar -xf app.tar.gz && chmod +x bitcoinplus-wallet && ./bitcoinplus-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz">bitcoinplus-wallet-v2.8.4-linux64.tar.gz</a>.
2. Extract the archive.
3. Run `bitcoinplus-wallet`.

Check the download: run the command below and compare the result with `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Bitcoin Plus staking guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md)
- [Bitcoin Plus coin maturity guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md)
- [UK tax guide for XBC staking](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
