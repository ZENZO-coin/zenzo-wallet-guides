![ZENZO Core Windows install guide](assets/zenzo-guide-article-banner.png)

# How to Install ZENZO Core Wallet on Windows

Run the Windows installer, open ZENZO Core and let the wallet reach the current block height.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Use the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> for a clean Windows install.

ZENZO Core installs on 64-bit Windows 10 (1909) or later with one setup file. Run the installer, keep the default folder, finish the wizard and open the wallet. This guide covers the installer, the first sync and the backup step that should follow.

<!-- ARTICLE-BODY-BEGIN -->

## Check the installer before the setup wizard
Download `zenzo-core-wallet-v2.1.1-windows.exe` from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">ZENZO Core release page</a> and open the release notes beside it.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md">ZENZO wallet download guide</a> shows the PowerShell command that compares the file with its SHA-256 checksum before you open it.

If SmartScreen appears when the installer starts, choose More info, then Run anyway. The file comes from the official ZENZO-coin release, and the checksum match is the proof.

## Run the ZENZO Core setup wizard
1. Double-click the downloaded file.
2. Accept the setup steps and keep the default install folder.
3. Finish the wizard and start ZENZO Core from the Start menu.

The wallet opens on the Home tab. The status bar shows the block height, the chain tip time and the connected peers. The first sync takes the longest, so leave the wallet open and connected while it downloads the chain.

If the counter stops moving, the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md">ZENZO wallet not syncing fixes</a> list the checks in order, from peers to the bootstrap resync.

## Protect the wallet before you receive coins
Before any ZNZ arrives, open Settings and write down your recovery words on paper. Store the paper away from the computer. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows the guided backup check, which asks you to confirm selected words inside the wallet to prove the backup matches.

Then use Settings > Security for the everyday habits that keep a desktop wallet safe: a password on the wallet, no recovery words in photos, cloud notes or chats, and a tested restore on a second computer.

## Keep the Windows wallet on the current release
Windows is the most common system for ZENZO Core, and it is also the target of most fake-site searches. Only files from the official release page are safe to run, and the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">fake ZENZO site check</a> explains how to tell an official page from a copy.

When a new version is published, install it over the old one and keep your data folder. The wallet upgrades in place.

## ZENZO Windows install FAQ
### The installer stops with a SmartScreen warning. What do I do?
Choose More info, then Run anyway. SmartScreen warns about new releases with few downloads; the SHA-256 match on the release page confirms the file is official.

### Where does ZENZO Core store the wallet on Windows?
In the ZENZO Core data folder under your user profile. The backup guide explains which file inside it restores the wallet.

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
- [ZENZO wallet download guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md)
- [ZENZO wallet not syncing fixes](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-not-syncing-fix.md)
- [ZENZO wallet backup guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
