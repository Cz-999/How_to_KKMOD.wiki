#  準備するもの
##   Unity 2018.4.29f1
必ずバージョンを合わせてください  
以下からダウンロードできます  
https://unity3d.com/jp/unity/qa/lts-releases  

## Build_unity3d_project
デフォルトのプロジェクトに以下のアセットとサンプル音声を追加したファイルを作成しました  
[ここ](https://github.com/Cz-999/How_to_KKMOD/releases/tag/Build_unity3d_project)からDLしてください



### 参考 追加したアセット（DLする必要はありません）  



1. Asset Bundles-Browser  
https://github.com/Unity-Technologies/AssetBundles-Browser  

2. Asset Bundle Manager  
https://github.com/SadPandaStudios/AssetBundleManager



## 音声ファイル(.mp3 or .ogg)  
追加したい音声ファイルを用意してください  
ファイル名は後々の事を考えてわかりやすく短いファイル名にしておきましょう  
(.csvファイルが作りやすくなります）  



# フローチャート
1. unityでBuild_unity3d_projectを開く
2. 音声ファイルをプロジェクトに追加する
3. 音声ファイルをAssetBundleに追加
4. AssetBundle(.unity3d)を出力、完成

## 1. unityでBuild_unity3d_projectを開く  
Build_unity3d_projectを解凍、unityを開き  
以下画像右上のOpenから解凍した中身を選択します  

![unity01](https://user-images.githubusercontent.com/75191616/105572491-c49e7d80-5d9a-11eb-862a-c3a44e71e43e.png)



## 2. 音声ファイルをプロジェクトに追加する
エクスプローラーからBuild_unity3d_projectを開き、Assetフォルダ以下に音声ファイルを追加します  
追加したのち、unityウィンドウを開くと音声ファイルが読み込まれ、.metaファイルが自動で作成されます  

![unity02](https://user-images.githubusercontent.com/75191616/105572606-7dfd5300-5d9b-11eb-98f2-95ae1c698d2e.png)

## 3. 音声ファイルをAssetBundleに追加する
unityの下画面で音声ファイルがあるフォルダを開き、音声ファイルを複数選択します  
次に右下画面のAssetBundle横のプルダウンメニューを開いてNewをクリック  
プルダウンメニューに入力できるようになるので、任意の名前.unity3dと記入しましょう(今回はtest.unity3dとしました)  
![unity03](https://user-images.githubusercontent.com/75191616/105572763-85712c00-5d9c-11eb-889c-872e8e9c688f.png)  
![unity04](https://user-images.githubusercontent.com/75191616/105573037-14cb0f00-5d9e-11eb-83f0-228ab1c54690.png)  

## 4. AssetBundle(.unity3d)を出力、完成
音声ファイルを複数選択して、右下画面AssetBundle横のプルダウンメニューで先ほど作成した.unity3dを選択します  
次にタブメニューからwindow → Asset Bundle Browser　を開きます  
![unity05](https://user-images.githubusercontent.com/75191616/105573273-b141e100-5d9f-11eb-919c-43de3e26d5aa.png)  
![unity06](https://user-images.githubusercontent.com/75191616/105573259-92dbe580-5d9f-11eb-8575-fab96ac2493e.png)  
出てきたウィンドウでoutput pathで出力先を変更（変更しなくても大丈夫です）  
buildタブを選択、buildを実行します  
![unity07](https://user-images.githubusercontent.com/75191616/105573301-e64e3380-5d9f-11eb-829e-47fc78a525c9.png)  
output pathで指定したフォルダに音声入り.unity3dが作成されます  
![unity08](https://user-images.githubusercontent.com/75191616/105573403-afc4e880-5da0-11eb-98f9-442d52f0417c.png)  




