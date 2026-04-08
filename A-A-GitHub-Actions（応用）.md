## IP取得
```yaml
steps:
  - name: Public IP Install
    id: ip
    uses: haythem/public-ip@v1.3

    echo ${{ steps.ip.outputs.ipv4 }} # 出力
```
<br>

