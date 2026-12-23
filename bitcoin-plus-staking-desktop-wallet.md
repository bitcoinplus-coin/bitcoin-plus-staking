![Stake XBC in the Bitcoin Plus desktop wallet](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Stake XBC in the Bitcoin Plus Desktop Wallet

Encrypt, unlock for staking, stay online and read the status panel.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Staking starts on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, release v2.8.4, with a synced wallet and a passphrase.

Open the staking tab, set wallet encryption and unlock the wallet for staking only. Leave the computer awake and online with the wallet open; the staking status panel then shows the staked amount and the stake state. Coins older than the maturity period stake from that point on.

<!-- ARTICLE-BODY-BEGIN -->

## Encrypt the wallet first

Open Settings then Encrypt Wallet and choose a strong passphrase. Write the passphrase down and keep it with your backup offline; the wallet cannot recover it. Encryption protects the keys on disk, and the wallet needs the passphrase to stake and to send.

Press Settings then Unlock Wallet and tick "for staking only" so the wallet stakes without leaving the keys open for sends. This option unlocks the staking key only.

## Check the staking tab

The staking tab in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows the staked balance, the number of eligible coin groups and the last stake time. A synced, unlocked wallet lists the staking state as active. A wallet without eligible coins shows zero staked and waits for maturity.

Read the state line before you troubleshoot anything. It names the exact blocker: not synced, locked, no peers or waiting for maturity.

## Keep the computer online and awake

1. Plug the computer into power.
2. Set sleep to Never in the system power settings.
3. Turn off network sleep for the Ethernet or Wi-Fi adapter.
4. Leave the wallet open on the staking tab.
5. Check once a day that the peer count stays above zero.

A staked block pays out to the wallet automatically. The reward appears in the history list and the balance updates after the block confirms.

## When staking does not switch on

A wallet that stays on waiting or inactive after the unlock has one of the common blockers. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md">Bitcoin Plus staking fix guide</a> checks maturity, sync, encryption and connection in order. When the status line names a missing sync, follow the sync steps before you change any staking setting.

For the wider view of how the reward is calculated, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> covers the 20% Proof-of-Stake model and what a holder needs.

## A clean install feeds staking

Matured coins do not stake when the block chain is incomplete or the wallet data is damaged. A fresh install from the release page fixes both in one pass; the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md">Bitcoin Plus wallet install and setup guide</a> shows the steps and the checksum check.

## FAQ

### Do I need to press a button to start staking?

No. An encrypted wallet unlocked for staking with eligible coins stakes on its own. The staking tab shows the live state.

### Can I send coins while staking runs?

Yes. The new spend uses the locked balance or the unlocked amount, and remaining coins keep staking. The locked and unlocked split shows on the overview panel.

### Is staking paid in XBC?

Yes. Each block that your stake signs pays new XBC into the wallet, and the reward appears in the history list.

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
- [Bitcoin Plus staking not working](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md)
- [Bitcoin Plus wallet install and setup](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
