# 將Lobi SDK安裝至使用Unity之Android應用程式的流程

**※已安裝5.3.0以下版本的用戶，請同時參閱[遷移指南](./transfer-5.3.0-TW#android-unity)**

## 下載

請先至[Lobi SDK的Github](http://github.com/kayac/Lobi)下載最新版SDK。

安裝Android Unity時，基本上只需要`/Unity/Lobi.unitypackage`。

## 新增至Unity專案

新增方式與一般的Unity文件包相同，請由此路徑`Assets->Import Package->Custom Package...`選取`Lobi.unitypackage`後，執行匯入。

完成匯入後，正常情況下會建立`Assets/LobiSDK/`與Lobi的Android專案檔案(`Assets/Plugins/Android/`路徑底下)。

此外，您可在匯入前，將不需要的檔案取消勾選。
請依所欲安裝之SDK，選擇LobiRanking與LobiRec中的檔案。

 - 必要檔案
    - `Assets/LobiSDK/Scripts/LobiAPIStatusCode.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreBridge.cs`
    - `Assets/Plugins/Android/LobiCore/`

 - LobiRec的必要檔案
    - `Assets/LobiSDK/Scripts/LobiRec.cs`
    - `Assets/LobiSDK/Scripts/LobiRec.prefab`
    - `Assets/LobiSDK/Scripts/LobiRecAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecCamera.cs`
    - `Assets/Plugins/Android/LobiRec/`

此外，`Assets/LobiSDK/Scenes/`路徑下為各SDK之GUI範例檔案，
雖然並非安裝Lobi SDK時的必要檔案，但您可視需求預先匯入，作為函式呼叫範例應用。

## 設定AndroidManifest.xml

若要在Android上執行Lobi SDK，則必須編輯apk匯出時的設定檔**AndroidManifest**(`Assets/Plugins/Android/LobiCore/AndroidManifest.xml`)。

Android版的SDK內，會透過此AndroidManifest，指定[developer註冊時所建立的](Android-Introduction-LobiSDK-TW#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)Client ID，以及在SDK內建立之預設使用者名稱。

請搜尋`com.kayac.lobi.sdk.clientId`以及`com.kayac.lobi.sdk.accountBaseName`這兩項名稱要素，並修改登錄值（value）。
（預設值為Client ID的範例）

```xml

    <application>
        <meta-data
            android:name="com.kayac.lobi.sdk.clientId"
            android:value="${Client ID}" >
        </meta-data>
        <meta-data
            android:name="com.kayac.lobi.sdk.accountBaseName"
            android:value="Game User Default Name" >
        </meta-data>
```

另外，尚有2處需要記述Client ID，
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

## 安裝各種功能
 - [安裝Ranking功能（Android Unity）](./Android-Implement-LobiRankingSDK-Unity-TW)
 - [安裝Rec功能（Anroid Unity）](./Android-Implement-LobiRecSDK-Unity-TW)
