# 公開環境

https://skillconnect.herokuapp.com

## 管理者ユーザー
admin@silverion.com
pass: ライン等で共有

## プロジェクト管理ツール

zenhub

chrome://extensions/?id=ogcgkffhplmphkaahpmffcafajaocjbd


## 動作環境

* https://dashboard.heroku.com/apps/skillconnect/access

サイトからコンソールに接続出来ますが、heroku CLIをインストールすると consoleから接続してサーバーのログとか railsコマンドを実行出来る

1. heroku.comでアカウントを作った上で、collaboratorを追加する。
2. heroku CLIをインストールする (https://devcenter.heroku.com/categories/command-line)
3. コンソールで、`heroku login` を実行して、ログインする
4. herokuのappが見えることを確認する `heroku apps` => appの一覧が見えるので、skillconnectというappが表示されることを確認
5. skillconnectリポジトリをクローン `heroku git:clone -a skillconnect`
6. skillconnectディレクトができている事を確認し、 `cd skillconnect`
7. `heroku apps:info` により skillconnectにデフォルトでつながることを確認する
8. `heroku run bash`　でssh接続が確認出来る

### databaseのリストア
コマンド `rails db:reset` が使えないので

`$ heroku pg:reset DATABASE' を使う

# 開発環境

* ruby 2.3.5
* Ruby on Rails 5.2
* Database : Postgresql 10.4

## その他の主なフレームワーク(開発にあって知識が必要となるもの）

* bootstrap
* sass
* haml
* jquery

