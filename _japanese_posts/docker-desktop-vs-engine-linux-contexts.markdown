---
title: "LinuxでDocker DesktopとDocker Engineのコンテナが別々に見える理由"
description: "Dockerコンテキストで接続先のデーモンを確認し、コンテナや名前付きボリュームを探す手順。"
date: '2026-06-02 09:00:00 +0900'
permalink: /ja/blog/2026/06/02/docker-desktop-vs-engine-linux-contexts.html
tags: ["docker","linux","developer-experience"]
image: /assets/posts/blog/2026/06/docker-desktop-vs-engine-linux-contexts/featured-image.png
image_alt: "Dockerの2つのコンテキストが別々のストレージを指している図"
image_caption: "同じDocker CLIでも、コンテキストによって接続先のデーモンが異なります。"
---

Docker Engineが入っているLinuxにDocker Desktopを追加すると、いつもの `docker` コマンドでコンテナやイメージ、ボリュームが見つからなくなることがあります。データを探す前に、CLIの接続先を確認します。

~~~bash
docker context ls
~~~

`*` が付いている行が現在のコンテキストです。`desktop-linux` はDocker Desktopを指します。Linuxに直接インストールしたDocker Engineを使う環境では、通常 `default` がローカルのデーモンを指します。

## なぜ一覧が違うのか

Linux版のDocker Desktopは仮想マシンでデーモンを動かします。一方、Linuxに直接インストールしたDocker Engineは、ホスト上のデーモンです。コンテキストには接続先の情報が入っており、`docker ps` はその接続先が管理するコンテナを表示します。

現在のコンテキストを切り替えなくても、`--context` で接続先を指定して一覧を比較できます。

~~~bash
docker context inspect default
docker context inspect desktop-linux

docker --context default ps -a
docker --context default image ls
docker --context default volume ls

docker --context desktop-linux ps -a
docker --context desktop-linux image ls
docker --context desktop-linux volume ls
~~~

Composeプロジェクトを探す場合も、コンテキスト名を指定して `docker --context <名前> compose ls` の結果を比較します。既定の接続先を切り替える場合は `docker context use default` または `docker context use desktop-linux` を実行します。

## バインドマウントと名前付きボリューム

バインドマウントは、ホストのパスをコンテナに公開する仕組みです。名前付きボリュームはDockerデーモンが管理するデータ領域です。そのため、片方のデーモンで作成した名前付きボリュームは、もう片方の一覧には通常現れません。同じ名前のボリュームが両方に存在する場合も、同じデータを参照しているとは限りません。

削除や再作成の前に、どのデーモンがデータを持っているかを確認してください。

## ローカルで確認したこと

2026年6月2日にWindowsでDocker CLI 29.5.2を使い、`default` と `desktop-linux` が異なる名前付きパイプを参照することを確認しました。Linux版が仮想マシンを使うこととストレージの構成は、Dockerの公式資料に基づいています。

- [Docker Desktop for Linuxのインストール](https://docs.docker.com/desktop/setup/install/linux/)
- [Dockerコンテキストの使い方](https://docs.docker.com/engine/context/working-with-contexts/)
- [Docker Desktop for LinuxのFAQ](https://docs.docker.com/desktop/faqs/linuxfaqs/)
- [Docker Desktopのネットワーク](https://docs.docker.com/desktop/features/networking/)
