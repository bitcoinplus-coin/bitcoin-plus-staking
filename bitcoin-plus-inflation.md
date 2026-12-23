![Bitcoin Plus staking inflation explained](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus XBC Staking Inflation Explained Year by Year

How new XBC enters the supply, and why the 1,000,000 cap shapes the rewards.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The supply figures for the chain you are synced to show in the overview panel of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>.

Bitcoin Plus creates new XBC as block rewards for miners and stakers. The 20% Proof-of-Stake share pays stakers, the proof-of-work share pays miners, and both draw from the same 1,000,000 XBC cap. As the circulating supply climbs, the remaining room for new coins falls, so the inflation rate declines over the life of the network.

<!-- ARTICLE-BODY-BEGIN -->

## Where new XBC comes from

Every accepted block carries a reward. Part of block production comes from miners who solve the X13 hash, and the Proof-of-Stake part comes from holders who sign blocks with mature coins. Both rewards arrive as new coins, and both count toward the cap.

There is no separate treasury and no unlocked team allocation in the rules. Every coin enters through a block reward, and the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows the supply totals in its overview panel.

## Why the inflation rate falls over time

Inflation is the number of new coins in a year divided by the coins already in circulation. With a fixed cap, the numerator shrinks as the supply nears 1,000,000 and the denominator grows. The percentage therefore falls year after year and approaches zero at the cap.

The desktop wallet shows the live supply against the cap in its overview panel, so you can read where the network sits without a separate calculator. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">Bitcoin Plus max supply guide</a> explains the ceiling itself.

## What inflation means for a staker

A staker earns a share of new coins. That share offsets the dilution from the same new coins, so a wallet that stakes a steady share of the network keeps its slice of the supply. A holder who never stakes watches the slice shrink as new coins go to the people who do.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md">Bitcoin Plus staking rewards guide</a> shows where a reward appears in the wallet and how to export the record.

## The two sides of block creation

The inflation design belongs to the wider hybrid model: mining and staking share block production, and the supply rules set the reward for both. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md">Bitcoin Plus proof of stake guide</a> explains the staking side and the protection against 51% attacks.

## FAQ

### How does XBC staking inflation work?

New coins arrive as block rewards, stakers receive the Proof-of-Stake share, and the 1,000,000 cap limits the total that can ever exist.

### Is XBC inflationary or deflationary?

The supply grows toward a fixed cap and then stops. Early years create more coins than later years, and the growth reaches zero at the cap.

### Where can I see the current supply?

Open the overview panel in the desktop wallet after the sync finishes. The panel shows the supply figures for the synced chain.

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

- [Bitcoin Plus XBC max supply](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md)
- [Bitcoin Plus staking rewards](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md)
- [Bitcoin Plus proof of stake explained](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
