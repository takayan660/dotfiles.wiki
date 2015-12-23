# Emacs起動高速化
まず、デーモンモードで起動させる<br>
`$ emacs --daemon`<br>
上記のコマンドを打ったあとこのコマンドを使って起動させると、素早く起動する<br>
`$ emacsclient -nw ファイル名`<br>
Emacsは裏で起動しっぱなしになるので、設定を反映させるときなどは以下のコマンドを打って停止させる<br>
`$ emacsclient -e "(kill-emacs)"`

上記のやり方だとPCを起動した時、いちいち打たなければならないので、PC起動時に一緒に起動できるようにする<br>
それを可能にするには、`/etc/rc.local`に以下を追加する<br>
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
