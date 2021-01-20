
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿

	.zipmod
	　　│
	　　├　manifest.xml						　			　　　　　　　	
	　　│
	　　└　abdata
		　│
	　	  ├(abdata以下任意の場所に）.unity3d			　
		　│
		　└ studio
		　　　│
		      └ info 
			  │
			  └(info以下任意の場所にフォルダ"XXX"）	
				│					
				├Voice_01_XXX_YYY.csv			
				│					
				├VoiceCategory_01_XXX.csv		
				│					
				└VoiceGroup_"NAME".csv			
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
	
## manifest.xml

MODの内部的な名前を決めます  
他のMODとGUID、NAMEが被らないようにしてください 
 
&nbsp;`<manifest schema-ver="1">`  
&nbsp;　&nbsp;　`<guid>`__GUIDを記入する__`</guid>`  
&nbsp;　&nbsp;　`<name>`__NAMEを記入する__`</name>`  
&nbsp;　&nbsp;　`<version>`__バージョン情報を記入する__`</version>`  
&nbsp;　&nbsp;　`<author>`__作者名を記入する__`</author>`  
&nbsp;　&nbsp;　`<description></description>`  
&nbsp;　&nbsp;　`<website>`__自由欄__`</website>`  
&nbsp; `</manifest>`  



## .unity3d
	
音声データを格納しています
abdata以下ならどこにおいてもかまいません  
（筆者はinfoフォルダに置いています）  
作り方はこちら  


## info 各csv
	
info以下で各csvを読み込みます  
各csvを用いて、スタジオでボイスグループの名称を決めます   
各csvファイルの編集等は少し複雑になるのでこちらで解説します  




