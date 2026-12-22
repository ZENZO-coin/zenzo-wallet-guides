![ZENZO wallet backup guide](assets/zenzo-guide-article-banner.png)

# How to Back Up a ZENZO Wallet and Keep the Backup Safe

Save your recovery words and wallet file so you can restore every ZNZ coin on any computer.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Set up the wallet from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a> before you take a backup.

A ZENZO wallet backup has two parts: the recovery words (the mnemonic) and, for a legacy wallet, the wallet.dat file. Write the recovery words on paper before you receive coins, store them offline, and test the restore once. Anyone who has the words or the file can spend the coins.

<!-- ARTICLE-BODY-BEGIN -->

## Write down the recovery words first
ZENZO Core shows your recovery words when the wallet is created. Write them in order on paper with a pen, check every word twice, and store the paper somewhere safe and dry away from the computer.

HD wallets, the default since version 1.3.0, restore from these words alone. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md">ZENZO wallet restore guide</a> walks through the restore on a second machine.

Never store the words in a photo, an email, a cloud note or a chat message. No member of the ZENZO team or any legitimate support channel asks for your recovery words or private keys.

## Run the guided backup check in the wallet
The current release includes a backup check under Settings > Security > Check backup. The wallet asks you to re-enter a few selected words from your mnemonic; the check runs on your own computer and nothing is sent anywhere.

A green result confirms that the paper copy matches the wallet. A wrong word shows at once, which is the cheapest time to find a mistake.

The check is one of the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-security-guide.md">ZENZO wallet security habits</a> that keep a desktop wallet safe, together with a wallet password and offline storage for the paper copy.

## Know what wallet.dat does
The `wallet.dat` file in the data folder holds the keys of a legacy wallet. For an HD wallet, the recovery words are the backup that matters, and wallet.dat carries the local settings, addresses and transaction labels.

Keep a copy of wallet.dat only if you run a legacy wallet or a masternode wallet that was created before HD wallets. Store the copy encrypted and offline. Restore it only in the wallet's own data folder on your own computer.

## Test the backup on a second computer
Install the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a> on a second computer, choose Restore wallet, and type your recovery words into the wallet window on that machine. The wallet rebuilds the addresses and shows the same balance after sync. The restore guide linked above covers the second machine step by step.

If you use cold staking, read how the mnemonic and the staking keys work in the <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md">HD wallet and cold staking explainer</a> before you move the backup.

## ZENZO backup FAQ
### How often should I back up a ZENZO wallet?
Once after creation, once after any restore, and before every update. The recovery words do not change; new receiving addresses are rebuilt from them.

### I lost my recovery words. Can anyone recover them?
No. Only your own backup can restore the wallet, and no support channel can recreate the words. This is why the paper copy and the backup check matter.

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
- [ZENZO wallet restore guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md)
- [ZENZO wallet security habits](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-security-guide.md)
- [HD wallets and cold staking explainer](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-hd-wallet-cold-staking.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
