![Bitcoin Plus mining and X13 hashing](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Can You Mine XBC? Bitcoin Plus Mining, Staking and the X13 Algorithm

What mining does on XBC, how X13 hashing works and why most holders stake.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Mining and staking both run on the rules inside the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>; the wallet itself stakes.

Bitcoin Plus still has a proof-of-work side that uses the X13 hashing algorithm, while 20% Proof-of-Stake lets coin holders sign blocks from a desktop wallet. Mining XBC needs mining software pointed at the XBC node and an X13-capable device. For most holders, staking in the wallet is the practical way to earn rewards.

<!-- ARTICLE-BODY-BEGIN -->

## How mining fits the Bitcoin Plus design

The node software carries the mining code of its Bitcoin Core base, so the network accepts proof-of-work blocks as it always did. A miner needs a connection to an XBC node, a worker address and software that speaks the XBC network rules. Solo mining and pool mining both work on that basis.

Mining competes with every other miner on the chain for the proof-of-work share of the blocks. Staking competes with every other staker for the Proof-of-Stake share. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md">Bitcoin Plus proof of stake guide</a> explains how the two shares divide block production.

## What the X13 algorithm is

X13 chains thirteen hash functions, one after another, so a mined block passes through BLAKE, BMW, CubeHash, ECHO, Fugue, Groestl, Hamsi, JH, Keccak, Luffa, SHaViTe, SIMD and Skein. Because the chain mixes thirteen different designs, a single-purpose mining chip gains less than it would on a single hash.

The project publishes the hash code behind the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> in its own repository, a C module with the thirteen functions and a test suite. Anyone can compile it and check a hash result against the chain.

## Mine or stake: what to expect

Mining pays per block found, and the expected result depends on hash power against the whole network. Staking pays per block signed, and the expected result depends on the coins held and their age. Staking needs no extra hardware beyond a computer that stays awake.

A holder with a normal desktop computer earns more reliably by staking. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> lists the conditions.

A new holder who wants the basics first can start with the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">XBC coin guide</a>.

## Give a miner a reliable node

A miner needs a node that stays connected to the network, and the project ships a DNS seeder and node tooling for that job. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">Bitcoin Plus node and seeder guide</a> covers running your own node and how peer addresses are collected.

## FAQ

### How do I mine XBC?

Point X13-capable mining software at an XBC node with your worker address. Confirm that the software supports the XBC network parameters and X13 before you start.

### What is the X13 hash algorithm?

A chain of thirteen hash functions applied one after another to each block header. Bitcoin Plus uses it for its proof-of-work side.

### Can I mine with the desktop wallet?

The desktop wallet does not mine; it stakes. Mining runs in separate software that connects to an XBC node.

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

- [Bitcoin Plus node and DNS seeder guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md)
- [Bitcoin Plus proof of stake explained](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-proof-of-stake.md)
- [What is XBC coin](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
