[1  LobiRecSDKの概要](#1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.1 LobiRecSDKが提供するユーザーインターフェース](#1.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2 LobiRecSDKへのサインアップ](#1.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.3 ユーザーが体験するフローの典型例](#1.3)<br />
[2 インストール手順 - iOS Unity](#2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1 Unityプロジェクトへの追加](#2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2 AudioSettings.outputSampleRateの設定](#2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.3 録画コードの挿入](#2.3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4 プレイ動画シェア画面表示コードの挿入](#2.4)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.5 動画一覧画面表示コードの挿入](#2.5)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.6 Xcodeプロジェクトの出力](#2.6)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.7 Xcodeプロジェクトへの追加](#2.7)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.8 Other Linker Flags の修正](#2.8)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.9 Info.plistの設定](#2.9)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.10 ソースコードの修正](#2.10)<br />
[3 ゲーム録画におけるガイドライン](#3)<br />

----

<a name="wiki-1"></a>

## 1  LobiRecSDKの概要

LobiRecSDKはiOSゲームアプリにゲーム実況機能を組み込むためのSDKです。
LobiRecSDKを利用することによりプレイ中のゲーム画面の録画が可能になり、また、音声＋自撮りワイプ表示によりゲーム実況をすることが出来るようになります。

- 対応OS: iOS 5.1 またはそれ以降のバージョン / iPhone4S以上推奨
- 対応アーキテクチャ: armv7, armv7s, arm64

<a name="wiki-1.1"></a>

### 1.1 LobiRecSDKが提供するユーザーインターフェース

LobiRecSDKは動画一覧画面と、プレイ動画シェア画面を提供します。

<center>[KLMPlayWebViewController]</center>

<center>
  <table cellspacing="10" border="0">
    <tr>
      <td><img src="images/rec/KLMPlayWebViewController.png" /></td>
      <td><img src="images/rec/movie_func_screen.png" /></td>
      <td><img src="images/rec/movie_detail_screen.png" /></td>
      <td><img src="images/rec/movie_profile_screen.png" /></td>
    </tr>
    <tr>
      <td><center>動画一覧画面</center></td>
      <td><center>機能一覧画面</center></td>
      <td><center>動画詳細画面</center></td>
      <td><center>プロフィール編集画面</center></td>
    </tr>
  </table>
</center>

動画一覧画面は、ユーザによって投稿されたゲーム実況動画を閲覧することができます。  
ユーザは動画一覧画面上から以下のことを行うことができます。

- 動画の閲覧
- 動画の通報
- 動画のシェア（Lobi/Line/Twitter/Facebook）
- ユーザ名の変更
- ユーザプロフィール画像の変更

<center>[KLMPostVideoViewController]</center>
<center><img src="images/rec/KLMPostVideoViewController.png" /></center>

プレイ動画シェア画面は、ユーザによってプレイされたゲーム実況動画のプレビュー、投稿をすることができます。投稿には利用規約の同意が必要になります。  
ユーザはプレイ動画シェア画面上から、以下のことを行うことができます。

- 動画のプレビュー
- 動画タイトルの編集
- 動画コメントの編集
- 動画のシェア（Lobi/Line/Twitter/Facebook）
- 動画の投稿

<a name="wiki-1.2"></a>

### 1.2 LobiRecSDKへのサインアップ

LobiRecSDKは初回起動時にユニークなIDを発行し、これを元にLobiアカウントを作成・管理します。

> **NOTE**  
> 厳密には作成されるLobiアカウントは導入アプリ専用のサブアカウントとなります。

<a name="wiki-1.3"></a>

### 1.3 ユーザーが体験するフローの典型例

<center>
  <table cellspacing="10" border="0">
    <tr>
      <td><img src="images/rec/game_screen.png" /></td>
      <td><img src="images/rec/face_screen.png" /></td>
      <td><img src="images/rec/KLMPostVideoViewController.png" /></td>
      <td><img src="images/rec/KLMPlayWebViewController.png" /></td>
    </tr>
    <tr>
      <td><center>ゲームホーム画面</center></td>
      <td><center>ゲームプレイ画面</center></td>
      <td><center>プレイ動画シェア画面</center></td>
      <td><center>動画一覧画面</center></td>
    </tr>
  </table>
</center>

1. ゲーム画面にて実装された録画機能をONにしてゲームをプレイします。
2. ゲーム終了など、任意のタイミングで録画を停止します。
3. ゲーム画面にて実装されたシェアボタンからゲーム動画シェア画面に遷移し、動画を投稿します。
4. ゲーム画面にて実装された動画一覧画面にてユーザの動画を閲覧することができます。


<a name="wiki-2"></a>

## 2 インストール手順 - iOS Unity

LobiRecSDKは以下のファイル群で構成されています。

- lobirec.unitypackage  
LobiRecSDKとUnityプログラムとの連携を行うためのファイルが格納されたUnityパッケージです。  
以下のファイルが含まれます。

    * Plugins/iOS/LobiCall.h  
    Unityで使用されるViewControllerをSDKに登録する関数が登録されています。
    * Plugins/iOS/LobiCall.m  
    LobiRecで使用される関数が実装されています。
    * Plugins/iOS/LobiUtil.m  
    ユーザデータを削除するための関数が実装されています。
    * Scripts/LobiRec.cs  
    C#からLobiRecの機能を呼び出すためのクラスが定義されています。
    * Scripts/Sample.cs  
    画面録画を行うサンプルプログラムです。
    * Scripts/Cube.cs  
    サンプルのオブジェクトを動かすプログラムです。
    * Scene/sample.unity  
    サンプルプロジェクトのシーンファイルです。

- libLobiRecSDK.a  
LobiRecSDKのプログラムを含むライブラリ本体

- ヘッダーファイル  
NakamapRanking.h  
KLRRanking.h  
KLRConfiguration.h  
KLRAPI.h  
KLRRankingViewController.h  
KLMNavigationController.h  
KLMPlayWebViewController.h  
KLMPostVideoViewController.h  
KLMVideoCapture.h  

- LobiRec.bundle  
LobiRecSDKの画像ファイルやローカライズファイル含む、素材をまとめたファイル

SDKを利用するには、これらの他にクライアントIDを用意する必要があります。
クライアントIDは開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得することができます。
すでにアプリが登録してある場合には、アプリの管理画面から確認することができます。

> **NOTE**  
> 既存アプリに組み込む場合はご連絡ください。

<a name="wiki-2.1"></a>

### 2.1 Unityプロジェクトへの追加

通常のUnityパッケージと同様に`Assets->Import Package->Custom Package...`から`lobirec.unitypackage`を選択し、インポートしてください。  

<a name="wiki-2.2"></a>

### 2.2 AudioSettings.outputSampleRateの設定

アプリの起動時に `AudioSettings.outputSampleRate = 44100` が行われるように以下のコードを記述してください。  

```csharp

public class Sample : MonoBehaviour {
	// Use this for initialization
	void Start () {
		// Lobi REC SDK を使用する際は起動時に以下の設定を必ず行ってください。
		AudioSettings.outputSampleRate = 44100;
	}

```

<a name="wiki-2.3"></a>

### 2.3 録画コードの挿入

録画を開始及び停止したい箇所に以下のコードを記述してください。  

```csharp

using Kayac.Lobi;
...

public class Rec : object {

    void StartRecoding(){
        LobiRec.MicEnable(true);             // 実況用にマイクを有効にする
        LobiRec.SetMicVolume(1.0f);          // マイクの入力音量を指定する
        LobiRec.SetGameSoundVolume(0.2f);    // ゲームの入力音量を指定する
    
        LobiRec.SetLiveWipeStatus(LobiRec.LiveWipeStatus.InCamera);    // 実況用にカメラを有効にする
        LobiRec.SetWipePositionX(100.0f);                              // 端末左端からの位置を指定する(non-retina)
        LobiRec.SetWipePositionY(100.0f);                              // 端末上端からの位置を指定する(non-retina)
        LobiRec.SetWipeSquareSize(100.0f);                             // ワイプのサイズを指定する(non-retina)
    
        LobiRec.SetCapturePerFrame(2);    // 何フレームに一度録画するか指定する。

        LobiRec.StartCapturing();    // 録画を開始する
    }

    void StopRecoding(){
        LobiRec.StopCapturing();    // 録画を停止する
    }
}

```

<a name="wiki-2.4"></a>

### 2.4 プレイ動画シェア画面表示コードの挿入

```csharp

using Kayac.Lobi;
...

public class Rec : object {

    void OpenPostVideo(){
        LobiRec.OpenPostVideo("sample title",          // 動画タイトルを設定します。
                              "sample description",    // 動画詳細を設定します。
                              123,                     // ゲームで獲得した得点等を設定します。
                              "Category"               // 得点に紐づくカテゴリを設定します。
                              );
    }
}

```

> **NOTE**  
> カテゴリの詳細は開発者ページをご確認ください。

<a name="wiki-2.5"></a>

### 2.5 動画一覧画面表示コードの挿入

```csharp

using Kayac.Lobi;
...

public class Rec : object {

    void OpenPlayVideo(){
        LobiRec.OpenPlayVideo();
    }
}

```

<a name="wiki-2.6"></a>

### 2.6 Xcodeプロジェクトの出力

通常のUnityプロジェクトと同様にXcodeプロジェクトを出力してください。

<a name="wiki-2.7"></a>

### 2.7 Xcodeプロジェクトへの追加

libLobiRecSDK.a / headerファイル / LobiRec.bundle をファイルシステムからドラッグしてXcodeプロジェクトに追加します。  
また、ビルドターゲットの設定からBuild PhasesのLink Binary with Librariesに下記のframeworkを追加してください。

- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- CoreVideo.framework
- CoreMedia.framework
- AVFoundation.framework
- Security.framework
- AudioToolbox.framework
- MediaPlayer.framework
- StoreKit.framework(optional)
 
追加後のプロジェクトは下図のようになります。

<center>
  <table cellspacing="10" border="0">
    <tr>
      <td><center>Unity</center></td>
      <td><center>Cocos2d</center></td>
      <td><center>Cocos2d-x</center></td>
    </tr>
    <tr>
      <td valign="top"><img src="images/rec/XCode-Unity.png" /></td>
      <td valign="top"><img src="images/rec/XCode-Cocos2d.png" /></td>
      <td valign="top"><img src="images/rec/XCode-Cocos2dx.png" /></td>
    </tr>
  </table>
</center>

<a name="wiki-2.8"></a>

### 2.8 Other Linker Flags の修正

TARGETSのBuild SettingsのOther Linker Flags に`-ObjC`を追加してください。

<a name="wiki-2.9"></a>

### 2.9 Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。

下図のように`TARGET`のInfoタブより、`URL Types`を編集します。
"nakamapapp-<クライアントID>"という形式のURLスキームを登録してください。

※下図の`NAKAMAP_CLIENT_ID`は、クライアントIDと置き換えてください。

<center><img src="images/rec/XCode-urlScheme.png" /></center>

<a name="wiki-2.10"></a>

### 2.10 ソースコードの修正

UnityのViewControllerを取得するために`Classes/UnityAppController.mm`に以下の修正を行ってください

```objectivec

#import "UnityAppController.h"
#import "iPhone_Sensors.h"

...

// Lobi用にヘッダをインポートする
#import "KLRConfiguration.h"
#import "NakamapRanking.h"
#import "../Libraries/LobiCall.h"

... 

- (BOOL)application:(UIApplication*)application didFinishLaunchingWithOptions:(NSDictionary*)launchOptions
{
    // UnityのViewControllerを取得する 
    KLR_set_root_view_controller_func(UnityGetGLViewController);
    // UnityPause関数を取得する
    KLR_set_unity_pause_func(UnityPause);

    // 初期化を行う
    KLRConfiguration *configuration = [KLRConfiguration currentConfiguration];
    configuration.clientID = @"<クライアントID>";
    configuration.accountBaseName = @"<デフォルトのユーザー名>";

}

- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([NakamapRanking handleOpenURL:url]) {
        return YES;
    }
    return NO;
}

```

動画をキャプチャする為に`Classes/Unity/GlesHelper.mm`に以下の修正を行ってください

```objectivec

#include <OpenGLES/ES1/gl.h>
#include <OpenGLES/ES1/glext.h>
#include <OpenGLES/ES2/glext.h>

#include <stdio.h>

#include "GlesHelper.h"
#include "EAGLContextHelper.h"

#include "iPhone_Profiler.h"

// Lobi用にヘッダをインポートする
#import "iPhone_View.h"
#import "KLMVideoCapture.h"

...

void CreateUnityRenderBuffers(UnityRenderingSurface* surface)
{
	extern void* UnityCreateUpdateExternalColorSurface(int api, void* surf, unsigned texid, unsigned rbid, int width, int height, bool is32bit);
	extern void* UnityCreateUpdateExternalDepthSurface(int api, void* surf, unsigned texid, unsigned rbid, int width, int height, bool is24bit);

	int w 	= surface->targetW;
	int h 	= surface->targetH;
	int api = surface->context.API;

	unsigned texid = 0, rbid = 0;

	if(surface->msaaFB)			rbid  = surface->msaaColorRB;
	else if(surface->targetFB)	texid = surface->targetColorRT;
	else						rbid  = surface->systemColorRB;

	surface->unityColorBuffer = UnityCreateUpdateExternalColorSurface(api, surface->unityColorBuffer, texid, rbid, w, h, surface->use32bitColor);
	surface->unityDepthBuffer = UnityCreateUpdateExternalDepthSurface(api, surface->unityDepthBuffer, 0, surface->depthRB, w, h, surface->use24bitDepth);

    // コンテキスト及びフレームバッファを設定する
    [[KLMVideoCapture sharedInstance] setCurrentContext:surface->context withGLView:UnityGetGLView()];
    [[KLMVideoCapture sharedInstance] createFramebuffer:surface->systemFB];
    
    [KLMVideoCapture sharedInstance].activeFramebufferCallback = ^(GLuint activeFramebuffer){
        gDefaultFBO = activeFramebuffer;
    };
}

...

void PreparePresentRenderingSurface(UnityRenderingSurface* surface, EAGLContext* mainContext)
{
    // 録画中かどうか取得する
    BOOL isCapturing = [[KLMVideoCapture sharedInstance] isCapturing];

	{
		EAGLContextSetCurrentAutoRestore autorestore(surface->context);

	#if GL_APPLE_framebuffer_multisample
		if(surface->msaaSamples > 1 && _supportsMSAA)
		{
			Profiler_StartMSAAResolve();

			GLuint targetFB = surface->targetFB ? surface->targetFB : surface->systemFB;

			GLES_CHK(glBindFramebufferOES(GL_READ_FRAMEBUFFER_APPLE, surface->msaaFB));
			GLES_CHK(glBindFramebufferOES(GL_DRAW_FRAMEBUFFER_APPLE, targetFB));
			GLES_CHK(glResolveMultisampleFramebufferAPPLE());

			Profiler_EndMSAAResolve();
		}
	#endif

		if(surface->allowScreenshot && UnityIsCaptureScreenshotRequested())
		{
			GLint targetFB = surface->targetFB ? surface->targetFB : surface->systemFB;
			GLES_CHK(glBindFramebufferOES(GL_FRAMEBUFFER_OES, targetFB));
			UnityCaptureScreenshot();
		}
	}

	if(surface->targetColorRT)
	{
		// shaders are bound to context
		EAGLContextSetCurrentAutoRestore autorestore(mainContext);

		gDefaultFBO = surface->systemFB;
		GLES_CHK(glBindFramebufferOES(GL_FRAMEBUFFER_OES, gDefaultFBO));
		UnityBlitToSystemFB(surface->targetColorRT, surface->targetW, surface->targetH, surface->systemW, surface->systemH);
	}
    // 録画フレームを追加する
    else {
        [[KLMVideoCapture sharedInstance] appendFrame:surface->systemFB];
    }
    
#if GL_EXT_discard_framebuffer
	// if(_supportsDiscard)
    if(!isCapturing && _supportsDiscard)    // 条件に録画中かどうかを追加する
	{
		EAGLContextSetCurrentAutoRestore autorestore(surface->context);

		GLenum	discardAttach[] = {GL_COLOR_ATTACHMENT0_OES, GL_DEPTH_ATTACHMENT_OES, GL_STENCIL_ATTACHMENT_OES};

		if(surface->msaaFB)
			GLES_CHK(glDiscardFramebufferEXT(GL_READ_FRAMEBUFFER_APPLE, 3, discardAttach));

		if(surface->targetFB)
		{
			GLES_CHK(glBindFramebufferOES(GL_FRAMEBUFFER_OES, surface->targetFB));
			GLES_CHK(glDiscardFramebufferEXT(GL_FRAMEBUFFER_OES, 3, discardAttach));
		}

		GLES_CHK(glBindFramebufferOES(GL_FRAMEBUFFER_OES, surface->systemFB));
		GLES_CHK(glDiscardFramebufferEXT(GL_FRAMEBUFFER_OES, 2, &discardAttach[1]));
	}
#endif
}

void SetupUnityDefaultFBO(UnityRenderingSurface* surface)
{
	extern GLint gDefaultFBO;
	if(surface->msaaFB)			gDefaultFBO = surface->msaaFB;
	else if(surface->targetFB)	gDefaultFBO = surface->targetFB;
	else						gDefaultFBO = surface->systemFB;

	GLES_CHK(glBindFramebufferOES(GL_FRAMEBUFFER_OES, gDefaultFBO));
    // 録画フレームの準備を行う
    [[KLMVideoCapture sharedInstance] prepareFrame];
}

...

```

<a name="wiki-3"></a>

## 3 ゲーム録画におけるガイドライン

[https://github.com/kayac/Lobi/wiki/developmentGuideline](https://github.com/kayac/Lobi/wiki/developmentGuideline)
