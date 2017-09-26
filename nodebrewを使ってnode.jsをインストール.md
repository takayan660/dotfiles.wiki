# 理由
marpのため

# nodebrew install
```
$ wget git.io/nodebrew
$ perl nodebrew setup
```
pathを追加（.zshrcや.bashrcに）
```
$ export PATH=$HOME/.nodebrew/current/bin:$PATH
```
再読み込み
```
$ source ~/.bashrc
```

# node.js install
installできるverの表示
```
$ nodebrew ls-remote
```
2017/09/26現在動作確認できているのは、v7.9.0

バージョンを指定してデフォルト設定
```
$ nodebrew install-binary v7.9.0
Fetching: https://nodejs.org/dist/v7.9.0/node-v7.9.0-linux-x64.tar.gz
######################################################################## 100.0%
Installed successfully
$ nodebrew ls
v7.9.0

current: none
$ nodebrew use v7.9.0
use v7.9.0
```
動作確認
```
$ node -v
v7.9.0
$ npm -v
1.3.10
```


参考元：
[nodebrewを使ってNode.jsの複数バージョンを簡単に使い分ける](http://dev.classmethod.jp/node-js/nodebrew-switch-node-versions/)