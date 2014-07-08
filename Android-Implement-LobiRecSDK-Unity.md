# Android Unity Lobi Rec SDK 導入手順書

![](images/modularize/rec-common14.png)  

- [Unity 導入準備](#h1-intro)
- [インストール手順 - Android Unity](#h1-how-to-install)
	- [Unityプロジェクトへの追加](#h2-import-unitypackage)
    - [プレハブの設置](#h2-put-prefab)
    - [AndroidManifest.xmlの設定](#h2-set-android-manifest)
    - [動作確認](#h2-how-to-build)
    - [リリース準備](#h2-set-client-id)
    
- [録画機能の実装](#h1-implementaion)  
	- [録画を開始、終了する](#h2-how-to-record)
	- [プレイ動画の投稿画面を表示する](#h2-how-to-post)
	- [動画一覧画面を表示する](#h2-how-to-list)
- [FAQ](#h1-faq)
    - [すでに定義したAndroidManifest.xmlと競合する](#h2-conflict-android-manifest)
    - [録音された音の速度がおかしい](#h2-output-sampling-rate)
    - [一部のカメラしか録画されない](#h2-camera-script-problem)


***************************************************************

RecSDK導入に関してお困りのことがありましたら、
お気軽にお問い合わせください。  
すべてのメールに回答いたします。

お問い合わせ先：[info@lobi.co](mailto:info@lobi.co?subject=Unity%20LobiRecSDK%20for%20Android)

***************************************************************


## 事前にお読みください

- [Lobi Recでできる事](./About-LobiRecSDK)
- [Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)  

<a name="h1-intro"></a>

## Android版の留意点

- Rec SDK は Ranking SDK に同梱されています。
- **初期設定では録画を無効**にし、ユーザ操作によって**有効・無効が切り替えられる**ようにしてください。
- 端末が録画機能に対応しているかを取得（後述の`LobiRecBridge.IsSupported()`を利用）し、
  **対応しない場合はユーザが録画機能を有効にできないように**してください。
- 端末が録画機能に対応しているかのフラグは**保存せず**、
  常に`LobiRecBridge.IsSupported()`を用いて取得してください。

## Unity 導入準備

LobiRecSDKではAndroidアプリにゲーム実況録画機能を提供します。  

- 対応OS: Android 4.1 またはそれ以降のバージョン  
- 最小動作OS: Android 2.2（録画はできません）
- 推奨Unity : 4.3
- 動作確認端末 : [一覧](./Android-Unity-Support-Devices)  
- 事前に用意いただくファイル・情報  
    - Lobi.unitypackage
    - Client ID  

### Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi SDK導入までのフロー](./iOS-Introduction-LobiSDK)を参照してください。  

<a name="h1-how-to-install"></a>

## インストール手順 - Android Unity

<a name="h2-import-unitypackage"></a>

### Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`Lobi.unitypackage`を選択し、インポートしてください。  
Android Rec SDKでは以下のファイルのみを用います。  

#### Assets/LobiSDK/Scenes

- LobiRecScene/LobiRecScene.cs

#### Assets/LobiSDK/Scripts

- LobiRec.cs
- LobiRec.prefab
- LobiRecCamera.cs

#### Assets/Plugins/Android

- LobiRankingRecSDKAndroidManifest.xml
- LobiRankingRecSDK（ディレクトリ）


<a name="h2-put-prefab"></a>

### プレハブの設置

`Assets/LobiSDK/Scripts/LobiRec.prefab`をゲームの一番始めのシーンに配置してください。  

録画機能を操作するサンプルのGUIも用意してあります。
`LobiRecScene/LobiRecScene.cs`をメインカメラなどにアタッチしてください。

<a name="h2-set-android-manifest"></a>

### AndroidManifest.xmlの設定

Unityプロジェクトの`Assets/Plugins/Android`内に`AndroidManifest.xml`がない場合は、
`LobiRankingRecSDKAndroidManifest.xml`を`AndroidManifest.xml`に名前変更してください。

すでに`Assets/Plugins/Android`内に`AndroidManifest.xml`がある場合は、
[すでに定義したAndroidManifest.xmlと競合する](#h2-conflict-android-manifest)をご覧になってください。

<a name="h2-how-to-build"></a>

### 動作確認

本SDKの組み込みは以上で完了です。
ビルドして動作を確認してみてください。

（なお、Unity 4.2以前ではEclipseプロジェクト経由のビルドのみ対応しています）

> **NOTE**  
> クライアントIDを置き換えるまでは、アップロードした動画はサンプル用のクライアントIDで
> **公開** されますので、ご注意ください。

<a name="h2-set-client-id"></a>

### リリース準備

#### クライアントIDの設定

`Assets/Plugins/Android/LobiRankingRecSDK`内の`AndroidManifest.xml`には、
サンプル用のクライアントIDが設定されています。
以下の2箇所を取得したクライアントIDで置き換えてください。

```xml
    <application>
        <!-- Client ID を設定してください。-->
        <meta-data android:value="f92bd261db0bf4a1cf277fcee37d26d07d1e06ec" android:name="client_id" />
        <activity
            android:name="com.kayac.lobi.ranking.sdk.activity.RankingActivity" >
            <intent-filter>
                <!-- Client ID を設定してください。-->
                <data android:scheme="nakamapapp-f92bd261db0bf4a1cf277fcee37d26d07d1e06ec" />
```

> **NOTE**  
> クライアントIDを置き換えた後は、アプリを **アンインストール** してからインストールし直してください。

#### 基本ユーザ名の設定

名前を指定せずにアカウントを作成する場合、基本ユーザ名を元にして名前が設定されます。

```xml
    <application>
        <!-- 基本ユーザ名 を設定してください。 -->
        <meta-data android:value="account base name" android:name="account_base_name" />
```

<a name="h1-implementaion"></a>

## 録画機能の実装

<a name="h2-how-to-record"></a>

### 録画を開始、終了する

録画を開始及び停止したい箇所に以下のコードを記述してください。  
iOS/Androidで共通です。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);          // 実況用にマイクを有効にする
        LobiRecBridge.SetMicVolume(1.0f);          // マイクの入力音量を指定する
        LobiRecBridge.SetGameSoundVolume(0.2f);    // ゲームの入力音量を指定する
    
        LobiRecBridge.SetCapturePerFrame(3);    // 何フレームに一度録画するか指定する。

        LobiRecBridge.StartCapturing();         // 録画を開始する
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 録画を停止する
    }
}

```

<a name="h2-how-to-post"></a>

### プレイ動画の投稿画面を表示する

iOS/Androidで共通です。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // 動画タイトルを設定します。
            "sample description",    // 動画詳細を設定します。
            123,                     // ゲームで獲得した得点等を設定します。
            "Category"               // 得点に紐づくカテゴリを設定します。
        );
    }
}

```

> **NOTE**  
> カテゴリの詳細は開発者ページをご確認ください。

<a name="h2-how-to-list"></a>

### 動画一覧画面を表示する

iOS/Androidで共通です。  

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

<a name="h1-faq"></a>

## FAQ

<a name="h2-conflict-android-manifest"></a>

### すでに定義したAndroidManifest.xmlと競合する

すでに`Assets/Plugins/Android`直下に`AndroidManifest.xml`がある場合は、
以下の手順によって競合を解消する必要があります。

まず、その`AndroidManifest.xml`を開いて
`<application>`コンポーネントの`android:name`属性を検索してください。

```xml
    <application
        android:name="com.my.plugin.MyApplication"
        ... >
```

`android:name`属性の記述がない場合は、以下のように変更することで競合を解消できます。

```xml
    <application
        android:name="com.kayac.lobi.ranking.sdk.utils.LobiRankingSDKApplication"
        ... >
```

すでに`android:name`属性が定義されている場合は、Applicationの競合を解消する必要があります。

本SDKではAndroidアプリに1つしか定義できない「Applicationクラス」を用いて初期化処理を行います。
すでに利用しているApplicationの処理の中に、本SDKの初期化処理を追加してください。

`android:name`属性に該当するApplicationクラス内のonCreate内に以下の処理を追記してください。

```java
import com.kayac.lobi.ranking.sdk.unity.LobiBridge;

public class MyApplication extends Application {

        @Override
        public void onCreate() {
                super.onCreate();
                // 本SDKの初期化処理
                LobiBridge.init(this);
                
                // その他の処理
                // ...
        }
        // ...
}
```


<a name="h2-output-sampling-rate"></a>

### 録音された音の速度がおかしい

iOS版のSDKでは必要となる`AudioSettings.outputSampleRate`の設定は、
Androidでは行わないでください。

```csharp
        #if UNITY_IOS || UNITY_IPHONE
		AudioSettings.outputSampleRate = 44100;
        #endif
```

<a name="h2-camera-script-problem"></a>

### 一部のカメラしか録画されない

`Assets/LobiSDK/Scripts/LobiRecCamera.cs`
を録画したい全てのカメラにアタッチしてください。
