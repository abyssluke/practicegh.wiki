# muskabot
ムスカBotのソースコードを公開します。

ライセンスはMIT Licenseとします(twitterOAuthがMITなので合わせたとか言えない…)。

公開してはマズイ箇所(OAuthのトークンやシークレットなど)があるためオリジナルとは若干異なります。予めご了承ください。

## 各ファイルについて

### メインファイル
* launchex.php
    * ほぼ一定時間おきにbombtter_rawのタイムラインを読みに行き、最近爆発したものに対して何かtweetする。
    * 「ほぼ一定時間おき」なのはいわゆるWebCRONなため。
    * たまに適当なことをtweetすることもある。
* launchreply.php
    * mentionsを読みに行き、自分宛にreplyが来ていた場合パターンに応じてreply返しをする。
    * バルスだけはmentionでも反応する。
    * 管理者の特定replyにより動作を開始・停止させることができる。
* launchjust.php
    * 毎時00分にCRONで呼び出されるスクリプト。時報をtweetする。
    * 日をまたいだ場合、月日・曜日によっては特別tweetとなる場合がある。
    * 特定のアニメの放送開始・終了時なども特別なtweetとなる場合がある。
* launchhf.php
    * 毎時30分にCRONで呼び出されるスクリプト。内容はlaunchjust.phpとほぼ同一。
    * たまにプロフィールの場所を変更する。

### サブファイル
* launchex.DoFilter.inc.php
    * launchex.phpで利用するもの。特定単語の退避・復元処理、一人称置換、検閲処理などを行う。
* ReplyPattern.php
    * launchreply.phpで利用するもの。このファイルに定義されたパターンやユーザーに一致した場合、指定されたreplyを行う。
* muska-core/callback.php
    * トークンを取得するために使った簡単なスクリプト。

### ライブラリ類
以下のライブラリ類の作者についてはAUTHOR.md参照。

* muska-core/twitterOAuth.php,OAuth.php
    * twitterにOAuthでアクセスするためのライブラリ。
* MutexFile.php
    * Mutexをファイルで実現するライブラリ。

# Authors

## twitterOAuth
> Copyright (c) 2009 Abraham Williams - http://abrah.am - abraham@abrah.am

[https://github.com/abraham/twitteroauth](https://github.com/abraham/twitteroauth)

## MutexFile
[ファイルロックを使った Mutex というか排他処理というか。 - 大カフェイン](http://d.hatena.ne.jp/hope-echoes/20080426/1209141189)
