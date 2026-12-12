---
title: "Dev Containersで本番に近いローカル開発環境を作る"
description: "VS Code Dev ContainersとDocker Composeで開発環境を揃え、依存関係のキャッシュで再ビルドの時間を短くする方法。"
date: '2025-10-14 09:00:00 +0900'
permalink: /ja/blog/2025/10/14/local-dev-parity-with-devcontainers.html
tags: ["devcontainers","docker","developer-experience","productivity"]
image: /assets/posts/blog/2025/10/dev-container-pairty/local-dev-parity.png
image_alt: "ローカル開発環境と開発コンテナの構成を比較する図"
image_caption: "実行環境を揃えながら、コードを変更して確認するまでの時間を短くします。"
---

ローカルの実行環境を本番に近づけると、環境の違いによる不具合を減らせます。新しいメンバーも同じ構成で開発を始められ、CIでだけ失敗する問題も調べやすくなります。実行環境はVS Code Dev Containersで定義し、データベースなどの補助サービスはDocker Composeで用意します。

## Dev Containerの設定

`.devcontainer/devcontainer.json` でイメージのビルド方法、作業ディレクトリ、ポート、拡張機能を指定します。この例では `/workspace` にソースをマウントし、コンテナ内でインストールした `node_modules` を名前付きボリュームに保存します。

~~~json
{
  "name": "MyApp Dev",
  "build": { "dockerfile": "Dockerfile", "context": ".." },
  "runArgs": ["--init"],
  "workspaceFolder": "/workspace",
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind",
  "customizations": {
    "vscode": { "extensions": ["ms-azuretools.vscode-docker"] }
  },
  "forwardPorts": [3000, 9229],
  "mounts": ["source=${localWorkspaceFolderBasename}-node-modules,target=/workspace/node_modules,type=volume"],
  "postCreateCommand": "npm ci",
  "remoteUser": "vscode"
}
~~~

## 依存関係のレイヤーを再利用する

変更頻度の高いソースより先に、`package.json` とロックファイルをコピーします。ソースだけを変更したときは、依存関係のインストール結果をイメージの再ビルドで再利用できます。開発時に `/workspace` をバインドマウントするとイメージ内の内容が隠れるので、上の設定では `postCreateCommand` で依存関係を入れ、専用のボリュームに保存します。

~~~dockerfile
FROM node:20-alpine AS deps
WORKDIR /workspace
COPY package.json package-lock.json ./
RUN npm ci

FROM deps AS dev
COPY . .
RUN addgroup -S vscode && adduser -S vscode -G vscode \
    && chown -R vscode:vscode /workspace
USER vscode
ENV NODE_ENV=development
CMD ["npm", "run", "dev"]
~~~

## Composeで補助サービスを起動する

データベースやRedisが必要なら、開発用のComposeファイルにサービスを定義します。データベースのデータには名前付きボリュームを使い、アプリのソースはバインドマウントします。ホストとコンテナで異なるプラットフォームを使う場合は、ホスト側の `node_modules` を持ち込まず、コンテナ内の依存関係を使います。

VS Codeタスクには、起動用の `docker compose -f docker-compose.dev.yml up --build app` や、コンテナ内でテストを実行するコマンドを登録できます。初期化が必要なら、手動でも実行できる冪等なスクリプトにまとめます。

## 使い分けと確認項目

チームで同じツールやネイティブライブラリが必要な場合は、Dev Containersで環境を揃える価値があります。依存関係が少ない短いスクリプトなら、ローカルで環境を作る方が手軽な場合もあります。本番のクラウドサービスとの統合はCIで確認し、ローカルでは扱いやすい代替を使います。

- 初回起動で必要なDBの初期化を用意する。
- 起動、停止、テストのコマンドを文書化する。
- キャッシュと永続データの保存先を明記する。

[VS CodeのDev Containersガイド](https://code.visualstudio.com/docs/devcontainers/containers) · [Docker Composeドキュメント](https://docs.docker.com/compose/)
