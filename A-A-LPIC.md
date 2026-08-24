**■体験談**<br>
Linux歴10年: 学習時間1か月（30～40h）<br>
Linux歴4ヶ月: 学習時間2か月（100h）、あずき本は全体像を掴む用に。<br>

```shell

■試験情報
101 102 どちらから受験しても合格しても良い。
90分 60問 65%以上で合格。

■参考書
試験直前チェックシートがある。

■ BIOS/UEFI
UEFIはBIOSの後継。しかし前代の癖でBIOSと呼ばれることが多い。

# /dev デバイス関連

# /proc デバイス情報 仮想ファイルシステム
cat /proc/cpuinfo # CPU情報
cat /proc/meminfo # メモリ情報

# /sys 仮想ファイルシステム

# シャットダウン 安全に停止させる
shutdown
shutdown -r now # シャットダウン後、すぐ再起動
```

```shell
# systemctl
# サービスやユニットを管理
systemctl start [サービス名]
```
<br>