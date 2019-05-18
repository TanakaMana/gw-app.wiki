## Herokuとは
Herokuは他のサーバーと比べて非常に簡単にアプリをアップロードする事ができます。<br>
本来であれば以下の手順を踏まなければアプリをアップロードする事はできませんでした。

* サーバー用PCやルータなどのハードウェアを購入
* インターネットに接続し、ファイアウォールを設定
* OSをインストール
* データベースをセットアップ
* Rubyなどのアプリケーション実行環境をセットアップ
このように、用意するだけで非常に時間と費用が掛かってしまいます。

Herokuはこれらの複雑な設定を最初からセットしてくれているので、簡単にアプリをアップロードする事ができます。

## Herokuの準備
Herokuを利用する為にはアカウントの登録が必要です。
Herokuのユーザー登録画面からアカウントを作成しましょう。
https://signup.heroku.com/identity

## クレジットカードを登録しましょう
Herokuは基本的に無料で利用が可能ですが、使用するデータベースの設定がデフォルトでPostgreSQLというデータベースになっています。

しかし、これまでのカリキュラムではMySQLを使用してきたので、データベースはMySQLを使用したいですよね。

HerokuでMySQLを使用する為にはクレジットカードの登録が必須となっているので、アカウント管理ページのBillingからカード情報を登録しましょう。
https://dashboard.heroku.com/account/billing

## Heroku Toolbeltをインストールする
基本的にHerokuのコントロールはコマンドラインから行うのですが、Heroku Toolbeltをインストールする事によって、その為のHeroku専用コマンドが使えるようになります。
こちらの作業はGitBush上で行ってください<br>
まずはHerokuでデプロイしたアプリケーションのディレクトリに移動します。

`sudo yum install -y wget`<br>

`wget -qO- https://toolbelt.heroku.com/install.sh | sh`<br>
`echo 'PATH="/usr/local/heroku/bin:$PATH"' >> ~/.profile`<br>
`echo 'source ~/.profile' >> ~/.bash_profile`<br>
`source ~/.profile`

これで、Heroku Toolbeltのインストールは完了です。

## Herokuにログインする
`heroku login --interactive`

メールアドレスとパスワードを入力してログイン

## Herokuにデプロイする
`git push heroku master`

db情報に変更がある場合は
`heroku run rake db:migrate`

アプリを開く<br>
`heroku open`

エラーが起こっている時にログを見る<br>
`heroku logs --tail`

## heroku上のデータベースへの接続方法
https://qiita.com/akiko-pusu/items/305e291465d6aac04bf3