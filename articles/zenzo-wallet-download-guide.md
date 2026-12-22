![ZENZO wallet download guide](assets/zenzo-guide-article-banner.png)

# ZENZO Wallet Download: Official Files and Checksums

Get the current ZENZO Core build for Windows, macOS or Linux and verify it in two minutes.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Start with the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> and match the file to your operating system before anything else.

ZENZO Wallet ships as one release with a separate file for each desktop system. Download the file that matches your computer, compare its SHA-256 value with the checksum shown on the release page, and run it. This guide covers the three files, the checksum check and the first launch.

<!-- ARTICLE-BODY-BEGIN -->

## Download the current ZENZO Core files
Every official installer is published on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">ZENZO Core release page on GitHub</a>. The release page lists the three files with their sizes and their SHA-256 checksums:

| Platform | File | Requirements |
| --- | --- | --- |
| Windows | zenzo-core-wallet-v2.1.1-windows.exe | Windows 10 (1909) or later, 64-bit |
| macOS | zenzo-core-wallet-v2.1.1-macos.dmg | macOS 12 or later |
| Linux | zenzo-core-wallet-v2.1.1-linux.zip | x64, Ubuntu 20.04 or later, or equivalent |

Take the file named for your system. Do not use a file from a mirror, a download portal or a link sent in a chat message.

## Install on Windows, macOS and Linux
On Windows, the installer opens a setup wizard. Choose the install folder, let the wizard finish, and start ZENZO Core from the Start menu. The full walk-through is in the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-install-windows.md">ZENZO Core Windows install guide</a>.

On macOS, open the .dmg file and drag ZENZO Core to Applications. On first launch, right-click the app and choose Open. On Linux, extract the .zip archive to a folder you own, then start the wallet program inside the extracted folder.

The first launch creates the data folder and starts the first sync. The wallet is ready for coins when it reaches the current block height.

## Verify the SHA-256 checksum before you run the file
The release page shows a SHA-256 value for each file. On Windows, open PowerShell in the Downloads folder and run:

```text
Get-FileHash .\zenzo-core-wallet-v2.1.1-windows.exe -Algorithm SHA256
```

On macOS or Linux, run `shasum -a 256` (or `sha256sum`) on the downloaded file. Compare the result character by character with the value on the release page. A match proves the file is the one ZENZO published and has not been changed in transit.

If a search result or an email points you to a different download page, stop and read the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">guide to spotting fake ZENZO wallet sites</a> before you open anything.

## Secure the wallet after the first launch
When the wallet opens, write down your recovery words on paper and store them away from the computer. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows how to test that the backup restores correctly.

The release you installed is the current one. Future versions install over the old ones, and the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-update.md">ZENZO Core update guide</a> shows how to move versions without touching your coins.

## ZENZO download FAQ
### Which file do I choose on a 32-bit Windows computer?
ZENZO Core is built for 64-bit Windows 10 (1909) or later. A 32-bit system is not supported, so use a 64-bit machine.

### Do I need a different wallet for staking?
No. The same ZENZO Core desktop wallet holds coins, stakes and manages masternode collateral.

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
- [ZENZO Core Windows install steps](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-install-windows.md)
- [Spotting fake ZENZO wallet sites](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md)
- [ZENZO wallet backup guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md)
- [ZENZO Core update guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-core-wallet-update.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
