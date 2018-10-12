# 公開環境

https://sleepy-spire-75249.herokuapp.com

## 管理者ユーザー
admin@silverion.com
pass: ライン等で共有

## 本番環境の覚え書き
（試していないですが・・）

1. heroku上のリモートリポジトリからクローンする
  * `heroku git:clone https://git.heroku.com/skillconnect.git`
２． heroku CLI をインストール (https://devcenter.heroku.com/articles/heroku-cli)
3. ローカル環境でコンソールを開き、インストールディレクトリ(1のクローンディレクトリ）に移動後 heroku loginを行う（移動前でもいいけど）
４． 1をクローンしたインストールディレクトリにて、 `heroku run bash`の実施


# 開発環境

* ruby 2.3.5
* Ruby on Rails 5.2
* Database : Postgresql 10.4

## その他の主なフレームワーク(開発にあって知識が必要となるもの）

* bootstrap
* sass
* haml
* jquery

