![ZENZO wallet not syncing fix](assets/zenzo-guide-article-banner.png)

# ZENZO Wallet Not Syncing: Step-by-Step Fixes

Find the cause of a stalled sync and get your block height moving again.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Start with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>, because sync fixes ship in the current build.

A wallet that stops syncing is almost always short of peers, stuck on old block data or on the wrong chain. Check the status bar first, then work down the list: network panel, resync, bootstrap replacement. The debug.log file records what the wallet tried.

<!-- ARTICLE-BODY-BEGIN -->

## Read the status bar before you touch anything
ZENZO Core shows the block height, the chain tip time and the connected peer count in the status bar. A healthy wallet follows the chain tip within seconds. Compare your height with the chain tip time: a tip time that is hours or days behind means sync has stopped.

The status bar also warns when the wallet falls behind by more than a few blocks, so a stalled wallet announces itself instead of silently missing rewards. That warning is part of the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

## Check peers in the network panel
Open Settings > Network. The panel lists every connected peer, the last handshake time and your addnode list. If the list is empty or the peers are stale, choose Reset peers. The wallet clears peers.dat, reconnects to the seed nodes and fills the list again.

A machine behind a strict firewall needs outbound access on the ZENZO network port. A home connection needs no port forwarding to sync as a client.

## Resync the block data from the Repair menu
Open Repair and choose Resync. ZENZO Core checks the block data, removes the damaged part and downloads it again from the peers. If the counter still stands after a resync, the next step is the full bootstrap replacement in the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-bootstrap-resync.md">ZENZO bootstrap and resync guide</a>.

If the wallet syncs but the height stays on a low block while peers are connected, the chain check may report a wrong chain. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-wrong-chain-fix.md">ZENZO wrong chain fix</a> shows how to read the warning and replace the chain data.

## When the wallet syncs but still fails
A synced wallet can still fail to stake because coins are immature or below the minimum age. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md">ZENZO wallet not staking fixes</a> explain the 3-hour minimum age, the 50-block maturity and where to read the eligibility timer.

For a bug report, open Settings > Open data folder and attach the last lines of debug.log. Remove anything that identifies your wallet or addresses first.

## ZENZO sync FAQ
### The wallet connects to peers but the block height does not move. Why?
The block data is usually corrupt or out of date. Run Repair > Resync, and use the bootstrap replacement if the height still stands.

### How long does the first sync take?
The full chain download takes a while on the first run because the wallet verifies every block. Later starts sync in seconds.

<!-- ARTICLE-BODY-END -->

## How to install ZENZO

### Windows
Quick install (CMD):

Run this in Command Prompt. The file downloads to your Downloads folder, so the folder you start in does not matter.

```cmd
curl -fLo "%USERPROFILE%\Downloads\setup.exe" https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe && start "" "%USERPROFILE%\Downloads\setup.exe"
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe">zenzo-core-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\setup.exe" SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg">zenzo-core-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x zenzo-core-wallet && ./zenzo-core-wallet
```

Manual install:
1. Download <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip">zenzo-core-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `zenzo-core-wallet`.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">release page</a>.

```bash
sha256sum app.zip
```


## Related guides
- [ZENZO bootstrap and resync guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-bootstrap-resync.md)
- [ZENZO wrong chain fix](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-wrong-chain-fix.md)
- [ZENZO wallet not staking fixes](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-wallet-not-staking-fix.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
