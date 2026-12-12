---
title: "公式ステータスページとcurlでサービス障害を確認する"
description: "GitHub、GitLab、AWSなどの公式ステータスページと、curlやjqで稼働状況を確認する方法。"
date: '2025-10-09 10:00:00 +0900'
permalink: /ja/blog/2025/10/09/service-healthchecks.html
tags: ["ops","monitoring","status","reliability"]
image: /assets/posts/blog/2025/10/service-health-check/featured-image.png
image_alt: "複数のサービスの稼働状況を確認するイラスト"
image_caption: "障害調査では、自分の変更履歴と外部サービスの状況の両方を確認します。"
---

障害が起きたら、直近のデプロイや設定・DNSの変更を確認しながら、利用している外部サービスの状況も調べます。状況や経過を読むには公式ステータスページを開き、監視や記録を自動化するには提供元の公開APIを使います。

## ソース管理とCI

| サービス | ステータスページ | API |
| --- | --- | --- |
| GitHub・GitHub Actions | [GitHub Status](https://www.githubstatus.com/) | [ステータスJSON](https://www.githubstatus.com/api/v2/status.json) |
| GitLab | [GitLab System Status](https://status.gitlab.com/) | [ステータスJSON](https://api.status.io/1.0/status/5b36dc6502d06804c08349f7) |
| Bitbucket | [Bitbucket Status](https://bitbucket.status.atlassian.com/) | [Atlassianの一覧](https://status.atlassian.com/) |
| CircleCI | [CircleCI Status](https://status.circleci.com/) | [概要JSON](https://status.circleci.com/api/v2/summary.json) |
| Travis CI | [Travis CI Status](https://www.traviscistatus.com/) | — |

GitHubとGitLabはJSONの形式が違うので、`jq` で選ぶフィールドも変えます。

~~~bash
curl -fsS https://www.githubstatus.com/api/v2/status.json | jq -er '.status.description'
curl -fsS https://api.status.io/1.0/status/5b36dc6502d06804c08349f7 | jq -er '.result.status_overall.status'
~~~

## クラウドと配信

- AWSとCloudFront — [公開サービスの稼働状況](https://health.aws.amazon.com/health/status)、[アカウント固有の状況](https://health.aws.amazon.com/health/home)（ログインが必要）
- [Google Cloud](https://status.cloud.google.com/)・[Microsoft Azure](https://azure.status.microsoft/en-us/status)
- [Cloudflare](https://www.cloudflarestatus.com/)・[Fastly](https://www.fastlystatus.com/)・[Akamai](https://www.akamaistatus.com/)
- [Netlify](https://www.netlifystatus.com/)・[Vercel](https://www.vercel-status.com/)

AWSやAzureなどでは、特定のリージョンやアカウントに限られる問題を公開ページだけでは把握できないことがあります。対象のリージョンと、管理コンソールのアカウント向け情報も確認します。

## レジストリ、データベース、その他のサービス

- レジストリ — [Docker Hub](https://www.dockerstatus.com/)・[npm](https://status.npmjs.org/)・[PyPI](https://status.python.org/)
- データベース — [MongoDB Atlas](https://status.mongodb.com/)・[Redis](https://status.redis.io/)・[Heroku](https://status.heroku.com/)
- 監視・通知 — [Sentry](https://status.sentry.io/)・[Datadog](https://status.datadoghq.com/)・[PagerDuty](https://status.pagerduty.com/)
- 決済とAPI — [Stripe](https://status.stripe.com/)・[Twilio](https://status.twilio.com/)

## コマンドで概要やHTTP応答を確認する

Statuspage.ioの概要APIでは、全体の状態と個別コンポーネントを取得できる場合があります。

~~~bash
url="https://www.cloudflarestatus.com/api/v2/summary.json"
curl -fsS "$url" | jq -r '.status.description'
curl -fsS "$url" | jq -r '.components[] | "\(.name): \(.status)"'
~~~

ステータスページ自体が応答するかだけを確認する場合は、HTTPコードと最終URLを出します。

~~~bash
curl -IL -s -o /dev/null -w "%{http_code} %{url_effective}\n" https://www.githubstatus.com/
~~~

HTTP 200はページが応答したことを示します。サービスの各機能が正常かどうかは、本文やAPIの状態を確認します。

## 自動監視と障害調査

APIを定期確認する場合は、提供元のレート制限に従います。通知の間隔を調整し、自分のアプリのエラー率、レイテンシー、デプロイ時刻と照合します。公式ページが正常でも問題が続く場合は、リージョン別の情報、最近のデプロイ、機能フラグ、DNS、複数のネットワークからの接続結果を確認します。
