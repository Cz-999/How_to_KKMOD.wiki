○必要なファイルについて  
スタジオ用とキャラメイク用それぞれ必要なファイルが異なりますので注意してください
	
__________＿＿＿キャラメイク用＿＿＿＿＿＿＿＿＿＿＿_______________

	.zipmod
	　　│
	　　├　manifest.xml						　			　　　　　　　	
	　　│
	　　└　abdata
		　│
		　├ chara
		　│    │
		　│    └ (以下任意の場所） 
		　│         │ 
		　│         ├ サムネイル用.unity3d
		　│         │
		　│         └ モデルデータ用.unity3d
		　│
		　└  list
		　     │
		　     └ characustom
                        │
                        └ アイテムリスト用.csv
__________＿＿＿__________＿＿＿＿＿＿＿＿＿＿＿_______________
	
## manifest.xml

**スタジオ、キャラメイク共通です**  
MODの内部的な名前を決めます  
他のMODとGUIDとNAMEが被らないようにしてください 
 
&nbsp;`<manifest schema-ver="1">`  
&nbsp;　&nbsp;　`<guid>`__GUIDを記入する__`</guid>`  
&nbsp;　&nbsp;　`<name>`__NAMEを記入する__`</name>`  
&nbsp;　&nbsp;　`<version>`__バージョン情報を記入する__`</version>`  
&nbsp;　&nbsp;　`<author>`__作者名を記入する__`</author>`  
&nbsp;　&nbsp;　`<description></description>`  
&nbsp;　&nbsp;　`<website>`__自由欄__`</website>`  
&nbsp; `</manifest>`  


## サムネイル用.unity3d
アイテムのサムネイル用の画像を格納しています
chara以下ならどこにおいてもかまいません  
（後述のモデルデータ用.unity3dファイルに同梱することもできます）
## モデルデータ用.unity3d
	
アイテムのモデルデータを格納しています  
chara以下ならどこにおいてもかまいません      
詳細は[別ページ](https://github.com/Cz-999/Cz_MOD/wiki/.unity3d%E3%81%AE%E6%BA%96%E5%82%99)にて解説します


##  アイテムリスト用.csv
	
characustom以下で各csvを読み込みます  
csvを用いて、アイテムの名称やどの衣装枠で選択できるか、
アイテムの属性、サムネイル画像を判断します 

各csvはファイル名が重複しないようにする必要がありますので注意してください  

csvファイルを編集する際、編集に使うソフトはExcelとメモ帳どちらでも良いです  
ただしメモ帳で編集する際は各セルの区分けとして`,`を使ってください  
![Studio_03](https://user-images.githubusercontent.com/75191616/100534815-4f10a800-3256-11eb-8bae-603ea9801d78.png)

