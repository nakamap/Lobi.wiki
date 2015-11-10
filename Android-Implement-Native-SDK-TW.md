# 將Lobi SDK安裝至Android原生應用程式的流程

**※已安裝SDK 5.3.0以下版本的用戶，請同時參閱[遷移指南](./transfer-5.3.0-TW)**

## 下載

請先至[Lobi SDK的Github](http://github.com/kayac/Lobi)下載最新版SDK。
您可在`/Android`路徑下，找到Android原生應用程式專用的SDK。

## 安裝函式庫專案

啟動Eclipse後，請將LobiCore、LobiChat、LobiRanking、LobiRec中想新增的功能匯入為函式庫專案。
([File] -> [New] -> [Android Project from Existing Code])

各目錄可直接作為函式庫專案運行。

此外，有關LobiChat、LobiRanking、LobiRec，請先從[Properties] -> [Android]，將**LobiCore新增**為函式庫（Library）。

完成上述步驟後，再從欲安裝之應用程式的路徑[Properties] -> [Android] -> [Library] -> [Add]，
選擇您要使用的模組。

除了LobiCore是一定要選擇的必要項目外，
您可自由選擇要使用的模組（LobiChat、LobiRanking、LobiRec）。

## 編輯AndroidManifest

運行Lobi SDK前，必須先編輯`AndroidManifest.xml`。

請將Lobi SDK中所使用的permission、activity、receiver、service，新增至預定安裝之應用程式的`AndroidManifest.xml`中。

依照您所使用的模組，必須新增的設定將有所不同。
請從下列範例中，複製您要使用的模組設定，新增至預定安裝的`AndroidManifest.xml`中。

(※LobiCore範例中的記述，為全模組的必要項目。)

 - [LobiCore AndroidManifest範例 (permission・activity・receiver・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiCore/AndroidManifest.xml)
 - [LobiRanking AndroidManifest範例 (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiRanking/AndroidManifest.xml)
 - [LobiRec AndroidManifest範例 (permission・activity・service)](https://github.com/kayac/Lobi/blob/master/Android/LobiRec/AndroidManifest.xml)
 - LobiChat AndroidManifest範例 (activity) `Android/LobiChat/AndroidManifest.xml`

此外，必須於AndroidManifest中，指定[developer註冊時建立的](Android-Introduction-LobiSDK-TW#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)Client ID以及在SDK內所建立的預設使用者名稱。

請分別在應用程式中，新增`com.kayac.lobi.sdk.clientId`與`com.kayac.lobi.sdk.accountBaseName`的背景資料。

```
<meta-data
    android:name="com.kayac.lobi.sdk.clientId"
    android:value="${Client ID}" >
</meta-data>
<meta-data
    android:name="com.kayac.lobi.sdk.accountBaseName"
    android:value="Game User Default Name" >
</meta-data>
```

另外，Client ID亦需記述至`com.kayac.nakamap.sdk.auth.NakamapAuchCallbackService`與`com.kayac.lobi.sdk.activity.RootActivity`的intent-filter內。
請一併進行修正。

```
<service android:name="com.kayac.nakamap.sdk.auth.NakamapAuthCallbackService" android:exported="true">
    <intent-filter>
        <action android:name="com.kayac.nakamap.NAKAMAP_APP_AUTH_CALLBACK_${Client ID}" />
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
        <data android:scheme="nakamapapp-${Client ID}" />
    </intent-filter>
</activity>
```

### 初始化(叫出LobiCore.setup)

 - 在實際使用Lobi SDK功能前，請務必叫出`LobiCore.setup(Context context)`並執行初始化。
 - 原則上，只要在最先啟動的Activity中執行即可。
 - 若有多個最先啟動的Activity，則這些Activity全部都需要叫出`LobiCore.setup(Context context)`。完成setup後，既使再度叫出setup，也不會再次重新進行初始化。

