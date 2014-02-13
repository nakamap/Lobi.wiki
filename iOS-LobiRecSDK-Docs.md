----

[1  LobiRecSDKの概要](#1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.1 LobiRecSDKが提供するユーザーインターフェース](#1.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.2 LobiRecSDKへのサインアップ](#1.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[1.3 ユーザーが体験するフロー例](#1.3)<br />
[2 インストール手順 - iOS ](#2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.1 Xcodeプロジェクトへの追加](#2.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.2 Other Linker Flags の修正](#2.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.3 Info.plistの設定](#2.3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4 ソースコードの修正](#2.4)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.1 SDKのセットアップ](#2.4.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[2.4.2 URLスキームへの対応](#2.4.2)<br />
[3 録画コードの挿入](#3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1 Cocos2d / Cocos2d-x](#3.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.1 録画を実行するためのコードを挿入(`CCES2Renderer`クラス)](#3.1.1)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.2 録画を実行するためのコード(`CCGLView`クラス)](#3.1.2)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.3 ゲームプログラムの中での録画開始/終了 (Cocos2d)](#3.1.3)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.4 プレイ動画シェア画面 / 動画一覧画面 (Cocos2d)](#3.1.4)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.5 ゲームプログラムの中での録画開始/終了 (Cocos2d-x)](#3.1.5)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[3.1.6 プレイ動画シェア画面 / 動画一覧画面 (Cocos2d-x)](#3.1.6)<br />
[4 ゲーム録画におけるガイドライン](#4)<br />

----


<a name="wiki-1"></a>

## 1  LobiRecSDKの概要

LobiRecSDKはiOSゲームアプリにゲーム実況機能を組み込むためのSDKです。
LobiRecSDKを利用することによりプレイ中のゲーム画面の録画が可能になり、また、音声＋自撮りワイプ表示によりゲーム実況をすることが出来るようになります。

- 対応OS: iOS 5.1 またはそれ以降のバージョン / iPhone4S以上推奨
- 対応アーキテクチャ: armv7, armv7s, arm64

<a name="wiki-1.1"></a>

### 1.1 LobiRecSDKが提供するユーザーインターフェース

LobiRecSDKは動画一覧画面 - `KLMPlayWebViewController`と、  
プレイ動画シェア画面 - `KLMPostVideoViewController`を提供します。

動画一覧画面 [KLMPlayWebViewController]  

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

`KLMPlayWebViewController`は、ユーザによって投稿されたプレイ動画を閲覧することができます。  
ユーザは動画一覧画面上から以下のことを行うことができます。

- ユーザプロフィール画像の変更
- ユーザ名の変更
- 動画の閲覧
- 動画の通報
- 動画のシェア（Lobi/Line/Twitter/Facebook）

プレイ動画シェア画面 [KLMPostVideoViewController]  
<center><img src="images/rec/KLMPostVideoViewController.png" /></center>

`KLMPostVideoViewController`は、ユーザによってプレイされたプレイ動画のプレビュー、投稿をすることができます。投稿には利用規約の同意が必要になります。  
ユーザはプレイ動画シェア画面上から、以下のことを行うことができます。

- 動画の投稿
- 動画のプレビュー
- 動画タイトルの編集
- 動画コメントの編集
- 動画のシェア（Lobi / Line / Twitter / Facebook）


<a name="wiki-1.2"></a>

### 1.2 LobiRecSDKへのサインアップ

LobiRecSDKは初回起動時にユニークなIDを発行し、これを元にLobiアカウントを作成・管理します。

<a name="wiki-1.3"></a>

### 1.3 ユーザーが体験するフロー例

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
3. LobiRecSDK提供のプレイ動画シェア画面に遷移し、プレイ動画を投稿します。
4. LobiRecSDK提供の動画一覧画面にてユーザのプレイ動画を閲覧することができます。


<a name="wiki-2"></a>

## 2 インストール手順 - iOS 

LobiRecSDKは以下のファイル群で構成されています。

1. libLobiRecSDK.a  
LobiRecSDKのプログラムを含むライブラリ本体

2. ヘッダーファイル  
NakamapRanking.h  
KLRRanking.h  
KLRConfiguration.h  
KLRAPI.h  
KLRRankingViewController.h  
KLMNavigationController.h  
KLMPlayWebViewController.h  
KLMPostVideoViewController.h  
KLMVideoCapture.h  

3. LobiRec.bundle  
LobiRecSDKの画像ファイルやローカライズファイル含む、素材をまとめたファイル

SDKを利用するには、これらの他にクライアントIDを用意する必要があります。  
クライアントIDは開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得することができます。  
すでにアプリが登録してある場合には、アプリの管理画面から確認することができます。  

<a name="wiki-2.1"></a>

### 2.1 Xcodeプロジェクトへの追加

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

- Cocos2d / Cocos2d-x開発環境にて、プロジェクト内でCocos2dプロジェクトをビルドする場合は、headerファイルをCocos2dプロジェクト内にもドラッグして参照を与えてください。

<a name="wiki-2.2"></a>

### 2.2 Other Linker Flags の修正

TARGETSのBuild SettingsのOther Linker Flags に`-ObjC`を追加してください。

<a name="wiki-2.3"></a>

### 2.3 Info.plistの設定

Lobi本体アプリへのアカウントの接続やアプリ間連携のため、URLスキームを設定します。

下図のように`TARGET`のInfoタブより、`URL Types`を編集します。
"nakamapapp-<クライアントID>"という形式のURLスキームを登録してください。

※下図の`NAKAMAP_CLIENT_ID`は、クライアントIDと置き換えてください。

<center><img src="images/rec/XCode-urlScheme.png" /></center>


<a name="wiki-2.4"></a>

### 2.4 ソースコードの修正

LobiRecSDKの導入にあたって、Unity / Cocos2d / Cocos2d-xで導入方法に一部違いがあります。以下共通して修正する箇所を記述します。  
LobiRecSDKを初期化するため、AppDelegateに対して以下のヘッダーファイルをインポートしてください。

```objectivec

#import "KLRConfiguration.h"
#import "NakamapRanking.h"

```

<a name="wiki-2.4.1"></a>

#### 2.4.1 SDKのセットアップ

アプリ起動時にLobiRecSDKの設定を行います。  
AppDelegateの`application:didFinishLaunchingWithOptions:`メソッドに以下のコードを挿入してください。

```objectivec

KLRConfiguration *configuration = [KLRConfiguration currentConfiguration];
configuration.clientID = @"<クライアントID>";
configuration.accountBaseName = @"<デフォルトのユーザー名>";

```

- `clientID` (必須)  
開発者向けページ([http://developer.lobi.co](http://developer.lobi.co))から取得したIDを指定してください。


- `accountBaseName` (必須)  
LobiRecSDKにサインアップする際のデフォルトのユーザー名となります。
ユーザー名が重複している場合には自動的に異なるユーザー名に変更されます。  
提供先アプリにアカウントの概念が存在する場合、そのアカウント名を`accountBaseName`とすることを推奨します。
アカウントの概念が存在しない場合には固定値を入れることも可能です。
例えば、`accountBaseName`を"勇者"で固定とした場合、ユーザー名は"勇者1", "勇者2", "勇者3" ...となります。

`KLRConfiguration`の設定は必ず以下のイベントが発生する前までに完了させてください。

- `KLRAPI`を利用してLobiのAPIを利用する
- `KLMVideoCapture`を利用してゲームの録画を行う
- `KLMPlayWebViewController` / `KLMPostVideoViewController`を表示する


<a name="wiki-2.4.2"></a>

#### 2.4.2 URLスキームへの対応

URLスキームによるイベントをハンドルするため、AppDelegateに以下のようなコードを追加してください。

```objectivec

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

LobiRecSDKの組み込むための最小限の実装は以上です。次のことが正しく実行されることを確認してください。

- safariから"nakamapapp-<クライアントID>://"にアクセスするとアプリが起動すること。

これ以降のページでは更に詳しいLobiRecSDKの説明に入ります。


<a name="wiki-3"></a>

## 3 録画コードの挿入

<a name="wiki-3.1"></a>

### 3.1 Cocos2d / Cocos2d-x

- サンプルコードを参照ください。([https://github.com/kayac/Lobi](https://github.com/kayac/Lobi))

<a name="wiki-3.1.1"></a>

#### 3.1.1 録画を実行するためのコードを挿入(`CCES2Renderer`クラス)

- KLMVideoCapture.hをインポートします。

```objectivec

#import "KLMVideoCapture.h"

```

<center><img src="images/rec/XCode-cocos2d_01.png" /></center>

- `CCES2Renderer`の初期化で作られるフレームバッファ`_defaultFramebuffer`を  
`- (void)createFramebuffer:(GLuint)framebufferRef`  
のパラメータに渡します。

```objectivec

- (id) initWithDepthFormat:(unsigned int)depthFormat 
withPixelFormat:(unsigned int)pixelFormat 
withSharegroup:(EAGLSharegroup*)sharegroup 
withMultiSampling:(BOOL)multiSampling 
withNumberOfSamples:(unsigned int)requestedSamples
{
    self = [super init];
    if (self)
    {
        if( ! sharegroup )
            _context = [[EAGLContext alloc] initWithAPI:kEAGLRenderingAPIOpenGLES2];
        else
            _context = [[EAGLContext alloc] initWithAPI:kEAGLRenderingAPIOpenGLES2 sharegroup:sharegroup];
    
        if (!_context || ![EAGLContext setCurrentContext:_context] )
        {
            [self release];
            return nil;
        }
    
        _depthFormat = depthFormat;
        _pixelFormat = pixelFormat;
        _multiSampling = multiSampling;
    
        // Create default framebuffer object. The backing will be allocated for the current layer in -resizeFromLayer
        glGenFramebuffers(1, &_defaultFramebuffer);
        NSAssert( _defaultFramebuffer, @"Can't create default frame buffer");
    
        glGenRenderbuffers(1, &_colorRenderbuffer);
        NSAssert( _colorRenderbuffer, @"Can't create default render buffer");
    
        glBindFramebuffer(GL_FRAMEBUFFER, _defaultFramebuffer);
        glBindRenderbuffer(GL_RENDERBUFFER, _colorRenderbuffer);
        glFramebufferRenderbuffer(GL_FRAMEBUFFER, GL_COLOR_ATTACHMENT0, GL_RENDERBUFFER, _colorRenderbuffer);
    
// ... 中略
    
        // _defaultFramebufferを渡します。
        [[KLMVideoCapture sharedInstance] createFramebuffer:_defaultFramebuffer];
        CHECK_GL_ERROR_DEBUG();
    }
    return self;
}

```

<img src="images/rec/XCode-cocos2d_02.png" />

<a name="wiki-3.1.2"></a>

#### 3.1.2 録画を実行するためのコード(`CCGLView`クラス(Cocos2d-xの場合`EAGLView`クラス))

- `KLMVideoCapture.h`をインポートします。

```objectivec

#import "KLMVideoCapture.h"

```

<center><img src="images/rec/XCode-cocos2d_03.png" /></center>


- レンダラが持つ `EAGLContext *context` と `CCGLView` インスタンス（Cocos2d-xの場合`EAGLView`）を  
`- (void)setCurrentContext:(EAGLContext*)context withGLView:(UIView*)glView`  
に渡します。

```objectivec

-(BOOL) setupSurfaceWithSharegroup:(EAGLSharegroup*)sharegroup
{
    CAEAGLLayer *eaglLayer = (CAEAGLLayer *)self.layer;
    
    eaglLayer.opaque = YES;
    eaglLayer.drawableProperties = [NSDictionary dictionaryWithObjectsAndKeys:
        [NSNumber numberWithBool:_preserveBackbuffer], kEAGLDrawablePropertyRetainedBacking,
        _pixelformat, kEAGLDrawablePropertyColorFormat, nil];
    
    // ES2 renderer only
    _renderer = [[CCES2Renderer alloc] initWithDepthFormat:_depthFormat
        withPixelFormat:[self convertPixelFormat:_pixelformat]
        withSharegroup:sharegroup
        withMultiSampling:_multiSampling
        withNumberOfSamples:_requestedSamples];
    
    NSAssert( _renderer, @"OpenGL ES 2.0 is required");
    
    if (!_renderer)
        return NO;
    
    _context = [_renderer context];
    
    _discardFramebufferSupported = [[CCConfiguration sharedConfiguration] supportsDiscardFramebuffer];
    
    // contetxとviewを渡します。
    [[KLMVideoCapture sharedInstance] setCurrentContext:_context withGLView:self];
    CHECK_GL_ERROR_DEBUG();
    
    return YES;
}

```

- `[_context presentRenderbuffer:GL_RENDERBUFFER]`の前後に  
`- (BOOL)prepareFrame`  
`- (BOOL)appendFrame:(GLuint)framebufferRef`  
を挟み込みます。

```objectivec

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

<center><img src="images/rec/XCode-cocos2d_05.png" /></center>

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

