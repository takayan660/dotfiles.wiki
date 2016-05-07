# Ubuntu環境構築
## 1. install
* はじめに、インストールディスクの作成（インストールDVDなどある場合はこの工程はしなくていい）<br>
3GBぐらいのUSBメモリーを用意する。<br>
UbuntuのISOをDLする<br>
[Ubuntu Desktop 日本語 Remixのダウンロード](https://www.ubuntulinux.jp/download/ja-remix)<br>
このインストーラーでUSBに書き込む（SanDiskのUSBメモリはシステムドライブと間違われるためこれを使用）<br>
[Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/)<br>
これでインストールディスクの完成<br>
<br>
* 次にUSBメモリをインストールするPCにさし、そのUSBメモリをBIOSなどで設定しそこから起動できるようにする。<br>
選択画面が出てくるのでInstall Ubuntuを選択<br>
日本語選択<br>
Updateはしますか？やInstallしますか？のところ（2つ）にチェックを入れる<br>
インストールする方法はその他を選択<br>
予め開けておいたパーテンションを選択し＋ボタンを押し、入力するところに/を入力<br>
swapは作らなくても作ってもどちらでもかなわない（いまつくらなくても、後々作れる)<br>
そのまま選択していくと、installは終わり<br>
再起動したあとは`$ sudo apt-get update`と`$ sudo apt-get upgrade`を入力<br>

## 2. 環境構築
### (1) ホームデレクトリを英語表記に
* 以下を実行<br>
 ```
LANG=C xdg-user-dirs-gtk-update
 ```<br>
Don't ask me this againにチェックを入れ、Update Namesをクリック<br>
直接編集する場合は、以下を編集<br>
`~/.config/user-dirs.dirs`<br>
<br>
参考：<br>
[Ubuntuでホームディレクトリの中身を英語にする](http://qiita.com/taiko19xx/items/d1a001bfc25245b91354#%E6%B3%A8%E6%84%8F)<br>
[UbuntuでLinuxライフ 小技など](http://starfaller.net/Linux/tech/dirname/)

### (2) パッケージ
* 次の順でパッケージをインストール<br>
 ```
 $ sudo add-apt-repository ppa:hrg/daily

 $ sudo apt-get update
 ```
パッケージ類<br>
<pre><code>build-essential cmake-gui  cmake-curses-gui subversion swig zeroc-ice35 libboost-all-dev libv4l-dev  openssh-server vim screen libeigen3-dev libqt4-dev python2.7-dev libopencv-dev python-espeak python-pygame libsdl1.2-dev ruby samba git libusb-dev libeigen3-dev libmcpp-dev libghc-bzlib-dev libdb++-dev libssl-dev freeglut3-dev libglew1.5-dev choreonoid libcnoid-dev hrpsys-base</pre></code>
不要？<br>
`choreonoid-editor libsdl1.2-dev`<br>
<br>
参考：<br>
[Choreonoid Install](http://fkanehiro.github.io/choreonoid-editor-doc/html-ja/install.html)<br>
[hrpsys-base Install](http://fkanehiro.github.io/hrpsys-tutorials/html/gazebo/install.html)<br>
[Ubuntu14.04、OpenGL& GLUTのインストール](https://github.com/tAkayan660/Robo-Kick_Simulator/wiki/Ubuntu14.04%E3%80%81OpenGL&-GLUT%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

### (3) キー設定
* CapsLockキーを追加のCtrlキーとして使う場合←現在これを使用中<br>
`$ dconf write /org/gnome/desktop/input-sources/xkb-options "['ctrl:nocaps']"`
* CapsLockキーとCtrlキーを入れ替える場合<br>
`$ dconf write /org/gnome/desktop/input-sources/xkb-options "['ctrl:swapcaps']"`
* CapsLockキーの動作をデフォルトに戻す場合<br>
`$ dconf reset /org/gnome/desktop/input-sources/xkb-options`<br>
<br>
参考：<br>
[UbuntuTips/Desktop/HowToSetCapsLockAsCtrl](https://wiki.ubuntulinux.jp/UbuntuTips/Desktop/HowToSetCapsLockAsCtrl)

### (4) Ice3.5のInstall<br>
* ソースの獲得<br>
[Ice 3.5](https://zeroc.com/distributions/ice/3.5/)<br>
から取ってくるか<br>
 ```
 $ git clone -b 3.5 https://github.com/zeroc-ice/ice.git
 ```
*  ビルドする
 ```
$ cd ice/cpp
$ make
 ```

* インストールする
 ```
$ sudo make install
 ```

### /opt/Ice-3.5.1にインストールされるので、設定が必要
* /etc/environmentに下記の行を追記

    ICE_HOME=/opt/Ice-3.5.1

* /etc/environmentのPATHに/opt/Ice-3.5.1/binを追加

* /etc/ld.so.conf.d/ice.conf というファイルを作成、下記の1行を書く

    /opt/Ice-3.5.1/lib

* sudo ldconfigを実行する

* 再起動する

### (5) Choreonoidのライブラリ関係
* [Github choreonoid](https://github.com/s-nakaoka/choreonoid)<br>
これを`$ git clone`し、この中の`/misc/script/install-requisites-ubuntu-14.04.sh`を実行すると入る。

* OpenRTM Install<br>
（これで合っているかわからない←理由は[Github choreonoid](https://github.com/s-nakaoka/choreonoid)をcmakeするときにOpenRTM関係でエラーが出る）<br>
<br>
apt-getを使う方法<br>
`/etc/apt/sources.lis`を編集
 ```
 deb http://openrtm.org/pub/Linux/ubuntu/ (code name) main
 または
 deb http://openrtm.org/pub/Linux/debian/ (code name) main
 ```
を入力（`code name = trusty ← Ubuntu 14.04の場合`）
 ```
$ apt-get update
$ apt-get install python
$ apt-get install python-omniorb-omg omniidl-python
$ apt-get install openrtm-aist-python openrtm-aist-python-example
 ```
参考：<br>
[Ubuntu/Debianへのインストール](http://www.openrtm.org/openrtm/ja/node/1182)

### (6) VNC® Viewer
* [VNC® Viewer](https://www.realvnc.com/download/vnc/latest/)のVNC for LinuxをDL<br>
解答しファイルを開く<br>
以下を実行<br>
`$ ./vncinstall`<br>
<br>
ショートカットキーに登録すると起動が楽<br>
`/usr/bin/vncviewer`<br>
ついでにChrome<br>
`/opt/google/chrome/google-chrome`<br>

### (7) マウスパッドの無効化
* Touchpad-Indicator install<br>
 ````
 $ sudo add-apt-repository ppa:atareao/atareao

 $ sudo apt-get update

 $ sudo apt-get install touchpad-indicator
 ````
installできたあと、起動し自動的に起動するやマウスパッドの無効化のチェックボックスをチェック<br>
<br>
参考:<br>
[Touchpad-Indicator Ubuntu 14.10起動時に自動的にタッチパッドを無効にする](http://ubuntuapps.info/blog-entry-697.html)