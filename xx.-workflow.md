# Webアプリ作成手順
## フレームワークに依存しない項目
+ Model（DBのテーブル）の設計

## Railsに関する主要コマンドや慣習
+ データモデルとWebインターフェイスを組み合わせることで，リソースとなる
+ scaffoldジェネレーターによるリソースの作成

```
# 慣習で，モデルは「単数形」，リソースやコントローラは「複数形」
# idパラメータはRailsによるって自動で付与されるため不要
$ rails g scaffold ModelName attr1:datatype1 attr2:datatype2 ... 
$ rails g scaffold User name:string email:string

# DBをmigrate
# 単にデータベースを更新し、usersデータモデルを作成
$ rails db:migrate
```