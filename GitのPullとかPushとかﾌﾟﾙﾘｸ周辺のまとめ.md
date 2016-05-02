# GithubであるプロジェクトをForkしてからPull Requestをするまでの流れ
http://www.machu.jp/diary/20100703.html#p01
## Fork する

GithubでForkしたいプロジェクトまで行って、右上にあるForkボタンを押します。今回、 https://github.com/apache/incubator-cordova-docs をForkしたので、私のGithubアカウントkeiko713上では https://github.com/keiko713/incubator-cordova-docs というリポジトリが作成されます。

## 自分のPCにcloneする

ターミナルでcloneしたいフォルダまで行って実行（そのフォルダ内にincubator-cordova-docsという名前のフォルダが作成されます）

git clone  https://github.com/keiko713/incubator-cordova-docs.git

## branchを作る（新規ブランチ作成とそのブランチへの切りかえ）

cd incubator-cordova-docs

git checkout -b [your_branch_name]

＞＞＞git checkout コマンドに -b オプションを付けることでブランチの名前を付けることができる

## ファイルを編集する

## commit する

新規に作成したファイルの場合はgit addするのを忘れずに

git commit -am 'Translate files related to hoge'

## pushする

git push origin [your_branch_name]

注意深く読んでいた人は気がついたかもしれないけど、 git push で GitHub へ反映するときに origin と master という2つの引数を指定している。

**$ git push origin master**

git push の書式は以下の通り。

**$ git push <リモートリポジトリ名> <ブランチ名>**

つまり、先ほどのコマンドは origin というリポジトリに master というブランチを push してね、という命令になる。 Subversion はリポジトリが1つなのでわざわざリモートリポジトリ名を指定する必要はないけど、 Git は複数のリポジトリと連携するためにリモートリポジトリ名を指定する必要がある。

origin というのは、複製元リポジトリ (今回は git@github.com:machu/test.git) の別名。 git では clone コマンドでリポジトリを複製したときに、自動的に複製元のリモートリポジトリ名に origin という別名が付けられる。 そのため、以下のようにリポジトリ名をそのまま書いても、同じ意味になる。

**$ git push git@github.com:machu/test.git master**

master は git でのデフォルトのブランチ名。

# リモートリポジトリ (GitHub) からの取得 (git pull)

GitHub への反映には git push を使ったけど、逆に GitHub から最新のコミットを取得するには git pull を使う。2台以上のマシンで開発する場合は、 git pull で GitHub から最新のコミットを取得し、ローカルで修正し、 git push で GitHub へ反映するというフローになる。

`$ git pull`

`remote: Counting objects: 3, done.`

`remote: Total 3 (delta 0), reused 0 (delta 0)`

`Unpacking objects: 100% (3/3), done.`

`From github.com:machu/test`

 `+ db57cb3...a68e87c master     -> origin/master  (forced update)`

`Auto-merging a`

`Merge made by recursive.`

`ローカルとリモートで別々に修正していると、自動的にファイルがマージされる。`

# git でのブランチとリポジトリ

ところで、 git pull の時は git pull origin master と指定していなかった。 実は git push origin master も、2回目からは git push とだけ指定すればいい。 git push で引数を省略すると、ローカルリポジトリとリモートリポジトリの両方にあるブランチを対象に push を実行する。 最初の git push でリポジトリとブランチ名を明記したのは、最初はリモートのリポジトリに1つもブランチが存在しないから。 1回目の push で GitHub 上にも master ブランチが作られるので、 2回目以降はブランチ名を指定しなくてOKになる。

# Fork元リポジトリの最新を取得しlocalのmasterを更新

## # branchをmasterに変更
git checkout master
## # upstreamからpullして最新を取得
git pull upstream master
## # localのmasterをoriginにpush（オプション）
git push origin master
# branchをrebase

## # branchを作成したbranchに変更
git checkout [your_branch_name]
## # branchをrebase
git rebase master
# branchをoriginにpush

git push -f origin [your_branch_name]
# Pull Requestを作成

GithubでForkした自分のリポジトリ (https://github.com/keiko713/incubator-cordova-docs) に行き、左側にあるボタンよりbranchを[your_branch_name]に切り替えます。右上にあるPull Requestボタンを押して、Pull Requestを送信します。