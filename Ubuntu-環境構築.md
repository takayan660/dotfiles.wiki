# Ubuntu 16.04
## install
* はじめに、インストールディスクの作成（インストールDVDなどある場合はこの工程はしなくていい）  
3GBぐらいのUSBメモリーを用意する。  
UbuntuのISOをDLする<br>
[Ubuntu Desktop 日本語 Remixのダウンロード](https://www.ubuntulinux.jp/download/ja-remix)  
以下のインストーラーでUSBに書き込む（SanDiskのUSBメモリはシステムドライブと間違われるためこれを使用）  
[Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/)  
これでインストールディスクの完成  

* 次にUSBメモリをインストールするPCにさし、そのUSBメモリをBIOSなどで設定しそこから起動できるようにする。  
選択画面が出てくるのでInstall Ubuntuを選択  
日本語選択  
Updateはしますか？やInstallしますか？のところ（2つ）にチェックを入れる  
インストールする方法はその他を選択  
予め開けておいたパーテンションを選択し＋ボタンを押し、入力するところに/を入力  
swapは作らなくても作ってもどちらでもかなわない（すぐにつくらなくても、後々作れる)  
そのまま選択していくと、installは終わり  
再起動したあとは  
`$ sudo apt-get update`<br>
`$ sudo apt-get dist-upgrade`

## 環境構築
### [[ ThinkPad X1 Carbon (2018) ]]
### [[ ホームデレクトリを英語表記に ]]
### [[ キー設定 ]]
### [[ スワップファイルの追加 ]]
### [[ ツールまとめ ]]
[[ 未使用まとめ ]]  

***

[[ トラブルシューティング ]]