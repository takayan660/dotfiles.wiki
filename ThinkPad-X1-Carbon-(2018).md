# 1. BitLockerでのデュアルブート環境構築
BitLockerを解除する方法で説明しているサイトが多いいが，Windows HomeだとできないのでBIOSをいじって設定する．

詳細は時間がある時に書く．

# 2. スリープ改善
以下のサイトの **## 2018/7/7 追記** を適用  
[Thinkpad X1 Carbon 第6世代＋Ubuntu18.04でスリープが正常に動作しない問題の解決手順](https://www.virment.com/thinkpad-x1-carbon-6th-ubuntu-sleepissue/) (Ubuntu16.04で動作確認済み)

上記の方法だと電源ボタンを長押ししないとスリープ解除出来ないので，それをキー入力で解除できるようにするには以下を実行
```
# echo enabled > /sys/devices/platform/i8042/serio0/power/wakeup
```

更に消費電力を下げたい場合は[[ 低消費電力化 ]]を参照