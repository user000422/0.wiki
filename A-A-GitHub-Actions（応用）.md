## IP取得
```yaml
steps:
  - name: Public IP Install
    id: ip
    uses: haythem/public-ip@v1.3

    echo ${{ steps.ip.outputs.ipv4 }} # 出力
```
<br>

## AWS関連
```yaml
steps:
  # CLI設定
  - name: AWS set Credentials
    uses: aws-actions/configure-aws-credentials@v6
    with:
      aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
      aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      aws-region: ap-northeast-1
```
<br>

