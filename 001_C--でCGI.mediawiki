==CGIの基本動作==
# ブラウザに表示されているHTMLファイルのSubmitをクリックする（Apacheへ、自分のIPアドレスと変数（key1=value1&key2=vlaue2&.....）を送る）
# Apacheは指定されたCGIを呼び出し、変数を渡す
# C++で書かれたCGIは、変数を標準入力を通して、変数を受け取る
## 変数は連続した文字列で標準入力から入ってくるので、'&'をセパレータとしてkey=valueの単位にばらし、さらに'='をセパレータとしてkeyとvalueを得る手続きが必要です（この関数は誰かが作れば、みんな共通で使える典型ですね）。
# C++で書かれたCGIは、出力（普通は、HTMLファイル）をApacheへ渡す
# Apacheは、「自分のIPアドレス」へCGIの出力を送る
# ブラウザは、CGIの出力（普通はHTMLファイル）を表示する

* ブラウザ、Apache、CGIの間で、文字コードが統一もしくは正しく変換されないと、文字化けが起きる
* それを避けるには、文字を全て英語にする（試作段階はこれがおすすめ）、もしくは、文字コードをUTF-8に統一するのがよい
** その筋では有名なとほほさんのページは、いい資料です：[http://www.tohoho-web.com/wwwxx005.htm 文字化けしないようにするには - とほほのWWW入門]

==CGI サンプルコード==
* 金道が書こうかと思ったけど、分かりやすいサンプルコードがあったので、それの紹介で代えます
* もっとも下記のサンプルコードは、標準入力からの読読み込みを、少し古めでC++と言うよりCっぽく、fread(),stdinを使っています。
* この部分は、std::cinを使えばもっと簡単になります（[http://www.kijineko.co.jp/tech/cppsamples/stdin.html 参考URL])
** [http://programing-memo.blogspot.com/2011/05/ccgi-post.html POSTメソッドでデータを受け取る]
** GET methodによる方法も同じサイトにあります

==CGI環境変数==
* 自分の作成するCGIがどんな環境変数を外に発信しているのかを知ることは大切です。
** [http://www9.wind.ne.jp/venom/study/perl/Basic/env.html 環境変数一覧を得る方法の一つ（Perl)]
*** 東大に[http://soildb.en.a.u-tokyo.ac.jp/docs/Basic/env.html 同じページ]がある・・・どっちがパクリだ？？
** PHPだと、phpinfo()で得られる（らしい・・・、金道はPHPの経験はない）
** C++だと、[https://oshiete.goo.ne.jp/qa/3275123.html ここにある方法]になりそうですね