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
