# セットアップマニュアル

セットアップは,Step 1~Step 3の3ステップにより構成されています.

Step1のいずれか1つ->Step2のいずれか1つ->Step3というフローになっています.

Step 1は,ビルド済みバイナリーをダウンロードする場合は[Step 1a](#step-1a-リリースページからビルド済みバイナリーをダウンロード),ソースコードからビルドする場合は,Linuxなら[Step 1l](#step-1l-ソースコードをクローンしてビルドlinux),Windowsなら[Step 1w](#step-1w-ソースコードをクローンしてビルドwindows)のいずれかを実行します.

Step 2は,ただ実行する場合は[Step 2a](#step-2a-ただ実行する),デーモン化する場合は,Linuxなら[Step 2l](#step-2l-デーモン化して実行linux),Windowsではデーモン化しにくいため[Step 2a](#step-2a-ただ実行する)<!--なら[Step 2w](#step-2w-デーモン化して実行windows)-->のいずれかを実行します.

[Step 3](#step-3-hondaboardにアクセスする)は確認作業です.

## 目次

- [セットアップマニュアル](#セットアップマニュアル)
  - [目次](#目次)
  - [Step 1l ソースコードをクローンしてビルド(Linux)](#step-1l-ソースコードをクローンしてビルドlinux)
  - [Step 1w ソースコードをクローンしてビルド(Windows)](#step-1w-ソースコードをクローンしてビルドwindows)
  - [Step 1a リリースページからビルド済みバイナリーをダウンロード](#step-1a-リリースページからビルド済みバイナリーをダウンロード)
  - [Step 2l デーモン化して実行(Linux)](#step-2l-デーモン化して実行linux)
  - [Step 2a ただ実行する](#step-2a-ただ実行する)
  - [Step 3 hondaboardにアクセスする](#step-3-hondaboardにアクセスする)
  - [その他](#その他)

## Step 1l ソースコードをクローンしてビルド(Linux)

```bash
git clone https://github.com/marimelon/hondaboard.git

cd hondaboard

chmod +x ./gradlew

./gradlew build
```

gitが利用できない場合,[ここから](https://github.com/marimelon/hondaboard/archive/master.zip)zipファイルをDLしてください.

通常,ビルド済みバイナリーは,hondaboard/build/libs/にjarファイルとして作成されます.

v1.0.0のソースからビルドする場合,プロジェクトルートであるhondaboardから/build/libs/hondaboard-v1.0.0.jarです.

デーモン化して実行する場合は,[こちら](#step-2l-デーモン化して実行linux).

ただ実行する場合は,[こちら](#step-2a-ただ実行する).

※WSLはSystemdが利用できず,WSL2も基本的には利用できないので,[Step 2a](#step-2a-ただ実行する)に移動してください.

## Step 1w ソースコードをクローンしてビルド(Windows)

Powershellあるいは,コマンドプロンプト(cmd)で以下のコマンドを実行します.
Windowsに,gitがインストールされており,パスが通っている必要があります.
パスが通っていない場合,gitを絶対パスで表現する必要があります.

```powershell
git clone https://github.com/marimelon/hondaboard.git

cd hondaboard

gradlew.bat build
```

gitが利用できない場合,[ここから](https://github.com/marimelon/hondaboard/archive/master.zip)zipファイルをDLしてください.

通常,ビルド済みバイナリーは,hondaboard\build\libs\にjarファイルとして作成されます.

v1.0.0のソースからビルドする場合,プロジェクトルートであるhondaboardから\build\libs\hondaboard-v1.0.0.jarです.

<!--デーモン化して実行する場合は,[こちら](#step-2w-デーモン化して実行windows).-->

ただ実行する場合は,[こちら](#step-2a-ただ実行する).

## Step 1a リリースページからビルド済みバイナリーをダウンロード

以下から,最新版をダウンロード.

[リリースページ](https://github.com/marimelon/hondaboard/releases)

[v1.0.0](https://github.com/marimelon/hondaboard/releases/download/v1.0.0/hondaboard-v1.0.0.jar)

## Step 2l デーモン化して実行(Linux)

前提条件として,Javaの他にSystemdが利用可能である必要があります.

※WSLはSystemdが利用できず,WSL2も基本的には利用できないので,[Step 2a](#step-2a-ただ実行する)に移動してください.

サービスファイルの配置場所である/etc/systemd/system/に対して以下のサービスファイルを作成する必要があります.

```bash
[Unit]
Description=This is hondaboard.
After=syslog.target

[Service]
User=root
ExecStart=Javaの絶対パス -jar ビルド済みバイナリーまでの絶対パス --server.port=ポート番号
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

Javaのパスは,以下のコマンドにより,調べる事ができます.

```bash
which java
```

ビルド済みバイナリーは,[Step 1l](#step-1l-ソースコードをクローンしてビルドlinux)の手順を実行した場合は通常,hondaboard/build/libs/にjarファイルとして作成されます.

v1.0.0のソースからビルドする場合,プロジェクトルートであるhondaboardから/build/libs/hondaboard-v1.0.0.jarです.

開発環境で利用したサービスファイルは以下の様になっています.

```bash
[Unit]
Description=This is hondaboard.
After=syslog.target

[Service]
User=root
ExecStart=/usr/bin/java -jar /home/isdev20/hondaboard/build/libs/hondaboard-v1.0.0.jar --server.port=80
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

/etc/systemd/system/への書き込みは通常,管理者権限である必要があります.

一般ユーザーから昇格する場合,一般的にsudoを利用します.

以降,Linuxシステムにおいて管理者権限が必要な場合は,コマンド頭にsudoを付けます.

rootである場合,はsudoは不要です.

管理者への昇格にdoasが採用されているシステムの場合,sudoの代わりにdoasをご利用ください.

テキストエディタをnano,サービスファイル名をhondaboard.serviceとして書き込むには,以下のコマンドを実行します.

以降,サービスファイル名をhondaboard.serviceとします.

```bash
sudo nano /etc/systemd/system/hondaboard.service
```

として,開き,前述のサービスファイルを書き込んで保存します.

サービスファイルの変更を適用するには,以下のコマンドを実行します.

```bash
sudo systemctl daemon-reload
```

サービスの開始をするためには,以下のコマンドを実行します.(以降の.serviceは省略可能です.)

```bash
sudo systemctl start hondaboard.service
```

サービスを自動起動する場合には,以下のコマンドを実行します.

```bash
sudo systemctl enable hondaboard.service
```

サービスの状態を確認するには,以下のコマンドを実行します.

```bash
systemctl status hondaboard.service
```

サービスを停止するには,以下のコマンドを実行します.

```bash
sudo systemctl stop hondaboard.service
```

サービスの自動起動を停止するには,以下のコマンドを実行します.

```bash
sudo systemctl disable hondaboard.service
```

[Step 3](#step-3-hondaboardにアクセスする)で確認してください.

<!--これはダメそう-->
<!--
## Step 2w デーモン化して実行(Windows)

```Powershell
New-Service -Name "HondaBoard" -BinaryPathName "Javaのフルパス -jar ビルド済みバイナリーのパス --server.port=80" -DisplayName "HondaBoard" -StartupType "Automatic" -Description "This is hondaboard."
```

javaパスの確認.

Powershellを利用する場合は,以下です.

```Powershell
gcm java
```

gcmは,Get-Commandのエイリアスです.

表示はcmdの方が見やすいため,cmd.exeを使って確認する場合は,以下のコマンドを実行します.

```cmd
where java
```

[Step 3](#step-3-hondaboardにアクセスする)で確認してください.
-->

## Step 2a ただ実行する

```bash
java(パスが通っていない場合は絶対パス) -jar ビルド済みバイナリーまでの絶対パス或いは相対パス --server.port=ポート番号
```

ビルド済みバイナリーは,Step1aの手順を実行した場合は通常,hondaboardのディレクトリ直下のbuild直下のlibs以下にjarファイルとして作成されます.

例としてLinuxでカレントディレクトリにビルド済みバイナリーがあり,80番ポートで起動する場合,以下の様になります.

```bash
sudo java -jar hondaboard-v1.0.0.jar --server.port=80
```

一般的に,Linuxでは,1024以下のポートでアプリを起動するには管理者権限が必要です.

そのため,Linuxでは,80番ポートで起動するには管理者権限が必要です.

一般ユーザーから昇格する場合,一般的にsudoを利用します.

Linuxシステムにおいて管理者権限が必要な場合は,コマンド頭にsudoを付けます.

rootである場合,はsudoは不要です.

[Step 3](#step-3-hondaboardにアクセスする)で確認してください.

## Step 3 hondaboardにアクセスする

http://サーバーIPアドレス:ポート番号

にブラウザからアクセス出来ることを確認します.

開発環境でのデモのURLは以下の通りです.

http://150.89.233.203/

80番ポートで起動しているため(起動している場合),ポート番号は不要です.

アクセス出来ない場合,サーバーのファイアウォールに該当ポートへのアクセス許可やhondaboardのサービスの状態を確認してください.

Linuxで,ファイアウォールにufwを採用しているシステムで,80番ポート(http)でHondaBoardを起動する場合は,以下のコマンドでアクセスを許可する事が出来ます.

```bash
sudo ufw allow http
```

一般ユーザーから昇格する場合,一般的にsudoを利用します.

以降,Linuxシステムにおいて管理者権限が必要な場合は,コマンド頭にsudoを付けます.

rootである場合,はsudoは不要です.

ufwの状態を確認するには,以下のコマンドを実行します.

```bash
sudo ufw status
```

ufwに追加したルールを削除したい場合は,以下のコマンドを実行します.

```bash
sudo ufw delete 状態確認で確認した該当ルールの番号
```

ufwを再読み込みする場合は,以下のコマンドを実行します.

```bash
sudo ufw reload
```

ufwを無効化するには以下のコマンドを実行します.

```bash
sudo ufw disable
```

ufwを有効化するには以下のコマンドを実行します.

```bash
sudo ufw enable
```

## その他

- HondaBoardのDBは,H2DBのファイル型を利用しています.

- セットアップマニュアル通りに実行しているのならば,ビルド済みバイナリーと同じディレクトリーに,DBというディレクトリが作成され,その中のobanabd.mv.dbというファイルに保存されます.同じく,ユーザーがプロフィール画像を設定したその画像は,ビルド済みバイナリーと同じディレクトリーにimgというディレクトリが作成され,その中に保存されます.

- bootrunを利用じて実行した場合は,プロジェクトルートであるhondaboardフォルダ直下に該当ディレクトリが生成されます.