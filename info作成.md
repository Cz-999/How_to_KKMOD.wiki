	
____________________________________________________________


　　　　　　　　abdata
		　│
	　	  ├(abdata以下任意の場所に）.unity3d			　
		　│
		　└ studio
		　　　│
		      └ info 
			  │
			  └(info以下任意の場所にフォルダ"NAME"）	
				│					
				├ItemCategory_01_XXX.csv			
				│					
				├ItemGroup_"NAME".csv			
				│					
				└ItemList_01_XXX_YYY.csv		
____________________________________________________________
	




## info 各csv
	
info以下で各csvを読み込みます  
各csvを用いて、スタジオでアイテムグループの名称や  
アイテムの名称、色変え可能かどうか等を判断します  

![Studio_01](https://user-images.githubusercontent.com/75191616/100533586-6eed9f00-3249-11eb-87ed-cee9bed6e726.png)

各csvはファイル名を変更する必要がありますので注意してください  

csvファイルを編集する際、編集に使うソフトはExcelとメモ帳どちらでも良いです  
ただしメモ帳で編集する際は各セルの区分けとして`,`を使ってください  
![Studio_03](https://user-images.githubusercontent.com/75191616/100534815-4f10a800-3256-11eb-8bae-603ea9801d78.png)

## ItemGroup_`NAME`.csv  
**NAME**にはこのファイルが入っているフォルダ名を入れてください 
 


**ファイルの中身**



| グループ番号| 名称 |
:---:|:---: 
| XXX | "任意の名称を入れる" |



`XXX`にはほかのMODに被らないように任意の数字３桁を入れてください  
またこれ以下の解説内で`XXX`はすべて同じ数値を代入してください

## ItemCategory_01_XXX.csv
ファイル名の`XXX`はItemGroupで設定した数値を入れてください

**ファイルの中身**






ItemGroupと同様にYYYの数値と任意の名称を入れてください

## ItemList_01_XXX_YYY.csv
ファイルの名前の`XXX`、`YYY`は上記で設定した数値を入れてください

