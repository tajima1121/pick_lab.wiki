# ローカルにサーバーをたてる
　・Anacondaでは簡易的にサーバーをたてることができる。（http-server module）  
　・cgi-binの一つ上のディレクトリ上で　`python -m http.server --cgi 8080`
### アクセス
　・ブラウザからhttp://localhost:8080/cgi-bin/html にアクセスする。
### CGI
　・PythonにはCGImoduleが入っている　`import cgi`
# リモート（SAIL-04）でアクセス
　・http://202.13.171.27:8080/cgi.html
## 躓き
　・.pyのファイル名をcgi.pyとしていたためにエラーが出た。これは、独自の.pyファイルに名前を付けるときに避けるべき他の標準モジュール名があることを示唆している。ファイルを変更すると、コードはより正常に動作した。