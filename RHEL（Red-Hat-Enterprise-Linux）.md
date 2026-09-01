# 基本
読み方 RHEL … れる<br>

メンテナンスサポート … 影響度が「重大」および「重要」レベルの対応は行われる。<br>

| バージョン | サポート（フル） | サポート（メンテナンス） |
| --- | --- | --- |
| 9.3 | 2027-05 | 2032-05 |
| 8.9 | 2024-05 | 2029-05 |
| 7.9 | 2019-08 | 2024-06 |

<br>

# コマンド
RHEL7までは `yum`、RHEL8以降は `dnf`<br>

```shell
# バージョン確認
cat /etc/redhat-release

# EPELインストール（RHEL7）
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

# タイムゾーンの変更（RHEL7）Asia/Tokyo
timedatectl set-timezone Asia/Tokyo

# firewalld ファイアウォール
systemctl start firewalld
systemctl stop firewalld

# FTP（vsftp）
systemctl start vsftpd
systemctl enable vsftpd # 自動起動
```

<br>

**■vsftpd**<br>
FTPサーバ<br>
ログ `/var/log/vsftpd.log`<br>

<br>

**■NTP（時刻同期）**<br>
RHEL6までは「ntpd」。7以降は「chrony」。
```shell
# 状態確認
systemctl status chronyd

# 起動
systemctl start chronyd

# 自動起動設定
systemctl enable chronyd
```

<br>

**■【RHEL 8 9】SELinuxを無効化**
https://tech-lab.sios.jp/archives/31392
```shell
# SELinuxを無効
grubby --update-kernel ALL --args selinux=0
# コマンド後サーバ再起動

# 確認
getenforce
```

<br>

## 特定の日時に固定したい（libfaketime）

```shell
dnf install libfaketime

# 環境変数（再起動でリセットされます）
export TZ=Asia/Tokyo
export LD_PRELOAD=/usr/lib64/libfaketime.so.1
export FAKETIME='@2026-07-31 12:00:00'
export FAKETIME_DONT_FAKE_MONOTONIC=1
export FAKETIME_DONT_RESET=1
export NO_FAKE_STAT=1
```

<br>
