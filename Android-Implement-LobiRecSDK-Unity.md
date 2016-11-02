# Android Unity Lobi Rec SDK 導入手順書

![](images/modularize/rec-common14.png)  

- [Unity 導入準備](#h1-intro)
- [インストール手順 - Android Unity](#h1-how-to-install)
	- [Unityプロジェクトへの追加](#h2-import-unitypackage)
    - [プレハブの設置](#h2-put-prefab)
    - [動作確認](#h2-how-to-build)
    
- [録画機能の実装](#h1-implementaion)
	- [録画準備処理(Android 7.0以上に対応する場合)](#h2-prepare)
	- [録画を開始、終了する](#h2-how-to-record)
	- [LobiRecorderサービスを終了する(Android 7.0以上に対応する場合)](#h2-finish)
	- [プレイ動画の投稿画面を表示する](#h2-how-to-post)
	- [動画一覧画面を表示する](#h2-how-to-list)
- [FAQ](#h1-faq)
    - [5.3.0よりも前のLobi Rec SDKからバージョンアップしたい](#h2-transfer-530)
    - [録音された音の速度がおかしい](#h2-output-sampling-rate)
    - [一部のカメラしか録画されない](#h2-camera-script-problem)
    - [ビルドに失敗する (Unable to convert classes into dex format. See the Console for details. が出力される)](#h2-multiple-dex-files-define)
    - [Unityで解像度の設定をしているが、録画には反映されない](#h2-output-screen-resolution)
    - [ニコニコ動画へのシェアを有効にしたい](#h2-share-with-niconico)
    - [マルチスレッドレンダリングを有効にして録画したい](#h2-multithreaded-rendering)
    - [Unity 5系に組み込みたい](#h2-unity5)
    - [ワイプの有効/無効を切り替えたい](#h2-wipe)
    - [LobiRecorderサービスが使用される場合、されない場合で処理を分けたい](#h2-should-use-rec-nougat)
    - [LobiRecorderサービスが使用できるLobiアプリがインストールされているか確認したい](#h2-is-supported-rec-nougat)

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

- **初期設定では録画を無効**にし、ユーザ操作によって**有効・無効が切り替えられる**ようにしてください。
- 端末が録画機能に対応しているかを取得（後述の`LobiRecBridge.IsSupported()`を利用）し、
  **対応しない場合はユーザが録画機能を有効にできないように**してください。
- 端末が録画機能に対応しているかのフラグは**保存せず**、
  常に`LobiRecBridge.IsSupported()`を用いて取得してください。
- [動作確認端末の一覧](./Android-Unity-Support-Devices)  
- Android 7.0以上の端末での録画には、バージョン8.9.2以上のLobiアプリに含まれる録画機能サービス(以下、**LobiRecorderサービス**と呼びます)を使用します。
  - LobiRecorderサービスを使用するためには、ゲーム中に別途処理を追加する必要があります。
  - LobiRecorderサービスは、Android 7.0以上のすべての端末に対応しています。
  - LobiRecorderサービスによる録画では、Android 7.0未満で使用される録画機能と以下の点で異なります。ご了承ください。
    - ゲーム映像でなく、端末の画面の映像を録画します(ステータスバーや通知、コントロールボタンが映像に含まれるようになります)。
    - マイク音声も必ず録音されます。
    - ワイプ機能には対応していません。

## Unity 導入準備

LobiRecSDKではAndroidアプリにゲーム実況録画機能を提供します。  

- 対応OS: Android 4.1 またはそれ以降のバージョン  
- 最小動作OS: Android 2.2（録画はできません）
- 推奨Unity : 4.3, 4.5, 4.7, 5.0, 5.1, 5.2, 5.3, 5.4
  - Android 7.0以上に対応している場合、4.3以上のすべての場合に対応できます。

- 動作確認端末 : [一覧](./Android-Unity-Support-Devices)  
- 事前に用意いただくファイル・情報  
    - Lobi.unitypackage
    - [Client ID](https://github.com/kayac/Lobi/wiki/Android-Introduction-LobiSDK#lobi-developer-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E7%99%BB%E9%8C%B2)

### Unity projectへのLobi SDKインストール

 - `Lobi.unitypackage`を使って、`LobiCore`と`LobiRec`のscript・pluginsをとりこみ、`AndroidManifest.xml`でclient idを設定して下さい。
 - 詳しくは、[Unityを使ったAndroidアプリへのLobi SDK組み込み手順](https://github.com/kayac/Lobi/wiki/Android-Implement-Unity-SDK)を参照して下さい。

<a name="h2-put-prefab"></a>

### プレハブの設置

`Assets/LobiSDK/Scripts/LobiRec.prefab`をゲームの一番始めのシーンに配置してください。  

録画機能を操作するサンプルのGUIも用意してあります。
`LobiRecScene/LobiRecScene.cs`をメインカメラなどにアタッチしてください。

<a name="h2-how-to-build"></a>

### 動作確認

`Player Settings`の`Device Filter`は`FAT`に設定してください。

本SDKの組み込みは以上で完了です。
ビルドして動作を確認してみてください。

（なお、Unity 4.2以前ではEclipseプロジェクト経由のビルドのみ対応しています）

> **NOTE**  
> クライアントIDを置き換えるまでは、アップロードした動画はサンプル用のクライアントIDで
> **公開** されますので、ご注意ください。

<a name="h2-set-client-id"></a>

<a name="h1-implementaion"></a>

## 録画機能の実装


<a name="h2-prepare"></a>

### 録画準備処理(Android 7.0以上に対応する場合)

Android 7.0以上の端末での録画は、Lobiアプリに含まれるLobiRecorderサービスを用います。
LobiRecorderサービスを使用するには、録画開始前に以下のコードを呼ぶ必要があります。

```csharp
LobiRecBridge.Prepare()
```

このメソッドにより、Lobiアプリの録画準備画面が開き、以下を行います。

- 録画に必要な端末のパーミッション(`WRITE_EXTERNAL_STORAGE`、`RECORD_AUDIO`)の取得要求
- 録画に必要なAndroid osの画面キャプチャー機能の使用の要求

上記2点の処理が成功した場合、

```csharp
LobiRecBridge.IsPrepareRecording()
```

が`true`を返すようになり、録画処理が可能になります。

この録画処理が可能な状態は、
- アプリが終了する
- `LobiRecBridge.Reset()`を呼ぶ
- 録画処理でエラーが発生する

などが起こると終了します。

そのため以下のように、録画開始前に、録画準備が完了している状態か判定し、
まだ準備がされていないときは録画準備画面を開くようにしてください。

```csharp
if (!LobiRecBridge.IsPrepareRecording()) {
    LobiRecBridge.Prepare();
}
```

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

        if (LobiRecBridge.IsFaceCaptureSupported()) {  // フロントカメラを使ったワイプ機能がサポートされているかを判定する
            LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.InCamera); // フロントカメラを使ったワイプ機能を有効にする
            LobiRecBridge.SetWipePositionX(100.0f);  // ワイプの画面左端からの距離を指定する
            LobiRecBridge.SetWipePositionY(100.0f);  // ワイプの画面下端からの距離を指定する
            LobiRecBridge.SetWipeSquareSize(100.0f); // ワイプの大きさを指定する
        }

        LobiRecBridge.StartCapturing();         // 録画を開始する
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 録画を停止する
    }
}

```

LobiRecorderサービスが使用される場合、非対応の機能(マイクの設定やワイプ)に関するメソッドは呼んでも問題ありませんが、ログに`unsupported`という文言が出力されます。
LobiRecorderサービスが使用されるかは`LobiRecBridge.ShouldUseRecAfterNougat()`により取得できますので、
LobiRecorderサービス使用時に非対応機能のメソッドを呼ばないようにする場合、

```csharp
void StartRecoding() {
	if (!LobiRecBridge.ShouldUseRecAfterNougat()) {
		... // 7.0未満の場合だけ有効な設定
	}

	LobiRecBridge.StartCapturing();         // 録画を開始する
}
```

のようにしてください。


<a name="h2-finish"></a>

### LobiRecorderサービスを終了する(Android 7.0以上に対応する場合)

録画を頻繁に行わない場合、録画終了後に以下のメソッドを使用し、LobiRecorderサービスを終了してください。

```csharp
LobiRecBridge.Reset()
```

`LobiRecBridge.Prepare()`を行うことで、再び録画処理が可能になります。
また、動画投稿は`Reset()`後でも可能です。

`Reset()`により、Android osの画面キャプチャー機能の解放や、LobiRecorderサービスの終了処理を行います
(ゲームアプリが終了した場合もLobiRecorederサービスは終了します)。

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

#### カテゴリについて

動画のカテゴリ機能を使うと、ゲーム側で定義したカテゴリを使って動画を整理することができます。

たとえば、ゲームに登場するステージをカテゴリとして使えば、
 - play.lobi.coでの動画詳細で、ステージ名を表示したり、
 - ステージごとの動画のページを作成したりできます。(例：[「姫ヒャク」の「1-1 はじまりの戦い」の動画一覧](https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1))

カテゴリを設定するには、まず[デベロッパーサイト](http://developer.lobi.co/)から、「REC機能」の「カテゴリ追加」を選んでください。このページでカテゴリ名・カテゴリID・スコアの設定などを入力して、カテゴリを定義できます。

カテゴリ名がplay.lobi.coで表示される名前、カテゴリIDが動画投稿時に指定するもの(`LobiRecBridge.PresentLobiPost`の第4引数)になります。

またステージが大量にあるゲームの場合は、このカテゴリ追加を1つずつ行うのも難しいと思いますので、カテゴリのデータをCSVにしてまとめて流し込む機能も用意しています。(デベロッパーサイトの「REC機能」→「REC カテゴリ CSV取り込み」)

## プログラムの実装 - メタ情報について

プレイ動画投稿の際、プレイ時のさまざまな情報を付与して、検索に使うことができます。

詳しくは、[Lobi Rec 動画メタ情報機能について](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData)をご覧ください。

<a name="h4-video-post-callback"></a>
#### 動画投稿時のコールバックを取る

以下のような実装を行うことで、動画の投稿時のコールバックを取得することができます。

正確に言うと、「動画投稿画面を閉じた時」にコールバックを受け取ることができ、
動画投稿を完了して閉じたのか、キャンセルして閉じたのかは、messageとして渡されたjsonの
`try_post`というパラメータから判断できます。

また、Twitter・Facebook・Youtube・ニコニコ動画のそれぞれで、シェアを行ったかどうかもパラメータから判断できます。


```java
public class SampleScene : MonoBehaviour {
    // Use this for initialization
    void Start () {
        // Lobiの動画投稿画面が閉じた時(投稿完了 or キャンセル)のコールバック
        LobiRecBridge.RegisterDismissingPostVideoViewNotification(
            name,
            "DismissingPostVideoViewCallback"
        );
    }

    void DismissingPostVideoViewCallback(string message)
    {
        // messageは以下のようなjson形式です
        // {"try_post": 1, "twitter_share": 1, "facebook_share": 0, "youtube_share": 0, "nicovideo_share": 0}
        // try_postが1ならば、投稿成功
        // twitter_share・facebook_share・youtube_share・nicovideo_shareが1ならば、それぞれのSNSへのシェアが実行される、ということです
        Debug.Log(message);
    }
}
```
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

動画を絞り込んで表示する場合は、同名のメソッドに引数を渡してください。

```
LobiRecBridge.PresentLobiPlay(string userExid, string category, bool letsplay, string metaJson)
```
以下、サンプルです。

 - exidが「hoge」のユーザーの動画一覧：
   -  `LobiRecBridge.PresentLobiPlay("hoge", "", false, "")`
 - カテゴリーが「moge」の動画一覧：
   - `LobiRecBridge.PresentLobiPlay("", "moge", false, "")`
 - 実況付きの動画一覧：
   -  `LobiRecBridge.PresetnLobiPlay("", "", true, "")`
 - [動画メタデータ](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData)を使って絞り込んだ動画一覧：
   - `LobiRecBridge.PresetnLobiPlay("", "", false, "{\"stage\":\"森\",\"boss\":\"ドラゴン\"}")`

> **NOTE**   
> PresetnLobiPlayメッソドの「string userExid」パラメータは、暗号化する前のExId文字列です。   


<a name="h1-faq"></a>

## FAQ

<a name="h2-transfer-530"></a>

### 5.3.0よりも前のLobi Rec SDKからバージョンアップしたい

 - [移行ガイド](https://github.com/kayac/Lobi/wiki/transfer-5.3.0)を参考にして下さい。
 - 古いAssetsの削除・古い`AndroidManifest.xml`の削除、などが必要です。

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

<a name="h2-multiple-dex-files-define"></a>

### ビルドに失敗する (Unable to convert classes into dex format. See the Console for details. が出力される)

Unityのログファイルをご確認ください。 (詳細はこちら http://docs.unity3d.com/Manual/LogFiles.html )


#### android-support-v4.jar の重複

ログファイルに `stderr` として

```
UNEXPECTED TOP-LEVEL EXCEPTION:
java.lang.IllegalArgumentException: already added: Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoIcsImpl;
```

が出力される場合は、`android-support-v4.jar`が重複しています。  
`Android/LobiCore/libs/android-support-v4.jar`を削除後、再度ビルドを実行してください。

ビルド後にLobiRec関連のActivityへ遷移すると強制終了する場合は、重複していた`android-support-v4.jar`が古いことが考えられます。
`android-support-v4.jar`を最新のものにアップデートしてください。

http://developer.android.com/tools/support-library/setup.html

#### メソッド数のオーバー

ログファイルに `stderr` として

```
trouble writing output: Too many method references: xxxxx; max is 65536.
You may try using --multi-dex option.
References by package:
```

が出力される場合は、Javaメソッド数が制限をオーバーしています。

Ranking機能を用いない場合、 `Assets/Plugins/Android/LobiRanking` は不要なので必ず削除してください。
その他にも `Assets/Plugins/Android` 以下に用いていないプラグインがある場合は削除してください。

それでも関数の数がオーバーしてしまう場合、LobiRecのライブラリファイルの一部を削除してください。
`Assets/Plugins/Android/LobiRec/libs` にある以下の2ファイルが削除できます。

- `aspectjrt-1.7.3.jar`
- `isoparser-1.0.2.jar`

（削除する場合は、 `LobiRecBridge.cs` の `SetStickyRecording(bool)` という関数は用いないでください）


<a name="h2-output-screen-resolution"></a>

### Unityで解像度の設定をしているが、録画に反映されない

```csharp
Screen.SetResolution(width, height, true);
```

等によって、解像度を変更している場合、**LobiRecプレハブの生成前** に以下を呼ぶ必要があります。

```csharp
LobiRec.SetResolution(width, height);
```

いずれかのシーンでLobiRecプレハブがすでに生成されていた場合、LobiRecに対する解像度の設定は反映されません。

<a name="h2-share-with-niconico"></a>

### ニコニコ動画へのシェアを有効にしたい

[よくある質問](./LobiSDK-FAQ#1.2)をご覧ください。

<a name="h2-multithreaded-rendering"></a>

### マルチスレッドレンダリングを有効にして録画したい

Lobi Rec はUnity4.5.3以上のMultiThreaded Renderingに対応しています。
LobiRecプレハブにアタッチされているスクリプト`LobiRec.cs` の、先頭にあるコメントアウトを解除してください。

<a name="h2-unity5"></a>

### Unity5系に組み込みたい

Lobi Rec はUnity5に一部対応しています。
以下の項目は今後のバージョンアップにより対応する予定です。

- Unity 5 では Multithreaded Renderingに対応していません。

<a name="h2-wipe"></a>

### ワイプの有効/無効を切り替えたい

ワイプ機能は次のようにして切り替えられます。

* `LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.None);`  
ワイプを無効にする。

* `LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.InCamera);`  
フロントカメラの映像を表示するワイプを有効にする。

* `LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.Icon);`  
Rec SDKのユーザーのアイコンを表示するワイプを有効にする。

フロントカメラを用いたワイプ機能がサポートされており(`LobiRecBridge.IsFaceCaptureSupported()`が`true`)、カメラ映像を使用したワイプを有効にしているにも関わらず、アイコンのワイプが表示される場合、アプリがフロントカメラの取得に失敗していることが考えられます。

<a name="h2-should-use-rec-nougat"></a>

### LobiRecorderサービスが使用される場合、されない場合で処理を分けたい

Android 7.0以上の端末の場合、`LobiRecorderサービス`が使用されます。
`LobiRecorderサービス`が使用されるかは`LobiRecBridge.ShouldUseRecAfterNougat()`によっても取得できます。

> **Note** `ShouldUseRecAfterNougat()`は、使用されている端末がAndroid 7.0以上であるかどうかのみチェックしています。
> `LobiRecorderサービス`が使用可能であるかは[下記](#h2-is-supported-rec-nougat)を参照ください。

<a name="h2-is-supported-rec-nougat"></a>

### LobiRecorderサービスが使用できるLobiアプリがインストールされているか確認したい

Android 7.0以上の端末の場合、`LobiRecBridge.IsSupported()`で判定できます
(Android 7.0未満の場合では、`IsSupported()`は、端末が録画機能に対応しているかを判定します)。

録画機能を有効にするため、Lobiアプリのインストールを促したい場合、`LobiRecBridge.ShowDownloadLobiDialog()`をご使用ください。
以下のようなダイアログが表示されます。
  
<img src="images/android/rec_unity_lobi_download_dialog.png" width="300px">

ダウンロードボタンが押された場合、PlayストアのLobiダウンロードページへ移動します。

以下のようにご使用ください。

```csharp
// 録画機能を有効にするボタンが押された場合
if (LobiRecBridge.IsSupported()) {
    LobiRecBridge.Prepare();
} else {
    LobiRecBridge.ShowDownloadLobiDialog();
}
```