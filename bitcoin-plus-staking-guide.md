![Bitcoin Plus staking guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Staking Guide: How 20% Proof-of-Stake Pays XBC

Unlock the wallet, keep it online and let matured coins stake.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Staking works inside the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> once the wallet is encrypted, unlocked and synced.

Bitcoin Plus pays block rewards through 20% Proof-of-Stake. Coins that sit in an unlocked, synced wallet for the maturity period become eligible to stake, and the wallet stakes them without a setting to switch on. Keep the computer awake and online while you want to stake; a closed wallet earns nothing.

<!-- ARTICLE-BODY-BEGIN -->

## How staking works in the XBC network

Bitcoin Plus uses a hybrid design: proof of work finds blocks and proof of stake lets coin holders take part in block production. Stakers sign blocks with the coins they hold, and the network weighs each stake by coin age. A staker with more coins and older coins gets a higher chance at the next block reward.

Staking keeps the network tied to people who hold XBC. It also makes an attack expensive: an attacker must hold a large share of the staked coins, not just hash power.

## What a wallet needs to stake

The staking wallet is the standard BitcoinPlus Core program from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a>. It needs these conditions:

1. Release v2.8.4 installed from the release page.
2. The wallet synced to the chain tip with several peers.
3. Wallet encryption on, with the passphrase stored safely.
4. The wallet unlocked for staking only, from Settings then Unlock Wallet.
5. The computer awake, online and connected to power.

The staking status panel lists the staked amount, the next expected stake and whether the wallet is currently staking. Open it from the staking tab.

## Does the wallet need to stay online to stake?

Yes. A staker must be online to sign and broadcast a block when the network picks its coins. A wallet that is closed, sleeping or disconnected cannot stake, and the status panel shows staking as inactive while the wallet is offline.

A desktop or laptop needs its power settings adjusted so that sleep does not cut the wallet off. A computer left on with the wallet open earns stakes around the clock.

## Can XBC be staked on a hardware signer?

The wallet pairs with a hardware signer in watch-only mode, which keeps the keys on the device. Staking signs blocks with the wallet keys, so coins held on a hardware signer sit in the wallet without staking. Holders who want both safety and staking split their coins: the staking balance in the desktop wallet, the rest offline.

## Start staking on the desktop

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">Bitcoin Plus desktop staking walkthrough</a> shows each click from unlock to the first stake.

Newly received coins wait before they sign a block; the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">Bitcoin Plus coin maturity guide</a> explains the wait and where each coin group shows.

When rewards start arriving, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md">Bitcoin Plus staking rewards guide</a> shows where each payout appears and how to export it.

## FAQ

### How much XBC do I need to stake?

Every coin past the maturity period is eligible. More coins and more coin age raise the chance of finding a block, and the staking status panel shows the size of your stake.

### Does staking lock my coins?

No. Staked coins stay in your spendable balance. A coin that signs a block continues staking after the block confirms.

### Why is staking inactive after I unlocked the wallet?

Check the peer count and the staking status line. A synced wallet unlocked for staking reports active on the next status refresh.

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

- [Stake XBC in the Bitcoin Plus desktop wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md)
- [Bitcoin Plus coin maturity guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md)
- [Bitcoin Plus staking rewards](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-rewards.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
