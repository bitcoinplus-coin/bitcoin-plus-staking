![Bitcoin Plus block explorer guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Use a Block Explorer to Check Bitcoin Plus XBC Transactions

Look up a transaction, an address or a block and read each field.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The transaction id you copy from the wallet is the same id a <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release</a> node relays to the network, so the explorer and the wallet agree.

A block explorer is a public search page for the XBC chain. Paste a transaction id to see the amount, the addresses and the confirmation count; paste an address to see its balance and every payment it received. The explorer reads the chain directly, so it gives an independent answer when a wallet figure looks wrong.

<!-- ARTICLE-BODY-BEGIN -->

## Look up a transaction by id

1. Open the history list in the desktop wallet.
2. Right-click the transaction and choose Copy transaction id.
3. Paste the id into the search field of the explorer.
4. Press Search and read the transaction page.

The page lists the transaction id, the time, the confirmations, the input amounts, the output amounts, the fee and the block height once the transaction is mined. A transaction still pending has no block height and a confirmation count of zero. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">Bitcoin Plus pending transaction guide</a> explains what to do when the count stays at zero.

## Read the fields on the page

- Confirmations: the number of blocks stacked on top of the block that holds the transaction.
- Inputs: the coins spent in this transaction.
- Outputs: the destination address, the amount sent and the change address that returns to the sender.
- Fee: the difference between the inputs and the outputs.
- Block height: the position of the block that mined the transaction.

An output back to an address you do not recognise in your own send is usually the change address the wallet created. The wallet owns it and its coins stay with you.

## Check an address and a full block

Paste an address into the explorer to see its confirmed balance and a list of every transaction that touched it. The explorer lists the staking output as well, so you can match a reward shown in the wallet with the chain.

A block page lists every transaction in one block, the block height, the time and the miner or staker reward. Each block reward follows the rules of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release</a>, and the explorer height and the block height in the wallet status bar should match once the sync reaches the tip. If the explorer page fails to show a block, the explorer node is behind; try the same search after a moment.

## Compare the explorer with the wallet view

A wallet reads its own history from the chain data and the wallet file. When the two differ, the explorer shows the network state, and the wallet needs a sync or a rescan. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">balance and history guide</a> covers the rescan and the CSV export.

Each block page also shows the reward paid to the miner or staker. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md">mining guide</a> explains how that reward is set.

## FAQ

### Where can I see XBC transactions on a block explorer?

The public explorer for the Bitcoin Plus chain has a search page with a transaction id field. Paste the id from the wallet and open the transaction page.

### How do I check XBC transactions in a block explorer?

Search the transaction id and read the confirmations, the outputs, the fee and the block height. Zero confirmations means the transaction is still pending.

### What is the Bitcoin Plus block explorer?

A public search page that shows the XBC chain: transactions, addresses, balances, blocks and the rewards paid to miners and stakers.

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

- [Bitcoin Plus pending transaction guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md)
- [Bitcoin Plus wallet balance and history](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md)
- [Bitcoin Plus mining and X13 hashing](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-mining.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
