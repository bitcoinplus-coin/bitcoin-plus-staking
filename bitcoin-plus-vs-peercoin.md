![Bitcoin Plus vs Peercoin comparison](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus vs Peercoin, Bitcoin, Litecoin and Monero: Feature Table

How XBC compares with five well known coins on consensus, supply and privacy.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Feature values for XBC follow the network rules in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus wallet release</a> source code and its readme.

Bitcoin Plus is a fork of Bitcoin Core that adds 20% Proof-of-Stake, X13 hashing and a 1,000,000 XBC cap. Compared with Bitcoin and Litecoin it adds staking; compared with Peercoin it changes the reward share and the hash; compared with Monero it keeps a public ledger and offers privacy through encrypted messages and a Tor proxy.

<!-- ARTICLE-BODY-BEGIN -->

## Features side by side

| Feature | Bitcoin Plus (XBC) | Bitcoin (BTC) | Peercoin (PPC) | Litecoin (LTC) | Monero (XMR) |
| --- | --- | --- | --- | --- | --- |
| Launched from | Bitcoin Core fork | Original | Bitcoin code base | Bitcoin code base | CryptoNote code base |
| Block production | Mining plus 20% Proof-of-Stake | Mining only | Mining plus Proof-of-Stake | Mining only | Mining only |
| Hash function | X13 | SHA-256 | SHA-256 | Scrypt | RandomX |
| Supply cap | 1,000,000 XBC | 21 million BTC | No hard cap | 84 million LTC | No hard cap |
| Ledger | Public | Public | Public | Public | Private by default |
| Desktop staking | Yes | No | Yes | No | No |
| Encrypted messages | Yes, in the wallet | No | No | No | Yes, private by default |

## What the table tells a holder

Proof-of-stake coins let holders earn from their balance. Bitcoin Plus and Peercoin both do that, and Bitcoin Plus sets the staking share at 20% of block production with the X13 hash on the mining side. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md">Bitcoin Plus proof of stake guide</a> explains the mechanism.

The fixed cap is the second difference. Bitcoin and Litecoin cap their supply, Peercoin has none, and Bitcoin Plus caps at 1,000,000 coins. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">XBC max supply guide</a> covers what the cap means for rewards.

## Privacy differences

Monero hides the sender, the receiver and the amount on its chain. XBC keeps the same public ledger model as Bitcoin: every transaction is visible, and the wallet adds encrypted secure messages and a Tor proxy for network privacy. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-privacy.md">wallet privacy guide</a> shows both settings.

The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> ships both privacy tools inside the desktop program, with no add-on to install.

## Where XBC fits

A holder who wants a Bitcoin Core wallet with staking built in, a fixed coin cap and a desktop program that runs on Windows, macOS and Linux has a clear reason to pick XBC. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">XBC coin guide</a> covers the basics for a new holder.

## FAQ

### Is Bitcoin Plus a fork of Bitcoin?

Yes. BitcoinPlus Core forks Bitcoin Core and changes the network parameters: block timing, 20% Proof-of-Stake, X13 hashing and protection against 51% attacks.

### How does Bitcoin Plus compare with Peercoin?

Both are hybrid coins with mining and staking. Bitcoin Plus sets the staking share at 20% of block production, uses X13 hashing and caps its supply at 1,000,000 XBC.

### How does Bitcoin Plus compare with Monero?

Monero hides transaction details on a private ledger. XBC keeps a public ledger like Bitcoin and adds encrypted messages and a Tor proxy in the wallet.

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

- [What is XBC coin](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md)
- [Bitcoin Plus proof of stake explained](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md)
- [Bitcoin Plus XBC max supply](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
