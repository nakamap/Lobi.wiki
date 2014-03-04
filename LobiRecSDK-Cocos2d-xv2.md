# Cocos2d v.2.x Lobi Rec SDK 導入手順書

## 事前にお読みください

- [Lobi Rec SDKでできる事](./iOS-About-LobiRecSDK)
- [Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)

<a name="1"></a>

## Cocos2d v.2.x 導入準備

- 事前に用意いただくファイル・情報
    - LobiRecSDKライブラリ
    - Client ID

### LobiRecSDKライブラリ構成  

LobiRecSDKは以下のファイル群で構成されています。  

#### ライブラリファイル
- libLobiRecSDK.a  
LobiRecSDKのプログラムを含むライブラリ本体  

#### ヘッダーファイル
- KLMNavigationController.h  
- KLRConfiguration.h  
- KLMPlayWebViewController.h  
- KLRRanking.h  
- KLMPostVideoViewController.h  
- KLRRankingViewController.h  
- KLMVideoCapture.h  
- NakamapRanking.h  
- KLRAPI.h  

#### バンドルファイル
- LobiRec.bundle  
LobiRecSDKの画像ファイルやローカライズファイル含む、素材をまとめたファイルです。  

#### ドキュメント  
- docディレクトリ  
LobiRecSDKのクラスリファレンスです。  

### Client ID

Lobi Rec SDKを利用するには、クライアントIDを用意する必要があります。  
クライアントIDは[開発者向けページ](http://developer.lobi.co)にて取得することができます。  
詳しくは[Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)を参照してください。  

<a name="2"></a>

## Xcodeプロジェクトへのライブラリ追加・プロジェクト設定

- [LobiRecSDKライブラリの追加](#2.1)
- [依存ライブラリの追加](#2.2)
- [Other Linker Flags の設定](#2.3)
- [Info.plistの設定](#2.4)

<a name="2.1"></a>

### LobiRecSDKライブラリの追加

LobiRecSDKライブラリを含むLobiRecSDKディレクトリををファイルシステムからドラッグしてXcodeプロジェクトに追加します。  
<img src="./images/rec/drag_lib.png" />  

<a name="2.2"></a>

### 依存ライブラリの追加

プロジェクトのTARGETの設定 -> Build PhasesのLink Binary with Librariesに下記のframeworkを追加してください。

- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- CoreVideo.framework
- CoreMedia.framework
- AVFoundation.framework
- Security.framework
- AudioToolbox.framework
- MediaPlayer.framework
- StoreKit.framework

追加後のライブラリは以下のイメージになります。  

<img src="./images/rec/dependencies_libs.png" />  

<a name="2.3"></a>
 
### Other Linker Flags の設定

TARGETSの設定 -> Build SettingsのOther Linker Flags に`-ObjC`が無ければ追加してください。  

<img src="./images/rec/other_linker_flag.png" />  

<a name="2.4"></a>

### Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。  
`nakamapapp-<クライアントID>`という形式のURLスキームを登録してください。  
クライアントIDの取得は[Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)を参照してください。  

<img src="images/rec/urlscheme_client_id.png" />


<a name="3"></a>

## プログラムの実装 - Lobi Rec SDK初期化処理

- [LobiRecSDKの初期化処理](#3.1)
- [URLスキームへの対応処理](#3.2)
- [処理の確認](#3.3)

<a name="3.1"></a>

### LobiRecSDKの初期化処理

LobiRecSDKを初期化するため、AppDelegateに対して以下のヘッダーファイルをインポートしてください。  

```
#import "KLRConfiguration.h"
#import "NakamapRanking.h"
```  

<img src="images/rec/appdelegate_import.png" />  

アプリ起動時に`KLRConfiguration`の設定を行います。  
AppDelegateの`application:didFinishLaunchingWithOptions:`メソッドに以下のコードを挿入してください。  

```
KLRConfiguration *configuration = [KLRConfiguration currentConfiguration];
configuration.clientID = @"<クライアントID>";
configuration.accountBaseName = @"<デフォルトのユーザー名>";
```  

<img src="images/rec/initconfigure.png" />  


- `clientID` (必須)  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。

- `accountBaseName` (必須)  

LobiRecSDKにサインアップする際のデフォルトのユーザー名となります。  
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。  
提供先アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。  
アカウントの概念が存在しない場合には固定値を入れることも可能です。  
例えば、`accountBaseName`を"勇者"で固定とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。  


#### ※`KLRConfiguration`の設定は必ず以下のイベントが発生する前までに完了させてください。  

- `KLRAPI`を利用してLobiのAPIを利用する
- `KLMVideoCapture`を利用してゲームの録画を行う
- `KLMPlayWebViewController` / `KLMPostVideoViewController`を表示する  

<a name="3.2"></a>

### URLスキームへの対応処理

URLスキームによるイベントをハンドルするため、AppDelegateに以下のコードを追加してください。

```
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

<img src="images/rec/openURL_with_client_id.png" />  

<a name="3.3"></a>

### 処理の確認

LobiRecSDKの組み込むための最小限の実装は以上です。次のことが正しく実行されることを確認してください。  

- safariから"nakamapapp-<クライアントID>://"にアクセスするとアプリが起動すること。


<a name="4"></a>

## プログラムの実装 - 録画コードの挿入

- [CCES2Rendererクラスの確認](#4.1)
- [KLMVideoCaptureのimport](#4.2)
- [createFramebufferメソッドの実装](#4.3)

<a name="4.1"></a>

### CCES2Rendererクラスの確認

`CCES2Renderer`クラスへの実装 (録画を実行するためのコードを挿入)  
<img src="images/rec/CCES2Renderer_file.png" />  

<a name="4.2"></a>

### KLMVideoCaptureのimport

`KLMVideoCapture.h`をインポートします。  

```
#import "KLMVideoCapture.h"
```  

<img src="images/rec/import_on_CCES2Renderer.png" />  

<a name="4.3"></a>

### createFramebufferメソッドの実装

`CCES2Renderer`の初期化で作られるフレームバッファ`_defaultFramebuffer`を  
`KLMVideoCapture`クラスの  
`- (void)createFramebuffer:(GLuint)framebufferRef`  
のパラメータに渡します。  

`CCES2Renderer`クラスの以下のメソッドに実装してください。

```
- (id) initWithDepthFormat:(unsigned int)depthFormat 
withPixelFormat:(unsigned int)pixelFormat 
withSharegroup:(EAGLSharegroup*)sharegroup 
withMultiSampling:(BOOL)multiSampling 
withNumberOfSamples:(unsigned int)requestedSamples
{
    self = [super init];
    if (self)
    {
    
// ... 中略
    
        // _defaultFramebufferを渡します。
        [[KLMVideoCapture sharedInstance] createFramebuffer:_defaultFramebuffer];
        CHECK_GL_ERROR_DEBUG();
    }
    return self;
}
```  

<img src="images/rec/implement_on_CCES2Renderer.png" />

----

- [CCGLViewクラスの確認](#4.4)
- [KLMVideoCaptureのimport](#4.5)
- [setCurrentContextメソッドの実装](#4.6)
- [prepareFrameメソッドの実装](#4.7)
- [appendFrameメソッドの実装](#4.8)

<a name="4.4"></a>

### CCGLViewクラスの確認

`CCGLView`クラスへの実装 (録画を実行するためのコードを挿入)  

<img src="images/rec/CCGLView_file.png" />

<a name="4.5"></a>

### KLMVideoCaptureのimport

`KLMVideoCapture.h`をインポートします。

```
#import "KLMVideoCapture.h"
```  

<img src="images/rec/import_on_CCGLView.png" />  

<a name="4.6"></a>

### setCurrentContextメソッドの実装

`CCES2Renderer`クラスが持つ `EAGLContext *context` と `CCGLView` のviewインスタンスを  
`KLMVideoCapture`クラスの  
`- (void)setCurrentContext:(EAGLContext*)context withGLView:(UIView*)glView`  
に渡します。  

`CCGLView`クラスの以下のメソッドに実装してください。  

```
-(BOOL) setupSurfaceWithSharegroup:(EAGLSharegroup*)sharegroup
{
// ... 中略    
    
    _context = [_renderer context];
    
    _discardFramebufferSupported = [[CCConfiguration sharedConfiguration] supportsDiscardFramebuffer];
    
    // contetxとviewを渡します。
    [[KLMVideoCapture sharedInstance] setCurrentContext:_context withGLView:self];
    CHECK_GL_ERROR_DEBUG();
    
    return YES;
}
```  

<img src="images/rec/implement_on_CCGLView.png" />  

<a name="4.7"></a>

### prepareFrameメソッドの実装

`[_context presentRenderbuffer:GL_RENDERBUFFER]`の直前に  
`KLMVideoCapture`クラスの  
`- (BOOL)prepareFrame`を挿入します。

<a name="4.8"></a>

### appendFrameメソッドの実装

`[_context presentRenderbuffer:GL_RENDERBUFFER]`の直後に  
`KLMVideoCapture`クラスの  
`- (BOOL)appendFrame:(GLuint)framebufferRef`を挿入します。

`CCGLView`クラスの以下のメソッドに実装してください。  

```
- (void) swapBuffers
{
    // IMPORTANT:
    // - preconditions
    //  -> _context MUST be the OpenGL context
    //  -> renderbuffer_ must be the the RENDER BUFFER
    
    if (_multiSampling)
    {
        /* Resolve from msaaFramebuffer to resolveFramebuffer */
        //glDisable(GL_SCISSOR_TEST);
        glBindFramebuffer(GL_READ_FRAMEBUFFER_APPLE, [_renderer msaaFrameBuffer]);
        glBindFramebuffer(GL_DRAW_FRAMEBUFFER_APPLE, [_renderer defaultFrameBuffer]);
        glResolveMultisampleFramebufferAPPLE();
    }
    
//... 中略
    
    // 録画用のフレームバッファを用意します。
    [[KLMVideoCapture sharedInstance] prepareFrame];
    
    if(![_context presentRenderbuffer:GL_RENDERBUFFER])
        CCLOG(@"cocos2d: Failed to swap renderbuffer in %s\n", __FUNCTION__);
    
    // デフォルトのフレームバッファをリバインドします。
    [[KLMVideoCapture sharedInstance] appendFrame:[_renderer defaultFrameBuffer] ];
    
    // We can safely re-bind the framebuffer here, since this will be the
    // 1st instruction of the new main loop
    if( _multiSampling )
        glBindFramebuffer(GL_FRAMEBUFFER, [_renderer msaaFrameBuffer]);
    
    CHECK_GL_ERROR_DEBUG();
}
```  

<img src="images/rec/implement_on_CCGLView2.png" />  

<a name="wiki-3.1.3"></a>

#### 3.1.3 ゲームプログラムの中での録画開始/終了 (Cocos2d)

- ゲーム録画は任意のタイミングで行えます。録画の開始をする場合は  
`- (void)startCapturing`  
を呼びます。  
録画の終了をする場合は  
`- (void)stopCapturing`  
を呼びます。  

```objectivec

    CCMenuItem *record = [CCMenuItemFont itemWithString:@"Record" block:^(id sender) {

        static int const offset   = 20;
        static int const wipesize = 100;
        CGFloat width  = [UIScreen mainScreen].bounds.size.width;
        CGFloat height = [UIScreen mainScreen].bounds.size.height;

        // ゲームに自撮りワイプを表示します。
        [KLMVideoCapture sharedInstance].liveWipeStatus  = KLMWipeStatusInCamera;

        // ワイプのサイズを指定します。
        [KLMVideoCapture sharedInstance].wipeSquareSize  = wipesize;

        // ワイプのX座標を指定します。
        [KLMVideoCapture sharedInstance].wipePositionX   = MAX(width, height) -offset -wipesize;

        // ワイプのX座標を指定します。
        [KLMVideoCapture sharedInstance].wipePositionY   = offset;

        // 実況録音にマイク仕様を許可します。
        [KLMVideoCapture sharedInstance].micEnable       = YES;

        // 実況録音のマイクボリュームを指定します。
        [KLMVideoCapture sharedInstance].micVolume       = 1;
        
        // 実況録音のゲームボリュームを指定します。
        [KLMVideoCapture sharedInstance].gameSoundVolume = 1;
        
        // ゲーム画面のワイプを非表示にする場合、YESを指定します。
        [KLMVideoCapture sharedInstance].hideFaceOnPreview = NO;
        
        // ゲーム録画にモザイクを掛ける場合 YESを指定します。
        [KLMVideoCapture sharedInstance].preventSpoiler    = NO;

        // 録画開始します。
        [[KLMVideoCapture sharedInstance] startCapturing];
    }];
    

    CCMenuItem *stop = [CCMenuItemFont itemWithString:@"Stop" block:^(id sender) {
        // 録画を終了します。
        [[KLMVideoCapture sharedInstance] stopCapturing];
    }];

```

<center><img src="images/rec/XCode-cocos2d_06.png" /></center>

<a name="wiki-3.1.4"></a>

#### 3.1.4 プレイ動画シェア画面 / 動画一覧画面 (Cocos2d)

- ヘッダファイルのインポート  
`KLMPostVideoViewController.h`  
`KLMPlayWebViewController.h`  
`KLMNavigationController.h`  
をインポートします。

```objectivec

#import "KLMPostVideoViewController.h"
#import "KLMPlayWebViewController.h"
#import "KLMNavigationController.h"

```

- 録画されたプレイ動画シェア画面、動画一覧画面の表示には、  
`KLMPostVideoViewController` / `KLMPlayWebViewController`を利用してください。  
動画が存在しているかどうかを  
`- (BOOL)hasMovie`  
で判定することができ、`KLMPostVideoViewController`の表示可否の条件に含めてください。  
`KLMPostVideoViewController`にはシェアタイトル、コメント、スコアを渡して表示することができます。

```objectivec

    CCMenuItem *share = [CCMenuItemFont itemWithString:@"Share" block:^(id sender) {
        if ([[KLMVideoCapture sharedInstance] hasMovie])
        {
            // プレイ動画シェア画面の表示
            KLMPostVideoViewController *vc = [[[KLMPostVideoViewController alloc] init] autorelease];
            vc.postTitle = @"プレイ動画をシェアします！";
            vc.postDescriotion = @"神懸ったこの華麗なプレイ。やばい。";
            vc.postScore = 100;
            KLMNavigationController *nc = [[[KLMNavigationController alloc] initWithRootViewController:vc] autorelease];
            AppController *app = (AppController*)[UIApplication sharedApplication].delegate;
            [app.navController presentViewController:nc animated:YES completion:^{}];
        }
    }];

    CCMenuItem *web = [CCMenuItemFont itemWithString:@"Web" block:^(id sender) {
        KLMPlayWebViewController *vc = [[[KLMPlayWebViewController alloc] init] autorelease];
        KLMNavigationController *nc = [[[KLMNavigationController alloc] initWithRootViewController:vc] autorelease];
        AppController *app = (AppController*)[UIApplication sharedApplication].delegate;
        [app.navController presentViewController:nc animated:YES completion:^{}];
    }];

```

<center><img src="images/rec/XCode-cocos2d_07.png" /></center>


<a name="wiki-3.1.5"></a>

#### 3.1.5 ゲームプログラムの中での録画開始/終了 (Cocos2d-x)

- インターフェイスを作成し、ゲーム実装からLobiRecSDKを呼び出せるようにします。(c++)

```objectivec

namespace KLRInterface
{
    void startCapturing();
    void stopCapturing();
    void openPostViewController();
    void openWebViewController();
    void resetAccount();
}

```

<center><img src="images/rec/XCode-cocos2d-x_01.png" /></center>

- ゲーム録画は任意のタイミングで行えます。録画の開始をする場合は  
`- (void)startCapturing`  
を呼びます。  
録画の終了をする場合は  
`- (void)stopCapturing`  
を呼びます。  

```objectivec

void KLRInterface::startCapturing()
{
    static int const offset   = 20;
    static int const wipesize = 100;
    CGFloat width  = [UIScreen mainScreen].bounds.size.width;
    CGFloat height = [UIScreen mainScreen].bounds.size.height;
    [KLMVideoCapture sharedInstance].liveWipeStatus    = KLMWipeStatusInCamera;
    [KLMVideoCapture sharedInstance].wipeSquareSize    = wipesize;
    [KLMVideoCapture sharedInstance].wipePositionX     = MAX(width, height) -offset -wipesize;
    [KLMVideoCapture sharedInstance].wipePositionY     = offset;
    [KLMVideoCapture sharedInstance].micEnable         = YES;
    [KLMVideoCapture sharedInstance].micVolume         = 1;
    [KLMVideoCapture sharedInstance].gameSoundVolume   = 1;
    [KLMVideoCapture sharedInstance].hideFaceOnPreview = NO;
    [KLMVideoCapture sharedInstance].preventSpoiler    = NO;
    
    [[KLMVideoCapture sharedInstance] startCapturing];
}

void KLRInterface::stopCapturing()
{
    [[KLMVideoCapture sharedInstance] stopCapturing];
}

```

<center><img src="images/rec/XCode-cocos2d-x_02.png" /></center>

```objectivec

// ゲーム内に録画処理、停止処理を実装します。
    CCMenuItemFont *record = CCMenuItemFont::create("Record", this, menu_selector(HelloWorld::recStartCallback));
    CCMenuItemFont *stop   = CCMenuItemFont::create("Stop", this, menu_selector(HelloWorld::recStopCallback));

// ... 中略

void HelloWorld::recStartCallback(CCObject* pSender)
{
    KLRInterface::startCapturing();
}

void HelloWorld::recStopCallback(CCObject* pSender)
{
    KLRInterface::stopCapturing();
}

```

<a name="wiki-3.1.6"></a>

#### 3.1.6 プレイ動画シェア画面 / 動画一覧画面 (Cocos2d-x)

- ヘッダファイルのインクルード  
`KLMPostVideoViewController.h`  
`KLMPlayWebViewController.h`  
`KLMNavigationController.h`  
をインクルードします。

```objectivec

#include "KLMPostVideoViewController.h"
#include "KLMPlayWebViewController.h"
#include "KLMNavigationController.h"

```

- 録画されたプレイ動画シェア画面、動画一覧画面の表示には、  
`KLMPostVideoViewController` / `KLMPlayWebViewController`を利用してください。  
動画が存在しているかどうかを  
`- (BOOL)hasMovie`  
で判定することができ、`KLMPostVideoViewController`の表示可否の条件に含めてください。  
`KLMPostVideoViewController`にはシェアタイトル、コメント、スコアを渡して表示することができます。

- インターフェイスを作成し、ゲーム実装からLobiRecSDKを呼び出せるようにします。(c++)

```objectivec

void KLRInterface::openPostViewController()
{
    AppController *app = (AppController*)[UIApplication sharedApplication].delegate;
    if (![[KLMVideoCapture sharedInstance] isCapturing] && [[KLMVideoCapture sharedInstance] hasMovie]) {
        [app openPostViewController];
    }
}
void KLRInterface::openWebViewController()
{
    AppController *app = (AppController*)[UIApplication sharedApplication].delegate;
    if (![[KLMVideoCapture sharedInstance] isCapturing]) {
        [app openWebViewController];
    }
}

```

<center><img src="images/rec/XCode-cocos2d-x_03.png" /></center>

```objectivec

// ゲーム内にプレイ動画シェア画面表示、動画一覧画面表示処理を実装します。
    CCMenuItemFont *share  = CCMenuItemFont::create("Share", this, menu_selector(HelloWorld::openShareViewCallback));
    CCMenuItemFont *web    = CCMenuItemFont::create("Web", this, menu_selector(HelloWorld::openWebViewCallback));

// ... 中略

void HelloWorld::openShareViewCallback(CCObject* pSender)
{
    KLRInterface::openPostViewController();
}

void HelloWorld::openWebViewCallback(CCObject* pSender)
{
    KLRInterface::openWebViewController();
}

```

<a name="wiki-4"></a>

## 4 ゲーム録画におけるガイドライン
[https://github.com/kayac/Lobi/wiki/developmentGuideline](https://github.com/kayac/Lobi/wiki/developmentGuideline)  

