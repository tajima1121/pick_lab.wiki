### ・Error処理について(小林)
####  ・CGI等でアプリケーションを開発する際には、どこでエラーが起きているか把握することは必須である．
##  void型、errorメッセージをtxt出力する関数を記述する．
```
void error_out(string message){//error内容表示
    //エラー内容を書き込み、上書き
    ofstream outputfile("./error/error_details.txt");
    //error内容
    outputfile << message << "\n";
    cout << "error" << endl;
    outputfile.close();
}
```
##  エラー処理を行いたい関数内でerrorメッセージを決める．
### --例:ファイル読みこみエラー--
```
    fs.open(filename, ios::in);//ios::in 読み取り専用
    if(!fs) {//error処理
        string message = "There is no file[" + filename + "]@get_file_lines()";//この様にメッセージの形式を決めてmessege変数に代入
        error_out(message);//エラー内容ファイル書きこみ
        exit(1);
    }else{
```
## Errorメッセージの形式

>"There is no file[" + filename + "]@get_file_lines()";

#### ・どの変数にどんな値が入っていて、どの関数でErrorが起きているかわかる様なフォーマットが好ましい．
