# Git tutorial

Gitの基本的なコマンドについて記載する。
難しくはないのだが、Gitを使わない期間にいつの間にか忘れてしまうのでまとめておく。

## Basic Commnad

|コマンド|意味|
| --- | ----|
|git add -A|全てgit全ての変更対象にする|
|git mv 元 先|元から先にファイル名を変更する|


## よく忘れるもの

- リモートリポジトリのaliasの設定方法

- git checkout

git push _リモートリポジトリ_ _ローカルブランチ:リモートブランチ_


git push orign master

- warning: push.default is unset...
git config --global push.default matching
とすれば既存の設定と同じ状態が保てる．
参考:http://qiita.com/yaotti/items/a8e9f5de8dcca81d3214
