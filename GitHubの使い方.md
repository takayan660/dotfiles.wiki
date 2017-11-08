#  GitHubの使い方

こんなの出てた
[(翻訳)【GitHub公式】Gitコマンドチートシート](https://qiita.com/okamu_/items/d52a6900311ad9073628?utm_source=Qiita%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9&utm_campaign=32a1ae99b3-Qiita_newsletter_285_11_08_2017&utm_medium=email&utm_term=0_e44feaa081-32a1ae99b3-33768097)

## 1. ソースの clone& push

* Download<br>
`$ git clone URL`<br>
更新は<br>
`$ git pull`<br>

* Upload<br>
まずは、Uploadするためにファイルの選択<br>
`$ git add ファイル名`<br>
全体の場合は<br>
`$ git add .`<br>
次にコミットを入力<br>
`$ git commit -m "コミット名"`<br>
最後にpush<br>
`$ git push origin ブランチ名`<br>
注意： 絶対に`$ git push`だけで実行しないでください、どこのブランチにpushしたかわからなくなります。<br>

* 消去<br>
`$ git rm ファイル名`<br>
デレクトリの場合は<br>
`$ git rm -rf デレクトリ`<br>
もしも、`$ rm`だけで消した場合は、`$ git add`の時エラーが起きるので、このコマンドを打つ<br>
`$ git add -A`<br>

## 2. ブランチ
マスターとは別にブランチを作る理由は、下手にいじってマスターをいじるよりは、ブランチを作って別にやることでその危険性を排除している。

* 作成<br>
`$ git branch ブランチ名`
* リスト表示<br>
`$ git branch`
* ブランチ移動<br>
`$ git checkout ブランチ名`
* 今いるブランチをリセット（今のコミットに戻す）したい場合<br>。
`$ git checkout .`
* 消去<br>
`$ git branch -d ブランチ名`
* 統合<br>
統合には２種類あり、それぞれでマスターとの結合方法が違う、説明は[このサイト](http://www.backlog.jp/git-guide/stepup/stepup1_4.html)を参照するとわかりやすい。<br>
mergeの場合、一旦マスターに戻り<br>
`$ git merge ブランチ名`<br>
rebaseの場合、一旦マスターに戻り<br>
`$ git rebase ブランチ名`


***
他にもありますが、ここでは説明を省きます。<br>
このサイトがわかりやすいのでお勧めです。
* [サルでもわかるGit入門](http://www.backlog.jp/git-guide/)