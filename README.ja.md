<div align="center">

# TurboKart

[English](README.md) · **日本語**

**ドリフトでミニターボ。アイテムを投げて、勝つ。**

Turbo Kart: Overdrive Deluxe。1つのHTMLファイルで動く3Dアーケードカートレーサー。3つのサーキットで8台のカートと競い、ドリフトでミニターボをため、アイテムを投げ、ガレージでドライバーとパーツを解放します。

he4dman個人のサイドプロジェクトです。アカウント不要、インストール不要。
ファイルを開けば遊べます。

[![Version](https://img.shields.io/badge/version-v1.0--beta-blue)](https://github.com/he4dman/TurboKart/releases/tag/v1.0-beta)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/TurboKart/)

### [オンラインで試す](https://he4dman.github.io/TurboKart/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/he4dman/TurboKart/releases/latest)

![TurboKart](docs/screenshots/turbokart.png)

</div>

## ハイライト

- **3つのサーキット**: Sunshine Circuit、Starlight Rainbow Road、Magma Fortress
- **モード**: Grand Prix、VS Race、Battle Mode、ゴーストアタック付きTime Trials、P2Pオンラインロビー
- **ガレージ**: レースでドライバーとパーツを解放できます
- **ソロは完全オフライン**: Three.jsとPeerJSまでファイルに内蔵しています

## 新着情報

- **改名と移転**: このゲームは旧来の束から引退し、TurboKartとして個人の
  単体リポジトリに移りました。名前と更新チェック先以外、ゲーム自体は
  変わっていません。同じブラウザなら旧版の保存データも引き継がれます。

## はじめ方

### 方法1: オンラインで遊ぶ

[ライブデモ](https://he4dman.github.io/TurboKart/)を開いて遊んでください。

### 方法2: ダウンロードしてローカルで遊ぶ

[最新リリース](https://github.com/he4dman/TurboKart/releases/latest)から
`TurboKart.html`をダウンロードし、モダンブラウザで開いてください。
ファイルは自己完結型で、ソロプレイとローカルプレイはオフラインで動きます。

## 仕組みとプライバシー

オンラインルームはP2Pで、PeerJSシグナリングを使ってブラウザ同士を直接
つなぎます。ゲームサーバーもアカウントもありません。部屋コードを
一緒に遊ぶ相手に共有してください。

- **オンラインルームはインターネット接続が必要です**。シグナリング接続のためです。
  ソロプレイとローカルプレイは完全オフラインで動きます。
- **部屋の他のプレイヤーにはあなたのIPアドレスが見えます**。直接つなぐ
  P2P接続では常にそうなります。コードは信頼できる相手にだけ共有してください。
- **部屋はホストのブラウザが動かしています**。ホストが抜けると部屋は終わります。

どこにもアップロードされません。保存データはあなたの端末のブラウザ内に残ります。

## 既知の制限

- タイトル画面の表記はv1.0-betaのままです
- 実機2台でのオンライン対戦はまだ未検証です
- 保存した進行データはブラウザ内にあります。サイトデータを消すと進行データも消えます

## ライセンス

MIT。[LICENSE](LICENSE)を見てください。内蔵ライブラリはそれぞれのライセンスに従います。
