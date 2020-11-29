
***at first  
I'm Japanese and I'm not good at English  
I am translating using machine translation  
Please let us know if there are any typographical errors or grammatical errors.***  

# Cz style MOD making tips

## MOD for studio
### File Configuration
#### For the required files
Different files are needed for studio and character makeup
	
__________＿＿＿fot Studio＿＿＿＿＿＿＿＿＿＿＿_______________

	.zipmod
	　　│
	　　├　manifest.xml						　			　　　　　　　	
	　　│
	　　└　abdata
		　│
	　	  ├(anywhere under abdata）.unity3d			　
		　│
		　└ studio
		　　　│
		      └ info 
			  │
			  └(anywhere under info make folder "NAME"）	
				│					
				├ItemCategory_01_XXX.csv			
				│					
				├ItemGroup_"NAME".csv			
				│					
				└ItemList_01_XXX_YYY.csv		
__________＿＿＿__________＿＿＿＿＿＿＿＿＿＿＿_______________
	
## manifest.xml

Decide on a name for your mod's ID 
Make sure the GUID and NAME do not overlap with other mods
 
&nbsp;`<manifest schema-ver="1">`  
&nbsp;　&nbsp;　`<guid>`__write GUID__`</guid>`  
&nbsp;　&nbsp;　`<name>`__write NAME__`</name>`  
&nbsp;　&nbsp;　`<version>`__write ver__`</version>`  
&nbsp;　&nbsp;　`<author>`__write author__`</author>`  
&nbsp;　&nbsp;　`<description>``</description>`  
&nbsp;　&nbsp;　`<website>`__Free column__`</website>`  
&nbsp; `</manifest>`  



## .unity3d
	
Stores model data for items
It doesn't matter where it is below abdata  
（I put it in the same place as the .csv file）  
Details will be explained on [another page](https://github.com/Cz-999/Cz_MOD/wiki/.unity3d)



## info and .csv
	

Read each csv files under info  

 

Using each csv, Judge the name of the item group, item name, whether the color can be changed, and etc. 

![Studio_01](https://user-images.githubusercontent.com/75191616/100533586-6eed9f00-3249-11eb-87ed-cee9bed6e726.png)

be careful about each csv files must change filename 


When editing a csv file, you can use Excel or notepad  
However, when editing with Notepad, please use `,` as the division of each cell. 
![Studio_03](https://user-images.githubusercontent.com/75191616/100534815-4f10a800-3256-11eb-8bae-603ea9801d78.png)

## ItemGroup_`NAME`.csv  
For **NAME**, enter the name of the folder that contains this file 
 


**The contents of the ItemGroup file**



| グループ番号| 名称 |
:---:|:---: 
| XXX | "Enter any name" |



Enter any 3 digits in `XXX` so that it will not be covered by other mods. 
Also, in the explanation below, substitute the same numerical value for all `XXX`.

## ItemCategory_01_XXX.csv
For `XXX` in the file name, enter the value set in ItemGroup.

**The contents of the ItemCategory file**



| カテゴリー番号| 名称 |
:---:|:---: 
| YYY | "Enter any name" |


Enter the YYY number and any name as in the Item Group.

## ItemList_01_XXX_YYY.csv
For the file names `XXX` and` YYY`, enter the values ​​set above.

**ファイルの中身**


| 管理番号| 大きい項目 |中間項目| 名称 |マニフェスト| バンドルパス |ファイルパス| 子の接続先 |アニメがあるか| 色替え |柄 |色替え(カラー２)| 柄 |カラー３ |柄 |拡縮判定| エミッション |
:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
| Enter any number | XXX | YYY | "Enter any name" | abdata| （Fill in the .unity3d path） | （.unity3d animator name） | "null" | "T/F" | "T/F" | "T/F" | "T/F" | "T/F" | "T/F" | "T/F" | "T/F" | "T/F" |


Please make sure that the `管理番号` is not covered in this mod.  


For `大きい項目` and` 中間項目`, enter the above XXX and YYY, respectively.
  
`マニフェスト` is fixed at ** abdata ** 

For `バンドルパス`, enter the .unity3d file path from under the studio file.  

In `ファイルパス`, enter the animator name that stores the target model data in .unity3d (reference image below). 

`子の接続先` is fixed at ** null　(Please do not write anything) ** 

__Enter True or False in all fields below__  

`色替え` and` 柄` allow you to change the color and pattern in the studio, respectively.  
However, you need to set the color map in .unity3d

The `拡縮判定` determines whether scaling is possible in the studio.
Basically fixed to True  
 
I'm not sure about `エミッション`
I would appreciate it if anyone could teach me.

You can register multiple items by changing these various numerical values ​​and writing them in the next column.

**ファイルパス (animeter name) location**  
![Studio_02_f](https://user-images.githubusercontent.com/75191616/100534872-2ccb5a00-3257-11eb-90d7-46bb04e9d9ee.png)



