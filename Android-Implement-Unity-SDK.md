# Unityを使ったAndroidアプリへのLobi SDK組み込み手順

**※5.3.0より前のSDKを既に組み込んでいる方は、[移行ガイド](./transfer-5.3.0#android-unity)も参考にしてみてください**

## ダウンロード

まずは[Lobi SDKのGithub](http://github.com/kayac/Lobi)から、最新のSDKをダウンロードしてください。

Android Unityの組み込み時に必要なのは、基本的に`/Unity/Lobi.unitypackage`のみです。

## Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。

`Assets/LobiSDK/`と、LobiのAndroidプロジェクトファイル(`Assets/Plugins/Android/`以下)が作成されるはずです。

なおimportの際、必要でないファイルはチェックを外しても問題ありません。
LobiChat・LobiRanking・LobiRecのうち、組み込みたいSDKに合わせて、ファイルを選択して下さい。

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

なお、`Assets/LobiSDK/Scenes/`以下のファイルは、各SDKのGUIサンプルになっています。
最終的な組み込みには必ずしも必要ではありませんが、importしておくとメソッド呼び出しの例として動作します。

## AndroidManifest.xmlの設定

Lobi SDKをAndroid上で動かすには、apk書き出し時の設定ファイルである**AndroidManifest**(`Assets/Plugins/Android/LobiCore/AndroidManifest.xml`)の編集が必要です。

Android版SDKでは、[developer登録の際に作成した](Android-Introduction-LobiSDK#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)Client ID、SDKで作成するデフォルトのユーザー名を、このAndroidManifestで指定しています。

それぞれ、`com.kayac.lobi.sdk.clientId`・`com.kayac.lobi.sdk.accountBaseName`という名前の要素を見つけて、valueを書き換えて下さい。
(デフォルトでは、サンプルのClient IDが入っています)

```xml

    <application>
        <meta-data
            android:name="com.kayac.lobi.sdk.clientId"
            android:value="${クライアントID}" >
        </meta-data>
        <meta-data
            android:name="com.kayac.lobi.sdk.accountBaseName"
            android:value="Game User Default Name" >
        </meta-data>
```

またClient IDについてはもう1箇所、以下の部分にも記述する必要があります。
こちらも合わせて修正してください。

```
<activity
    android:name="com.kayac.lobi.sdk.activity.RootActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
    android:theme="@style/lobisdk_lobi_activity_theme"
    android:windowSoftInputMode="adjustResize">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="nakamapapp-${クライアントID}" />
    </intent-filter>
</activity>
```

## 各種機能の実装
 - [Chat機能の実装 (Android / Unity)](./Android-Implement-LobiChatSDK-Unity)
 - [Ranking機能の実装 (Android / Unity)](./Android-Implement-LobiRankingSDK-Unity)
 - [Rec機能の実装 (Anroid / Unity)](./Android-Implement-LobiRecSDK-Unity)