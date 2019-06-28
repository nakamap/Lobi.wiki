# Unityを使ったAndroidアプリへのLobi SDK組み込み手順

**※5.3.0より前のSDKを既に組み込んでいる方は、[移行ガイド](./transfer-5.3.0#android-unity)も参考にしてみてください**

## Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。

`Assets/LobiSDK/`と、LobiのAndroidプロジェクトファイル(`Assets/Plugins/Android/`以下)が作成されるはずです。

なお、`Assets/LobiSDK/Scenes/`以下のファイルは、各SDKのGUIサンプルになっています。
最終的な組み込みには必ずしも必要ではありませんが、importしておくとメソッド呼び出しの例として動作します。

## AndroidManifest.xmlの設定

Lobi SDKの動作には、`AndroidManifest.xml`の編集が必要です。

組み込み先アプリの`AndroidManifest.xml`のapplicationタグ内に以下を追加して下さい。
なお、[developer登録の際に作成した](Android-Introduction-LobiSDK#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)Client IDが必要です。

※ `[組み込み先アプリのpackage name]`、`[Client Id]`、`[ChatSDKで作成するアカウントのデフォルトのユーザー名]`をそれぞれ置き換えてください。

```xml

<!-- Chat SDKで使用するFileProvider -->
<provider
    android:name="android.support.v4.content.FileProvider"
    android:authorities="[組み込み先アプリのpackage name].lobichatfileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/provider_paths" />
</provider>

<!-- Client Id -->
<meta-data
    android:name="com.kayac.lobi.sdk.clientId"
    android:value="[Client Id]" />

<!-- ChatSDKで作成するアカウントのデフォルトのユーザー名 -->
<meta-data
    android:name="com.kayac.lobi.sdk.accountBaseName"
    android:value="[ChatSDKで作成するアカウントのデフォルトのユーザー名]" >
</meta-data>

<!-- Chat SDKのActivityを起動するintent filter -->
<activity android:name="com.kayac.lobi.sdk.activity.RootActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="nakamapapp-[Client Id]" />
    </intent-filter>
</activity>
```

## 各種機能の実装
 - [Ranking機能の実装 (Android Unity)](./Android-Implement-LobiRankingSDK-Unity)
 - [Rec機能の実装 (Anroid Unity)](./Android-Implement-LobiRecSDK-Unity)
