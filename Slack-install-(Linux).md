# 1. Install
以下からパッケージをDLしてインストール  
[Linux 版 Slack](https://slack.com/intl/ja-jp/downloads/linux)

# 2. Dark theme
2019/11/8追記
最近この方法でできなくなった

以下を開く
```
$ sudo vi /usr/lib/slack/resources/app.asar.unpacked/src/static/ssb-interop.js
```
末端に以下のコードを追加
```ssb-interop.js
document.addEventListener('DOMContentLoaded', function() {
 $.ajax({
   url: 'https://cdn.rawgit.com/laCour/slack-night-mode/master/css/raw/black.css',
   success: function(css) {
     $("<style></style>").appendTo('head').html(css);
   }
 });
});
```
Slackを再起動したら適用される．

***
### 参考
[5分でデスクトップ版のSlackにDark Themeを適用する](https://qiita.com/kazuki1213/items/bfc85bc847caa1617c18)