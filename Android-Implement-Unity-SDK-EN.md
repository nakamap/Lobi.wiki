# Lobi SDK Guide for Unity Android Apps

**If you have been implemented older than v5.3.0, please refer this as well:[Transfer Guide](./transfer-5.3.0#android-unity)** *Japanese*

## Download

First, download Lobi SDK from [Github](http://github.com/kayac/Lobi).

Basically, only `/Unity/Lobi.unitypackage` is needed for Unity Android app.

## Importing

1. Select `Assets->Import Package->Custom Package...`
2. Select `Lobi.unitypackage`

The script files and sample scene files are imported into `Assets/LobiSDK/`, and Android library projects are imported into `Assets/Plugins/Android/` in your project.
If you don’t use both of LobiRec and LobiRanking, please remove unused LobiRanking/LobiRec files from imported files list.

 - Common files
    - `Assets/LobiSDK/Scripts/LobiAPIStatusCode.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiCoreBridge.cs`
    - `Assets/Plugins/Android/LobiCore/`

 - LobiRec files
    - `Assets/LobiSDK/Scripts/LobiRec.cs`
    - `Assets/LobiSDK/Scripts/LobiRec.prefab`
    - `Assets/LobiSDK/Scripts/LobiRecAPIBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecBridge.cs`
    - `Assets/LobiSDK/Scripts/LobiRecCamera.cs`
    - `Assets/Plugins/Android/LobiRec/`

Sample scenes are placed in `Assets/LobiSDK/Scenes/`.
You don't have to import these files, but these would be a good explanation to call Lobi SDK APIs.




## Editing AndroidManifest.xml

You need to set client ID **AndroidManifest**(`Assets/Plugins/Android/LobiCore/AndroidManifest.xml`), which will be created in [developer registration](Android-Introduction-LobiSDK-EN#3), and user default name.

Find `<meta-data>` tags named by followings and edit these values:

- Client ID: `com.kayac.lobi.sdk.clientId`
- User default name: `com.kayac.lobi.sdk.accountBaseName`




```xml

    <application>
        <meta-data
            android:name="com.kayac.lobi.sdk.clientId"
            android:value="${Your Client ID Here}" >
        </meta-data>
        <meta-data
            android:name="com.kayac.lobi.sdk.accountBaseName"
            android:value="Game User Default Name" >
        </meta-data>
```

Client id must be defined by 2 other tags as well:

```xml
<service android:name="com.kayac.nakamap.sdk.auth.NakamapAuthCallbackService" android:exported="true">
    <intent-filter>
        <action android:name="com.kayac.nakamap.NAKAMAP_APP_AUTH_CALLBACK_${Your Client ID Here}" />
    </intent-filter>
</service>
```

```xml
<activity
    android:name="com.kayac.lobi.sdk.activity.RootActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
    android:theme="@style/lobisdk_lobi_activity_theme"
    android:windowSoftInputMode="adjustResize">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="nakamapapp-${Your Client ID Here}" />
    </intent-filter>
</activity>
```


## Implementing Features
 - [Ranking (Android Unity)](./Android-Implement-LobiRankingSDK-Unity) *Japanese*
 - [Rec (Android/iOS Unity)](./Implement-LobiRecSDK-Unity-EN)

