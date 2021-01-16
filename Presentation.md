---
marp: true
---

<!--
headingDivider: 1
-->

# HondaBoard

![bg right:40%](https://raw.githubusercontent.com/marimelon/hondaboard/master/idea/favicon/other_size/icon-256.png#center)

## チーム「ちさき研」

[marimelon](https://github.com/marimelon) [Yutaro-B18016](https://github.com/Yutaro-B18016) <!--[e1b18004(除名)](https://github.com/e1b18004)-->

# 目次

<span style="font-size: 20px;">

- [HondaBoard](#hondaboard)
  - [チーム「ちさき研」](#チームちさき研)
- [目次](#目次)
- [about HondaBoard](#about-hondaboard)
- [画面遷移](#画面遷移)
- [非同期通信](#非同期通信)
- [デモ](#デモ)
- [技術的な工夫](#技術的な工夫)
- [チーム開発の振り返り](#チーム開発の振り返り)
- [デプロイについて](#デプロイについて)
- [Github Actions](#github-actions)
- [情報共有について](#情報共有について)
- [DoDについて](#dodについて)
- [Github Projects](#github-projects)
- [Github Flowの強制.](#github-flowの強制)
- [その他](#その他)
- [振り返りまとめ](#振り返りまとめ)

</span>

# about HondaBoard

HondaBoardはHondaBoardは,共有リマインダー機能を有したチャットアプリケーションです.

ユーザー登録を行いログインすることで,チャットルームを作成したり,チャットを送信したり,リマインダーを登録したり,することが出来ます.

又,プロファイル画像をアップロードし,設定することが出来ます.(チャットルーム内で表示されます.)

閲覧のみであればログインなしで利用可能です.

# 画面遷移

![PageFlow](./images/PageFlow.svg)

# 非同期通信

![Async](./images/Async.svg)

# デモ

[http://150.89.233.203/](http://150.89.233.203/)

デモを行います.

# 技術的な工夫

- Github Actionsを用いて,masterブランチにマージ自動デプロイ.

- チャットページのUI.

- Systemdを用いたデーモン化.

# チーム開発の振り返り

- デプロイについて

- 情報共有について

- DoDについて

- Github Flowの強制.

- その他

# デプロイについて

問題点: いちいちデプロイするのが面倒だった.

解決策: Github Actionsを利用した自動デプロイ

**⇒解決**

# Github Actions

![Acitons](images/Github-Actions.png)

# 情報共有について

問題点: 情報共有が不足していた(Discordを余り利用していなかった).

解決策: Githubのissueや,ドラフトプルリクエストでブランチの実装している情報を共有した.

**⇒解決**

# DoDについて

問題点: 具体的なDoDが定まらなかった.

解決策: 小目標に分割し,Github Projectsで管理.

**⇒解決**

# Github Projects

![Projects](images/Github%20Projects.png)

# Github Flowの強制.

問題点: masterブランチで誤ってコミットしかけることがある.

解決策: Githubのブランチ保護機能を用いて,プルリクエストなしで,masterブランチにプッシュ出来ないようにした.

**⇒解決**

# その他

- Draw.ioを用いたer図と画面遷移図の作成.

- プルリクエスト作成時のビルドチェック(Guthub Actions).

- Github Wikiを用いたマニュアル管理.

- Systemdを用いたデーモン化.

- 起動オプションを利用し,80ポートで公開することにより,ポート指定なしで接続可能.

# 振り返りまとめ

- Githubのissueや,ドラフトプルリクエストでブランチの実装している情報を共有した.

- Github Actionsを利用した自動デプロイ.

- プルリクエスト作成時のビルドチェック(Guthub Actions).

- Github Wikiを用いたマニュアル管理.

- Githubのブランチ保護機能を用いて,プルリクエストなしで,masterブランチにプッシュ出来ないようにした.

**⇒Githubの機能の知識を用いて問題を解決していった.**