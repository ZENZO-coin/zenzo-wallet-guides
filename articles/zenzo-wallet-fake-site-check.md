![Spotting fake ZENZO wallet sites](assets/zenzo-guide-article-banner.png)

# How to Spot a Fake ZENZO Wallet Site or Download

Check the source, the file name and the checksum before you trust any ZENZO download.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Only the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">official ZENZO Core release page</a> holds files safe to run.

Fake wallet sites copy the logo, the colours and the wording of the real project. They promise faster sync or bonus coins and deliver a file that steals keys. The defence is simple: use the official GitHub release page, compare the file name and verify the SHA-256 checksum. A real ZENZO file never asks for your recovery words.

<!-- ARTICLE-BODY-BEGIN -->

## Use the official ZENZO release page only
The ZENZO-coin GitHub account publishes every wallet file on the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">ZENZO Core release page</a>. The three file names follow the pattern `zenzo-core-wallet-v2.1.1-windows.exe`, `zenzo-core-wallet-v2.1.1-macos.dmg` and `zenzo-core-wallet-v2.1.1-linux.zip`.

A page on another domain, an advertisement with a download button, a direct message with an installer or a short link is not official. Close it and return to the release page.

## Check the file name and the SHA-256 value
Each release file has a published SHA-256 checksum on the release page. Run the hash command on your download and compare the result with the published value. A single different character means the file is not the ZENZO build, and you should delete it.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-download-guide.md">ZENZO wallet download guide</a> shows the exact commands for Windows, macOS and Linux.

## Know the warning signs of a fake wallet
- The site offers a bonus, an airdrop or free ZNZ for installing the wallet.
- A page asks you to type or paste your recovery words or private key to "verify" or "unlock" the wallet.
- The download starts from a pop-up, a redirect or a file-sharing link.
- A support account sends a private message with a download link.
- The file name differs from the release names, for example an appended number or a different version.

Any one of these signs is enough to stop. ZENZO Core restores a wallet from recovery words typed only into the wallet window on your own computer.

## Verify the official presence
The official account, repository and release page are listed in the <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-help-support.md">ZENZO support guide</a>.

The <a href="https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md">ZENZO legit check</a> explains how each official presence can be confirmed from the others.

If you find a fake site, share the details with the official channels. Do not send the site your keys or your coins.

## Fake ZENZO wallet FAQ
### Does ZENZO ever ask for my recovery words?
No. No member of the team or official channel asks for recovery words or private keys. Any request for them is a scam.

### A site says my wallet is locked and needs my seed. What now?
Close the site. ZENZO Core never unlocks a wallet with a recovery phrase. Restore only inside the wallet window on your own computer.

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
- [Is ZENZO legit?](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/is-zenzo-legit.md)
- [ZENZO support guide](https://github.com/ZENZO-coin/zenzo-coin-guides/blob/HEAD/articles/zenzo-help-support.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
