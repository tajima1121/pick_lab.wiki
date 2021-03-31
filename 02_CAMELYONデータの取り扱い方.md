=ASAPでCAMELYONのtiff画像を表示=
[https://github.com/Smart-Agent-and-Intelligence-Labs/CV-Projects/wiki/X_CAMELYON%E3%81%AEtiff%E7%94%BB%E5%83%8F%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B X_ASAPでCAMELYONのtiff画像を表示する]


=MATLABを使ってTIFFから第１レイヤーの画像を取り出す=

== MATLABでのTIFFから第１レイヤーの画像の読み込み==
* iMacProで、1時間位かかる
 >>T=imread('/Users/kindo/Documents/MATLAB/tumor_009-029.tif');

== MATLABで、画像を分割して、PNGフォーマットで書き出す（分割しないと書き出せない）==
* 以下の分割＆書き出し関数を作成して、MATLABのワークフォルダに cropAndSaveBlock.m という名前でセーブする

 function cropAndSaveBlock(bs) 
 save_loc ='./output'; 
 fileName = [save_loc, '/img', int2str(bs.location(1)), '_', int2str(bs.location(2)), '.png']; 
 imwrite(bs.data, fileName) 
 end

*　以下の　コマンドを実行する（iMacProで、1時間位かかる）
 >> blockSize=[2160 3840]; //4Kのサイズを指定する
 >> blockproc(T,blockSize,@cropAndSaveBlock);　//Tとして読み出した画像をblockSizeに分割して保存する