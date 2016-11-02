# Android Cocos2d-x Lobi Rec SDK 導入手順書

![](images/modularize/rec-common09.png)

- [Cocos2d-x 導入準備](#1)
- [Cocos2d-x への導入](#2)
- [プログラムの実装 - Lobi SDK初期化処理](#3)
- [プログラムの実装 - 録画準備処理(Android 7.0以上に対応する場合)](#4)
- [プログラムの実装 - 録画開始/終了](#5)
- [プログラムの実装 - LobiRecorderサービスを終了する(Android 7.0以上に対応する場合)](#6)
- [プログラムの実装 - プレイ動画シェア画面](#7)
- [プログラムの実装 - リプレイ動画一覧画面](#8)
- [プログラムの実装 - 通知のハンドリング](#9)
- [プログラムの実装 - カテゴリについて](#10)
- [プログラムの実装 - メタ情報について](#11)
- [FAQ](#12)

***************************************************************

RecSDK導入に関してお困りのことがありましたら、
お気軽にお問い合わせください。
すべてのメールに回答いたします。

お問い合わせ先：[info@lobi.co](mailto:info@lobi.co?subject=Cocos2d%2dx%20LobiRecSDK%20for%20Android)

***************************************************************

## 事前にお読みください

- [Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)

## Android版の留意点

- **初期設定では録画を無効**にし、ユーザ操作によって**有効・無効が切り替えられる**ようにしてください。
- 端末が録画機能に対応しているかを取得（後述の`bool LobiAndroidRec::isSupported()`を利用）し、
  **対応しない場合はユーザが録画機能を有効にできないように**してください。
- 端末が録画機能に対応しているかのフラグは**保存せず**、
  常に`bool LobiAndroidRec::isSupported()`を用いて取得してください。
- [動作確認端末の一覧](./Android-Cocos2dx-Support-Devices)
- Android 7.0以上の端末での録画には、バージョン8.9.2以上のLobiアプリに含まれる録画機能サービス(以下、**LobiRecorderサービス**と呼びます)を使用します。
  - LobiRecorderサービスを使用するためには、ゲーム中に別途処理を追加する必要があります。
  - LobiRecorderサービスは、Android 7.0以上のすべての端末に対応しています。
  - LobiRecorderサービスによる録画では、Android 7.0未満で使用される録画機能と以下の点で異なります。ご了承ください。
    - ゲーム映像でなく、端末の画面の映像を録画します(ステータスバーや通知、コントロールボタンが映像に含まれるようになります)。
    - マイク音声も必ず録音されます。
    - ワイプ機能には対応していません。

<a name="1"></a>

## Cocos2d-x 導入準備

LobiRecSDKではAndroidアプリにゲーム実況録画機能を提供します。

- 対応OS: Android 4.1 またはそれ以降のバージョン
- 最小動作OS: Android 2.2（録画はできません）
- 対応Cocos2dx : 2.2.x, 3.x
- 動作確認端末 : [一覧](./Android-Cocos2dx-Support-Devices)
- 事前に用意いただくファイル・情報
    - LobiRecSDK
    - Client ID

### LobiRecSDK構成

LobiRecSDKは[LobiSDK](https://github.com/kayac/Lobi)に含まれています。

以下のファイル群で構成されています。

#### Android ライブラリプロジェクト

- Android/LobiCore
- Android/LobiRec

#### Cocos2dx カスタマイズファイル

Android/LobiRec/cocos2dx/java/各バージョン番号

- `Cocos2dxMusic.java` (SimpleAudioEngine用)
- `Cocos2dxSound.java` (SimpleAudioEngine用)
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

Android/LobiRec/cocos2dx/cpp

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`
- `AudioEngine/AudioEngine-inl.cpp`
- `AudioEngine/AudioEngine-inl.h`
- `AudioEngine/LobiAudioEngine.cpp`
- `AudioEngine/LobiAudioEngine.h`

### Client ID

Lobi SDKを利用するには、クライアントIDを用意する必要があります。
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。
詳しくは[Lobi SDK導入までのフロー](./Android-Introduction-LobiSDK)を参照してください。

<a name="2"></a>

## Cocos2d-x への導入

- [Cocos2d-xライブラリプロジェクトのファイルを上書き](#2.1)
- [Eclipseへのインポート](#2.2)

<a name="2.1"></a>

### Cocos2d-xライブラリプロジェクトのファイルを上書き

[http://www.cocos2d-x.org/download](http://www.cocos2d-x.org/download)から取得したCocos2d-xに対して、

- v2.2.xの場合 `<COCOS2DX_LIBRARY_ROOT>/cocos2dx/platform/android/java/src/org/cocos2dx/lib`
- v3.0の場合 `<COCOS2DX_LIBRARY_ROOT>/cocos/2d/platform/android/java/src/org/cocos2dx/lib`
- v3.1以降の場合 `<COCOS2DX_LIBRARY_ROOT>/cocos/platform/android/java/src/org/cocos2dx/lib`

内の以下の4ファイル

- `Cocos2dxMusic.java` (SimpleAudioEngine用)
- `Cocos2dxSound.java` (SimpleAudioEngine用)
- `Cocos2dxRenderer.java`
- `Cocos2dxGLSurfaceView.java`

を

`Android/LobiRec/cocos2dx/java/Cocos2d-xのバージョン`

内の同名4ファイルで上書きしてください。

なお、上記の上書き作業を行ったCocos2d-x v2.2のライブラリプロジェクトは、以下に同梱されています。
`Android/cocos2d-x/platform/android/java`

<a name="2.2"></a>

### Eclipseへのインポート

Eclipseに以下の4プロジェクトをインポートしてください。

- LobiCore
- LobiRec
- 上書き処理を行ったCococs2d-xライブラリプロジェクト
- ゲームのAndroidプロジェクト

ライブラリプロジェクトの参照関係は以下のように設定してください。

- ゲームのAndroidプロジェクト から Cocos2d-xライブラリプロジェクト へ
- Cocos2d-xライブラリプロジェクト から LobiRec へ
- LobiRec から LobiCore へ

参照関係を追加するには、
参照元プロジェクトのプロパティを開き、`Android` > `Library` > `Reference` > `Add...` から
参照先プロジェクトを選択してください。

<a name="3"></a>

## プログラムの実装 - Lobi SDK初期化処理

- [LobiRecSDK用ファイルの追加](#3.1)
- [SimpleAudioEngine、AudioEngineの音声に対応させる(Cocos2d-x 3.3以降)](#3.2)
- [AndroidManifest.xmlの修正](#3.3)

<a name="3.1"></a>

### LobiRecSDK用ファイルの追加

`Android/LobiRec/cocos2dx/cpp` 内の以下の4ファイル

- `LobiRec/LobiAndroidRec.cpp`
- `LobiRec/LobiAndroidRec.h`
- `LobiInterface.cpp`
- `LobiInterface.h`

を `<COCOS2DX_PROJECT_ROOT>/Classes` 以下に配置してください。

そして、
`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Android.mk` に以下を追記してください。

```make
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE := game_shared

LOCAL_MODULE_FILENAME := libgame

LOCAL_SRC_FILES := hellocpp/main.cpp \
                   ...

# LobiRecSDKで使用するために追加
LOCAL_SRC_FILES += ../../Classes/LobiRec/LobiAndroidRec.cpp ../../Classes/LobiInterface.cpp

LOCAL_C_INCLUDES := $(LOCAL_PATH)/../../Classes

LOCAL_WHOLE_STATIC_LIBRARIES := cocos2dx_static cocosdenshion_static

include $(BUILD_SHARED_LIBRARY)

$(call import-module,CocosDenshion/android)
$(call import-module,cocos2dx)
```


`<COCOS2DX_PROJECT_ROOT>/proj.android/jni/Application.mk` に以下を追記してください。

```make
# ARMv7-A, x86向けにもビルドする
APP_ABI := armeabi armeabi-v7a x86
```

<a name="3.2"></a>

### SimpleAudioEngine、AudioEngine音声に対応させる(Cocos2d-x 3.3以降)

Cocos2d-x 3.3以降の`SimpleAudioEngine`、`AudioEngine`による音声に対応する場合、
`<COCOS2DX_PROJECT_ROOT>/cocos2d/cocos/audio/android`ディレクトリ内で、次を行ってください。

- `LobiAudioEngine.cpp`
- `LobiAudioEngine.h`

の2ファイルを、`Android/LobiRec/cocos2dx/cpp/AudioEngine`内の同名ファイルで上書きしてください。

`Android/LobiRec/cocos2dx/cpp/AudioEngine`内の以下の2ファイルを追加してください。

- `AudioEngine/LobiAudioEngine.cpp`
- `AudioEngine/LobiAudioEngine.h`

また、`android.mk`内の`audioengine_static`モジュールの`LOCAL_SRC_FILES`に`LobiAueioEngine.cpp`を追加してください。

```make
...

LOCAL_MODULE := audioengine_static

LOCAL_MODULE_FILENAME := libaudioengine

LOCAL_SRC_FILES := AudioEngine-inl.cpp \
                   ../AudioEngine.cpp \
                   LobiAudioEngine.cpp

...
```

<a name="3.3"></a>

### AndroidManifest.xmlの修正

[ネイティブアプリに組み込む場合](./Android-Implement-Native-SDK#androidmanifest%E3%81%AE%E7%B7%A8%E9%9B%86)
と同様にして、AndroidManifest.xmlに必要な項目を追加してください。


<a name="4"></a>

## プログラムの実装 - 録画処理

- 録画機能のサポートチェック処理
- 録画準備処理(Android 7.0以上に対応する場合)
- 録画開始処理
- 録画終了処理
- 状態の取得

**クラス構成**

- `LobiRec/LobiAndroidRec` : LobiRecSDKのJavaメソッドをラップするクラス。編集する必要はありません。
- `LobiInterface` : `LobiAndroidRec`を使うインタフェースクラス。サンプルとして実装してありますので、編集してお使いいただけます。ヘッダファイル`LobiInterface.h`はiOSと共通です。

### 録画機能のサポートチェック処理

録画機能がサポートされるかのチェックを行います。
Android 7.0以上の端末では、LobiRecorderサービスを含むLobiアプリが端末にインストールされているかをチェックします。

> **NOTE**
> サポートされていない端末でも、リプレイ動画一覧画面を開くことができます。


```cpp
bool LobiAndroidRec::isSupported();
```

Android 7.0未満の端末では、録画機能をサポートするかどうかは端末のスペックに依存します。
[対応状況](#1)

本SDKは必要に応じて通信を行い、最新のサポート状況を反映します。
この反映処理はアプリ起動時に非同期で行われ、
反映処理が終了するまでは、この関数は常に`false`を返します。

### 録画準備処理(Android 7.0以上に対応する場合)

Android 7.0以上の端末での録画は、Lobiアプリに含まれるLobiRecorderサービスを用います。
LobiRecorderサービスを使用するには、録画開始前に以下のコードを呼ぶ必要があります。

```cpp
void LobiAndroidRec::prepare()
```

このメソッドにより、Lobiアプリの録画準備画面が開き、以下を行います。

- 録画に必要な端末のパーミッション(`WRITE_EXTERNAL_STORAGE`、`RECORD_AUDIO`)の取得要求
- 録画に必要なAndroid osの画面キャプチャー機能の使用の要求

上記2点の処理が成功した場合、

```cpp
void LobiAndroidRec::isPrepareRecording()
```

が`true`を返すようになり、録画処理が可能になります。

この録画処理が可能な状態は、
- アプリが終了する
- `LobiAndroidRec::reset()`を呼ぶ
- 録画処理でエラーが発生する

などが起こると終了します。

そのため以下のように、録画開始前には録画準備が完了している状態か判定し、
まだ準備が完了していないときは録画準備画面を開くようにしてください。

```cpp
if (!LobiAndroidRec::isPrepareRecording()) {
    LobiAndroidRec::prepare();
}
```

### 録画開始処理

ゲーム録画は任意のタイミングで行えます。録画の開始をする場合は`LobiAndroidRec::startCapturing()`を呼びます。
録画開始までに以下の録画設定を行うことができます(Android 7.0以上では対応していません)。

- `LobiAndroidRec::setMicEnable(bool enabled)`
録画中のマイク入力可否を設定します。
- `LobiAndroidRec::setMicVolume(double volume)`
録画中のマイク入力ボリュームの大きさを設定します。(0.0以上。推奨2.0程度)
- `LobiAndroidRec::setGameSoundVolume(double volume)`
録画中のゲームボリュームの大きさを設定します。(0.0 - 1.0)
- `LobiAndroidRec::setCapturePerFrame(int frames)`
何フレームに1回キャプチャするかを設定します。より大きな値にすることで録画処理の負荷が小さくなります。
- `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LiveWipeStatus status)`
録画中に表示するワイプの状態を設定します。
- `LobiAndroidRec::setWipePosition(int x, int y)`
録画中に表示するワイプの位置を指定します。
- `LobiAndroidRec::setWipeSquareSize(int wipeSize)`
録画中に表示するワイプの大きさを指定します。

なお、上記以外のiOS版に実装されている機能は、現在Android版ではサポートされません。

ゲーム開始処理の実装例は`LobiInterface::recStart()`にあります。
用途に応じて書き換えてご利用ください。

**組み込み例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStart();

```


### 録画終了処理

録画の終了をする場合は`LobiAndroidRec::stopCapturing()`を呼びます。

**組み込み例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::recStop();

```

### 状態の取得

- `bool LobiAndroidRec::hasMovie()` 未送信の録画ファイルがあるかどうかを返します。
- `bool LobiAndroidRec::isCapturing()` 録画中かどうかを返します。

### LobiRecorderサービスを終了する(Android 7.0以上に対応する場合)
録画を頻繁に行わない場合、録画終了後に以下のメソッドを使用し、LobiRecorderサービスをリセットしてください。

```cpp
void LobiAndroidRec::reset()
```

`LobiAndroidRec::prepare()`を行うことで、再び録画処理が可能になります。
また、動画投稿は`reset()`後でも可能です。

`reset()`により、Android osの画面キャプチャー機能の解放や、LobiRecorderサービスの終了処理を行います。

<a name="5"></a>

## プログラムの実装 - プレイ動画シェア画面

### プレイ動画シェア画面

**組み込み例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentShare();
```

<a name="6"></a>

## プログラムの実装 - リプレイ動画一覧画面

### リプレイ動画一覧画面

**組み込み例** ：

```cpp
#include "LobiInterface.h"
...

LobiInterface::presentLobiPlay();
```

<a name="7"></a>

## プログラムの実装 - 通知のハンドリング

### 通知のハンドリング

LobiRecSDKでは以下のイベント発生時に`Broadcast Intent`の送信を行います。
適宜通知を受け取った際に処理してください。

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED`
プレイ動画情報をサーバにPOSTした際に、Extraに`com.kayac.lobi.libnakamap.rec.LobiRec.EXTRA_MOVIE_CREATED_URL`をキーとした、投稿動画情報を格納して通知する通知名称です。動画情報は以下のようなjson形式です。

```json
{
    "url": "https://play.lobi.co/video/hogehoge",
    "videoId": "hogehoge"
}
```

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_CREATED_ERROR`
プレイ動画情報をサーバにPOST中にエラーが発生した際に通知する通知名称です。

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED`
プレイ動画ファイルをサーバにPOSTした際に通知する通知名称です。

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_MOVIE_UPLOADED_ERROR`
プレイ動画ファイルをサーバにPOST中にエラーが発生した際に通知する通知名称です。

- `com.kayac.lobi.libnakamap.rec.LobiRec.ACTION_FINISH_POST_VIDEO_ACTIVITY`
プレイ動画シェア画面(`com.kayac.lobi.sdk.rec.activity.RecPostVideoActivity`)を閉じた際に,`EXTRA_FINISH_POST_VIDEO_ACTIVITY_TRY_POST`に投稿画面の状態・投稿を試みたかの情報を格納して通知する通知名称です。以下のようなjson形式で格納されます。

```
{
    // 動画投稿を試みたかどうか (1:true / 0:false)
    "try_post": 1,

    // 各SNSシェアがONになっていたかどうか (1:true / 0:false)
    "twitter_share": 1,
    "facebook_share": 0,
    "youtube_share": 0,
    "nicovideo_share": 0
}
```

<a name="8"></a>

## プログラムの実装 - カテゴリについて

動画のカテゴリ機能を使うと、ゲーム側で定義したカテゴリを使って動画を整理することができます。

たとえば、ゲームに登場するステージをカテゴリとして使えば、
 - play.lobi.coでの動画詳細で、ステージ名を表示したり、
 - ステージごとの動画のページを作成したりできます。(例：[「姫ヒャク」の「1-1 はじまりの戦い」の動画一覧](https://play.lobi.co/videos?app=e016a23f2ca26edc59868593c4545e2be04236e2&category=1))

カテゴリを設定するには、まず[デベロッパーサイト](http://developer.lobi.co/)から、「REC機能」の「カテゴリ追加」を選んでください。このページでカテゴリ名・カテゴリID・スコアの設定などを入力して、カテゴリを定義できます。

カテゴリ名がplay.lobi.coで表示される名前、カテゴリIDが動画投稿時に指定するもの(`LobiAndroidRec.presentLobiPostWithTitle`の第4引数)になります。

またステージが大量にあるゲームの場合は、このカテゴリ追加を1つずつ行うのも難しいと思いますので、カテゴリのデータをCSVにしてまとめて流し込む機能も用意しています。(デベロッパーサイトの「REC機能」→「REC カテゴリ CSV取り込み」)

<a name="9"></a>

## プログラムの実装 - メタ情報について

プレイ動画投稿の際、プレイ時のさまざまな情報を付与して、検索に使うことができます。

詳しくは、[Lobi Rec 動画メタ情報機能について](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData)をご覧ください。

<a name="10"></a>

## FAQ

<a name="h2-multiple-dex-files-define"></a>

### Multiple dex files define エラーが発生し、apkを作成できない

apkを作成しようとした際に以下のエラーが発生する

```
[xxxx-xx-xx xx:xx:xx - Dex Loader] Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
[xxxx-xx-xx xx:xx:xx - xxxxxxxxxx] Conversion to Dalvik format failed: Unable to execute dex: Multiple dex files define Landroid/support/v4/accessibilityservice/AccessibilityServiceInfoCompat$AccessibilityServiceInfoVersionImpl;
```

`android-support-v4.jar`が重複しています。
`Android/LobiCore/libs/android-support-v4.jar`を削除後、再度apkを作成してください

ビルド後にLobiRec関連のActivityへ遷移すると強制終了する場合は、重複していた`android-support-v4.jar`が古いことが考えられます。
`android-support-v4.jar`を最新のものにアップデートしてください。

http://developer.android.com/tools/support-library/setup.html

#### メソッド数がオーバーし、apkを作成できない

apkを作成しようとした際に以下のエラーが発生する

```
trouble writing output: Too many method references: xxxxx; max is 65536.
You may try using --multi-dex option.
References by package:
```

Javaメソッド数が制限をオーバーしています。
Ranking機能を用いない場合、 `LobiRanking` は不要ですのでEclipseにインポートしないでください。
その他にも用いていないライブラリがある場合は削除してください。

それでも関数の数がオーバーしてしまう場合、LobiRecのライブラリファイルの一部を削除してください。
`LobiRec/libs` にある以下の2ファイルが削除できます。

- `aspectjrt-1.7.3.jar`
- `isoparser-1.0.2.jar`

（削除する場合は、 `LobiAndroidRec.h` の `setStickyRecording(bool)` という関数は用いないでください）


<a name="h2-share-with-niconico"></a>

### ニコニコ動画へのシェアを有効にしたい

[よくある質問](./LobiSDK-FAQ#1.2)をご覧ください。

### v3でのAndroid SimpleAudioEngineのサポートはしているか

はい。ただし、SEのPitch、Pan、Gainには未対応です。

<a name="h2-wipe"></a>

### ワイプの有効/無効を切り替えたい

ワイプ機能は次のようにして切り替えられます。

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_NONE);`
ワイプを無効にする。

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_IN_CAMERA);`
フロントカメラの映像を表示するワイプを有効にする。

* `LobiAndroidRec::setLiveWipeStatus(LobiAndroidRec::LIVE_WIPE_STATUS_ICON);`
Rec SDKのユーザーのアイコンを表示するワイプを有効にする。

フロントカメラを用いたワイプ機能がサポートされており(`LobiAndroidRec::isFaceCaptureSupported()`が`true`)、カメラ映像を使用したワイプを有効にしているにも関わらず、アイコンのワイプが表示される場合、アプリがフロントカメラの取得に失敗していることが考えられます。

### LobiRecorderサービスが使用される場合、されない場合で処理を分けたい

Android 7.0以上の端末の場合、`LobiRecorderサービス`が使用されます。
`LobiRecorderサービス`が使用されるかは`LobiAndroidRec::shouldUseRecAfterNougat()`によっても取得できます。

> **Note**`shouldUseRecAfterNougat()`は、使用されている端末がAndroid 7.0以上であるかどうかのみチェックしています。
> `LobiRecorderサービス`が使用可能であるかは[下記](#h2-is-supported-rec-nougat)を参照ください。

<a name="h2-is-supported-rec-nougat"></a>

### LobiRecorderサービスが使用できるLobiアプリが端末にインストールされているか確認したい

Android 7.0以上の端末の場合、`LobiAndroidRec::isSupported()`で判定できます
(Android 7.0未満の場合では、`IsSupported()`は、端末が録画機能に対応しているかを判定します)。

録画機能を有効にするため、Lobiアプリのインストールを促したい場合、`LobiAndroidRec::showDownloadLobiDialog()`をご使用ください。
以下のダイアログが表示されます。

<img src="images/android/rec_cocos2dx_download_lobi_dialog.png" width="300px">

ダウンロードボタンが押された場合、PlayストアのLobiダウンロードページへ移動します。

以下のようにご使用ください。

```cpp
// 録画を使用するボタンが押された場合
if (LobiAndroidRec::isSupported()) {
    LobiAndroidRec::prepare();
} else {
    LobiAndroidRec::showDownloadLobiDialog();
}
```
