![Bitcoin Plus staking and network guides](assets/bitcoin-plus-wallet-staking-xbc-guide-hub-banner.png)

# Bitcoin Plus Staking and Network Guides for XBC

Learn how XBC staking works in the desktop wallet: proof of stake, coin maturity, staking rewards, the 1,000,000 XBC supply cap, mining, nodes, the block explorer and coin basics.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


> Staking runs in the same desktop wallet that holds your keys, and every guide here starts from the current release.

## What these Bitcoin Plus staking guides cover

Bitcoin Plus (XBC) is a proof-of-stake coin. Holders who keep an unlocked wallet online with matured coins take part in block creation, and the network pays them in new XBC. This repository explains that system from two sides: the practical side for a holder who wants the staking status panel to show active, and the design side for a reader who wants to understand the rules behind the coin.

The guide set starts with the steps in the desktop wallet, then covers the reasons staking stays inactive: coin maturity, a locked wallet, a wallet that is not synced and a release that is out of date. From there it moves to rewards, the supply cap and the emission schedule, and then to the wider network: mining with the X13 algorithm, nodes and the DNS seeder, the block explorer and the design history of the project.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">plain-language guide to what XBC is</a> works as an entry point if you are new to the coin, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">guide to staking XBC in the desktop wallet</a> is the fastest route to a working staking setup.

## Start staking in the desktop wallet

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> explains the 20% Proof-of-Stake rule, how a wallet takes part in block creation and what a staker can expect over time.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">guide to staking XBC in the desktop wallet</a> gives the exact steps: unlock the wallet, keep it online, read the staking status panel and confirm that staking is active.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md">staking not working guide</a> lists the checks in order when staking stays off, from coin maturity to sync state and the installed release.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">coin maturity guide</a> explains why fresh coins wait before they can stake and how the wallet shows maturity progress.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md">guide to XBC staking rewards</a> shows how a reward appears as a transaction, how it is confirmed and where to find it in the history.

## Learn the proof-of-stake design

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md">Bitcoin Plus proof of stake explainer</a> covers the 20% Proof-of-Stake rate, block production and the protection against 51% attacks.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">guide to the 1,000,000 XBC maximum supply</a> explains the hard cap and how the wallet displays circulating and staked coins.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-inflation.md">Bitcoin Plus staking inflation guide</a> follows the emission year by year as the circulating supply moves toward the cap.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-whitepaper.md">Bitcoin Plus whitepaper and design history</a> collects the design notes and the ideas behind the coin in one place.

## Network, mining and tools

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md">guide to mining XBC and the X13 algorithm</a> explains proof-of-work mining, the X13 hash chain and how mining compares with staking.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">Bitcoin Plus node and DNS seeder guide</a> covers running a node, the bitcoinplusd daemon and how the seeder helps wallets find peers.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">guide to using a block explorer for XBC</a> shows how to look up a transaction id, an address and a block in the public chain view.

## Coin basics and comparisons

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">plain-language guide to what XBC is</a> covers the coin, the wallet and the proof-of-stake model in short sections.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-vs-peercoin.md">feature table against Peercoin, Bitcoin, Litecoin and Monero</a> compares supply, consensus, hashing and wallet features in one neutral table.

## Common problems and quick fixes

- **Staking stays inactive after a deposit.** Coins must mature first, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">coin maturity guide</a> explains the wait.
- **The staking panel shows a sync warning.** Install the current release from the download table above and follow the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">wallet sync fixes</a>.
- **No reward appears for weeks.** Check that staking is on and the wallet is unlocked, as described in the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">staking steps</a>.
- **The balance does not match the explorer.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">block explorer guide</a> shows how to compare an address against the chain.

## Questions people ask

### How much XBC do I need to stake?

Every mature coin in an unlocked, online wallet can take part in staking. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">maturity guide</a> explains which coins are eligible and when.

### How often are staking rewards paid?

Rewards arrive when the wallet creates a block, so the timing follows the network and the size of the staking balance. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md">rewards guide</a> shows how each payment appears in the transaction list.

### Is XBC supply capped?

Yes. The network caps the total supply at 1,000,000 XBC, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">maximum supply guide</a> explains how the cap works with staking rewards.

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


## About and license

These guides describe the staking and network rules as they ship in release v2.8.4. The source is open under the MIT license, and the license file sits in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet">Bitcoin Plus desktop wallet repository</a>. More guides live in <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet">Bitcoin Plus wallet guides</a> and <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security">Bitcoin Plus security guides</a>.
