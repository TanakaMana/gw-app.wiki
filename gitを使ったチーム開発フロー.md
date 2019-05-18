※以下は私が普段やっているやり方で、大きく通常とはずれてはいないと思うけどベストではないかもです

アプリケーションのディレクトリに移動

## リモートのmasterをpullしてきてローカルのmasterを最新にする
`git branch`
->master
`git pull origin master`

## 作業用ブランチを作成して移動
`git checkout add-user-function`
`git branch`
->add-user-function

## 差分をaddしてcommit
### 差分のあるファイルを確認
git status

### 1commitに含めたいファイルをadd
`git add ファイル名`（空白を挟んで複数ファイルをadd可能）
### 全部のファイルをaddしたい場合
`git add .`

### commitメッセージを書く
`git commit`

エディターが起動されます。<br>
`i`と入力で編集モードに切り替わる

1行目に何をしたか<br>
空行をいれて<br>
3行目になぜそうしたか<br>
を書きます

編集が終わったら<br>
`:wq`で保存され、commit完了

commitをやめたいときは
`:q!`で保存せずに終了

## 作業ブランチをリモートにpush
git branch
->add-user-function

複数人で開発するときは、自分が作業している間にリモートの最新masterに更新が加わっている可能性があるため、自分のブランチをpushする前に最新masterの差分を取り込みます。<br>
`git pull origin master`

`git push origin add-user-function`

## 以降はこちらを見てね！
https://ics.media/entry/14449/

## Herokuにログインする
heroku login --interactive