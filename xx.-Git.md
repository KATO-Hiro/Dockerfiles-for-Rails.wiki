# Git

## コマンド一覧
```
# レポジトリの初期化
$ git init

# プロジェクトのファイルをリポジトリに追加
$ git add -A

# ステージング状況（一時的な状態）を確認
$ git status

# 変更をリポジトリに反映
$ git commit -m "Initialize repository"

+ コミットメッセージは，現在形かつ命令形で記述（日本語の場合は体言止め）

# コミットメッセージの履歴を参照（ある程度長い場合は，qキーで終了）
$ git log

# 削除前の状態に戻す
git checkout -f

# ブランチを作成して移動
$ git checkout -b branch_name

# ブランチ一覧
$ git branch

# masterブランチに移動
$ git checkout master

# masterブランチにトピックbranchをmerge
$ git merge branch_name

# リモートブランチに変更を反映
$ git push
```

## 参考資料
>[Learn Enough Git to Be Dangerous](https://www.learnenough.com/git-tutorial/getting_started)

>[Pro Git](https://git-scm.com/book/ja/v2)