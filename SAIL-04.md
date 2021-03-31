== SAIL-04：金道研の研究用主力PC＆固定IPを持つサーバ ==
* 管理者：金道、学生管理者：芦川（2020.07.30-)
* IP adress: [http://202.13.171.27]
* ドメイン名：[http://sail-04.etc.kanazawa-it.ac.jp sail-04.etc.kanazawa-it.ac.jp]
* 機能定義：　研究及び実験用の共用PC&サーバ
** 金道研のメンバー（教員および学生）は、上記機能定義に合致しかつ後述の禁止事項に反しない範囲で自由に利用できる。
* 禁止事項：
** 法律、大学のルールに反する行為のための利用
** 研究室活動外の利用
** ドキュメントの作成
** コーディング
*** 短時間のデバッグを除く。但し、他のメンバーのコンソール利用希望が優先する

* 使用上の注意：
** 自分以外の人のプログラムが稼働している前提で使って下さい
*** 他のメンバーがメンテナンスしたい場合等には、気持ちよくコンソールを譲りましょう
** SAIL-04のディスクを標準のデータ置き場にしないこと。ディスク容量は、不要データが溜まることを回避するために、あえて小さくしてあります。

* アカウント作成基準
** 管理者は、金道および学生管理者のみ。それ以外の管理者アカウントの作成は禁止
** 研究室共用アカウント： SAIL (パスワードは口頭で展開)
** 新規アカウント
*** タイプは、「通常」に限る
*** 新規アカウントの命名規則
*** フルネームは本名の漢字の「氏名」
*** アカウント名は本名のローマ字の姓（区別できない時は、ローマ字の名前を加える）
*** 上記のルールに従わないアカウントは、管理者が見つけ次第、'''警告なしに削除'''する

== apacheの設定 ==
*2020/09/10日現時点
** インストールしたApacheのフォルダはC:Users\SAIL\Desktop\Apache24に置いた。
** 設定ファイル(httpd.conf)はC:Users\SAIL\Desktop\Apache24\confの中にある。
** C:\Apache24\htdocs に置いたhtmlファイルはhttp://localhost:8080/○○.htmlで見れる(サーバ起動時)
** サーバのルートは37行目Define SRVROOT "C:Users\SAIL\Desktop\Apache24"で指定している。
** ポート番号は8080で設定した。60行目、228行目
** CGIディレクトリの設定 369/385行目 ScriptAlias /cgi-bin/ "CGI設置ディレクトリを指定"
** ApacheでPythonを動かす 389行目、434行目に.pyを追加記載。266行目Options Indexes FollowSymLinksをOptions Indexes FollowSymLinks ExecCGIに変更した。
** C:Users\SAIL\Desktop\Apache24\binの中のhttpd.exeでサーバ起動

==CGIの作成上の注意点==
* C言語/C++のコードを表示する場合
** 1.実行ファイル(.exe)の拡張子を.cgiに変更する。
** 2.そのファイルをC:Users\SAIL\Desktop\Apache24\cgi-bin の中に入れる。
** 3.ブラウザからhttp://localhost:8080/cgi-bin/〇〇.cgi にアクセスする。
** C:\Apache24\cgi-bin 上でcファイルをコンパイルするとエラーが起きるので、別の場所でコンパイルした実行ファイルを持ってきたほうが良さそう。

* Pythonで書かれたコードを表示する場合
** 1.ファイルの1行目に　#!C:\Users\SAIL\AppData\Local\Programs\Python\Python35\python.exe　と記述する(Pythonまでのpath)
** 2.pythonのファイルをC:Users\SAIL\Desktop\Apache24\cgi-bin の中に入れる。
** 3.ブラウザからhttp://localhost:8080/cgi-bin/〇〇.py にアクセスする。

* 外部PCからアクセスする場合
** SAIL04は学内LANに接続されているため、学内LAN(リモートVPNからは可)に接続していなければならない。
** ブラウザから http://202.13.171.27:8080/cgi-bin/ファイル名 にアクセスする。
** 例 http://202.13.171.27:8080/cgi-bin/HelloWorld.cgi

== WindowsPCからのアクセス==
=== リモートログイン（下記を修正すること） ===
* Windows Command Prompt> ssh SAIL@sail-04.kanazawa-it.ac.jp 
** もしくは、>ssh SAIL@202.13.171.27 
* パスワードは、展開済のものを入力する
===ファイル共有（下記を修正すること）===
* Windowsの「資格情報マネージャ」に、SAIL-04のIPアドレス、ユーザアカウント（例：ユーザ＝SAIL,パスワード=別途伝達)を登録する
* （未確認）Windowsの「ファイル名を指定して実行」に、SAIL-04のIP Adress(¥¥202.13.171.27)を直打ち実行すると、エクスプローラが立ち上がり、SAILで入った場合、SAILのホームディレクトリ以下、およびパブリックフォルダが見える
*(SAIL-01のトラブル事例)
** PCWindowsから、SAIL-01のファイルが直接ひらけないことがある@2020.04.23
** Chromeだと開ける場合がある
**Windowsの場合、デフォルトではsshが有効になっていないので[リンク先](https://qiita.com/TukamotoRyuzo/items/7bd4ff6810421bdc9924)のような処理が必要
 
== インストールしたソフト（必ず記入すること） ==
*'''メールソフトのインストールは禁止です'''（個人情報がPCに入ることを防ぐため）
* GoogleChrome 20200731
* GitBash(windows用git) 20200731
* Atom(Editor) 20200731
* Open ssh Server 20200804
* Visual Studio2019 20200806 
* Apache 2.4.46 win64 VS16 20200907
* Python3.5系 使用できるライブラリの関係で少しverを下げた 20200908
* MinGW(gcc)9.2.0 ([https://qiita.com/pengincoalition/items/2bc1e0a80b114d6c49a6 参考]) 20200908
* LAN DISK CONNECT 20210304
== 停止手順　→ 起動 （修正すること）==
# 停止開始
# 停止時間を事前に研究室内へ、スケジューラ＆メールで知らせる（前日が望ましい。最低１時間前にはメールで連絡する）
# Terminalから：% who と打って、ログインしているユーザが自分だけだと確認する([https://xtech.nikkei.com/it/article/COLUMN/20060228/230998/ 参考])
## いい気分の時なら、誰かログインしていたらメールの一本位打ってあげてもいい
# シャットダウンする
# 停止終了
# 起動開始
# 起動のため、電源を入れる
# 管理者でログインし、ブラウザを立ち上げて、http://127.0.0.1/ にアクセスし、apacheが立ち上がっているか確認する
## It works! Here is the default directory. が表示されたら、apacheは立ち上がっている
## 表示されない場合は、Terminalを開いて、% sudo apachectl start と打ってapacheを起動させる
# Redmineを立ち上げ（Redmineのコントロールウィンドウが開いたら、Startをクリックでよい）、[http://www.max.hi-ho.ne.jp/kindo/image_for_github/SetupRedmine.png 外部PCから使えるようにNetwork設定]をし、他のPCからアクセスできるか確認する
# Windowsの「ファイル名を指定して実行」に、SAIL-01のIP Adress(¥¥202.13.171.16)を直打ち実行すると、エクスプローラが立ち上がり、SAILで入った場合、SAILのホームディレクトリ以下、およびパブリックフォルダが見えることを確認する
# 起動終了

== 基本情報 （修正記入のこと）==
* 2020.07.29 購入（金道研立上げ予算)
* 研究室管理番号　KIT-KINDO-SU-COMPUTER-B｜大学資産管理番号：(未定)
** -01:  DELL Precision 7920 Tower 10Core 48Gメモリ NVIDIA Quadro P400-2G　512G-SSD+500G-HDD　Windows10 Pro Workstation
** -02: IO-Data 32inch 4K monitor(未納入)
** -03: 付属マウス
** -04: 付属keyboard
** -05: APC UPS [https://cyber.apc.co.jp/product/ups/apc_rs/index.html RS550]
*** （実施すべきこと）UPSの自動シャットダウンソフトを設定すること
*** （実施すべきこと）設定情報をここに記載すること