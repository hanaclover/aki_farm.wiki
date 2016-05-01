<h1>
<span id="init" class="fragment"></span><a href="#init"><i class="fa fa-link"></i></a>init</h1>

<p><code>$ git init</code><br>
ディレクトリにリポジトリを作成.</p>

<p><code>$ git init --bare</code><br>
ベアリポジトリの作成</p>

<p><code>$ git init --shared</code><br>
グループ書き込み権限を有効にする.</p>

<h1>
<span id="add" class="fragment"></span><a href="#add"><i class="fa fa-link"></i></a>add</h1>

<p><code>$ git add [filename]</code><br>
ファイルやディレクトリをインデックスに登録.</p>

<p><code>$ git add -A</code><br>
すべての変更を含むワークツリーの内容をインデックスに追加.</p>

<p><code>$ git add -u</code><br>
以前コミットしたことがあるファイルだけインデックスに追加.</p>

<h1>
<span id="commit" class="fragment"></span><a href="#commit"><i class="fa fa-link"></i></a>commit</h1>

<p><code>$ git commit</code><br>
インデックスに追加されたファイルをコミットする.</p>

<p><code>$ git commit -m “[comment]”</code><br>
コミットメッセージを同時に指定.</p>

<p><code>$ git commit -a</code><br>
変更されたファイル(新規を除く)をインデックスに追加し,コミットする.</p>

<p><code>$ git commit --amend</code><br>
直前のコミットを修正する.</p>

<h1>
<span id="status" class="fragment"></span><a href="#status"><i class="fa fa-link"></i></a>status</h1>

<p><code>$ git status</code><br>
前回のコミットと比較してどのファイルが変更されたかを表示.</p>

<h1>
<span id="log" class="fragment"></span><a href="#log"><i class="fa fa-link"></i></a>log</h1>

<p><code>$ git log</code><br>
コミットログを参照する.</p>

<p><code>$ git log --oneline</code><br>
コミットログの先頭７桁のコミットIDを表示する.</p>

<p><code>$ git log --decorate</code><br>
コミットログのHEADの位置を明示する.</p>

<p><code>$ git log --graph</code><br>
コミットログを縦グラフで表示する.</p>

<p><code>$ git log --grep [filter]</code><br>
指定した文字がコミットログに含まれるコミットを表示する.</p>

<h1>
<span id="diff" class="fragment"></span><a href="#diff"><i class="fa fa-link"></i></a>diff</h1>

<p><code>$ git diff</code><br>
インデックスとワーキングツリーの差異を表示.<br>
<code>$ git diff --cache</code><br>
HEADとインデックスの差分を表示.<br>
<code>$ git diff [commit id 1] [commit id 2]</code><br>
コミット間の差異を表示する.</p>

<h1>
<span id="checkout" class="fragment"></span><a href="#checkout"><i class="fa fa-link"></i></a>checkout</h1>

<p><code>$ git checkout [commit id] [filename]</code><br>
コミットされた過去のファイルを復元する.</p>

<p><code>$ git checkout [branch]</code><br>
ブランチを変更する.</p>

<p><code>$ git checkout --ours [filename]</code><br>
マージでコンフリクトしたときに情報を指定してファイル内容を採用する.</p>

<p><code>$ git checkout --theirs [filename]</code><br>
マージでコンフリクトしたときに下方を指定してファイル内容を採用する.</p>

<h1>
<span id="show" class="fragment"></span><a href="#show"><i class="fa fa-link"></i></a>show</h1>

<p><code>$ git show</code><br>
最新のコミット内容を表示.</p>

<p><code>$ git show [tagname]</code><br>
タグを指定してコミット内容を表示.</p>

<h1>
<span id="reset" class="fragment"></span><a href="#reset"><i class="fa fa-link"></i></a>reset</h1>

<p><code>$ git reset [commit id]</code><br>
インデックスを現在のHEADの状態にする.</p>

<p><code>$ git reset HEAD [filename]</code><br>
インデックスからファイルをアンステージする.</p>

<p><code>$ git reset --hard [commit id]</code><br>
ワークツリーを含めたすべてをコミットIDの状態に戻す.</p>

<p><code>$ git reset --hard HEAD@{[number]}</code><br>
git reflogで確認した番号の状態に戻す.</p>

<p><code>$ git reset --hard ORIG_HEAD</code><br>
直前の状態に戻す.</p>

<h1>
<span id="rm" class="fragment"></span><a href="#rm"><i class="fa fa-link"></i></a>rm</h1>

<p><code>$ git rm [filename]</code><br>
ワークツリーとインデックスからファイルを削除.</p>

<p><code>$ git rm --cache [filename]</code><br>
インデックスのファイルを削除.</p>

<h1>
<span id="mv" class="fragment"></span><a href="#mv"><i class="fa fa-link"></i></a>mv</h1>

<p><code>$ git mv [filename 1] [filename 2]</code><br>
ファイル名を変更(インデックスとワークツリーに同ファイル存在時)</p>

<h1>
<span id="revert" class="fragment"></span><a href="#revert"><i class="fa fa-link"></i></a>revert</h1>

<p><code>$ git revert [commit id]</code><br>
コミットIDのコミットを取り消す.</p>

<h1>
<span id="rebase" class="fragment"></span><a href="#rebase"><i class="fa fa-link"></i></a>rebase</h1>

<p><code>$ git rebase -i [commit id]</code><br>
コミットIDから古い順にコミットが表示され,コミットの行を消すとコミットの取り消し,先頭のpickをほかのものに置き換えるとコミットメッセージなどの編集が可能になる.</p>

<p><code>$ git rebase --abort</code><br>
直前のgit rebaseの編集を中止する.</p>

<p><code>$ git rebase --continue</code><br>
git rebaseの変更を適応する.</p>

<h1>
<span id="clone" class="fragment"></span><a href="#clone"><i class="fa fa-link"></i></a>clone</h1>

<p><code>$ git clone [repository PATH] [new repository PATH]</code><br>
リポジトリをコピーする.</p>

<h1>
<span id="push" class="fragment"></span><a href="#push"><i class="fa fa-link"></i></a>push</h1>

<p><code>$ git push [remote repository PATH] [branch]</code><br>
リモートリポジトリに変更を書き込む.</p>

<p><code>$ git push [remote repository] --tags</code><br>
リモートリポジトリにすべてのタグをアップロードする.</p>

<p><code>$ git push [remote repository] [tagname]</code><br>
リモートリポジトリに指定したタグをアップロードする.</p>

<p><code>$ git push [remote repository] :[branch or tagname]</code><br>
指定したブランチ,もしくはタグをリモートリポジトリから削除する.</p>

<h1>
<span id="pull" class="fragment"></span><a href="#pull"><i class="fa fa-link"></i></a>pull</h1>

<p><code>$ git pull [remote repository PATH] [branch]</code><br>
リモートリポジトリの変更を取り込む.</p>

<h1>
<span id="remote" class="fragment"></span><a href="#remote"><i class="fa fa-link"></i></a>remote</h1>

<p><code>$ git remote</code><br>
リモートリポジトリの一覧表示</p>

<p><code>$ git remote add [username] [remote repository PATH]</code><br>
名前とリモートリポジトリを関連付けする(リモートリポジトリの追加).</p>

<p><code>$ git remote rename [remoterepository] [new name]</code><br>
リモートリポジトリの名前を変更する.</p>

<p><code>$ git remote show [remote repository]</code><br>
リモートリポジトリの情報を見る.</p>

<p><code>$ git remote prune [remote repository]</code><br>
リモートリポジトリで排除されたブランチをローカルからも削除する.</p>

<h1>
<span id="fetch" class="fragment"></span><a href="#fetch"><i class="fa fa-link"></i></a>fetch</h1>

<p><code>$ git fetch [remote repository]</code><br>
リモートリポジトリの最新情報を追加する.</p>

<p><code>$ git fetch --prune</code><br>
リモートリポジトリの削除情報をローカルに更新する.</p>

<h1>
<span id="branch" class="fragment"></span><a href="#branch"><i class="fa fa-link"></i></a>branch</h1>

<p><code>$ git branch &amp;[new branch]</code><br>
現在のブランチの確認.&amp;新しいブランチを作成する.</p>

<p><code>$ git branch -a</code><br>
すべてのブランチを確認する.</p>

<p><code>$ git branch -r</code><br>
リモートブランチを確認する.</p>

<p><code>$ git branch -d [branch]</code><br>
ブランチを削除する.</p>

<p><code>$ git branch -m [branch] [new branchname]</code><br>
ブランチの名前を変更する.</p>

<p><code>$ git branch --set-upstream [my branch] [other branch]</code><br>
他のユーザーのブランチと自分のブランチを関連付ける.</p>

<h1>
<span id="merge" class="fragment"></span><a href="#merge"><i class="fa fa-link"></i></a>merge</h1>

<p><code>$ git merge [branch]</code><br>
現在のブランチをほかのブランチとマージする.</p>

<h1>
<span id="tag" class="fragment"></span><a href="#tag"><i class="fa fa-link"></i></a>tag</h1>

<p><code>$ git tag</code><br>
タグの一覧を表示.</p>

<p><code>$ git tag -n[number]@</code><br>
タグとそのメッセージ[行数指定]の一覧を表示する(行数指定なしの場合１行).</p>

<p><code>$ git tag -l [filter]</code><br>
タグを,フィルターをかけて表示する.</p>

<p><code>$ git tag [tagname]</code><br>
現在のコミットIDにタグを関連付けする.</p>

<p><code>$ git tag [tagname] [commit id]</code><br>
コミットIDを指定してタグを関連付けする.</p>

<p><code>$ git tag -a [tagname]</code><br>
現在のコミットIDにメッセージ付きのタグを関連付けする.</p>

<p><code>$ git tag -d [tagname]</code><br>
指定したタグを削除する.</p>

<h1>
<span id="stash" class="fragment"></span><a href="#stash"><i class="fa fa-link"></i></a>stash</h1>

<p><code>$ git stash</code><br>
現在の状態を保存する.</p>

<p><code>$ git stash save “[message]”</code><br>
メッセージ付きで現在の状態を保存する.</p>

<p><code>$ git stash list</code><br>
保存した状態の一覧を表示する.</p>

<p><code>$ git stash pop</code><br>
最新の保存状態を復元する.</p>

<p><code>$ git stash pop stash@{[numbar]}</code><br>
番号を指定して保存状態を復元する.</p>

<p><code>$ git stash apply</code><br>
保存状態をリストに残したまま最新の保存状態を復元する.</p>

<p><code>$ git stash apply stash@{[number]}</code><br>
保存状態をリストに残したまま指定した番号の保存状態を復元する.</p>

<p><code>$ git stash drop stash@{[number]}</code><br>
保存状態を削除する.</p>

<p><code>$ git stash clear</code><br>
保存状態をすべて削除する.</p>

<h1>
<span id="reflog" class="fragment"></span><a href="#reflog"><i class="fa fa-link"></i></a>reflog</h1>

<p><code>$ git reflog</code><br>
過去にHEADが指していたコミット一覧をを表示する.</p>

<p><code>$ git reflog [branch]</code><br>
ブランチを指定して過去にHEADが指していたコミット一覧を表示する.</p>

<h1>
<span id="cherry-pick" class="fragment"></span><a href="#cherry-pick"><i class="fa fa-link"></i></a>cherry-pick</h1>

<p><code>$ git cherry-pick [commit id]</code><br>
別のブランチのコミットを現在のブランチにコピーする.</p>

<h1>
<span id="config" class="fragment"></span><a href="#config"><i class="fa fa-link"></i></a>config</h1>

<p><code>$ git config -l</code><br>
使用されるリポジトリの設定を表示する.</p>

<p><code>$ git config --global user.name [username]</code><br>
ユーザ名の設定.</p>

<p><code>$ git config --global user.email [email address]</code><br>
メールアドレスの設定.</p>

<p><code>$ git config --global color.ui auto</code><br>
出力結果を色づけする.</p>
<div class="hidden"><form class="js-task-list-update" action="/2m1tsu3/items/6d49374230afab251337" accept-charset="UTF-8" method="post"><input name="utf8" type="hidden" value="&#x2713;" /><input type="hidden" name="_method" value="patch" /><input type="hidden" name="authenticity_token" value="BA6z4IE412SJVrGYzJi3WN9DEz/2mq9bQg1WughyszkZxnU3MHl8M95JrG7/7O7YAWRhtBfzKRO7MJ8MZKooGg==" /><input type="hidden" name="updated_at_confirmation_in_unixtime" id="updated_at_confirmation_in_unixtime" value="1435820094" class="js-task-list-updated-at" /><textarea name="raw_body" id="raw_body" class="js-task-list-field">
基本的なgitコマンドまとめ。
そもそも自分用に作ったものなので見づらいです。



#init
`$ git init`
ディレクトリにリポジトリを作成.

` $ git init --bare`
ベアリポジトリの作成

` $ git init --shared`
グループ書き込み権限を有効にする.

#add
` $ git add [filename]`
ファイルやディレクトリをインデックスに登録.

` $ git add -A`
すべての変更を含むワークツリーの内容をインデックスに追加.

` $ git add -u`
以前コミットしたことがあるファイルだけインデックスに追加.

#commit
` $ git commit`
インデックスに追加されたファイルをコミットする.

` $ git commit -m “[comment]”`
コミットメッセージを同時に指定.

` $ git commit -a`
変更されたファイル(新規を除く)をインデックスに追加し,コミットする.

` $ git commit --amend`
直前のコミットを修正する.

#status
` $ git status`
前回のコミットと比較してどのファイルが変更されたかを表示.


#log
` $ git log`
コミットログを参照する.

` $ git log --oneline`
コミットログの先頭７桁のコミットIDを表示する.

` $ git log --decorate`
コミットログのHEADの位置を明示する.

` $ git log --graph`
コミットログを縦グラフで表示する.

` $ git log --grep [filter]`
指定した文字がコミットログに含まれるコミットを表示する.

#diff
` $ git diff`
インデックスとワーキングツリーの差異を表示.
` $ git diff --cache`
HEADとインデックスの差分を表示.
` $ git diff [commit id 1] [commit id 2]`
コミット間の差異を表示する.

#checkout
` $ git checkout [commit id] [filename]`
コミットされた過去のファイルを復元する.

` $ git checkout [branch]`
ブランチを変更する.

` $ git checkout --ours [filename]`
マージでコンフリクトしたときに情報を指定してファイル内容を採用する.

` $ git checkout --theirs [filename]`
マージでコンフリクトしたときに下方を指定してファイル内容を採用する.

#show
` $ git show`
最新のコミット内容を表示.

` $ git show [tagname]`
タグを指定してコミット内容を表示.

#reset
` $ git reset [commit id]`
インデックスを現在のHEADの状態にする.

` $ git reset HEAD [filename]`
インデックスからファイルをアンステージする.

` $ git reset --hard [commit id]`
ワークツリーを含めたすべてをコミットIDの状態に戻す.

` $ git reset --hard HEAD@{[number]}`
git reflogで確認した番号の状態に戻す.

` $ git reset --hard ORIG_HEAD`
直前の状態に戻す.

#rm
` $ git rm [filename]`
ワークツリーとインデックスからファイルを削除.

` $ git rm --cache [filename]`
インデックスのファイルを削除.

#mv
` $ git mv [filename 1] [filename 2]`
ファイル名を変更(インデックスとワークツリーに同ファイル存在時)

#revert
` $ git revert [commit id]`
コミットIDのコミットを取り消す.

#rebase
` $ git rebase -i [commit id]`
コミットIDから古い順にコミットが表示され,コミットの行を消すとコミットの取り消し,先頭のpickをほかのものに置き換えるとコミットメッセージなどの編集が可能になる.

` $ git rebase --abort`
直前のgit rebaseの編集を中止する.

` $ git rebase --continue`
git rebaseの変更を適応する.

#clone
` $ git clone [repository PATH] [new repository PATH]`
リポジトリをコピーする.

#push
` $ git push [remote repository PATH] [branch]`
リモートリポジトリに変更を書き込む.

` $ git push [remote repository] --tags`
リモートリポジトリにすべてのタグをアップロードする.

` $ git push [remote repository] [tagname]`
リモートリポジトリに指定したタグをアップロードする.

` $ git push [remote repository] :[branch or tagname]`
指定したブランチ,もしくはタグをリモートリポジトリから削除する.

#pull
` $ git pull [remote repository PATH] [branch]`
リモートリポジトリの変更を取り込む.

#remote
` $ git remote`
リモートリポジトリの一覧表示

` $ git remote add [username] [remote repository PATH]`
名前とリモートリポジトリを関連付けする(リモートリポジトリの追加).

` $ git remote rename [remoterepository] [new name]`
リモートリポジトリの名前を変更する.

` $ git remote show [remote repository]`
リモートリポジトリの情報を見る.

` $ git remote prune [remote repository]`
リモートリポジトリで排除されたブランチをローカルからも削除する.

#fetch
` $ git fetch [remote repository]`
リモートリポジトリの最新情報を追加する.

` $ git fetch --prune`
リモートリポジトリの削除情報をローカルに更新する.

#branch
` $ git branch &amp;[new branch]`
現在のブランチの確認.&amp;新しいブランチを作成する.

` $ git branch -a`
すべてのブランチを確認する.

` $ git branch -r`
リモートブランチを確認する.

` $ git branch -d [branch]`
ブランチを削除する.

` $ git branch -m [branch] [new branchname]`
ブランチの名前を変更する.

` $ git branch --set-upstream [my branch] [other branch]`
他のユーザーのブランチと自分のブランチを関連付ける.

#merge
` $ git merge [branch]`
現在のブランチをほかのブランチとマージする.

#tag
` $ git tag`
タグの一覧を表示.

` $ git tag -n[number]@`
タグとそのメッセージ[行数指定]の一覧を表示する(行数指定なしの場合１行).

` $ git tag -l [filter]`
タグを,フィルターをかけて表示する.

` $ git tag [tagname]`
現在のコミットIDにタグを関連付けする.

` $ git tag [tagname] [commit id]`
コミットIDを指定してタグを関連付けする.

` $ git tag -a [tagname]`
現在のコミットIDにメッセージ付きのタグを関連付けする.

` $ git tag -d [tagname]`
指定したタグを削除する.

#stash
` $ git stash`
現在の状態を保存する.

` $ git stash save “[message]”`
メッセージ付きで現在の状態を保存する.

` $ git stash list`
保存した状態の一覧を表示する.

` $ git stash pop`
最新の保存状態を復元する.

` $ git stash pop stash@{[numbar]}`
番号を指定して保存状態を復元する.

` $ git stash apply`
保存状態をリストに残したまま最新の保存状態を復元する.

` $ git stash apply stash@{[number]}`
保存状態をリストに残したまま指定した番号の保存状態を復元する.

` $ git stash drop stash@{[number]}`
保存状態を削除する.

` $ git stash clear`
保存状態をすべて削除する.

#reflog
` $ git reflog`
過去にHEADが指していたコミット一覧をを表示する.

` $ git reflog [branch]`
ブランチを指定して過去にHEADが指していたコミット一覧を表示する.

#cherry-pick
` $ git cherry-pick [commit id]`
別のブランチのコミットを現在のブランチにコピーする.

#基本的なGitコマンドまとめ

#config
` $ git config -l`
使用されるリポジトリの設定を表示する.

` $ git config --global user.name [username]`
ユーザ名の設定.

` $ git config --global user.email [email address]`
メールアドレスの設定.

` $ git config --global color.ui auto`
出力結果を色づけする.
</textarea>

#※参照元 
基本的なGitコマンドまとめ <a href="http://qiita.com/2m1tsu3/items/6d49374230afab251337">http://qiita.com/2m1tsu3/items/6d49374230afab251337</a>