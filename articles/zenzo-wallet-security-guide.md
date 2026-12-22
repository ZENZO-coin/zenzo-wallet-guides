![ZENZO wallet security guide](assets/zenzo-guide-article-banner.png)

# ZENZO Wallet Security: Backups, Recovery Words and Safe Habits

Set up passwords, backups and safe storage so your ZNZ stays yours.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Start from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> on the official page.

A desktop wallet puts you in control of your keys, and that control comes with a few habits. Back up the recovery words on paper, test the restore once, set a password on the wallet, keep keys offline where you can, and treat any request for your recovery words as a scam. This guide lists the steps in the order that makes sense.

<!-- ARTICLE-BODY-BEGIN -->

## Back up the recovery words before you hold coins
Write the words on paper in the correct order and store the paper offline, away from the computer. Do not keep a photo or a cloud note; those are the places attackers look first. Install the wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> before you create it.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows the paper copy, the guided backup check in the wallet and the wallet.dat file for legacy wallets.

## Test one restore on a second machine
Install the current release on a second computer and restore the wallet from the recovery words. When the balance appears after sync, the backup is proven. A backup you have never restored is only a hope.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md">ZENZO wallet restore steps</a> cover the restore, and the same steps rebuild a cold staking setup on a new computer.

## Use cold staking to move keys offline
Cold staking keeps the spending keys away from the connected computer while the coins still earn rewards. ZENZO Core supports cold staking for HD wallets: the connected machine stakes, and the spending keys stay offline.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md">HD wallet and cold staking explainer</a> shows how the two addresses split the roles.

## Recognise scam requests and fake downloads
No legitimate channel asks for your recovery words, private key or wallet file. A support message that offers to fix a stuck wallet in return for the words is a scam. A download link from a chat is a fake until it matches the official release page.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md">fake ZENZO wallet site check</a> lists the warning signs and the checksum test. For paper storage, print the words or write them clearly, keep two copies in separate places and never photograph them. For hardware wallets, move large holdings offline and keep the paper phrase separate from the device.

## ZENZO wallet security FAQ
### Does ZENZO support hardware wallets?
ZENZO Core is a self-custody desktop wallet. For long-term storage, keep the recovery words offline and separate from the computer, and use cold staking so the keys that spend coins stay offline.

### What is a ZENZO paper wallet?
A paper wallet is a printout of an address and its private key. Write the recovery words on paper instead: they restore the whole HD wallet and never appear on a screen for someone to copy.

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
- [ZENZO wallet backup guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md)
- [ZENZO wallet restore steps](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md)
- [Fake ZENZO wallet site check](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-fake-site-check.md)
- [HD wallet and cold staking explainer](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
