![What is XBC Bitcoin Plus coin](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# What Is XBC? Bitcoin Plus Coin Basics in Plain Words

The coin, the wallet and the safe way to hold and stake it.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


XBC is the coin of the Bitcoin Plus network, and the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> is the official program that holds it.

XBC is the native coin of Bitcoin Plus, a proof-of-stake network forked from Bitcoin Core with its own rules: 20% Proof-of-Stake, the X13 hashing Algorithm, a fixed supply of 1,000,000 XBC and protection against 51% attacks. You store XBC in the BitcoinPlus Core desktop wallet, which keeps the keys in wallet.dat on your computer.

<!-- ARTICLE-BODY-BEGIN -->

## What XBC is and where it comes from

XBC is a crypto coin on its own block chain. The network pays miners on its proof-of-work side and stakers on its Proof-of-Stake side, and the supply is capped at 1,000,000 coins. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release</a> shows the supply figure and the staking state on its overview panel. The code is a fork of Bitcoin Core with changed parameters: block timing, staking rules and the X13 hash.

The coin is not a token on another chain. It runs on the Bitcoin Plus network with its own addresses, its own nodes and its own explorers. People confuse it with a token badge carrying the same letters; the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-name-confusion.md">name confusion guide</a> sorts those cases out.

## How XBC is different from Bitcoin

Bitcoin runs on proof of work alone and pays rewards to miners only. XBC adds a staking side: holders keep coins in an unlocked, synced wallet and sign blocks with them. The network splits block production, 20% follows Proof-of-Stake, and the cap is 1,000,000 instead of 21 million.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md">Bitcoin Plus proof of stake guide</a> explains the staking side and how the two-sided design makes a 51% attack harder.

## How to store XBC safely

1. Download the installer from the official release page only.
2. Check the SHA-256 hash of the file against the release page before you install.
3. Encrypt the wallet with a strong passphrase and keep the passphrase offline.
4. Back up wallet.dat with File then Backup Wallet and store the copy on a separate drive.
5. Keep the system updated and never share the wallet file or the passphrase.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> shows the official files for Windows, macOS and Linux and the hash check for each.

## Can a hardware signer hold XBC?

Yes. The desktop wallet pairs with a hardware signer in watch-only mode, which keeps the keys on the device and lets the wallet watch the balance and prepare transactions. A hardware signer does not stake, so a holder who wants staking keeps a staking balance in the desktop wallet and the rest offline.

## FAQ

### What is XBC cryptocurrency?

The coin of the Bitcoin Plus proof-of-stake network. It is mined on the X13 proof-of-work side, staked with mature coins and capped at 1,000,000 XBC.

### Is XBC a Bitcoin fork?

Yes. BitcoinPlus Core is a fork of Bitcoin Core with its own network parameters, its own addresses and its own chain.

### Is XBC the same as other coins with the same letters?

No. XBC here means the Bitcoin Plus coin only. Check the chain name and the repository before you trust a page or a token badge.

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

- [Bitcoin Plus wallet download guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md)
- [Bitcoin Plus proof of stake explained](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md)
- [Is this the same Bitcoin Plus](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-name-confusion.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
