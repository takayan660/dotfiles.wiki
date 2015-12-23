# Emacs起動高速化
まず、デーモンモードで起動させる<br>
`$ emacs --daemon`<br>
上記のコマンドを打ったあとこのコマンドを使って起動させると、素早く起動する<br>
`$ emacsclient -nw ファイル名`<br>
Emacsは裏で起動しっぱなしになるので、設定を反映させるときなどは以下のコマンドを打って停止させる<br>
`$ emacsclient -e "(kill-emacs)"`

上記のやり方だとPCを起動した時、いちいち打たなければならないので、PC起動時に一緒に起動できるようにする<br>
それを可能にするには、`/etc/rc.local`に以下を記入する<br>
`su -l ユーザ名 -c 'emacs --daemon'`<br>
`exit 0`<br>
だか、これだけだと起動するときに読み込まれないので、以下のコマンドを打つ<br>
`$ sh /etc/rc.local`<br>
`$ sudo chmod +x  /etc/rc.local`<br>
これで起動時に読み込まれるようになる

ついでに、設定を反映させた時などにEmacsを止めるなどして、あの長いコマンドを打つのを短縮するため alias を登録した<br>
`$ \emacs --daemon`-->> `$ semacs`<br>
`$ emacsclient -nw`-->> `$ emacs`<br>
`$ emacsclient -e "(kill-emacs)"`-->> `$ kemacs`

参考サイト<br>
[emacsclientを使ってEmacsの起動を速くする](http://keisanbutsuriya.hateblo.jp/entry/2015/02/13/133858)<br>
[rc.localの実行権限とsuによるユーザー切り替えで詰まった](http://blue.hatenadiary.jp/entry/2014/05/29/205147)<br>
[rc.localでのRubyスクリプトの自動実行](http://www.mugbot.com/2013/10/11/rc-local%E3%81%A7%E3%81%AErubyg%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E8%87%AA%E5%8B%95%E5%AE%9F%E8%A1%8C/)<br>
