![HD wallets and cold staking explainer](assets/zenzo-guide-article-banner.png)

# HD Wallets and Cold Staking in ZENZO Core

Use a mnemonic wallet with cold staking and keep the spending keys off the staking computer.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`zenzo-core-wallet-v2.1.1-windows.exe`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`zenzo-core-wallet-v2.1.1-macos.dmg`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`zenzo-core-wallet-v2.1.1-linux.zip`](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest/download/zenzo-core-wallet-v2.1.1-linux.zip) |


Use the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Wallet release</a>, which supports HD wallets and cold staking.

HD wallets restore from a recovery phrase and became the default in version 1.3.0. Cold staking, added in version 2.0, splits the coins that earn rewards from the keys that spend them. ZENZO Core now supports cold staking for HD wallets, so you can keep the mnemonic backup and still run cold staking.

<!-- ARTICLE-BODY-BEGIN -->

## How an HD wallet differs from a legacy wallet
An HD wallet derives every address from one recovery phrase. Back up the phrase once and the whole wallet can be restored on any computer. A legacy wallet keeps its keys in wallet.dat and needs a copy of that file as its backup. The wallet that uses this format comes from the <a href="https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest">current ZENZO Core release</a>.

The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-backup-guide.md">ZENZO wallet backup guide</a> shows how the guided backup check proves that the paper phrase matches the wallet.

## Set up cold staking with an HD wallet
1. Open the Staking tab and choose Cold staking.
2. ZENZO Core creates a spending address and a cold staking address from your HD wallet.
3. Send the coins you want to stake to the cold staking address.
4. Keep the spending keys offline and let the staking wallet run on the connected computer.

The coins stay in your own wallet. The staking machine earns the block rewards and cannot spend the coins, because it never holds the spending keys.

## Move the wallet or the stake to another machine
Your recovery phrase restores both sides of the setup on a new computer. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md">ZENZO wallet restore guide</a> shows the restore steps, and the staking addresses rebuild from the same phrase.

Keep the paper phrase offline during any move. The <a href="https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-security-guide.md">ZENZO wallet security habits</a> cover passwords, offline storage and the rule that no support channel ever asks for recovery words.

## Expect the first reward after eligibility
Staking starts when the wallet is open, synced and the coins are eligible. The Staking tab shows coin age against the 3-hour minimum, maturity against 50 blocks and the expected reward timing. The <a href="https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md">ZENZO staking guide</a> explains the reward split and how to read the figures.

## ZENZO HD cold staking FAQ
### Can I send coins from a cold staking address?
Yes. The spending address holds the keys, so you can spend from it while the staking side earns rewards.

### Is my mnemonic enough to restore a cold staking setup?
Yes. The phrase rebuilds the spending and staking addresses, and the balance appears after sync.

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
- [ZENZO wallet restore guide](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-restore-guide.md)
- [ZENZO staking guide](https://github.com/ZENZO-coin/zenzo-staking-guides/blob/HEAD/articles/zenzo-staking-guide.md)
- [ZENZO wallet security habits](https://github.com/ZENZO-coin/zenzo-wallet-guides/blob/HEAD/articles/zenzo-wallet-security-guide.md)
- [Download the current ZENZO release](https://github.com/ZENZO-coin/ZENZO-Core-Wallet/releases/latest)
