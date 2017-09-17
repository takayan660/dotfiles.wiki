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
### (1) ホームデレクトリを英語表記に
* 以下を実行
 ```
$ LANG=C xdg-user-dirs-gtk-update
 ```
Don't ask me this againにチェックを入れ、Update Namesをクリック<br>
直接編集する場合は、以下を編集<br>
`~/.config/user-dirs.dirs`<br>
<br>
参考：<br>
[Ubuntuでホームディレクトリの中身を英語にする](http://qiita.com/taiko19xx/items/d1a001bfc25245b91354)<br>
[UbuntuでLinuxライフ 小技など](http://starfaller.net/Linux/tech/dirname/)

### (2) パッケージ
* 次の順でパッケージをインストール<br>
 ```
 $ sudo add-apt-repository ppa:hrg/daily

 $ sudo apt-get update
 ```
パッケージ類<br>
<pre><code>build-essential cmake-qt-gui  cmake-curses-gui subversion swig zeroc-ice35 libboost-all-dev libv4l-dev  openssh-server vim screen libqt4-dev python2.7-dev libopencv-dev python-espeak python-pygame libsdl1.2-dev ruby samba git libusb-dev libeigen3-dev libmcpp-dev libghc-bzlib-dev libdb++-dev libssl-dev freeglut3-dev libglew1.5-dev choreonoid libcnoid-dev hrpsys-base python-psutil apt-file aptitude python-dev python-matplotlib xbacklight recordmydesktop global gimp gnuplot-x11 exuberant-ctags zsh python-pip python-scipy tmux</pre></code>
不要？<br>
`choreonoid-editor libsdl1.2-dev gufw`<br>
<br>
* eigen3の環境設定<br>
/etc/environmentに下記の行を追記<br>
`EIGEN3_INCLUDE_DIR="/usr/include/eigen3"`<br>
<br>
参考：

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
参考：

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

#### /opt/Ice-3.5.1にインストールされるので、設定が必要
* /etc/environmentに下記の行を追記

    ICE_HOME=/opt/Ice-3.5.1

* /etc/environmentのPATHに/opt/Ice-3.5.1/binを追加

* /etc/ld.so.conf.d/ice.conf というファイルを作成、下記の1行を書く

    /opt/Ice-3.5.1/lib

* sudo ldconfigを実行する

* 再起動する

### (5) Choreonoidのライブラリ関連
* [Github choreonoid](https://github.com/s-nakaoka/choreonoid)<br>
これを`$ git clone`し、この中の`/misc/script/install-requisites-ubuntu-14.04.sh`を実行すると入る。

* OpenRTM Install<br>
（これで合っているかわからない←理由は[Github choreonoid](https://github.com/s-nakaoka/choreonoid)をcmakeするときにOpenRTM関係でエラーが出る）<br>

apt-getを使う方法<br>
`/etc/apt/sources.lis`を編集
 ```
 deb http://openrtm.org/pub/Linux/ubuntu/ (code name) main
 または
 deb http://openrtm.org/pub/Linux/debian/ (code name) main
 ```
を入力（`code name = trusty ← Ubuntu 14.04の場合`）
 ```
$ sudo apt-get update
$ sudo apt-get install python
$ sudo apt-get install python-omniorb-omg omniidl-python
$ sudo apt-get install openrtm-aist-python openrtm-aist-python-example
 ```
参考：<br>
[Ubuntu/Debianへのインストール](http://www.openrtm.org/openrtm/ja/node/1182)<br>
<br>
name server<br>
確認<br>
`$ ps ax | grep omni`<br>
以下のようになっていれば起動している
 ```
 1284 ?        Sl     0:00 /usr/bin/omniNames -start 2809 -logdir /
 2513 pts/10   S+     0:00 grep --color=auto omni
 ```
起動<br>
`rtm-naming`

* OpenRTP 1.1.2 install
 ```
 $ cd /usr/share/openrtm-1.1
 $ sudo wget http://openrtm.org/pub/openrtp/packages/1.1.2.v20160526/eclipse442-openrtp112v20160526-ja-linux-gtk-x86_64.tar.gz
 $ sudo tar xvzf eclipse442-openrtp112v20160526-ja-linux-gtk-x86_64.tar.gz
 $ cd /usr/bin
 $ sudo ln -s /usr/share/openrtm-1.1/eclipse/openrtp .
 $ cd 
 $ openrtp
 ```
参考:<br>
[OpenRTP 1.1.2](http://www.openrtm.org/openrtm/node/6037)

### (6) VNC® Viewer
* [VNC® Viewer](https://www.realvnc.com/en/connect/download/viewer/linux/)のVNC for Linux GenericをDL<br>
解答しファイルを開く<br>
以下を実行<br>
`$ sudo ./vncinstall`<br>
<br>
ショートカットキーに登録すると起動が楽

`/usr/bin/vncviewer`

ついでにChrome

`/opt/google/chrome/google-chrome`

ファイルマネージャ

`nautilus -w`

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

### (8) 低消費電力化
* ppaを追加して、install<br>
 ```
$ sudo add-apt-repository ppa:linrunner/tlp

$ sudo apt-get update

$ sudo apt-get install tlp tlp-rdw smartmontools ethtool
 ```
* 使用しているPCがThinkPadの場合はこれを追加

`$ sudo apt-get install tp-smapi-dkms acpi-call-tools tlp tlp-rdw smartmontools ethtool`
* Ubuntuのデフォルトセッティングを削除

`$ sudo update-rc.d -f ondemand remove`

#### 設定
* 設定ファイルを開く<br>
`sudo vi /etc/default/tlp`<br>

* Processor and Frequency Scaling
 ```
CPU_SCALING_GOVERNOR_ON_AC=ondemand
CPU_SCALING_GOVERNOR_ON_BAT=powersave
 ```
以下、その他に設定できるパラメータの説明です。
>ondemand : Dynamically switch between CPU(s) available if at 95% cpu load<br>
>performance : Run the cpu at max frequency<br>
>conservative : Dynamically switch between CPU(s) available if at 75% load<br>
>powersave : Run the cpu at the minimum frequency<br>

* Turbo Boost<br>
 ```
CPU_BOOST_ON_AC=1
CPU_BOOST_ON_BAT=0
 ```
この設定は、0で無効。1で有効です。

* System Start and Shutdown<br>
システムの起動時に前回のシャットダウンからの無線デバイスの状態（bluetooth, wifi, wwan）を復元します。<br>
`RESTORE_DEVICE_STATE_ON_STARTUP=0`<br>
起動時にONにしない設定もあります。<br>
`DEVICES_TO_DISABLE_ON_STARTUP=”bluetooth wifi wwan”`<br>
ONにしたいものは削除してください。区切りはスペースです。

 参考：<br>
 [Ubuntuで省電力設定「TLP」編](http://zaka-think.com/linux/ubuntu/ubuntu%E3%81%A7%E7%9C%81%E9%9B%BB%E5%8A%9B%E8%A8%AD%E5%AE%9A%E3%80%8Ctlp%E3%80%8D%E7%B7%A8/)

### (9) 液晶の照度調整の有効化
（現在は不使用）<br>
* 設定の変更
 ```
$ sudo vi /etc/default/grub
 ```
 ```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

GRUB_CMDLINE_LINUX=""
 ```
これを以下に変更<br>
 ```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_backlight=vendor" 

GRUB_CMDLINE_LINUX="acpi_osi=Linux"
 ```
 `$ sudo update-grub`<br>
再起動する<br>
<br>
照度方法<br>
`xbacklight -set 30`
<br>
<br>
参考：<br>
[【Ubuntu】ラップトップ機でモニタの輝度を調整できない際に試してみること（主にAcer Aspireシリーズ）
](https://manjxun.wordpress.com/2013/05/08/%E3%80%90ubuntu%E3%80%91%E3%83%A9%E3%83%83%E3%83%97%E3%83%88%E3%83%83%E3%83%97%E6%A9%9F%E3%81%A7%E3%83%A2%E3%83%8B%E3%82%BF%E3%81%AE%E8%BC%9D%E5%BA%A6%E3%82%92%E8%AA%BF%E6%95%B4%E3%81%A7%E3%81%8D/)<br>
[Ubuntu 14.04 で LCD の明るさをコマンドラインから変えたい](http://qiita.com/xr0038/items/7a22a63f121ce2c205c7)

### (10) スワップファイルの追加
* スワップ状態の確認<br>
`$ sudo cat /proc/swaps`

* スワップファイル作成
 ```
$ sudo mkdir /var/swap/
$ sudo dd if=/dev/zero of=/var/swap/swap0 bs=2M count=4096
$ sudo chmod 600 /var/swap/swap0
 ```
この設定だと、2Mのブロックサイズを4096個作る（8GB分）<br>

* スワップファイルをスワップに割り当て
 ```
sudo mkswap /var/swap/swap0
sudo swapon /var/swap/swap0
 ```

* 起動時にスワップファイルとして設定されるようにする<br>
`$ sudo vi /etc/fstab`<br>
最終行に以下を追加<br>
`/var/swap/swap0 swap swap defaults 0 0`<br>

参考：
[Ubuntu でスワップファイルを追加する方法 - Killed とか (x _ x)ひえー](http://qiita.com/scleen_x_x/items/f3fc492bcbf0f6c2896c)

### (11) ODE install
必要なパッケージのインストール
```
$ sudo apt-get install automake libtool freeglut3-dev
```
ODEを[ここ](https://sourceforge.net/projects/opende/files/ODE/)からDLして解凍（2017/07/11現在ver0.13)
```
$ ./bootstrap
$ ./configure --with-trimesh=opcode --enable-new-trimesh --enable-shared  --enable-release --with-x --enable-double-precision --with-libccd
$ make
$ sudo make install
```
drawstuffが必要な場合はさらに以下のコマンドで, /usr/local以下に必要なファイルをコピーする.
```
$ sudo cp -r include/drawstuff /usr/local/include/
$ sudo cp drawstuff/src/.libs/libdrawstuff.* /usr/local/lib
$ sudo ldconfig
```
コンパイルはG++で<br>
インクルードオプション
```
-I/usr/local/include/ode -I/usr/local/include/drawstuff -DdTRIMESH_ENABLED -DdDOUBLE
```
ライブラリオプション
```
-lode -ldrawstuff -lGL -lGLU -lglut -lX11
```
参考元:
[Open Dynamics Engine 0.13をubuntuにインストールする](http://szmlb.hatenablog.com/entry/2014/12/29/234455)

### トラブルシューティング
[Ubuntuで手動で削除してしまった設定ファイルが再インストールで生成されない件](http://qiita.com/wnoguchi/items/3257fb3130757ac4b26d)