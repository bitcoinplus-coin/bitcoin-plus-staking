![Bitcoin Plus staking not working](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Staking Not Working: Why XBC Staking Shows Inactive

Fix the blocker named in the staking status line, one check at a time.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Staking status in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> depends on the coin maturity, the sync state and the wallet lock.

XBC staking shows inactive for four reasons: the wallet is locked, the wallet is not synced, the coins are still maturing or the computer is offline or asleep. The staking status panel names the blocker, so read that line first and fix the single cause it reports.

<!-- ARTICLE-BODY-BEGIN -->

## Check the wallet lock and encryption

The wallet stakes only while it is encrypted and unlocked for staking. Open Settings, click Unlock Wallet and tick "for staking only". An unencrypted wallet shows an inactive state until you set a passphrase.

If the wallet relocks after a restart or a send, unlock it again from the same menu. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> keeps the passphrase out of the wallet file, so each session needs the unlock.

## Are the coins old enough to stake?

Newly received coins wait for the maturity period before they count toward staking, and coins spent back into the wallet restart the wait. The staking status panel shows the number of eligible coin groups; a zero there means the coins are still maturing.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">Bitcoin Plus coin maturity guide</a> explains the wait and where each group shows in the wallet.

## Check the peer count and the block height

A wallet that is not synced cannot sign a valid block. Look at the peer count and the block height in the status bar: with zero peers or a block counter below the explorer, the staking status stays inactive.

Restart the wallet, confirm the computer clock and rebuild the chain data when the block counter stays still. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> list those steps in order.

## Stop the computer from sleeping

A staking wallet must stay awake and online. Sleep, hibernate and Wi-Fi power saving stop the wallet from seeing the next block. Set sleep to Never, plug the computer into power and turn off network sleep on the adapter, then watch the staking status line change to active.

A laptop lid that closes the session counts as sleep as well. Keep the lid open or change the lid action in the power settings.

## Run the newest release for staking

Staking rewards and the status panel follow the network rules of release v2.8.4. Older builds can show an inactive state even when every other check passes. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">desktop wallet staking walkthrough</a> starts from a fresh install, and the update guide covers installing over an old version with the wallet file intact.

## FAQ

### Why does staking show as not active right after I unlock the wallet?

The status line refreshes on the next status update, a few seconds after the unlock. Watch the line for one update cycle before you change any setting.

### Staking worked yesterday and stopped today. Why?

Check whether the computer slept, the connection dropped or the wallet relocked. Each of those turns staking inactive until it is restored.

### Can staking run with the wallet window closed?

No. The wallet process must run to sign a block. Minimize the window instead of closing it.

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

- [Bitcoin Plus coin maturity guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md)
- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Stake XBC in the Bitcoin Plus desktop wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
