---
title: "Jekyllテーマの箇条書きマーカーが消えないとき"
description: "Jekyllが配信しているCSSを調べ、Hackerテーマの箇条書きマーカーを直した記録。"
date: '2026-06-03 09:00:00 +0900'
permalink: /ja/blog/2026/06/03/jekyll-theme-list-style-image-gotcha.html
tags: ["jekyll","css","developer-experience"]
image: /assets/posts/blog/2026/06/jekyll-theme-list-style-image-gotcha/featured-image.png
image_alt: "画像で表示されたリストマーカーが通常の黒丸に置き換わる図"
image_caption: "緑色のマーカーは、list-style-imageで指定された画像でした。"
---

サイトのデザインを見直したとき、Markdownの箇条書きにHackerテーマの緑色の `>>` が残っていました。最初は疑似要素が原因だと思い、`li::before` を無効にしました。ところが、表示は変わりませんでした。

## 実際に配信されているCSSを確認する

テーマのソースを推測する代わりに、Jekyllが配信しているCSSを調べました。

~~~powershell
curl.exe -s http://127.0.0.1:4000/assets/css/style.css |
  Select-String -Pattern "ul|ol|li|list-style|marker|background" -Context 1
~~~

原因は次のルールでした。`bullet.png` が緑色のマーカーです。

~~~css
ul li {
  list-style-image: url("../images/bullet.png");
}
~~~

## 通常の箇条書きに戻す

テーマのCSSの後に読み込む `site.css` で、`list-style-image` を上書きします。記事一覧など、独自のスタイルを持つリストは最初のルールの対象から外します。

~~~css
.page-content ul:not(.writing-list):not(.archive-list):not(.tag-collection__list) {
  list-style: disc !important;
  list-style-image: none !important;
}

.page-content ol {
  list-style: decimal !important;
  list-style-image: none !important;
}

#main_content ul li,
#main_content ol li {
  list-style-image: none !important;
}
~~~

再ビルドしても表示が変わらない場合は、ブラウザーが古いCSSを使っていないか確認します。このサイトでは自前のスタイルシートのURLにビルド時刻を付けています。

## 次に同じ問題が出たら

開発者ツールで実際に適用されているルールを見ます。`::before`、`::marker`、`list-style`、`list-style-image` のどれが見た目を作っているか確認してから、テーマを読み込んだ後に対象のルールを上書きします。gemで配布されるJekyllテーマのスタイルや画像も、生成後のサイトで確認できます。

2026年6月3日にJekyllのビルドとローカルサーバーで確認しました。

- [MDNのlist-style-imageの解説](https://developer.mozilla.org/ja/docs/Web/CSS/list-style-image)
- [Jekyllのテーマに関するドキュメント](https://jekyllrb.com/docs/themes/)
- [Jekyllのアセットに関するドキュメント](https://jekyllrb.com/docs/assets/)
