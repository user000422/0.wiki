# 疎通
```bat
rem ポート指定 疎通確認
Test-NetConnection 10.10.10.99 -Port 443
```

<br>

# API
**■Invoke-RestMethod**<br>
HTTPまたはHTTPSで要求する。<br>
```bat
rem URLを指定
Invoke-RestMethod "https://yesno.wtf/api"
```


