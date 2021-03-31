## Apache　インストールから起動まで
・PA-Projectsより：[参考wiki](https://github.com/Smart-Agent-and-Intelligence-Labs/PA-Projects/wiki/C%EF%BC%8B%EF%BC%8B%E3%81%A7%E3%81%AECGI%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  
・Apacheを起動させるコマンド`httpd -k start`を使うには、Apacheをサービスとして登録する必要がある：[参考サイト](https://www.adminweb.jp/apache/install/index3.html#section3)

## <font color="Red">躓き</font>  
・ローカルにある画像を表示させるにはファイル名の前に`\`を入れる  
例：`std::cout << "<img src='\c_normal_0.png'>" << std::endl;`