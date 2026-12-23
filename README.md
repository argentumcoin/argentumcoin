![Argentum Wallet desktop client](assets/argentum-wallet-desktop-client-profile-banner.png)

# Argentum Wallet

Official desktop wallet for the Argentum (ARG) proof-of-work chain, with guides for setup, sync, backup and safe daily use.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


## What Argentum Wallet does

Argentum Wallet keeps your ARG under your own keys. It downloads the chain to your computer, checks every block against the consensus rules, and shows a balance that comes from your own copy of the ledger. Keys stay in wallet.dat in your data folder, a passphrase can encrypt that file, and the wallet sends and receives ARG without asking a third party to hold anything.

The same window carries an exchange view for ARG against Bitcoin (BTC) and Tether (USDT), and the result stays in your own wallet file. The client is open source under the MIT license and ships as a desktop package for Windows, macOS and Linux. This account hosts the wallet code, its release, three guide repositories and the related network source trees.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download and install on a desktop | [argentum-wallet-setup](https://github.com/argentumcoin/argentum-wallet-setup) | [Install guide](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md) |
| Fix peers, sync and block height | [argentum-wallet-sync](https://github.com/argentumcoin/argentum-wallet-sync) | [Not syncing fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md) |
| Back up and restore wallet.dat | [argentum-wallet-backup](https://github.com/argentumcoin/argentum-wallet-backup) | [Backup guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md) |
| Understand the wallet and the ARG coin | [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) | [What Argentum Wallet is](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md) |
| Exchange ARG for BTC or USDT | [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) | [Exchange guide](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md) |
| Send ARG to an outside exchange | [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) | [Exchange deposit steps](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md) |
| Read the Argentum network tree | [argentum](https://github.com/argentumcoin/argentum) | [The Argentum coin](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md) |
| Study the Edge mobile wallet source | [edge-react-gui](https://github.com/argentumcoin/edge-react-gui) | [Desktop or mobile answer](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-mobile-app.md) |
| Read the Edge Bitcoin plugin | [edge-currency-bitcoin](https://github.com/argentumcoin/edge-currency-bitcoin) | [Wallet review](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-review.md) |

## How the guides are organized

Each guide answers one question and stops. The setup hub takes a new computer from the release page to a working wallet, the sync hub covers what happens when the node stops following the chain, and the backup hub covers the file that holds your keys. The main repository holds the guides about the product itself: what the wallet is, how it compares with an exchange account, how the in-wallet exchange works and what the ARG coin is.

Every guide starts with the same first fix for a client that misbehaves: download and run the current v4.14.6 release before you change settings or files. The guides then give the exact paths, the exact settings and the checks in order, so a reader can follow them on Windows, macOS or Linux without guessing. Where a page touches money or keys, it repeats the rule that no helper ever needs a recovery phrase, a private key or a passphrase.

## Popular questions

### How do I know a download is the official file?

Start from the release page of the main repository and compare the SHA-256 checksum of the file with the value listed there. The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">official download guide</a> shows the comparison for each desktop.

### Why does the wallet show zero peers?

A fresh install can sit with no connections when peer discovery returns nothing, and the fix starts with the current v4.14.6 release. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md">zero peers fix</a> adds reachable peers through addnode lines in argentum.conf.

### How long does the first sync take?

The client validates every block from genesis, so the first run takes hours rather than minutes. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync guide</a> explains what speeds it up and what slows it down.

### Is wallet.dat enough to recover my funds?

Yes for wallets that hold keys in wallet.dat, because the file holds the private keys for every address the wallet created. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">backup guide</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">restore guide</a> cover the copy and the restore.

### How do I move the wallet to a new computer?
Copy wallet.dat from the data folder, install the current release on the new machine and place the file in the same folder before the client starts. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md">new computer guide</a> gives the order for each desktop.

### Can I use Argentum Wallet on a phone?

No, there is no Android or iOS app and no light client. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-mobile-app.md">mobile app page</a> names the desktop package that fits each kind of computer.

## Repositories

[argentum-wallet](https://github.com/argentumcoin/argentum-wallet) is the main repository: the official desktop client source, the v4.14.6 release packages and the guides about the product, including the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-review.md">Argentum Wallet review</a> and the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md">comparison with an exchange account</a>.

[argentum-wallet-setup](https://github.com/argentumcoin/argentum-wallet-setup) collects fourteen setup guides, from the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md">download guide</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md">Windows install</a> to the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">source build</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">release history</a>.

[argentum-wallet-sync](https://github.com/argentumcoin/argentum-wallet-sync) collects eleven network guides, including the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers but no blocks steps</a>, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md">addnode configuration</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">block height check</a>.

[argentum-wallet-backup](https://github.com/argentumcoin/argentum-wallet-backup) collects ten backup and safety guides, from the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">wallet.dat explainer</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">data folder paths</a> to the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md">passphrase guide</a> and the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">safety rules</a>.

[argentum](https://github.com/argentumcoin/argentum) is the integration and staging source tree for the Argentum network.

[edge-react-gui](https://github.com/argentumcoin/edge-react-gui) is the Edge Wallet multi-currency mobile wallet application source, a separate codebase from the Argentum Wallet desktop client.

[edge-currency-bitcoin](https://github.com/argentumcoin/edge-currency-bitcoin) is the Edge Bitcoin currency plugin library used by Edge wallet codebases.

[argentumcoin](https://github.com/argentumcoin/argentumcoin) is this profile repository, which lists the release downloads and the guides on this account. Every downloaded package can be checked against the SHA-256 value on the release page before it runs.
