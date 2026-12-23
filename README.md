![quarkcoinj Java library for the Quark QRK network](assets/quark-wallet-full-node-backup-app-banner.png)

# quarkcoinj

A Java library for the Quark (QRK) cryptocurrency network, with wallet, key and protocol classes. The downloads below are for the companion Quark Wallet desktop app.

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |


## What this repository does

quarkcoinj gives Java programs a native way to work with the Quark (QRK) network. Quark is a peer-to-peer cryptocurrency on its own blockchain, launched in 2013 and secured by proof of work and proof of stake. The library collects the building blocks that a Java application needs to talk about that network: wallet classes that hold keys, key classes that create and encode addresses, and protocol classes that read and build the messages nodes exchange.

The library is code for developers, not a wallet application. It opens no window, holds no funds by itself and does not download the blockchain. You add it as a dependency and call it from your own program. The official desktop wallet is Quark Wallet, a separate full-node application for Windows, macOS and Linux. The download block on this page installs that application; use it when you want to hold, send, receive or swap QRK.

## Who uses it

The library fits projects that already run on the Java Virtual Machine and want to work with Quark data. A service can use it to derive addresses and check key formats. A tool can use it to build or inspect transaction messages. A test harness can use it to compare how a Java implementation behaves against the desktop node. Students can read the classes to learn how a cryptocurrency protocol is put together.

Most QRK owners never write Java code. They install the desktop wallet, keep their keys in wallet.dat, and let the wallet validate blocks, send payments and swap QRK to USDT. The library serves the developer who needs the same network pieces inside a Java service, a desktop tool or a test suite, where the classes can be extended, tested and documented like any other dependency.

If your goal is to use QRK rather than to build with it, install the wallet instead. Quark Wallet is the official desktop wallet for the original Quark network, published by the Quark Project. It runs as a full node, keeps keys in wallet.dat on your computer, encrypts them with a passphrase, and swaps QRK to USDT in the wallet. The [Quark Wallet download and install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md) walks through the download on each platform, and the [Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md) covers the first launch.

## Setup

The library needs a Java Development Kit on your machine, version 8 or later, plus Maven or Gradle to fetch dependencies and run the build. Windows, macOS and Linux all work. Clone the repository, then run the Maven build or the Gradle build for your platform. A successful build compiles the classes and runs the unit tests.

A typical workflow has four short steps. First, install a Java Development Kit and confirm the java command works in your terminal. Second, add quarkcoinj to your project as a dependency, or build the jar from source and place it on your classpath. Third, write a small Java class that creates a key, derives its address and prints the result. Fourth, run the class and compare the address format with the one the desktop wallet shows in its Receive tab.

For the desktop side, install the [current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest) first, then save a backup from the File menu. The [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md) shows where wallet.dat and the blockchain live on each system, which helps when your Java tool reads files the wallet wrote.

## Contents

The repository holds the library source with its wallet, key and protocol classes, the build files for Maven and Gradle, and the unit tests. The classes are grouped by the job they do: key classes handle private keys, public keys and address encoding; wallet classes collect keys and track their transactions; protocol classes handle the messages that nodes send to each other.

The repository does not include the desktop application, the installers or chain data. Those live in the main repository, where the Windows installer, the macOS disk image and the Linux archive are published with their SHA-256 checksums. A release of this library carries only the Java source, the build files and the tests, so you can read every class before your program uses it.

For help with the desktop wallet, the [Quark Wallet help hub](https://github.com/qrk-project/quark-wallet-help) collects fixes for sync stalls, peer connections and block source errors. If your Java tool reads a wallet file, the [Quark Wallet data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md) shows where wallet.dat lives on each operating system, and the [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md) shows how to save a copy first.

## Documentation and license

This README is the starting point. For background reading, the [What is Quark Coin explainer](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-what-is-quark-coin.md) covers the coin, the ticker and the chain, and the [Quark Coin mining guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-mining.md) explains how miners receive block rewards in a wallet address.

The repository belongs to the Quark Project account. Read the LICENSE file in the repository for the license terms that apply. The companion desktop wallet lives in [qrk-desktop-wallet](https://github.com/qrk-project/qrk-desktop-wallet), and the Node.js implementation of the Quark hash lives in [node-quark-hash](https://github.com/qrk-project/node-quark-hash).
