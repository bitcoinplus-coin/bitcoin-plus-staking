![Bitcoin Plus whitepaper and design history](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Whitepaper and Design History

What the whitepaper sets out, who built the code and how the design evolved.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The whitepaper describes the same rules that the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> follows on the network today.

Bitcoin Plus has a design paper that sets out a proof-of-stake coin built on Bitcoin Core: a hybrid model with 20% Proof-of-Stake, the X13 hashing algorithm, a fixed supply of 1,000,000 XBC and protection against 51% attacks. The coin grew from a community project, and its software stays open under the MIT license.

<!-- ARTICLE-BODY-BEGIN -->

## Does XBC have a whitepaper?

Yes. The Bitcoin Plus whitepaper describes the original design: a coin that combines proof of work through X13 hashing with a proof-of-stake share, under a hard supply cap. It explains the block reward model, the staking process and the security argument behind the hybrid.

Read the paper alongside the source code. The code is the final word on what the network enforces, and the repository stays public.

## What the whitepaper covers

- The hybrid consensus model: mining and staking share block production.
- The 20% Proof-of-Stake share and how coin age selects a stake.
- The X13 hashing Algorithm on the proof-of-work side.
- The 1,000,000 XBC limit and the reward schedule.
- The protection against 51% attacks that the two-sided design provides.

Each of these subjects has its own guide here. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">XBC coin guide</a> gives the plain-word version for new holders.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md">Bitcoin Plus max supply guide</a> covers the 1,000,000 XBC cap and how circulating supply differs from it.

## Who created Bitcoin Plus?

Bitcoin Plus grew from a community project, and the copyright line in the source credits the Bitcoin Core developers whose code the project forked. The coin is not tied to a company. The code, the release files and the license sit in the public GitHub account, and anyone can inspect the history.

The software stays under the MIT license, which allows anyone to read, build and share the code; the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> carries the same license.

## How the design changed since the paper

The design in the paper holds on the network today: 20% Proof-of-Stake, X13 hashing, the cap and the 51% attack protection all still apply. The software around it moved with the times: release v2.8.4 is built on a newer Bitcoin Core base and adds a refreshed desktop wallet with a staking status panel, a crash log viewer, a backup wizard and a proxy setting. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">Bitcoin Plus project status guide</a> lists the current state of the repositories and the release line.

## FAQ

### Who created Bitcoin Plus?

Bitcoin Plus is a community project built on Bitcoin Core code. The source copyright line credits The Bitcoin Core developers, and the code is public under the MIT license.

### Is the whitepaper still accurate?

The core parameters in the paper still match the network rules: 20% Proof-of-Stake, X13 hashing, the 1,000,000 XBC cap and the 51% attack protection.

### Where is the XBC source code?

In the public GitHub account, with the main desktop wallet repository, the node code and the DNS seeder beside it.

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
- [Bitcoin Plus XBC max supply](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-max-supply.md)
- [Bitcoin Plus project status](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
