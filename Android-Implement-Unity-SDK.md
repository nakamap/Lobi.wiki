# Unityを使ったAndroidアプリへのLobi SDK組み込み手順

## ダウンロード

まずは[Lobi SDKのGithub](http://github.com/kayac/Lobi)から、最新のSDKをダウンロードしてください。

Android Unityの組み込み時に必要なのは、基本的に`/Unity/Lobi.unitypackage`のみです。

## Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。

`Assets/LobiSDK/`と、LobiのAndroidプロジェクトファイル(`Assets/Plugins/Android/`以下)が作成されるはずです。

なおimportの際、必要でないファイルはチェックを外しても問題ありません。
LobiChat・LobiRanking・LobiRecのうち、組み込みたいSDKに合わせて、ファイルを選択して下さい

 - 必ず必要なファイル
    - `Assets/LobiSDK/Scripts/LobiAPIStatusCode.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreBridge.cs`
    - `Assets/Plugins/Android/LobiCore/`

 - LobiChatで必要なファイル
    - `Assets/LobiSDK/Scripts/LobiChatAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiChatBridge.cs`
    - `Assets/Plugins/Android/LobiChat/`

 - LobiChatで必要なファイル
    - `Assets/LobiSDK/Scripts/LobiRankingAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRankingBridge.cs`
    - `Assets/Plugins/Android/LobiRanking/`

 - LobiRecで必要なファイル
    - `Assets/LobiSDK/Scripts/LobiRec.cs`
    - `Assets/LobiSDK/Scripts/LobiRec.prefab`
    - `Assets/LobiSDK/Scripts/LobiRecAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecCamera.cs`
    - `Assets/Plugins/Android/LobiRec/`

## AndroidManifest.xmlの設定

(準備中)