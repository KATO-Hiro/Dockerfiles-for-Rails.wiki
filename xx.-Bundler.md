# Bundler

+ gemをGemfileで管理

## コマンド

```
$ bundle install # 実行にはしばらく時間がかかるかもしれない．先にbundle updateを要求されるケースもある
$ bundle update
```

## Gemfileのバージョン指定

```Gemfile:
gem 'uglifier', '>= 1.3.0' # 1.3.0以上の最新版がインストールされる
gem 'coffee-rails', '~> 4.0.0' # マイナーバージョンの部分に相当するアップデート済みのgem (例: 4.0.0から4.0.1) をインストール
```