---
title: NeoHM をインストールする
description: macOS、Windows、Linux に NeoHM をダウンロードしてインストールします。
group: はじめる
order: 2
---

[GitHub Releases](https://github.com/oneo-dev/neohm/releases/latest) から NeoHM をダウンロードし、お使いのシステムの手順に進んでください。

| システム | 対応環境 | ダウンロード |
| --- | --- | --- |
| macOS | macOS 13 以降、Apple シリコンと Intel | `.dmg` |
| Windows | x64 と ARM64 | インストーラ `.exe` |
| Linux | x64 と ARM64 | `install.sh` または `.deb` |

## macOS

1. `.dmg` を開き、NeoHM を“アプリケーション”フォルダにドラッグします。
2. NeoHM は Apple の公証を受けていないため、macOS が最初の起動をブロックします。ターミナルで一度だけ許可してください。

   ```sh
   xattr -dr com.apple.quarantine /Applications/NeoHM.app
   ```

3. “アプリケーション”から NeoHM を開きます。アイコンは Dock ではなくメニューバーに表示されます。

NeoHM は“アプリケーション”フォルダに置いたままにしてください。[アプリからアップデート](updates.md)するために必要です。

## Windows

1. プロセッサに合ったインストーラ `.exe` を実行します。x64（`amd64` とも呼ばれます）と ARM64 があります。
2. インストーラには署名がないため、SmartScreen が警告を出すことがあります。**詳細情報**をクリックし、続けて**実行**をクリックします。
3. スタートメニューから NeoHM を開きます。アイコンはタスクバーのトレイに表示されます。隠れているアイコンの中に入ることもあります。

## Linux

root ではなく、普段のユーザーとしてターミナルで実行します。

```sh
curl -fsSL https://github.com/oneo-dev/neohm/releases/latest/download/install.sh | sh
```

その後、アプリケーションメニューから NeoHM を開きます。足りないものがあるとスクリプトに表示された場合は、示されたコマンドを実行してください。

トレイアイコンには、さらに次の 2 つが必要です。

- **AppIndicator ライブラリ**：`libayatana-appindicator3`。標準ではインストールされないディストリビューションもあります。
- **GNOME の場合**：AppIndicator 拡張機能。これがないと GNOME はトレイアイコンを表示しません。

:::note[.deb パッケージについて]
Releases には、コンピュータの全ユーザー向けに NeoHM をインストールする `.deb` パッケージもあります。この方法でインストールした NeoHM は自動でアップデートできません。アプリからアップデートしたい場合は `install.sh` を使ってください。
:::

## 次のステップ

[NeoHM を Home Assistant に接続する](connect.md)。
