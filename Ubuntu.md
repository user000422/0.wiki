| バージョン | LTS |
| --- | --- |
| 18.04 | ○ |
| 20.04 | ○ |
| 22.04 | ○ |

<br>

# Wine
Unix系OSでWindowsアプリケーションを動かすことを目的としたソフトウェア<br>
導入参考（公式） https://wiki.winehq.org/Ubuntu<br>

**■インストールに失敗で詰まった**<br>
ミラーサーバに変更したら成功した<br>
```shell
sudo sed -i.org -e 's|archive.ubuntu.com|ubuntutym.u-toyama.ac.jp|g' /etc/apt/sources.list
```

<br>