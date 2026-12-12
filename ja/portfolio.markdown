---
layout: default
title: ポートフォリオ
permalink: /ja/portfolio/
description: Nabin Sadembaが手がけたクラウドインフラと開発ツールの制作実績。
adsense: false
---

# 制作実績

福岡を拠点に活動するNabin Sadembaです。クラウドインフラと開発ツールの分野で取り組んだ事例を紹介します。

## 音声処理をAWS Lambdaへ移行

音声の結合と文字起こしを、常時稼働するEC2ワーカーからLambdaに移行しました。機能フラグで段階的に切り替え、問題が起きたときに戻せるよう旧ワーカーも一定期間残しました。常時稼働のインスタンスは4台から1台になり、月額のコンピューティング費用は試算で約48％減りました。

[移行事例を読む]({{ '/ja/blog/2026/07/29/from-four-instances-to-one-lambda-migration.html' | relative_url }})

## VS Code拡張機能「TOON FMTR」

TOONファイルの構文強調と整形に対応し、TOONとJSONを相互変換できるVS Code拡張機能を開発・公開しました。保存時の自動変換にも対応し、既存の出力ファイルを上書きする場合は既定で確認します。

- [TOON FMTRをインストール](https://marketplace.visualstudio.com/items?itemName=sademban.toon-tools)
- [GitHubでソースコードを見る](https://github.com/sademban/toon-tools)
- [公開までの記録を読む]({{ '/ja/blog/2026/06/15/publishing-toon-fmtr-vscode-extension.html' | relative_url }})
