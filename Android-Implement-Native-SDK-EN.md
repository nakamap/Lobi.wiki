# Start guide for Android Native app

** Developers use older than ver.5.3.0, please see [Upgrading guide](./transfer-5.3.0)**


## Download

First download the Lobi SDK from [Lobi SDKのGithub](http://github.com/kayac/Lobi)

Under `/Android`, there all is SDK for Android Native

## Import library project

Import SDK - LobiCore / LobiChat / LobiRanking / LobiRec - you need as a library project by Eclipse.
([File] -> [New] -> [Android Project from Existing Code])

These directories work directly as a library projects.

When you import LobiChat / LobiRanking / LobiRec, make sure **to add LobiCore** from [Properties] -> [Android] as a Library.

Then, choose module from [Properties] -> [Android] -> [Library] -> [Add] in your app project.

Please choose LobiCore and the other module(LobiChat / LobiRanking / LobiRec) you want to use.
* LobiCore always needs to be chosen.

## Edit AndroidManifest

Please edit `AndroidManifest.xml` to activate Lobi SDK.

Add `permission`, `activity`, `receiver` and `service` into your app’s `AndroidManifest.xml`.

It depends on which module you use.

See following samples and copy them and paste it to your app’s `AndroidManifest.xml`.

* LobiCore samples always needs to be chosen.

 - [LobiCore AndroidManifest sample (permission,activity,receiver,service)](https://github.com/kayac/Lobi/blob/master/Android/LobiCore/AndroidManifest.xml)
 - [LobiChat AndroidManifest sample(activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiChat/AndroidManifest.xml)
 - [LobiRanking AndroidManifest sample (activity)](https://github.com/kayac/Lobi/blob/master/Android/LobiRanking/AndroidManifest.xml)
 - [LobiRec AndroidManifest sample (permission, activity, service)](https://github.com/kayac/Lobi/blob/master/Android/LobiRec/AndroidManifest.xml)

Put your Client ID - which you create at [developer website](Android-Introduction-LobiSDK-EN#3.2) -  and default user name into your app’s AndroidManifest, .

Add the `meta-data` named as `com.kayac.lobi.sdk.clientId` and `com.kayac.lobi.sdk.accountBaseName` into `application`.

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

Add your Client ID into `intent-filter` in `com.kayac.nakamap.sdk.auth.NakamapAuchCallbackService` / `com.kayac.lobi.sdk.activity.RootActivity`.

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

### Initialization(calling LobiCore.setup)

 - Initialization is needed before you use Lobi SDK. Please call `LobiCore.setup(Context context)` and initialize it.
 - Basically, initialization works good in first Activity in your app.
 - If your app has multiple Activity when it starts, make sure to call `LobiCore.setup(Context context)` in every Activities. Don’t worry. When setup has finished, initialization doesn’t run again. 

