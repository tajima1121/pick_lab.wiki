### Apacheのインストール
* 以下のページを参考にインストール（https://www.adminweb.jp/apache/install/index1.html ）

### Apacheファイルであるhttpd.confの設定を修正する。(重要)
* モジュールの追加（デフォルトで追加されている。はず？）
> LoadModule cgi_module modules/mod_cgi.so
* CGIディレクトリの設定
> ScriptAlias /cgi-bin/ "CGI設置ディレクトリを指定"
* CGI利用可能の設定を変更（option の設定項目をExecCGIに）
> <Directory "CGI設置ディレクトリを指定">  
        AllowOverride None  
        Options ExecCGI  
        Order allow,deny  
        Allow from all  
   </Directory>  
* 以上のApacheの設定を終えたら再起動する。

### 起動するためのコマンド（できなければ管理者権限を持つコマンドプロンプトで）
* 起動
　例：C:\Apache24\bin>httpd -k start
* 停止
　httpd -k stop

### ブラウザ表示させるためのディレクトリ構造（httpd.confの設定によって変わる）
* C:\Apache24\
> Cドライブ直下にApacheファイルを置く
* C:\Apache24\cgi-bin
> CGIファイルはcgi-binディレクトリに置く
* C:\Apache24\htdocs
> htmlファイルはhtdocsディレクトリに置く

### URLをたたく
* 例（http://localhost/sample.html）

### コンパイルするときのコマンド(c++11バージョンを使う場合)
* C:\Apache24\cgi-bin > g++ -std=c++11 -o ex.cgi ex.cpp
