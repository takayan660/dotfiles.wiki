# Ubuntu 14.04 環境構築
## 1. install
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
再起動したあとは`$ sudo apt-get update`と`$ sudo apt-get dist-upgrade`を入力<br>

## 2. 環境構築
### (1) [[ ホームデレクトリを英語表記に ]]

### (2) [[ パッケージ類 ]]

### (3) [[ キー設定 ]]

### (4) [[ Ice3.5のInstall ]]

### (5) [[ Choreonoidのライブラリ関連 ]]

### (6) [[ VNC® Viewer ]]

### (7) [[ マウスパッドの無効化 ]]

### (8) [[ 低消費電力化 ]]

### (9) [[ 液晶の照度調整の有効化 ]]

### (10) [[ スワップファイルの追加 ]]

### (11) [[ ODE install ]]

### [[ トラブルシューティング ]]
