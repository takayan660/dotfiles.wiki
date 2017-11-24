# Ubuntu 14.04
# Ubuntu 16.04
## install
* はじめに、インストールディスクの作成（インストールDVDなどある場合はこの工程はしなくていい）<br>
3GBぐらいのUSBメモリーを用意する。<br>
UbuntuのISOをDLする<br>
[Ubuntu Desktop 日本語 Remixのダウンロード](https://www.ubuntulinux.jp/download/ja-remix)<br>
以下のインストーラーでUSBに書き込む（SanDiskのUSBメモリはシステムドライブと間違われるためこれを使用）<br>
[Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/)<br>
これでインストールディスクの完成<br>

* 次にUSBメモリをインストールするPCにさし、そのUSBメモリをBIOSなどで設定しそこから起動できるようにする。<br>
選択画面が出てくるのでInstall Ubuntuを選択<br>
日本語選択<br>
Updateはしますか？やInstallしますか？のところ（2つ）にチェックを入れる<br>
インストールする方法はその他を選択<br>
予め開けておいたパーテンションを選択し＋ボタンを押し、入力するところに/を入力<br>
swapは作らなくても作ってもどちらでもかなわない（いまつくらなくても、後々作れる)<br>
そのまま選択していくと、installは終わり<br>
再起動したあとは<br>
`$ sudo apt-get update`<br>
`$ sudo apt-get dist-upgrade`

## 環境構築
### [[ ホームデレクトリを英語表記に ]]
### [[ キー設定 ]]
### [[ スワップファイルの追加 ]]
### [[ パッケージ類 ]]
### [[ マウスパッドの無効化 ]]
### [[ vim airline ]]
### [[ Ubuntu高速化 ]]
### [[ 低消費電力化 ]]
### [[ VNC® Viewer ]]
### [[ GNU GLOBAL ]]
### [[ OpenGL, GLUT ]]
### [[ Choreonoidのライブラリ関連 ]]
### [[ nodebrewを使ってnode.jsをインストール ]] :arrow_left: marpのため
### [[ ODE install ]]
### [[ ROS kinetic install ]]
[[ 未使用まとめ ]]
<br>

***

[[ トラブルシューティング ]]