http://blog.t-lab.cs.teu.ac.jp/2013/12/git-commit-amaddfixdel-git.html　より

# GIT FETCH
リモートリポジトリの変更を取り込むのに，

git pull
or
git pull origin master
等としていませんか？

実はgit-pullサブコマンドは，2つのサブコマンドを実行しています．1つ目はgit-fetch，2つ目はgit-mergeです．

git-fetchは，リモートリポジトリに適用された変更を，ローカルリポジトリに取得するためのサブコマンドです．

git fetch
と引数なしで実行することにより，リモートリポジトリ<origin>から，すべてのブランチの最新状態を取得できます．リモートリポジトリにおけるmasterブランチは，ローカルリポジトリではremotes/origin/master等として表されます．ローカルリポジトリでこれらのブランチをcheckoutすることで，Webインターフェース等を用いることなくリモートブランチの状態を参照できます．

git fetch
# Omitted output
git branch -a
* master
  remotes/origin/master
git checkout origin/master
fetchした内容は，git-pullを実行するまでローカルリポジトリのブランチには反映されないので，安心して実行できます．リモートリポジトリの状態を把握しておくために，定期的にgit-fetchを実行する癖をつけましょう．他のgitコマンドと一緒に使いこなすことで，Webインターフェースに頼らなくても作業ができるようになります．