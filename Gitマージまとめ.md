# マージ方法
### （http://qiita.com/LOUIS_rui/items/8e66f6f8f1a536830081）

マージするにはマージされる（他ブランチのコードを取り込む）側のブランチをチェックアウトして、
マージ対象（他のブランチにコードを取り込まれる）ブランチを指定して実行。
マージする時には余計なトラブルを避ける為に、未コミットのものがある状態でのマージは避ける。

git checkout ${マージされる側}

git merge ${マージ対象ブランチ}

## git show-branch

### 全体の構成
* 最初の何行かはブランチやタグの最新情報が表示
* 残りはブランチが分岐してから現在までの記録
### それぞれの意味
* 行頭の * は現在自分が居るブランチ。たとえば一文字目に * があると、一つ目のブランチ、上の例では bui-test に属しているという意味。
* 行頭の ! はその他の最新(HEAD)
* 行頭の + はその行が属するブランチ。
* 行頭の - はその文字があるブランチでマージが行われた事。上の例では最終行に三つ - があるので、三つのブランチ(とタグ)がそこでマージされている。
* 行頭の [] の中身は short name。SHA1 の代わりにコミット(記録) を指定するのに使う。
* 行の残りはコミットログ。

### HEAD
「Git では、HEAD はあなたが作業しているローカルブランチへのポインタとなります。」である。
git checkoutによってHEADを移動させることができる。

（https://git-scm.com/book/ja/v1/Git-%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E6%A9%9F%E8%83%BD-%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%A8%E3%81%AF）参照

# 競合のあるマージ

例としてmasterにファイルhello.txtを用意し、topicブランチ作成後hello.txtに両ブランチで文言を追加し、masterにマージして競合を発生させる。

***
$ echo "hello from master" > hello.txt

$ git add hello.txt 

$ git commit -m "hello from master"

$ git checkout -b topic

#topicブランチで編集

$ echo "hello from topic" >> hello.txt 

$ git commit -am "hello from topic"

$ git checkout - 

#masterブランチでも編集

$ echo "hello from master" >> hello.txt  

$ git commit -am "hello from master again"

#同じファイルに対して、マージする、される側両方で編集していることを確認

$ git show-branch

* [master] hello from master again

 ! [topic] hello from topic

--

*  [master] hello from master again

 + [topic] hello from topic

*+ [master^] hello from master

$ git merge topic

Auto-merging hello.txt

CONFLICT (content): Merge conflict in hello.txt

Automatic merge failed; fix conflicts and then commit the result.

#競合した

$ cat hello.txt 

hello from master

<<<<<<< HEAD

hello from master

=======

hello from topic

>>>>>>> topic

***

topicでもmasterでも編集したファイルを、masterブランチにいる状態からtopicをマージしようとした場合、以上のように衝突が発生する。
ファイルの中にHEADとかtopicとか書き込まれてしまう。この場合のHEADはmasterに対するポインタのことらしい。

競合後、git diffをとると++<<<<<<< HEADのように+が二重でかかっている。（場合によってはもっと増えることもある）左側がHEAD(マージされる側)に対するdiffで右側がtopic(取り込まれる側)に対してつけられたものなので注意。ちなみに、マージされる側の参照はMERGE_HEADで、マージ後に参照可能。

## git diffとは
まだ index に add していないモノを表示

**git diff**

index と working tree の差分を表示するコマンド。
indexとは、git addした内容を保持するところ。working treeは、自分たちがローカルで実際に編集しているファイルたちのこと。ワーキングコピーとも呼ぶみたいである。

つまりは、gitは基本的に以下のような動作をしている。

***

indexは、コミットを永遠に記録するリポジトリと、ワーキングコピーとの間にある緩衝地帯であると考えると理解しやすいと思います。
* リポジトリに格納された「最新のコミット」
* stageした内容を保持する「index」
* ユーザが通常のファイルとして編集する「ワーキングコピー」
の関係を図示すると、checkout直後は

「(リポジトリに格納された)最新のコミット」＝「index」＝「ワーキングコピー」

となっています。ワーキングコピーを編集すると

「最新のコミット」＝「index」≠「ワーキングコピー」

となりますね。次にaddの操作をを図示すると、

「最新のコミット」＝「index」←(git add)←「ワーキングコピー」

であり、その結果、

「最新のコミット」≠「index」＝「ワーキングコピー」

となります。
なお、「index」の内容を「最新のコミット」として反映するリポジトリに反映するコマンドはgit commitです。
commitの操作を図示すると、

「最新のコミット」←(git commit)←「index」＝「ワーキングコピー」

であり、その結果

「最新のコミット」＝「index」＝「ワーキングコピー」

となります。

このstage機構を利用することで「ひとつのコミットには主題となる変更とは無関係な変更を含めない」というポリシーを実現しやすくなります。
例えば「あー、調子に乗って途中で別のバグも修正しちゃったけど、まぁいいかcommitしたれ」と、複数の意味を持った変更を、ひとつのチェンジセットとしてcommitしてしまった経験がないでしょうか？

***

## 次の commit で反映される変更を表示

**git diff --cached**

index と HEAD の差分を表示するコマンド。
commit 直前によく実行する。

## 競合がどこにあるかをチェックする場合は、git statusかgit ls-files -uを行う。

$ git status

On branch master

You have unmerged paths.

  (fix conflicts and run "git commit")

Unmerged paths:

  (use "git add <file>..." to mark resolution)

    both modified:      hello.txt

no changes added to commit (use "git add" and/or "git commit -a")

# 競合解決

通常であれば、競合したファイルを編集後、ステージ(git add)してcommitすれば良い。（マージマーカなどが残った状態でもこの手順でgitには競合を解決したとして、commit可能になるので注意。

# マージ中断

マージ後（ただし、マージ完了をコミットしていない状態で）マージ前の状態に戻したい場合は

$ git reset --hard HEAD

マージ後（マージ完了をコミットした状態で）マージ前に戻したい時は以下のようにする

$ git reset --hard ORIG_HEAD