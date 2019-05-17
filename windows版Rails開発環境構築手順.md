## 前提知識
Linuxコマンド<br>
`網がかったコマンド`はGitBash上で実行

## 仮想開発環境の構築に必要なソフトウェアダウンロード
### virtualboxをダウンロードしてインストール        
http://download.virtualbox.org/virtualbox/5.1.30/VirtualBox-5.1.30-118389-Win.exe
### vagrantをダウンロードしてインストール
https://releases.hashicorp.com/vagrant/2.2.4/vagrant_2.2.4_x86_64.rpm
### git for windowsが入っていなければダウンロードしてインストール
https://git-for-windows.github.io/

## 仮想環境の構築
### GitBashの起動
### 作業ディレクトリの作成
`mkdir dev`<br>
`cd dev`<br>
`mkdir vagrant`<br>

### 環境構築用ファイルの設置
以下ファイルをダウンロード<br>
https://www.dropbox.com/s/6c754fnudwosigt/package.box?dl=0_
https://www.dropbox.com/s/bg8j8ctx7q8u3g6/Vagrantfile?dl=0<br>
エクスプローラーでvagrantディレクトリを開き、ダウンロードディレクトリから上記ファイルを移動させる

`cd dev/vagrant`
`vagrant box add CentOS6.5 ./package.box`

## 仮想環境の起動
`vagrant up`

## 仮想環境へ接続
`vagrant ssh`

## vagrantディレクトリに移動
`cd /vagrant`

## Railsの環境構築
vagrant sshした状態の/vagrantディレクトリで以下コマンドを実行
### Rubyのバージョン管理をしてくれるrbenvをインストール
`git clone https://github.com/sstephenson/rbenv.git ~/.rbenv`<br>
`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`<br>
`echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`<br>
`source ~/.bash_profile`<br>
`rbenv --version`でバージョン情報が返ってくることを確認

## 開発アプリケーションのダウンロード
vagrant sshした状態の/vagrantディレクトリで以下コマンドを実行<br>
`git clone https://github.com/TanakaMana/gw-app.git`<br>
`cd gw-app`

## 開発アプリケーションのセットアップ
`rbenv install 2.5.3`<br>
`rbenv rehash`<br>
`ruby -v`で2.5.3になっていることを確認<br>
`gem install bundler`<br>
`bundle install`(Railsのライブラリ群をインストール)<br>
`rails db:create`(DBを作る)<br>
`rails db:migrate`(DB定義ファイルに沿ってテーブルを作成)<br>
`rails s`(windowsの場合は「rails -b 0.0.0.0」)(サーバを起動)

※Nodeのバージョンが古いエラーが起こる場合は以下記事を参考に解決
https://blog.kobalab.net/entry/20170910/1505010764