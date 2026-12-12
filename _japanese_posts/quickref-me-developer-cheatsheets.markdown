---
title: "quickref.meでコマンドや構文をすぐに確認する"
description: "Pythonや正規表現の構文、GitやDockerのコマンドを早見表で確認する方法。"
date: '2026-06-12 09:00:00 +0900'
permalink: /ja/blog/2026/06/12/quickref-me-developer-cheatsheets.html
tags: ["productivity","developer-experience"]
image: /assets/posts/blog/2026/06/quickref-me-developer-cheatsheets/featured-image.png
image_alt: "quickref.meの文字とコードの早見表が並ぶ机のイラスト"
image_caption: "構文がうろ覚えのときは、早見表が役立ちます。"
show_hero_image: true
---

やりたいことは分かっているのに、PythonのスライスやGitのコマンド、Dockerのオプションが思い出せない。そんなときに私はチートシートを使います。[quickref.me](https://quickref.me/)には、プログラミング言語、コマンドラインツール、データベース、キーボード操作などの早見表があります。

## quickref.meとcheatsheets.zip

quickref.meからリンクされている[Fechin/reference](https://github.com/Fechin/reference)によると、現在メンテナンスされているドメインは[cheatsheets.zip](https://cheatsheets.zip/)です。早見表で構文を思い出し、本番の細かい挙動は公式ドキュメントで確認します。

## Python

[Pythonの早見表](https://cheatsheets.zip/python)には、文字列、リスト、辞書、ファイル、f文字列、スライスなどがまとまっています。

~~~python
name = "quickref.me"
items = ["python", "git", "docker"]

print(f"{name} has {len(items)} references")
print(items[:2])
~~~

## 正規表現

[正規表現の早見表](https://cheatsheets.zip/regex)では、アンカーや文字クラスを確認できます。次のパターンは、メールアドレスの構造を表す簡単な例です。実用的な検証の代わりにはなりません。

~~~regex
^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$
~~~

`^` と `$` は開始と終了を示し、`[a-z]{2,}` は英小文字が2文字以上並ぶ部分に一致します。`\.` はピリオドそのものです。使う前に、想定した入力と想定外の入力で試します。

## Git

[Gitの早見表](https://cheatsheets.zip/git)は、変更の確認やステージングなど、日常の操作を思い出すのに向いています。

~~~bash
git status
git diff -- README.md
git add README.md
git commit -m "Document quickref.me workflow"
~~~

履歴を書き換えたりリモートを変更したりするときは、公式ドキュメントとプロジェクトの運用ルールを確認します。

## Docker

[Dockerの早見表](https://cheatsheets.zip/docker)には、ローカルのコンテナを調べるときによく使う操作が載っています。

~~~bash
docker ps
docker logs --tail 50 web
docker exec -it web sh
~~~

Dockerfile、ネットワーク、ボリューム、Compose、デプロイについては[Dockerの公式ドキュメント](https://docs.docker.com/)を確認します。

## 私の使い方

早見表で構文を確認し、今の作業に合わせて調整してから、小さく安全に試します。挙動がバージョンや環境に依存する場合は、公式資料に戻って確認します。
