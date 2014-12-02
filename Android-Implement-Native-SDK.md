# AndroidネイティブアプリへのLobi SDK組み込み手順

**※5.3.0より前のSDKを既に組み込んでいる方は、[移行ガイド](./transfer-5.3.0)も参考にしてみてください**

## ダウンロード

まずは[Lobi SDKのGithub](http://github.com/kayac/Lobi)から、最新のSDKをダウンロードしてください。
`/Android` 以下が、Androidネイティブ用のSDK一式になっています。

## ライブラリプロジェクト組み込み

Eclipseを起動して、LobiCore・LobiChat・LobiRanking・LobiRecのうち、必要なものをライブラリプロジェクトとしてインポートしましょう。
([File] -> [New] -> [Android Project from Existing Code])

各ディレクトリがそのままライブラリプロジェクトとして動作するようになっています。

なおLobiChat・LobiRanking・LobiRecについては、[Properties] -> [Android]から、Libraryとして**LobiCoreを追加**しておいてください。

その後、組み込みたいアプリの[Properties] -> [Android] -> [Library] -> [Add]で
使いたいモジュールを選択してください。

LobiCoreは選択必須、その他のモジュール(LobiChat・LobiRanking・LobiRec)は
使いたいものだけを選択してください。

## AndroidManifestの編集

Lobi SDKの動作には、`AndroidManifest.xml`の編集が必要です。

Lobi SDK側で使用するpermission・activity・receiver・serviceを、組み込み先アプリの`AndroidManifest.xml`に追加して下さい。

なお追加するべき設定は、どのモジュールを利用するかによって異なります。
以下のサンプルから、使いたいモジュールの設定をコピーして、組み込み先の`AndroidManifest.xml`に追加するようにして下さい。

(※LobiCoreのサンプルにある記述は、どのモジュールを使う場合でも必須です。)

 - [LobiCore AndroidManifestサンプル (permission・activity・receiver・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiCore/AndroidManifest.xml)
 - [LobiChat AndroidManifestサンプル (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiChat/AndroidManifest.xml)
 - [LobiRanking AndroidManifestサンプル (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiRanking/AndroidManifest.xml)
 - [LobiRec AndroidManifestサンプル (permission・activity・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiRec/AndroidManifest.xml)

また、AndroidManifestには、[developer登録の際に作成した](Android-Introduction-LobiSDK#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)Client ID、SDKで作成するデフォルトのユーザー名を指定する必要があります。

それぞれ、applicationの中に、`com.kayac.lobi.sdk.clientId`・`com.kayac.lobi.sdk.accountBaseName`というmeta-dataを追加して下さい。

```
<meta-data
    android:name="com.kayac.lobi.sdk.clientId"
    android:value="${クライアントID}" >
</meta-data>
<meta-data
    android:name="com.kayac.lobi.sdk.accountBaseName"
    android:value="Game User Default Name" >
</meta-data>
```

またClient IDは、`com.kayac.nakamap.sdk.auth.NakamapAuchCallbackService`・`com.kayac.lobi.sdk.activity.RootActivity`のintent-filter内にも記述する必要があります。
こちらも合わせて修正してください。

```
<service android:name="com.kayac.nakamap.sdk.auth.NakamapAuthCallbackService" android:exported="true">
    <intent-filter>
        <action android:name="com.kayac.nakamap.NAKAMAP_APP_AUTH_CALLBACK_${クライアントID}" />
    </intent-filter>
</service>
```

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

### 初期化(LobiCore.setupの呼び出し)

 - Lobi SDKの機能を実際に使う前には、必ず `LobiCore.setup(Context context)` を呼び、初期化を行う必要があります。
 - 基本的には、最初に起動するActivityの中で実行すれば問題ありません。
 - 最初に起動される可能性のあるActivityが複数ある場合は、そのすべてのActivityで`LobiCore.setup(Context context)`を呼び出すようにして下さい。setupが既に完了しているときにsetupを呼び出しても、2重に初期化処理は走らないようになっています。

