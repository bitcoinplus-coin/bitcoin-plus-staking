![Bitcoin Plus node and DNS seeder guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Node and DNS Seeder Guide for Better Connectivity

Run a node, host a seeder and give the XBC network more reachable peers.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Hosting a node or seeder uses the same network rules as the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus wallet release</a>; the node program ships beside the wallet.

The desktop wallet connects to peers, and a node on your own connection gives you a local peer that never drops. The project also publishes a DNS seeder that crawls known nodes, checks their availability and hands fresh peer addresses to every wallet on start-up. Run either one on a computer that stays online, and the wallets around you sync faster.

<!-- ARTICLE-BODY-BEGIN -->

## Run a Bitcoin Plus node

1. Install the release for your platform.
2. Start the node program, bitcoinplusd, with the default settings.
3. Leave the computer online so the node stays reachable.
4. Open the network port on the router and the firewall for inbound connections.
5. Confirm in the node console that peers connect and the block counter reaches the tip.

A node from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release</a> that accepts inbound connections helps every wallet that finds it through the seeders. The peer list in the node console shows the connections and the block height.

## Point your wallet at your own node

In the wallet settings, add your node address as a peer and restart the wallet. The wallet then dials the local node on the first attempt and the sync starts from there. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> list the other peer and chain checks when a wallet still stalls.

## Run a DNS seeder

The seeder is the crawler that keeps the peer list fresh. It revisits known nodes on a schedule, checks each one, bans addresses that fail the check and keeps statistics across 2 hour, 8 hour, 1 day and 1 week windows. Crawlers run in parallel, so the walk completes in a short time.

To host one, build the seeder from source, give it the node list and a domain name, and start the crawler. The seeder reads the node list, fills the answer file and the domain answers wallet queries with reachable addresses. The project tracks seeder output on its status page, so a new seeder shows up as its address list grows.

## Keep the node data honest

A node that feeds the seeder needs to stay synced and reachable. A node behind a closed port answers the crawl only on outbound requests, and the seeder drops it after repeated failures. The project status page lists the nodes and seeders it sees. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">Bitcoin Plus project status page guide</a> explains what the page reports.

## Check the node on the explorer

A block explorer lists the transactions and blocks your node relays. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">Bitcoin Plus block explorer guide</a> shows how to compare the explorer height with your node height, which is the quickest health check for a node.

## FAQ

### How do I run a Bitcoin Plus node?

Install the release, start bitcoinplusd, open the network port on the router and the firewall, and let the node sync to the chain tip.

### How do I run a Bitcoin Plus DNS seeder?

Build the seeder from its repository, load the node list, set the domain and start it. The crawler revisits and validates nodes and answers wallet queries.

### Why does my wallet still have few peers?

A local node with a closed inbound port helps less. Open the port, then restart the wallet so it looks for peers again.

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

- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Bitcoin Plus block explorer guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md)
- [Bitcoin Plus project status](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
