# Lobi SDK導入までのフロー
- [Lobi Developer アカウント登録](#3)
- [導入](#4)

<a name="3"></a>

## Lobi Developer アカウント登録

- [アカウント登録 / アプリケーション登録](#3.1)
- [Client IDの発行](#3.2)

<a name="3.1"></a>

### アカウント登録 / アプリケーション登録

各LobiSDKの利用はLobi Developerへのアカウント登録(無料)が必要になります。  
[https://developer.lobi.co/](https://developer.lobi.co/)よりアカウント登録を行ってください。  
LobiSDKのアカウント登録は  

- Twitter 
- Facebook
- メール

での登録を受け付けています。  

Lobi SDKのご利用はアカウント登録後、[ダッシュボード](https://developer.lobi.co/myapps)ページ内にて利用する機能（チャット・REC・ランキング）を登録してください。

<a name="3.2"></a>

### Client IDの発行 

アプリケーションの登録(本登録まで行ってください)後、[ダッシュボード](https://developer.lobi.co/myapps)ページに登録いただいたアプリケーションが表示されるようになります。  

登録いただいたアプリケーション画面に遷移し、基本情報内にClient IDが発行されていることを確認してください。  
このClient IDは、導入時にプログラムコード内に記述する必要があるIDです。  

<a name="4"></a>

## 導入

### 組み込み(ネイティブ)について

#### ダウンロード

まずは[Lobi SDKのGithub](http://github.com/kayac/Lobi)から、最新のSDKをダウンロードしてください。
`/Android` 以下が、Androidネイティブ用のSDK一式になっています。

#### ライブラリプロジェクト組み込み

Eclipseを起動して、LobiCore・LobiChat・LobiRanking・LobiRecのうち、必要なものをライブラリプロジェクトとしてインポートしましょう。
([File] -> [New] -> [Android Project from Existing Code])

各ディレクトリがそのままライブラリプロジェクトとして動作するようになっています。

なおLobiChat・LobiRanking・LobiRecについては、[Properties] -> [Android]から、Libraryとして**LobiCoreを追加**しておいてください。

その後、組み込みたいアプリの[Properties] -> [Android] -> [Library] -> [Add]で
使いたいモジュールを選択してください。

LobiCoreは選択必須、その他のモジュール(LobiChat・LobiRanking・LobiRec)は
使いたいものだけを選択してください。

#### AndroidManifestの編集

Lobi SDKの動作には、 `AndroidManifest.xml` の編集が必要です。

 - `LobiCore/AndroidManifest.xml` には、どのSDKでも共通して必要な、
 - `LobiChat/AndroidManifest.xml`・`LobiRanking/AndroidManifest.xml`・`LobiRec/AndroidManifest.xml` には、それぞれのモジュールで必要な、

permission・activity・receiver・serviceが記述されていますので、利用したいモジュールに応じて必要な設定をコピーするようにして下さい。

 - [LobiCore用AndroidManifest (permission・activity・receiver・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiCore/AndroidManifest.xml)
 - [LobiChat用AndroidManifest (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiChat/AndroidManifest.xml)
 - [LobiRanking用AndroidManifest (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiRanking/AndroidManifest.xml)
 - [LobiRec用AndroidManifest (permission・activity・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiRec/AndroidManifest.xml)

また、AndroidManifestには、先ほど作成したClient ID、SDKで作成するデフォルトのユーザー名を指定する必要があります。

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

またClient IDは、`com.kayac.lobi.sdk.activity.RootActivity`のintent-filter内にも記述する必要があります。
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

### 初期化(LobiCore.setupの呼び出し)

 - Lobi SDKの機能を実際に使う前には、必ず `LobiCore.setup(Context context)` を呼び、初期化を行う必要があります。
 - 基本的には、最初に起動するActivityの中で実行すれば問題ありません。
 - 最初に起動される可能性のあるActivityが複数ある場合は、そのすべてのActivityで`LobiCore.setup(Context context)`を呼び出すようにして下さい。setupが既に完了しているときにsetupを呼び出しても、2重に初期化処理は走らないようになっています。

======================

- [Lobi チャットの実装・導入方法(Android)](https://github.com/nakamap/docs/wiki/Android-SDK-Docs)  
- [Lobi ランキングの実装・導入方法(Android)](./Android-LobiRankingSDK-Docs)  