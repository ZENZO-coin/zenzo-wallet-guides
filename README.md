![ZENZO wallet guides hub](assets/zenzo-wallet-guides-hub-banner.png)

# ZENZO Wallet Guides: Download, Install, Back Up and Fix ZENZO Core

Twelve step-by-step guides for the official ZENZO (ZNZ) desktop wallet on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


> Every guide starts from the current release: download it above, install it, then follow the steps for your task.

## What this ZENZO wallet guide set covers
These guides cover ZENZO Core, the official desktop wallet for the ZENZO (ZNZ) proof-of-stake network. ZENZO Core keeps your keys on your own computer. It holds ZNZ, stakes coins, manages masternodes, swaps ZNZ to BTC and USDT and repairs its own chain data. The set answers the tasks and problems that wallet users meet most: the first download, the Windows install, updates, the backup, the restore, a stuck sync, a wrong chain and a repeated transaction row. Every guide follows the current release, version 2.1.1, and uses its real file names and SHA-256 checksums. Start with the download guide, install the wallet, then set up the backup before any coins arrive. If the wallet already runs, go straight to the section that matches the symptom that brought you here, then return to the table of tasks when the wallet works again.

## Guides by task
### Download, install and update the wallet
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md">ZENZO wallet download guide</a> lists the Windows, macOS and Linux files with their checksums and the SHA-256 check for each system.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-install-windows.md">ZENZO Core Windows install guide</a> runs the setup wizard, clears the SmartScreen prompt and starts the first sync.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-update.md">ZENZO Core update guide</a> installs a new version over the old one and keeps keys, settings and masternode.conf in place.

### Back up, restore and keep the wallet safe
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> covers the paper copy of the recovery words, the guided backup check and the wallet.dat file.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md">ZENZO wallet restore guide</a> rebuilds a wallet on a new computer from the mnemonic and confirms the balance after sync.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-security-guide.md">ZENZO wallet security guide</a> lists the habits for passwords, offline storage and scam requests.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">fake ZENZO wallet site check</a> shows how to spot a copy and verify a file against its checksum.

### Fix sync, chain and display problems
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> follow the status bar, the peer panel, the Repair menu and the bootstrap in order.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-wrong-chain-fix.md">ZENZO wrong chain fix</a> reads the chain state warning and replaces the chain data so rewards and confirmations return.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-bootstrap-resync.md">ZENZO bootstrap and resync guide</a> replaces slow or stuck block data with the current bootstrap after its hash check.
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-duplicate-transactions.md">duplicate transactions guide</a> explains the repeated Home tab rows of older versions and how to check the real history.

### Understand HD wallets and cold staking
- The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md">HD wallet and cold staking explainer</a> shows how the mnemonic backup and cold staking split spending keys from staking keys.

## Common wallet symptoms and the fix
| Symptom | Where the fix lives |
| --- | --- |
| Block height stops moving | Run the peer check and Repair menu steps in the not syncing guide. |
| Wallet warns about the chain | Follow the wrong chain guide and replace the chain data. |
| First sync takes too long | Use the bootstrap replacement described in the bootstrap guide. |
| Same transaction shown twice | Update to v2.1.1; the duplicate transactions guide explains the old rows. |
| New coins do not stake | Wait for the 3-hour minimum age and 50-block maturity shown on the Staking tab. |
| Unsure about a download page | Compare the file name and SHA-256 value using the fake site check. |

## Questions about the ZENZO wallet guides
### Is ZENZO Core free to download?
Yes. The official release files for Windows, macOS and Linux are free to download from the release page on this account.

### Do these guides work with older ZENZO Core versions?
Update to the current release first. Version 2.1.1 carries the chain state indicator, the Repair menu, the peer panel and the swap history that these guides describe.

### Where are my coins stored?
The coins live on the ZENZO blockchain. Your keys stay in the wallet on your own computer, protected by the recovery words you write down on paper.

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


## About and license
These guides are published by the ZENZO-coin GitHub account for ZENZO Core users. ZENZO Core is released under the MIT license. The other hubs are the [ZENZO staking guides](https://github.com/ZENZO-coin/zenzo-staking-guides) and the [ZENZO coin guides](https://github.com/ZENZO-coin/zenzo-coin-guides), and the wallet source lives in [ZENZO-Core-Wallet](https://github.com/ZENZO-coin/ZENZO-Core-Wallet).
