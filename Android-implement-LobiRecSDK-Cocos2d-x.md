# Android Cocos2d-x Lobi Rec SDK 導入手順書

![](images/modularize/rec-common09.png)  

- [Cocos2d-x 導入準備](#1)
- [Cocos2d-xプロジェクト設定](#2)
- [プログラムの実装 - Lobi SDK初期化処理](#3)
- [プログラムの実装 - 録画開始/終了](#4)
- [プログラムの実装 - プレイ動画シェア画面](#5)
- [プログラムの実装 - リプレイ動画一覧画面](#6)
- [プログラムの実装 - 通知のハンドリング](#7)
- [FAQ](#8)

***************************************************************

RecSDK導入に関してお困りのことがありましたら、
お気軽にお問い合わせください。  
すべてのメールに回答いたします。

お問い合わせ先：[info@lobi.co](mailto:info@lobi.co?subject=Cocos2d%2dx%20LobiRecSDK%20for%20Android)

***************************************************************

> **NOTE**  
> Android版LobiRankingSDKはLobiRecSDKと統合されました

## 事前にお読みください

- [Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)

## Android版の留意点

- **初期設定では録画を無効**にし、ユーザ操作によって**有効・無効が切り替えられる**ようにしてください。
- 端末が録画機能に対応しているかを取得（後述の`bool KLMVideoCapture::isSupported()`を利用）し、
  **対応しない場合はユーザが録画機能を有効にできないように**してください。
- 端末が録画機能に対応しているかのフラグは**保存せず**、
  常に`bool KLMVideoCapture::isSupported()`を用いて取得してください。

<a name="1"></a>

## Cocos2d-x 導入準備  

LobiRecSDKではAndroidアプリにゲーム実況録画機能を提供します。  

- 対応OS: Android 4.1 またはそれ以降のバージョン  
- 最小動作OS: Android 2.2（録画はできません）
- 対応Cocos2dx : 2.2.x
- 動作確認端末 : [一覧](./Android-Cocos2dx-Support-Devices)  
- 事前に用意いただくファイル・情報  
    - LobiRankingSDK  
    - Client ID  

### LobiRecSDK構成  

LobiRecSDKは以下のファイル群で構成されています。  

#### LobiRankingSDKライブラリプロジェクト

- LobiRankingSDKライブラリプロジェクト

#### Cocos2dxカスタマイズファイル

java

- Cocos2dxMusic.java
- Cocos2dxSound.java
- Cocos2dxRenderer.java
- Cocos2dxGLSurfaceView.java

cpp

- KLMVideoCapture.cpp
- KLMVideoCapture.h
- KLRInterface.cpp
- KLRInterface.h

### Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)を参照してください。  

<a name="2"></a>

## Cocos2d-xプロジェクト設定  

- [Cocos2d-xファイルの置換](#2.1)
- [Cocos2d-xライブラリプロジェクトへLobiRankingSDKライブラリプロジェクトを追加](#2.2)

<a name="2.1"></a>

### Cocos2d-xファイルの置換

[http://www.cocos2d-x.org/download](http://www.cocos2d-x.org/download)からCocos2d-x v2.2.xを取得し、LobiRanking内のファイルで置換します。  

Cocos2d-xの以下のファイル

- `<COCOS2DX_LIBRARY_ROOT>/platform/android/java/src/org/cocos2dx/lib/Cocos2dxMusic.java`
- `<COCOS2DX_LIBRARY_ROOT>/platform/android/java/src/org/cocos2dx/lib/Cocos2dxSound.java`
- `<COCOS2DX_LIBRARY_ROOT>/platform/android/java/src/org/cocos2dx/lib/Cocos2dxRenderer.java`
- `<COCOS2DX_LIBRARY_ROOT>/platform/android/java/src/org/cocos2dx/lib/Cocos2dxGLSurfaceView.java`

を以下で置き換えます。

- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/java/Cocos2dxMusic.java`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/java/Cocos2dxSound.java`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/java/Cocos2dxRenderer.java`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/java/Cocos2dxGLSurfaceView.java`

<a name="2.2"></a>

### LobiRankingSDKライブラリプロジェクトへの参照

録画機能を使用するためには、Cocos2d-xライブラリプロジェクトからLobiRankingSDKライブラリプロジェクトを参照する必要があります。  
Cocos2d-xライブラリプロジェクトのプロパティを開き、`Android` > `Library` > `Reference` > `Add...` からLobiRankingSDKを選択してください。

![](images/android/add_lobirec_to_cocos2dx.png)  

<a name="3"></a>
 
## プログラムの実装 - Lobi SDK初期化処理

- [LobiRecSDK用ファイルの追加](#3.1)
- [LobiRecSDKの初期化処理](#3.2)
- [AndroidManifest.xmlの修正](#3.3)

<a name="3.1"></a>

### LobiRecSDK用ファイルの追加

`<LOBI_RANKING_SDK_ROOT>/cocos2dx/Classes`以下の

- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/cpp/KLMVideoCapture.cpp`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/cpp/KLMVideoCapture.h`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/cpp/KLRInterface.cpp`
- `<LOBI_RANKING_SDK_ROOT>/cocos2dx/cpp/KLRInterface.h`

を`<COCOS2DX_PROJECT_ROOT>/Classes`以下に配置してください。

`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Android.mk` に以下を追記してください。

```make
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE := game_shared

LOCAL_MODULE_FILENAME := libgame

LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ...

# LobiRecSDKで使用するために追加
LOCAL_SRC_FILES += ../../Classes/KLMVideoCapture.cpp ../../Classes/KLRInterface.cpp

LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../Classes                   

LOCAL_WHOLE_STATIC_LIBRARIES := cocos2dx_static cocosdenshion_static
            
include $(BUILD_SHARED_LIBRARY)

$(call import-module,CocosDenshion/android)
$(call import-module,cocos2dx)
```


`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Application.mk` に以下を追記してください。

```make
# ARMv7-A向けにもビルドする
APP_ABI := armeabi armeabi-v7a
```


<a name="3.2"></a>

### LobiRecSDKの初期化処理

LobiRecSDKの初期化をするために以下のように`android.app.Application`を継承したクラスを作成する必要があります  

```java
package org.cocos2dx.simplegame;

import com.kayac.lobi.ranking.sdk.NakamapRanking;
import com.kayac.lobi.ranking.sdk.model.Configuration;

import android.app.Application;

public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        // SDK の初期化
        // RankingSDKとRecSDKは統合されたため、
        // RankingSDKの初期化を行うことで、RecSDKの初期化も行われます。
        NakamapRanking.sharedInstance().setContext(this);
        Configuration.currentConfiguration().setCliendId("<CLIENT_ID>");
    }
}

```

> **NOTE**  
> 取得したクライアントIDが`1234`の場合は`Configuration.currentConfiguration().setCliendId("1234");`としてください

<a name="3.3"></a>

### AndroidManifest.xmlの修正

LobiRecSDKでは動画投稿画面、動画閲覧画面や動画投稿サービス等の機能があります。そのため`AndroidManifest.xml`に以下を記述してください。  
また、`nakamapapp-<CLIENT_ID>`はあらかじめ取得したクライアントIDと置き換えてください。

> **NOTE**  
> 取得したクライアントIDが`1234`の場合は`nakamapapp-1234`としてください

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
      package="org.cocos2dx.simplegame"
      android:versionCode="1"
      android:versionName="1.0">

    <!-- 以下のパーミッションを許可してください -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <!-- 実況を有効にする場合のみ必要です -->
    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <uses-sdk android:minSdkVersion="8"/>
    <uses-feature android:glEsVersion="0x00020000" />

    <!-- LobiRecSDKの初期化処理ので作成したorg.cocos2dx.simplegame.MyApplicationを使用するように指定します -->
    <application android:label="@string/app_name"
        android:name="org.cocos2dx.simplegame.MyApplication"
        android:icon="@drawable/icon">

        <activity android:name=".SimpleGame"
                  android:label="@string/app_name"
                  android:screenOrientation="landscape"
                  android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
                  android:configChanges="orientation">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- for LobiRecSDK START -->
        <!-- 現在はRankingSDK同梱されているためRankingSDK用の設定も必要です -->
        <activity
            android:name="com.kayac.lobi.ranking.sdk.activity.RankingActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            >
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="nakamapapp-<CLIENT_ID>" />
            </intent-filter>
        </activity>

        <!-- リプレイ動画一覧画面 -->
        <activity
            android:name="com.kayac.lobi.rec.ui.RecPlayActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            />
        <!-- プレイ動画シェア画面 -->
        <activity
            android:name="com.kayac.lobi.rec.ui.RecPostVideoActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            />
        <!-- プレイ動画シェア時用のSNSログイン画面 -->
        <activity
            android:name="com.kayac.lobi.rec.ui.RecSNSLoginActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            />
        <!-- 動画再生画面 -->
        <activity
            android:name="com.kayac.lobi.rec.ui.RecVideoPlayerActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
            />
        <!-- プレイ動画投稿サービス -->
        <service android:name="com.kayac.lobi.rec.service.MovieUploadService" />
        <!-- 広告の効果測定の為に使用します -->
        <receiver
            android:name="com.kayac.lobi.ranking.sdk.receiver.PackageAddedReceiver"
            android:exported="true" >
            <intent-filter>
                <action android:name="com.android.vending.INSTALL_REFERRER" />
            </intent-filter>
        </receiver>
        <!-- for LobiRecSDK END -->
        
    </application>
    <supports-screens android:largeScreens="true"
                      android:smallScreens="true"
                      android:anyDensity="true"
                      android:normalScreens="true"/>
</manifest> 
```

<a name="4"></a>

## プログラムの実装 - 録画処理

- 録画機能のサポートチェック処理
- 録画開始処理
- 録画終了処理
- 状態の取得

**クラス構成**

- `KLMVideoCapture` : LobiRecSDKのJavaメソッドをラップするクラス。編集する必要はありません。
- `KLRInterface` : `KLMVideoCapture`を使うインタフェースクラス。サンプルとして実装してありますので、編集してお使いいただけます。

### 録画機能のサポートチェック処理

録画機能がサポートされるかのチェックを行います。

> **NOTE**  
> サポートされていない端末でも、リプレイ動画一覧画面を開くことができます。


```cpp
bool KLMVideoCapture::isSupported();
```

録画機能をサポートするかどうかは、端末のスペックに依存します。  
[対応状況](#1)  

本SDKは必要に応じて通信を行い、最新のサポート状況を反映します。  
この反映処理はアプリ起動時に非同期で行われ、
反映処理が終了するまでは、この関数は常に`false`を返します。


### 録画開始処理

ゲーム録画は任意のタイミングで行えます。録画の開始をする場合は`KLMVideoCapture::startCapturing()`を呼びます。  
録画開始までに以下の録画設定を行うことができます。  

- `KLMVideoCapture::setMicEnable(bool enabled)`  
録画中のマイク入力可否を設定します。  
- `KLMVideoCapture::setMicVolume(double volume)`  
録画中のマイク入力ボリュームの大きさを設定します。(0.0 - 1.0)  
- `KLMVideoCapture::setGameSoundVolume(double volume)`  
録画中のゲームボリュームの大きさを設定します。(0.0 - 1.0)  
- `KLMVideoCapture::setCapturePerFrame(int frames)`  
レンダリングループのフレームに対してゲーム録画ファイルに出力する回数を設定します。  

なお、上記以外のiOS版に実装されている機能は、現在Android版ではサポートされません。  

ゲーム開始処理の実装例は`KLRInterface::startCapturing(int)`にあります。  
用途に応じて書き換えてご利用ください。  

**組み込み例** ：

```cpp
#include "KLRInterface.h"
...

if (/* 録画しない */) {
    // 何もしない
} else if (/* 実況なし録画 */) {
    KLRInterface::startCapturing(1);
} else if (/* 実況あり録画 */) {
    KLRInterface::startCapturing(2);
}

```


### 録画終了処理

録画の終了をする場合は`KLMVideoCapture::stopCapturing()`を呼びます。  

**組み込み例** ：

```cpp
#include "KLRInterface.h"
...

KLRInterface::stopCapturing();

```

### 状態の取得

- `bool KLMVideoCapture::hasMovie()` 未送信の録画ファイルがあるかどうかを返します。
- `bool KLMVideoCapture::isCapturing()` 録画中かどうかを返します。

<a name="5"></a>

## プログラムの実装 - プレイ動画シェア画面

### プレイ動画シェア画面

**組み込み例** ：

```cpp
#include "KLRInterface.h"
...

KLRInterface::openPostViewController();
```

<a name="6"></a>

## プログラムの実装 - リプレイ動画一覧画面

### リプレイ動画一覧画面

**組み込み例** ：

```cpp
#include "KLRInterface.h"
...

KLRInterface::openWebViewController();
```

<a name="7"></a>

## プログラムの実装 - 通知のハンドリング

### 通知のハンドリング

LobiRecSDKでは以下のイベント発生時に`Broadcast Intent`の送信を行います。  
適宜通知を受け取った際に処理してください。  

- `com.kayac.lobi.rec.LobiRec.ACTION_MOVIE_CREATED`  
プレイ動画情報をサーバにPOSTした際に、Extraに`com.kayac.lobi.rec.LobiRec.EXTRA_MOVIE_CREATED_URL`をキーとした[http://play.lobi.co](http://play.lobi.co)のプレビューURLを文字列で格納して通知する通知名称です。  

- `com.kayac.lobi.rec.LobiRec.ACTION_MOVIE_CREATED_ERROR`  
プレイ動画情報をサーバにPOST中にエラーが発生した際に通知する通知名称です。  

- `com.kayac.lobi.rec.LobiRec.ACTION_MOVIE_UPLOADED`  
プレイ動画ファイルをサーバにPOSTした際に通知する通知名称です。  

- `com.kayac.lobi.rec.LobiRec.ACTION_MOVIE_UPLOADED_ERROR`  
プレイ動画ファイルをサーバにPOST中にエラーが発生した際に通知する通知名称です。  

- `com.kayac.lobi.rec.LobiRec.ACTION_FINISH_POST_VIDEO_ACTIVITY`  
プレイ動画シェア画面(`com.kayac.lobi.rec.ui.RecPostVideoActivity`)を閉じた際に,`EXTRA_FINISH_POST_VIDEO_ACTIVITY_TRY_POST`に動画投稿を試みたかどうかをboolean型で格納して通知する通知名称です。  

<a name="8"></a>

## FAQ

### Multiple dex files define エラーが発生し、apkを作成できない

apkを作成しようとした際に以下のエラーが発生する

```
[xxxx-xx-xx xx:xx:xx - Dex Loader] Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
[xxxx-xx-xx xx:xx:xx - xxxxxxxxxx] Conversion to Dalvik format failed: Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
```

`android-support-v4.jar`が重複しています。  
`LobiRecSDK/libs/android-support-v4.jar`を削除後再度apkを作成してください

