基本的には最後にインストールしたUbuntuパーティションのGrubが使われる．  
どのパーテーションのUbuntuのGrubを使うか設定したい場合は以下のを参考にGrubを再インストールする．

1. 使用したいGrubがあるパーティションのUbuntuにログインする．
2. 以下を実行
```bash
$ sudo grub-install --boot-directory=/boot/ /dev/起動ディスクのデバイスファイル
```
3. `No error reported`がでれば成功

参考:  
[Ubuntu Grub2 その１ - Grub2の再インストール](https://kledgeb.blogspot.com/2012/10/ubuntu-grub2-grub2.html)