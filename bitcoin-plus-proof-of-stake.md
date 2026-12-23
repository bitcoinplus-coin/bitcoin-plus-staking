![Bitcoin Plus proof of stake explained](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Proof of Stake Explained: 20% Staking and Network Security

How staking secures XBC, how rewards work and why 51% attacks stay hard.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Staking runs in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>; the network rules live in the open C++ source.

Bitcoin Plus is a proof-of-stake coin built on Bitcoin Core code with its own parameters. Twenty percent of block production follows Proof-of-Stake: a synced, unlocked wallet with mature coins signs blocks and earns rewards. Staking adds a second cost to any attack, because an attacker needs a large share of the coins as well as hash power.

<!-- ARTICLE-BODY-BEGIN -->

## The design in one paragraph

BitcoinPlus Core is a fork of the Bitcoin Core project. The parameter set changes the block timing, adds 20% Proof-of-Stake, carries the X13 hashing algorithm and adds protection against 51% attacks. The proof-of-work side keeps mining alive; the proof-of-stake side lets coin holders take part in block production.

The result, as shipped in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, is a hybrid chain: miners and stakers both bring blocks to the network, and each side checks the other.

## How a stake produces a block

A wallet that meets the staking conditions makes its mature coins eligible. The network weighs each eligible coin group by its coin age, so coins held longer carry more weight. When the network picks your coins, your wallet signs the block with the keys for those coins and broadcasts it. The block confirms, the reward lands in the same wallet and the coins keep staking.

Signing happens inside wallet.dat. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> lists the wallet conditions: encryption, unlock for staking, a live connection and an awake computer.

## How proof of stake protects against 51% attacks

A 51% attack needs more than half of the block production. With 20% Proof-of-Stake, hash power alone no longer controls every block: a staker with a large share of the coins also takes part in block production and signs blocks that honest nodes accept. An attacker would need both sides at once.

The stake also costs the attacker coins. A staker signs with real coins held in the network, so an attack risks the attacker's own balance and leaves a public record of the signing keys on the chain.

## Proof of stake against the 1,000,000 cap

Bitcoin Plus caps the coin supply at 1,000,000 XBC. Staking rewards are paid inside that cap, so the supply curve flattens as the cap approaches. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">XBC max supply guide</a> explains the cap and how circulating coins differ from the maximum.

## Where Bitcoin Plus sits among similar coins

Bitcoin runs on proof of work alone, Peercoin runs a hybrid design of its own, and Litecoin and Monero stay on proof of work. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-vs-peercoin.md">Bitcoin Plus comparison table</a> sets the five coins side by side on consensus, hashing, supply and privacy tools.

## FAQ

### What is proof of stake in Bitcoin Plus?

A block production method where holders sign blocks with coins they keep in a synced wallet. Bitcoin Plus applies it to 20% of block production and keeps proof of work for the rest.

### How does Bitcoin Plus protect against 51% attacks?

Block production is split between miners and stakers, so hash power alone cannot dictate every block. Attackers would need a large share of staked coins too.

### Do stakers need mining hardware?

No. Any computer that runs the desktop wallet and stays online can stake.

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
- [Bitcoin Plus XBC max supply](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md)
- [Bitcoin Plus vs Peercoin comparison](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-vs-peercoin.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
