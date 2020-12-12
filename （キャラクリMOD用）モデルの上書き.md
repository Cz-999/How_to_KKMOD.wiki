# 3Dモデルファイルの読み込み、ファイルへの上書き  
## 各ファイルの読み込み  
1. スタジオMOD用ベースデータのCz_sample_MOD.unity3dをSB3Utilityで読み込みます  
2. 次に用意した3DモデルファイルをSB3Utilityで読み込みます  
左上のFileタブからOpenを選択し、ICO球.fbxを選択してください  

## モデルデータ上書き
1. 左下タブの右にあるマークをクリックして、Cz_sample_MOD.unity3dを選択します  
2. AnimaterタブからCz_main_0をダブルクリックしてメイン画面にCz_main_0を表示させます
![S_unity3d_02](https://user-images.githubusercontent.com/75191616/100537127-25ad4780-3269-11eb-9bbc-bfb5137de76c.png)  

3. 中央タブからMeshを選択、Mein_dataを選択します  
4. 右画面のGotoFrameを押して中央画面でObjectTreeタブを開きます  
![S_unity3d_03](https://user-images.githubusercontent.com/75191616/100537180-97859100-3269-11eb-9c5c-b82d8b6c4174.png)  

5. 左下タブの右にあるマークをクリックして、ICO球.fbxを選択します  
ICO球(unskinned)をMain_dataにドラッグ&ドロップします  
![S_unity3d_04](https://user-images.githubusercontent.com/75191616/100537253-25617c00-326a-11eb-9299-8a4774e1825b.png)  

6. 以下の画面が出てくるので、上からMerge Replace CopyNearest Submesh を選択してOKを押します
![S_unity3d_05](https://user-images.githubusercontent.com/75191616/100537325-d7994380-326a-11eb-92a0-b685c90299d1.png)　　

以上でモデルデータの上書きは完了です
## 上書きオプションについて
今回使った上からMerge Replace CopyNearest Submeshの上書きだと  
上書きされるデータのボーン、ウエイトの設定が上書きするデータに大まかにコピーされます  
もしボーン、ウエイトを設定しているモデルデータを上書きしたいときは  
上からReplace Replace Replace SubmeshでOKを押すと完全に上書きされます  
スタジオMODではあまり出番がありませんが、衣装MODだと時々使います  
