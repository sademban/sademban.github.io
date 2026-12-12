---
title: "初めてのVS Code拡張機能「TOON FMTR」を公開"
description: "TOONファイルの構文強調と整形、JSONとの相互変換に対応するVS Code拡張機能を公開した記録。"
date: '2026-06-15 09:00:00 +0900'
permalink: /ja/blog/2026/06/15/publishing-toon-fmtr-vscode-extension.html
tags: ["vscode","developer-experience","javascript","tooling"]
image: /assets/posts/blog/2026/06/publishing-toon-fmtr-vscode-extension/featured-image.png
image_alt: "TOON FMTRのロゴとJSONとTOONの変換を示すイラスト"
image_caption: "TOON FMTRはTOONの構文強調、整形、JSONとの変換に対応します。"
show_hero_image: true
---

[TOON FMTR](https://github.com/sademban/toon-tools)は、VS CodeでTOONファイルを扱うために私が開発した拡張機能です。`.toon` ファイルの構文強調と整形、JSONとの相互変換に対応します。初めての拡張機能だったので、マニフェストやコマンドの実装がどうつながるのかを、作りながら確かめました。

[Visual Studio Marketplaceでインストール](https://marketplace.visualstudio.com/items?itemName=sademban.toon-tools)

## 拡張機能の構成

`package.json` は、コマンド、設定、言語、文法、起動条件とエントリーポイントを宣言するマニフェストです。この拡張機能では `./dist/extension.js` を指定しました。`src/extension.ts` に登録するコマンドIDは、マニフェストの宣言と一致させます。

`.toon` 用の言語設定は `language-configuration.json` に置き、構文強調には `syntaxes/toon.tmLanguage.json` のTextMate文法を使います。フォーマッターは拡張機能のコードで登録するため、VS Codeの「ドキュメントのフォーマット」を `.toon` にも使えます。

## コマンドと設定

コマンドパレットから `TOON: Convert JSON to TOON` と `TOON: Convert TOON to JSON` を実行できます。設定画面では次の項目を変更できます。

| 設定 | 内容 |
| --- | --- |
| `toonTools.autoConvertOnSave` | 保存時に自動変換するか |
| `toonTools.autoConvertDirection` | 変換の方向 |
| `toonTools.autoConvertOverwriteExisting` | 既存ファイルの上書きを許可するか |
| `toonTools.autoConvertMaxFileSizeKb` | 自動変換を行うファイルサイズの上限 |

## 保存時の安全性

自動変換はJSONとTOONに限定し、拡張子がないファイルは対象外にしました。既存の出力ファイルがあるときは、設定で許可していなければ上書きの確認を表示します。自動変換にサイズ上限を設け、大きなファイルでは手動コマンドを使えるようにしました。

## ローカルでの確認

~~~bash
npm install
npm run compile
npm audit --omit=dev
npm run vsix
~~~

VS Codeで `F5` を押して拡張機能開発ホストを開き、サンプルのJSONとTOONの相互変換、整形、保存時の自動変換を試しました。上書き時に確認が表示され、拡張子のないファイルが変換の対象外になることも確認しました。公開前の `npm audit` では本番用の依存パッケージに脆弱性は報告されず、`vsce` でVSIXパッケージも作成できました。

## Marketplaceでの公開

最初のパッケージはMarketplaceの発行者ポータルから手動でアップロードしました。アップロード済みのバージョンには上書きできないため、修正時は `0.0.1` から `0.0.2` に更新し、VSIXを作り直しました。

GitHub Actionsでは依存関係のインストール、監査、コンパイル、パッケージ化を検証できます。自動公開にはMarketplaceへ認証する設定が必要です。このリリースでは検証をActionsに任せ、公開は手動にしました。

次は、TOONの入力検証、エディターでの診断、分かりやすい変換エラー、サンプル、変換と保存時変換の自動テストを充実させたいです。

- [TOON FMTRのソースコード](https://github.com/sademban/toon-tools)
- [VS Code拡張機能の公開手順](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [拡張機能のマニフェスト](https://code.visualstudio.com/api/references/extension-manifest)
- [拡張機能のContribution Points](https://code.visualstudio.com/api/references/contribution-points)
- [構文強調のガイド](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide)
