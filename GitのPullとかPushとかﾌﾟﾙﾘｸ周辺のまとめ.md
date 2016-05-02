# GithubであるプロジェクトをForkしてからPull Requestをするまでの流れ
## Fork する

GithubでForkしたいプロジェクトまで行って、右上にあるForkボタンを押します。今回、 https://github.com/apache/incubator-cordova-docs をForkしたので、私のGithubアカウントkeiko713上では https://github.com/keiko713/incubator-cordova-docs というリポジトリが作成されます。

## 自分のPCにcloneする

ターミナルでcloneしたいフォルダまで行って実行（そのフォルダ内にincubator-cordova-docsという名前のフォルダが作成されます）

git clone  https://github.com/keiko713/incubator-cordova-docs.git

## branchを作る（新規ブランチ作成とそのブランチへの切りかえ）

cd incubator-cordova-docs

git checkout -b [your_branch_name]

## ファイルを編集する

## commit する

新規に作成したファイルの場合はgit addするのを忘れずに

git commit -am 'Translate files related to hoge'

## pushする

git push origin [your_branch_name]