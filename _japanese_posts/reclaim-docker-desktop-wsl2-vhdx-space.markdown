---
title: "Docker DesktopのVHDXが縮まないときにWindowsの空き容量を取り戻す"
description: "WindowsでDocker DesktopのVHDXを特定し、重要なデータをバックアップしてから安全に空き領域を回収する手順。"
date: '2026-10-16 09:00:00 +0900'
permalink: /ja/blog/2026/10/16/reclaim-docker-desktop-wsl2-vhdx-space.html
tags: ["docker","windows","wsl","ops"]
image: /assets/posts/blog/2026/10/reclaim-docker-desktop-wsl2-vhdx-space/featured-image.png
image_alt: "Windows上のDocker DesktopとWSL 2の仮想ディスクを示す図"
image_caption: "Docker内の不要データを整理し、Docker DesktopとWSLを終了してからVHDXのサイズを縮小します。"
show_hero_image: true
---

Docker Desktopで古いコンテナやイメージを削除しても、Windows上のVHDXファイルのサイズはすぐには減らないことがあります。Docker内で空きを作ったあと、仮想ディスクのサイズを縮小するコンパクト化を行うと、その領域をWindowsで使えるようになります。

## どのディスクかを特定する

| データの所有者 | 通常のVHDX | 圧縮方法 |
| --- | --- | --- |
| Ubuntuなど、登録済みのWSL 2ディストリビューション | ディストリビューションの `ext4.vhdx` | 対応していれば `wsl --manage <Distro> --compact` |
| Docker DesktopのWSL 2エンジン | `%LOCALAPPDATA%\Docker\wsl\disk\docker_data.vhdx` | Docker DesktopとWSLを終了してからDiskPart |

Docker DesktopがWSL 2バックエンドを使っていることを確認し、**Settings → Resources → Advanced** に表示されるディスクの場所を優先します。既定の場所を確認するだけなら次のPowerShellコマンドを使えます。

~~~powershell
$vhd = Join-Path $env:LOCALAPPDATA 'Docker\wsl\disk\docker_data.vhdx'
Get-Item -LiteralPath $vhd | Select-Object FullName, Length
~~~

ファイルが見つからない場合は、設定画面に戻ります。複数のVHDXから推測で選ばないでください。

## 空き容量が足りない場所を確認する

~~~powershell
Get-PSDrive -Name C | Select-Object Used, Free
wsl -d Ubuntu -- df -h /
docker system df -v
~~~

`Ubuntu` は確認したいディストリビューション名に置き換えます。Linux側の空き容量が足りない場合は、不要データの削除やディスクの拡張を検討します。Linux側に空きがあり、Windows側で容量が不足している場合は、VHDXのコンパクト化で空き領域を取り戻せることがあります。

Dockerが起動する場合は、まず `docker system df -v` で使用量を確認します。`docker builder prune` は不要なビルドキャッシュを削除するコマンドです。`docker system prune` も削除を伴うので、実行時の確認メッセージで対象を確認してから進めます。

停止中のコンテナにしか結び付いていない名前付きボリュームにも、重要なデータが残っていることがあります。容量を空けるためにVHDXを削除したり、`wsl --unregister` を実行したり、プルーンに `--volumes` を追加したりしないでください。

Windows側の空きがなくDockerを起動できない場合は、先にDockerと無関係なファイルを別のドライブに移すなどして、作業に必要な空きを確保します。

## スパースVHDの設定とバックアップ

WSLの `sparseVhd=true` は新規作成されるVHDに関係する設定です。既存のDockerデータディスクを圧縮する操作とは異なります。WSL 2.5.6ではスパースVHDの利用に制限が加わりました。データ破損の可能性があるため、不足した空き容量の対処として安全性の制限を解除しないでください。Windowsのファイルのプロパティで「サイズ」と「ディスク上のサイズ」を比較します。

再作成できないデータは作業前にバックアップします。バックアップ先は、必要に応じて別ドライブを使います。Docker Desktopを完全に終了してからデータVHDXをコピーします。重要な名前付きボリュームは、用途に合った方法で個別にバックアップします。コンテナのコピーには、取り付けたボリュームのデータが含まれません。

## 登録済みWSL 2ディストリビューションの場合

`wsl --help` と `wsl --list --verbose` で、`--compact` の有無と正確なディストリビューション名を確認します。使用中のアプリを終了してから実行します。

~~~powershell
wsl --shutdown
wsl --manage Ubuntu --compact
~~~

Docker Desktopが別に管理するデータVHDXは、通常のディストリビューションのディスクとは別に確認します。

## Docker DesktopのデータVHDXの場合

1. タスクトレイからDocker Desktopを終了します。WSLのターミナルやエディターも閉じます。
2. PowerShellで `wsl --shutdown` を実行します。
3. 管理者としてターミナルを開き、`diskpart` を起動します。
4. 確認済みの絶対パスに置き換えて、DiskPartで以下を実行します。

~~~text
select vdisk file="C:\Users\<自分のユーザー名>\AppData\Local\Docker\wsl\disk\docker_data.vhdx"
detail vdisk
attach vdisk readonly
compact vdisk
detach vdisk
exit
~~~

`compact vdisk` は、切り離された状態か、読み取り専用で接続された動的拡張ディスクに対して実行します。使用中と表示されたら、Docker DesktopやWSLがまだディスクを保持していないか確認します。Hyper-VのPowerShellモジュールがある環境では、同じ停止手順を踏んだうえで `Optimize-VHD -Path 'C:\path\to\docker_data.vhdx' -Mode Full` も選べます。

DiskPartがスパースディスクを拒否する場合は、空きの少ないドライブ上でスパース属性の変更を強行しないでください。「ディスク上のサイズ」と空き領域を確認し、バックアップのうえでDocker Desktopがサポートする移動や復元方法を検討します。**Troubleshoot → Clean up data** はデータを消すリセット操作です。

## 回収後の確認

Docker Desktopを起動して `docker info` と `docker system df -v` を実行します。必要なプロジェクトを起動し、データベースなど重要なボリュームを確認します。最後にVHDXのディスク上のサイズとWindowsの空き領域をもう一度確認します。

執筆時にWSL 3.0.3.0とDocker CLI 29.8.2でコマンドの構文を確認しました。使用する環境で実行前にヘルプを確認してください。

- [MicrosoftのWSLディスク容量ガイド](https://learn.microsoft.com/ja-jp/windows/wsl/disk-space)
- [WSL設定リファレンス](https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config)・[WSL 2.5.6リリースノート](https://github.com/microsoft/WSL/releases/tag/2.5.6)
- [DiskPartのcompact vdisk](https://learn.microsoft.com/ja-jp/windows-server/administration/windows-commands/compact-vdisk)
- [docker system df](https://docs.docker.com/reference/cli/docker/system/df/)・[docker builder prune](https://docs.docker.com/reference/cli/docker/builder/prune/)
- [Docker DesktopのWSL 2バックエンド](https://docs.docker.com/desktop/features/wsl/)・[バックアップと復元](https://docs.docker.com/desktop/settings-and-maintenance/backup-and-restore/)
