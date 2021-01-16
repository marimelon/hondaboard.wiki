# セットアップマニュアル

セットアップは,Step 1~Step 3の3ステップにより構成されています.
Step 1には,ソースコードからクローンして,自分でビルドするか,ビルド済みバイナリーをダウンロードするかにより,いずれかを実行します.

Step 2は,デーモン化するか,ただ実行するだけかにより,分岐し,デーモン化する場合は,OSの環境によって分岐します.

Step 3は確認作業です.

Step 1(l or a) -> Step 2(l <!--or w--> or a) -> Step 3というフローになります.

## 目次

- [セットアップマニュアル](#セットアップマニュアル)
  - [目次](#目次)
  - [Step 1l ソースコードをクローンしてビルド(Linux)](#step-1l-ソースコードをクローンしてビルドlinux)
  - [Step 1a リリースページからビルド済みバイナリーをダウンロード.](#step-1a-リリースページからビルド済みバイナリーをダウンロード)
  - [Step 2l デーモン化して実行(Linux)](#step-2l-デーモン化して実行linux)
  - [Step 2a ただ実行する.](#step-2a-ただ実行する)
  - [Step 3 hondaboardにアクセスする.](#step-3-hondaboardにアクセスする)

## Step 1l ソースコードをクローンしてビルド(Linux)

```bash
git clone https://github.com/marimelon/hondaboard.git

cd hondaboard

chmod +x ./gradlew

./gradlew build
```

gitが利用できない場合,[ここから](https://github.com/marimelon/hondaboard/archive/master.zip)zipファイルをDLしてください.

通常,ビルド済みバイナリーは,hondaboardのディレクトリ直下のbuild直下libs以下にjarファイルとして作成されます.

## Step 1a リリースページからビルド済みバイナリーをダウンロード.

以下から,最新版をダウンロード.

[リリースページ](https://github.com/marimelon/hondaboard/releases)

[v1.0.0](https://github.com/marimelon/hondaboard/releases/download/v1.0.0/hondaboard-v1.0.0.jar)

## Step 2l デーモン化して実行(Linux)

前提条件として,Javaの他にSystemdが利用可能である必要があります.

サービスファイルの配置場所である/etc/systemd/system/に対して以下のサービスファイルを作成する必要があります.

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

ここで,/home/isdev20/hondaboard/build/libs/hondaboard-v1.0.0.jarはhondaboardアプリケーションのビルド済みバイナリのパスで/usr/bin/javaはJavaのパスです.

Javaのパスは,以下のコマンドにより,調べる事ができます.(Linux)

```bash
which java
```

ビルド済みバイナリーは,Step1aの手順を実行した場合は通常,hondaboardのディレクトリ直下からbuild/libs以下にjarファイルとして作成されます.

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

サービスファイルの変更を適応するには,以下のコマンドを実行します.

```bash
sudo systemctl daemon-reload
```

サービスの開始をするためには,以下のコマンドを実行します.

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

<!-- ## Step 2w デーモン化して実行(Windows)

javaパスの確認.

cmd.exeを使って確認する場合は,以下のコマンドを実行します.

```cmd
where java
```

Powershellを利用する場合は,以下です.

```Powershell
gcm java
```

gcmは,Get-Commandのエイリアスです.
-->

## Step 2a ただ実行する.

```bash
java -jar hondaboard-v1.0.0.jar --server.port=80
```

hondaboard-v1.0.0.jarは,ビルド済みバイナリーへのパスです.

ビルド済みバイナリーは,Step1aの手順を実行した場合は通常,hondaboardのディレクトリ直下のbuild直下のlibs以下にjarファイルとして作成されます.

## Step 3 hondaboardにアクセスする.

http://サーバーIPアドレス

にブラウザからアクセス出来ることを確認します.

アクセス出来ない場合,サーバーのファイアウォールにhttp(80)ポートへのアクセス許可やhondaboardのサービスの状態を確認してください.