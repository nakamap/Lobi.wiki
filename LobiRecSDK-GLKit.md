# GLKit Lobi Rec SDK 導入手順書

- [GLKit 導入準備](#1)
- [Xcodeプロジェクトへのライブラリ追加・プロジェクト設定](#2)
- [プログラムの実装 - Lobi Rec SDK初期化処理](#3)
- [プログラムの実装 - 録画コードの挿入](#4)
- [プログラムの実装 - 録画開始/終了](#5)
- [プログラムの実装 - プレイ動画シェア画面](#6)
- [プログラムの実装 - リプレイ動画一覧画面](#7)
- [プログラムの実装 - 通知のハンドリング](#8)

## 事前にお読みください

- [Lobi Rec SDKでできる事](./iOS-About-LobiRecSDK)
- [Lobi Rec SDK導入までのフロー](./iOS-Introduction-LobiRecSDK)

<a name="1"></a>

## GLKit 導入準備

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
<img src="./images/rec/gl_drag_lib.png" />  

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

- [録画実行クラスの確認](#4.1)
- [KLMVideoCaptureのimport](#4.2)
- [setCurrentContextメソッドの実装](#4.3)
- [createFramebufferメソッドの実装](#4.4)
- [prepareFrameメソッドの実装](#4.5)
- [appendFrameメソッドの実装](#4.6)

<a name="4.1"></a>

### 録画実行クラスの確認

`GLKView`を保持するコントローラクラスへの実装 (録画を実行するためのコードを挿入)  
`EAGLContext*`インスタンスと`GLKView`を保持するViewControllerクラスに録画コードを挿入します。  

<img src="images/rec/GLView_file.png" />  

<a name="4.2"></a>

### KLMVideoCaptureのimport

`KLMVideoCapture.h`をインポートします。  

```
#import "KLMVideoCapture.h"
```  

<img src="images/rec/import_on_GLKView.png" />  

<a name="4.3"></a>

### setCurrentContextメソッドの実装

`GLKView`コントローラクラスクラスが持つ `EAGLContext *context` と `CGKView` のviewインスタンスを  
`KLMVideoCapture`クラスの  
`- (void)setCurrentContext:(EAGLContext*)context withGLView:(UIView*)glView`  
に渡します。  

`GLKView`コントローラクラスクラスにて、EAGLContextの生成後に実装してください。

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    
    self.context = [[EAGLContext alloc] initWithAPI:kEAGLRenderingAPIOpenGLES2];

    if (!self.context) {
        NSLog(@"Failed to create ES context");
    }
    
    GLKView *view = (GLKView *)self.view;
    view.context = self.context;
    view.drawableDepthFormat = GLKViewDrawableDepthFormat24;

    [[KLMVideoCapture sharedInstance] setCurrentContext:self.context withGLView:self.view];
```  

<img src="images/rec/implement_GLKView1.png" />  

<a name="4.4"></a>

### createFramebufferメソッドの実装

GLint型のframeBufferをクラスのメンバーに用意します。  

```
@interface RRViewController () {

// 中略
    
    GLint _frameBuffer;
}
```  

<img src="images/rec/implement_GLKView_frameBuffer.png" />  

GLKViewのprotocolの  
`- (void)glkView:(GLKView *)view drawInRect:(CGRect)rect;`  
にて、用意したframeBufferクラスに現在バインドされているフレームバッファを退避し、  
`KLMVideoCapture`クラスの`createFramebuffer`メソッドに渡します。

```
- (void)glkView:(GLKView *)view drawInRect:(CGRect)rect
{
    if (!_frameBuffer) {
        glGetIntegerv(GL_FRAMEBUFFER_BINDING, &_frameBuffer);
        [[KLMVideoCapture sharedInstance] createFramebuffer:_frameBuffer];
    }

```

<img src="images/rec/implement_GLKView2.png" />  


<a name="4.5"></a>

### prepareFrameメソッドの実装

GLKViewのprotocolの  
`- (void)glkView:(GLKView *)view drawInRect:(CGRect)rect;`  
の処理開始、[createFramebufferメソッドの実装](#4.4)直後に  
`KLMVideoCapture`クラスの  
`- (BOOL)prepareFrame`を挿入します。

<a name="4.6"></a>

### appendFrameメソッドの実装

GLKViewのprotocolの  
`- (void)glkView:(GLKView *)view drawInRect:(CGRect)rect;`  
の処理終了直前に  
`KLMVideoCapture`クラスの  
`- (BOOL)appendFrame:(GLuint)framebufferRef`を挿入します。

```
- (void)glkView:(GLKView *)view drawInRect:(CGRect)rect
{
    if (!_frameBuffer) {
        glGetIntegerv(GL_FRAMEBUFFER_BINDING, &_frameBuffer);
        [[KLMVideoCapture sharedInstance] createFramebuffer:_frameBuffer];
    }
    
    [[KLMVideoCapture sharedInstance] prepareFrame];
    
    glClearColor(0.65f, 0.65f, 0.65f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    
    glBindVertexArrayOES(_vertexArray);

    // Render the object with GLKit
    [self.effect prepareToDraw];
    
    glDrawArrays(GL_TRIANGLES, 0, 36);
    
    // Render the object again with ES2
    glUseProgram(_program);
    
    glUniformMatrix4fv(uniforms[UNIFORM_MODELVIEWPROJECTION_MATRIX], 1, 0, _modelViewProjectionMatrix.m);
    glUniformMatrix3fv(uniforms[UNIFORM_NORMAL_MATRIX], 1, 0, _normalMatrix.m);

    glDrawArrays(GL_TRIANGLES, 0, 36);
    
    [[KLMVideoCapture sharedInstance] appendFrame:_frameBuffer];

}
```  

<img src="images/rec/implement_GLKView3.png" />  

<a name="5"></a>

## プログラムの実装 - 録画開始/終了

### 録画開始処理

ゲーム録画は任意のタイミングで行えます。録画の開始をする場合は  
`KLMVideoCapture`クラスの  
`- (void)startCapturing`  
を呼びます。  

録画開始までに以下の録画設定を行うことができます。  

- `@property (nonatomic, assign) KLMLiveWipeStatus liveWipeStatus;`  
録画中に表示するワイプの状態を設定します。  

- `@property (nonatomic, assign) CGFloat wipePositionX;`  
録画中に表示するワイプのx座標を設定します。デバイス毎に設定する必要があります。  

- `@property (nonatomic, assign) CGFloat wipePositionY;`   
録画中に表示するワイプのy座標を設定します。デバイス毎に設定する必要があります。  

- `@property (nonatomic, assign) CGFloat wipeSquareSize;`  
録画中に表示するワイプのサイズを設定します。  

- `@property (nonatomic, assign) CGFloat gameSoundVolume;`  
録画中のゲームボリュームの大きさを設定します。(0.0 - 1.0)  

- `@property (nonatomic, assign) CGFloat afterRecordingVolume;`  
アフレコ録画中のボリュームの大きさを設定します。(0.0 - 1.0)  

- `@property (nonatomic, assign) CGFloat micVolume;`  
録画中のマイク入力ボリュームの大きさを設定します。(0.0 - 1.0)  

- `@property (nonatomic, assign) BOOL micEnable;`  
録画中のマイク入力可否を設定します。  

- `@property (nonatomic, assign) BOOL preventSpoiler;`  
録画中このプロパティがtrueの間、ゲーム録画ファイルにモザイク処理がかかります。  

- `@property (nonatomic, assign) BOOL hideFaceOnPreview;`  
録画中このプロパティがtrueの間、ゲーム画面にワイプの表示がされません。  

- `@property (nonatomic, assign) NSUInteger capturePerFrame;`  
レンダリングループのフレームに対してゲーム録画ファイルに出力する回数を設定します。  

UIButtonなどのセレクタに録画開始処理を実装してください。  

```
- (void)startCapture
{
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

    // フレームのキャプチャ単位を設定します。
    [KLMVideoCapture sharedInstance].capturePerFrame   = 1;
    
    // 録画開始します。
    [[KLMVideoCapture sharedInstance] startCapturing];
}
```  

<img src="images/rec/implement_GLKView4.png" />  

### 録画終了処理

録画の終了をする場合は  
`- (void)stopCapturing`  
を呼びます。  

UIButtonなどのセレクタなどに録画終了処理を実装してください。  

```
- (void)stopCapture
{
    [[KLMVideoCapture sharedInstance] stopCapturing];
}
```  

<img src="images/rec/implement_GLKView5.png" />  

<a name="6"></a>

## プログラムの実装 - プレイ動画シェア画面

録画されたプレイ動画シェア画面の表示には、  
`KLMPostVideoViewController`を利用してください。  
動画が存在しているかどうかを  
`KLMVideoCapture`クラスの  
`- (BOOL)hasMovie`  
で判定することができ、`KLMPostVideoViewController`の表示可否の条件に含めてください。  
`KLMPostVideoViewController`にはシェアタイトル、コメント、スコア、カテゴリを渡して表示することができます。  

UIButtonなどのセレクタにシェア画面の表示を実装してください。  

```
- (void)showPostViewController
{
    if (![KLMVideoCapture sharedInstance].isCapturing && [[KLMVideoCapture sharedInstance] hasMovie])
    {
        // プレイ動画シェア画面の表示
        KLMPostVideoViewController *vc = [[KLMPostVideoViewController alloc] init];
        vc.postTitle = @"プレイ動画をシェアします！";
        vc.postDescriotion = @"神懸ったこの華麗なプレイ。やばい。";
        vc.postScore = 100;
        vc.postCategory = @"stage1";
        KLMNavigationController *nc = [[KLMNavigationController alloc] initWithRootViewController:vc];
        [self presentViewController:nc animated:YES completion:^{}];
    }
}
```  
<img src="images/rec/implement_GLKView6.png" />  

<a name="7"></a>

## プログラムの実装 - リプレイ動画一覧画面

UIButtonなどのセレクタにリプレイ動画一覧表示処理を実装してください。  

```
- (void)showPlayList
{
    if (![[KLMVideoCapture sharedInstance] isCapturing]) {
        KLMPlayWebViewController *vc = [[KLMPlayWebViewController alloc] init];
        KLMNavigationController *nc = [[KLMNavigationController alloc] initWithRootViewController:vc];
        [self presentViewController:nc animated:YES completion:^{}];
    }
}
```  

<img src="images/rec/implement_GLKView7.png" />  


<a name="8"></a>

## プログラムの実装 - 通知のハンドリング

Lobi Rec SDKでは以下のイベントで通知を行います。  
適宜通知を受け取った際に処理してください。  

- `NSString *const KLMDryingUpInStorageNotification;`  
ゲーム録画ファイルの保存領域が100MB以下になった際に録画処理が停止され、userInfoにnilを格納して通知する通知名称です。  

- `NSString *const KLMMovieCreatedNotification;`  
ゲーム録画情報をサーバにPOSTした際に、userInfoに"url"をキーとした[http://play.lobi.co](http://play.lobi.co)のプレビューURLを格納して通知する通知名称です。  

- `NSString *const KLMMovieCreatedErrorNotification;`  
ゲーム録画情報をサーバにPOST中エラーが発生した際に、userInfoにnilを格納して通知する通知名称です。  

- `NSString *const KLMMovieUploadedNotification;`  
ゲーム録画ファイルをサーバにPOSTした際に、userInfoにnilを格納して通知する通知名称です。  

- `NSString *const KLMMovieUploadedErrorNotification;`  
ゲーム録画ファイルをサーバにPOSTエラーが発生した際に、userInfoにnilを格納して通知する通知名称です。  

- `NSString *const KLMDismissingPostVideoViewControllerNotification;`  
動画ポストviewControllerを閉じた時に、userInfoに動画のポスト処理の有無を格納して通知する通知名称です。  

