---
title: "非公開リポジトリでCopilotのコードレビューを自動化する前に"
description: "非公開リポジトリでGitHub Copilotのコードレビューを試すときに、AIクレジットとActionsの使用量を確認する手順。"
date: '2026-06-04 09:00:00 +0900'
permalink: /ja/blog/2026/06/04/github-copilot-code-review-billing-checklist.html
tags: ["github","copilot","github-actions","developer-experience"]
image: /assets/posts/blog/2026/06/github-copilot-code-review-billing-checklist/featured-image.svg
image_alt: "コードレビューのチェックリストと使用量のメーター"
image_caption: "非公開リポジトリを対象にする場合は、レビューとランナーの両方の使用量を確認します。"
---

Copilotのコードレビューを使うと、人がプルリクエストを確認する前に、小さなミスやテストの漏れ、説明が足りない箇所に気づきやすくなります。非公開リポジトリでレビューを自動化するなら、先に使用量と費用への影響を確認します。

## 2026年6月時点で確認した変更

GitHubは2026年6月1日から課金の仕組みを変更しました。非公開リポジトリでのレビューでは、レビュー自体に使うGitHub AIクレジットと、処理を担うGitHub Actionsランナーの実行時間が、それぞれ別に計上される場合があります。執筆時点でGitHubは、公開リポジトリでは標準ランナーの利用が引き続き無料だと案内していました。

PR画面でレビューを依頼すると、裏側でActionsランナーが動きます。予算を見積もるときは、AIクレジットとActionsの実行時間を両方確認します。

## 導入前の確認項目

1. 対象の非公開リポジトリとPRのおおよその数を調べます。
2. レビューが手動で始まるのか、自動で始まるのかを分けます。
3. Copilotの使用量とAIクレジット、GitHub Actionsの実行時間をそれぞれ確認します。
4. GitHubホストの標準ランナー、大型ランナー、セルフホストのどれを使うか確認します。セルフホストでも、マシンやメンテナンス、容量管理の負担があります。

## 小さく試す

更新頻度の高いリポジトリを1〜2件選び、1週間ほど手動で試します。変更内容が複雑なPRや、慎重な確認が必要なPRから始めます。試用後は、コメントがレビュー時間の短縮につながったか、AIクレジットとActionsの使用量が想定の範囲に収まったかを確認します。

自動化する範囲は結果を見て決めます。最終判断は人が行い、非公開の請求画面やリポジトリ名、利用レポートを公開資料に載せないようにします。

## 参照資料

- [GitHubの変更履歴：コードレビューによるActions実行時間の消費](https://github.blog/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/)
- [GitHubの変更履歴：Copilotの料金とプランの更新](https://github.blog/changelog/2026-06-01-updates-to-github-copilot-billing-and-plans/)
- [GitHub Docs：Copilotコードレビュー](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- [GitHub Docs：Enterpriseでコードレビューを有効にする](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/enable-copilot-code-review)

この記事は公開資料を基にしています。有料のGitHub組織での実際の請求額は検証していません。
