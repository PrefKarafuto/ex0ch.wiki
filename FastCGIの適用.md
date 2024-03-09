大量の書き込みが予想される掲示板では、FastCGIの導入を検討してください。  
  
## サーバー側の設定
Apacheの場合は公式レポジトリ  
https://httpd.apache.org/download.cgi#mod_fcgid  
からFastCGIモジュールをダウンロードしていただき、鯖の公式ドキュメントに沿って各種設定を行ってください。  

## スクリプト側の設定
FCGIモジュール
https://metacpan.org/pod/FCGI
をインストールした上でbbs.cgiを以下のように改修
```
# 前略
use FCGI;
my $request = FCGI::Request();
while($request->Accept() >= 0){
    # CGIの実行
    BBSCGI();
}
# 以下略
```

## 注意
必ず動作試験を行い、動作に問題がないことを確認した上で本番環境で有効化してください。