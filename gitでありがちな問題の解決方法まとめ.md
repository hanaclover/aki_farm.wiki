<h2>
<span id="ブランチを切り忘れてmasterでコミットしてしまった" class="fragment"></span><a href="#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E5%88%87%E3%82%8A%E5%BF%98%E3%82%8C%E3%81%A6master%E3%81%A7%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%97%E3%81%A6%E3%81%97%E3%81%BE%E3%81%A3%E3%81%9F"><i class="fa fa-link"></i></a>ブランチを切り忘れてmasterでコミットしてしまった</h2>

<p>その時点でブランチを切る&amp;reset --hardで間違ったコミットたちをmasterから消す</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="nv">$ </span>git checkout -b new-branch
<span class="c"># masterの最新コミットを消す</span>
<span class="nv">$ </span>git checkout master <span class="o">&amp;&amp;</span> git reset --hard HEAD~
</pre></div></div>

<h2>
<span id="ブランチを移動し忘れてコミットしてしまった" class="fragment"></span><a href="#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E7%A7%BB%E5%8B%95%E3%81%97%E5%BF%98%E3%82%8C%E3%81%A6%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%97%E3%81%A6%E3%81%97%E3%81%BE%E3%81%A3%E3%81%9F"><i class="fa fa-link"></i></a>ブランチを移動し忘れてコミットしてしまった</h2>

<p>cherry-pickでコミットを引っ張ってくる．</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="c"># 現在間違ったブランチ(bad-branch)にいる</span>
<span class="nv">$ </span>git checkout good-branch
<span class="nv">$ </span>git cherry-pick bad-branch <span class="c"># 間違ったブランチに行なったコミットを持ってくる</span>
<span class="c"># 間違ったブランチに行なったコミットを消す</span>
<span class="nv">$ </span>git checkout bad-branch <span class="o">&amp;&amp;</span> git reset --hard HEAD~ 
</pre></div></div>

<h2>
<span id="間違ったコミットをpushしてしまった" class="fragment"></span><a href="#%E9%96%93%E9%81%95%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%82%92push%E3%81%97%E3%81%A6%E3%81%97%E3%81%BE%E3%81%A3%E3%81%9F"><i class="fa fa-link"></i></a>間違ったコミットをpushしてしまった</h2>

<p>個人プロジェクトならコミットを消して<a href="http://qiita.com/items/e37c707938847aee671b">反則技のgit push -f</a>する．そうでないなら，可能な限り速やかにgit revertを使って「間違ったコミットを打ち消すコミット」を行ない，pushする</p>

<h2>
<span id="マージ済みのブランチが大量にある" class="fragment"></span><a href="#%E3%83%9E%E3%83%BC%E3%82%B8%E6%B8%88%E3%81%BF%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%8C%E5%A4%A7%E9%87%8F%E3%81%AB%E3%81%82%E3%82%8B"><i class="fa fa-link"></i></a>マージ済みのブランチが大量にある</h2>

<p><code>git branch --merged</code>で一覧が見られるので，masterとカレントブランチ以外を以下のようにして消す．</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="nv">$ </span>git branch -d <span class="k">$(</span>git branch --merged <span class="p">|</span> grep -v master <span class="p">|</span> grep -v <span class="s1">'*'</span><span class="k">)</span> <span class="c"># masterと現在いるブランチは消さない</span>
</pre></div></div>

<h2>
<span id="間違ってreset---hardで戻しすぎた" class="fragment"></span><a href="#%E9%96%93%E9%81%95%E3%81%A3%E3%81%A6reset---hard%E3%81%A7%E6%88%BB%E3%81%97%E3%81%99%E3%81%8E%E3%81%9F"><i class="fa fa-link"></i></a>間違ってreset --hardで戻しすぎた</h2>

<p>git reflogを使う．詳しくは昨日のエントリ(<a href="http://qiita.com/items/e37c707938847aee671b">いざという時のためのgit reflog</a>)を参照．</p>

<h2>
<span id="重要なstashを消しちゃった" class="fragment"></span><a href="#%E9%87%8D%E8%A6%81%E3%81%AAstash%E3%82%92%E6%B6%88%E3%81%97%E3%81%A1%E3%82%83%E3%81%A3%E3%81%9F"><i class="fa fa-link"></i></a>重要なstashを消しちゃった</h2>

<p><code>git stash drop</code>したり，<code>git stash pop</code> -&gt; <code>git reset --hard</code>したとき．<br>
<code>git fsck</code>するとdangling commitが見られるので，<code>git cherry-pick &lt;SHA1&gt;</code>か<code>git stash apply &lt;SHA1&gt;</code>してあげるとよい．<br>
git gcが走ってたら消えてるかも．</p>

<h2>
<span id="コミットメッセージでtypoした" class="fragment"></span><a href="#%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%81%A7typo%E3%81%97%E3%81%9F"><i class="fa fa-link"></i></a>コミットメッセージでtypoした</h2>

<p>直前のコミットの場合は<code>git commit --amend</code>を使う．amendと打つのが面倒なので，<code>git commit --amend</code>は<code>git fix</code>にエイリアスしてる</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="nv">$ </span>git commit <span class="c"># コミットメッセージでtypoした</span>
<span class="nv">$ </span>git commit --amend <span class="c"># 入力しなおす</span>
</pre></div></div>

<h2>
<span id="ブランチを移動しようとしたら怒られた" class="fragment"></span><a href="#%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E7%A7%BB%E5%8B%95%E3%81%97%E3%82%88%E3%81%86%E3%81%A8%E3%81%97%E3%81%9F%E3%82%89%E6%80%92%E3%82%89%E3%82%8C%E3%81%9F"><i class="fa fa-link"></i></a>ブランチを移動しようとしたら怒られた</h2>

<p>以下のようなメッセージが出たとき</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="nv">$ </span>git checkout fix/piyo
error: Your <span class="nb">local </span>changes to the following files would be overwritten by checkout:
        config/deploy.rb
Please, commit your changes or stash them before you can switch branches.
Aborting
</pre></div></div>

<p>消してもいい変更なら<code>git reset --hard HEAD</code>とか<code>git co .</code>する．後者をよく使う．<br>
消さずに保存したい場合はきちんとコミットするか，stash saveする．<br>
git stashについては<a href="http://qiita.com/items/41288806e4733cb9c342">fukajuneさんの「変更を一時的に退避！キメろgit stash」</a>が詳しいです．</p>

<h2>
<span id="昔のコミット内容にちょっとしたバグを見つけた" class="fragment"></span><a href="#%E6%98%94%E3%81%AE%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E5%86%85%E5%AE%B9%E3%81%AB%E3%81%A1%E3%82%87%E3%81%A3%E3%81%A8%E3%81%97%E3%81%9F%E3%83%90%E3%82%B0%E3%82%92%E8%A6%8B%E3%81%A4%E3%81%91%E3%81%9F"><i class="fa fa-link"></i></a>昔のコミット内容にちょっとしたバグを見つけた</h2>

<p><strong>そのコミットをまだpushしていない場合限定</strong><br>
新しく行なった変更を以前のコミットに含めたい．</p>

<h3>
<span id="直前のコミットに含めたい" class="fragment"></span><a href="#%E7%9B%B4%E5%89%8D%E3%81%AE%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%AB%E5%90%AB%E3%82%81%E3%81%9F%E3%81%84"><i class="fa fa-link"></i></a>直前のコミットに含めたい</h3>

<p>上記の<code>commit --amend</code>を使うとよい．</p>

<h3>
<span id="それ以上古いコミットに含めたい" class="fragment"></span><a href="#%E3%81%9D%E3%82%8C%E4%BB%A5%E4%B8%8A%E5%8F%A4%E3%81%84%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%81%AB%E5%90%AB%E3%82%81%E3%81%9F%E3%81%84"><i class="fa fa-link"></i></a>それ以上古いコミットに含めたい</h3>

<p>変更をcommitしたあと，<code>git rebase</code>を使う．</p>

<div class="code-frame" data-lang="sh"><div class="highlight"><pre><span class="nv">$ </span>git commit -m <span class="s1">'適当なメッセージ'</span>
<span class="nv">$ </span>git rebase -i HEAD~3 <span class="c"># 修正したいコミットを指定</span>
<span class="c"># エディタが立ち上がるので，'適当なメッセージ'のコミットを修正したいコミットの下に移し，先頭をsquashに変更する</span>
</pre></div></div>

<h2>
<span id="その他困った" class="fragment"></span><a href="#%E3%81%9D%E3%81%AE%E4%BB%96%E5%9B%B0%E3%81%A3%E3%81%9F"><i class="fa fa-link"></i></a>その他困った</h2>

<p><a href="http://qiita.com/tags/Git">QiitaのGitタグ投稿</a>を見るか，<a href="https://github.com/rosylilly/git-tasukete">git-tasukete</a>に助けを求めてみる</p>
<div class="hidden"><form class="js-task-list-update" action="/yaotti/items/0d5364eae36ad1bb8e01" accept-charset="UTF-8" method="post"><input name="utf8" type="hidden" value="&#x2713;" /><input type="hidden" name="_method" value="patch" /><input type="hidden" name="authenticity_token" value="JUiGp+o438R479sT1odAEleUvCIHVaKAoHF+CIsYtLM4gEBwW3l0ky/wxuXl8xmSibPOqeY8JMhZTLe+58AvkA==" /><input type="hidden" name="updated_at_confirmation_in_unixtime" id="updated_at_confirmation_in_unixtime" value="1419811314" class="js-task-list-updated-at" /><textarea name="raw_body" id="raw_body" class="js-task-list-field">
[Git Advent Calendar / Jun.](http://qiita.com/advent-calendar/git) 最終日(30日目)の記事です．29日目は「[いざという時のためのgit reflog](http://qiita.com/items/e37c707938847aee671b)」でした．
Git Advent Calendar最後なので，git操作でやりがちなミスからどう回復するかをまとめます．他にもあればコメントもらえるとマージしていきます．


## ブランチを切り忘れてmasterでコミットしてしまった
その時点でブランチを切る&amp;reset --hardで間違ったコミットたちをmasterから消す

```sh
$ git checkout -b new-branch
# masterの最新コミットを消す
$ git checkout master &amp;&amp; git reset --hard HEAD~
```


## ブランチを移動し忘れてコミットしてしまった
cherry-pickでコミットを引っ張ってくる．

```sh
# 現在間違ったブランチ(bad-branch)にいる
$ git checkout good-branch
$ git cherry-pick bad-branch # 間違ったブランチに行なったコミットを持ってくる
# 間違ったブランチに行なったコミットを消す
$ git checkout bad-branch &amp;&amp; git reset --hard HEAD~ 
```


## 間違ったコミットをpushしてしまった
個人プロジェクトならコミットを消して[反則技のgit push -f](http://qiita.com/items/e37c707938847aee671b)する．そうでないなら，可能な限り速やかにgit revertを使って「間違ったコミットを打ち消すコミット」を行ない，pushする


## マージ済みのブランチが大量にある
`git branch --merged`で一覧が見られるので，masterとカレントブランチ以外を以下のようにして消す．

```sh
$ git branch -d $(git branch --merged | grep -v master | grep -v &#39;*&#39;) # masterと現在いるブランチは消さない
```


## 間違ってreset --hardで戻しすぎた
git reflogを使う．詳しくは昨日のエントリ([いざという時のためのgit reflog](http://qiita.com/items/e37c707938847aee671b))を参照．

## 重要なstashを消しちゃった
`git stash drop`したり，`git stash pop` -&gt; `git reset --hard`したとき．
`git fsck`するとdangling commitが見られるので，`git cherry-pick &lt;SHA1&gt;`か`git stash apply &lt;SHA1&gt;`してあげるとよい．
git gcが走ってたら消えてるかも．

## コミットメッセージでtypoした
直前のコミットの場合は`git commit --amend`を使う．amendと打つのが面倒なので，`git commit --amend`は`git fix`にエイリアスしてる

```sh
$ git commit # コミットメッセージでtypoした
$ git commit --amend # 入力しなおす
```


## ブランチを移動しようとしたら怒られた
以下のようなメッセージが出たとき

```sh
$ git checkout fix/piyo
error: Your local changes to the following files would be overwritten by checkout:
        config/deploy.rb
Please, commit your changes or stash them before you can switch branches.
Aborting
```

消してもいい変更なら`git reset --hard HEAD`とか`git co .`する．後者をよく使う．
消さずに保存したい場合はきちんとコミットするか，stash saveする．
git stashについては[fukajuneさんの「変更を一時的に退避！キメろgit stash」](http://qiita.com/items/41288806e4733cb9c342)が詳しいです．


## 昔のコミット内容にちょっとしたバグを見つけた
**そのコミットをまだpushしていない場合限定**
新しく行なった変更を以前のコミットに含めたい．
### 直前のコミットに含めたい
上記の`commit --amend`を使うとよい．

### それ以上古いコミットに含めたい
変更をcommitしたあと，`git rebase`を使う．

```sh
$ git commit -m &#39;適当なメッセージ&#39;
$ git rebase -i HEAD~3 # 修正したいコミットを指定
# エディタが立ち上がるので，&#39;適当なメッセージ&#39;のコミットを修正したいコミットの下に移し，先頭をsquashに変更する
```


<h4>
参照元
</h4>
http://qiita.com/yaotti/items/0d5364eae36ad1bb8e01
