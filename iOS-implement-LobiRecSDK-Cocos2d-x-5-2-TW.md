# Cocos2d-x Lobi Rec SDK 導入流程說明書

![](images/modularize/rec-common09.png)  

- [Cocos2d-x 導入準備](#1)
- [新增函式庫至Xcode專案及專案設定](#2)
- [安裝程式 - Lobi Rec初始化處理](#3)
- [安裝程式 - 插入錄影程式碼](#4)
- [安裝程式 - 錄影開始／結束](#5)
- [安裝程式 - 遊戲實況影片的分享畫面](#6)
- [安裝程式 - 標籤功能](#6.1)
- [安裝程式 - 遊戲過程影片的一覽畫面](#7)
- [安裝程式 - 通知處理](#8)
- [LobiSDK多語系支援](#9)

----

- [其它框架的安裝及導入](#10)

## 請事先閱讀下列內容

- [Lobi Rec的功用](./About-LobiRecSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)  
<a name="1"></a>

## Cocos2d-x 導入準備

在LobiRec框架下，可提供iOS應用程式遊戲實況錄影功能。  

- 支援OS: iOS 5.1以上的版本   
- 支援架構: armv7, armv7s, arm64
- 需事先準備的檔案與資料
    - LobiCore框架、組件 (LobiSDK整合框架)
    - LobiRec框架、組件
    - Client ID

### LobiRec框架結構  

LobiRec框架由下列多個檔案建構而成。  

#### 框架檔案
- LobiRec.framework  
包含LobiRec程式的主要框架  

#### 標頭檔案
- LobiRec.h (與LobiRec框架同放一起)

#### 組合檔案
- LobiRec.bundle  
素材整合檔案，包含LobiRec的圖像檔案與在地化檔案。 

### Client ID
  
使用Lobi SDK必須備有Client ID。  
Client ID可自[開發人員專屬頁面](http://developer.lobi.co)取得。  
詳細內容請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。

<a name="2"></a>

## 新增框架到Xcode專案及專案設定

- [新增LobiCore框架](#2.1)
- [設定Other Linker Flags](#2.2)
- [設定Info.plist](#2.3)
- [新增LobiRec框架](#2.4)
- [新增相依函式庫](#2.5)  

<a name="2.1"></a>

### 新增LobiCore框架
  
於LobiSDK使用聊天、錄影、排名等各項功能時，必須要有LobiCore框架。
將LobiCore.framework、LobiCore.bundle自檔案系統拖曳至Xcode專案中以做新增。    

![](images/modularize/common01.png)  


<a name="2.2"></a>
 
### 設定Other Linker Flags

設定TARGETS -> 若Build Settings的Other Linker Flags中沒有`-ObjC`，請新增此程式碼。    

![](images/modularize/common02.png)  

<a name="2.3"></a>

### 設定Info.plist
 
為連結帳號至Lobi主要應用程式及建立應用程式間的連動性，需設定URL配置。   
請以`nakamapapp-<Client ID>`的形式，登錄URL配置。  
關於如何取得Client ID，請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。   

![](images/modularize/common03.png)  


<a name="2.4"></a>

### 新增LobiRec框架

將LobiRec.framework、LobiRec.bundle自檔案系統拖曳至Xcode專案中以做新增。  

![](images/modularize/rec-common02.png)  


<a name="2.5"></a>

### 新增相依函式庫

請在專案的TARGET設定 -> Build Phases的Link Binary with Libraries中新增下列framework。 
※若目標為包含iOS4.3版本的iOS，請將框架由required設定為optional。 

- LobiCore.framework
- libsqlite3.0.dylib
- OpenGLES.framework
- QuartzCore.framework
- MediaPlayer.framework
- MessageUI.framework
- CoreData.framework
- CoreMedia.framework
- Security.framework
- CoreImage.framework (optional)
- StoreKit.framework (optional)
- AVFoundation.framework (optional)
- Foundation.framework (optional)
- AudioToolbox.framework (optional)
- AssetsLibrary.framework (optional)
- UIKit.framework (optional)

新增完畢的函式庫如以下圖像所示。 

![](images/modularize/rec-common01.png)  


<a name="3"></a>

## 安裝程式 - Lobi SDK初始化處理

- [LobiSDK初始化處理](#3.1)
- [設定viewController](#3.2)
- [針對URL配置的支援處理](#3.3)
- [確認處理程序](#3.4)

<a name="3.1"></a>

### Lobi SDK初始化處理

為執行Lobi SDK初始化，請將下列標頭檔案匯入AppController中。

```objectivec
#import <LobiCore/LobiCore.h>
```  

啟動應用程式時，會執行LobiSDK的初始化設定。    
請在AppDelegate的`application:didFinishLaunchingWithOptions:`函式中插入以下程式碼。   

```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	[LobiCore setupClientId:@"Client ID" accountBaseName:@"預設使用者名稱"];

```  

![](images/modularize/common04.png)  


- `clientID` (必備)  
請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所取得的ID。

- `accountBaseName` (必備)  

註冊LobiSDK時所使用的預設使用者名稱。 
當使用者名稱重複時。將會自動變更為不同的使用者名稱。   
例如，當`accountBaseName`取名為「勇者」時，使用者名稱將會變更為「勇者1」、「勇者2」、「勇者3」……以此類推。  
製作的應用程式存有帳號概念時，建議將該帳號名稱取為`accountBaseName`。 
若應用程式並無帳號概念，也可以輸入固定值。    

#### ※LobiSDK的初始化設定必須在以下事件發生前執行完畢。  

- 使用LobiAPI Class，並使用API
- 顯示LobiCore / LobiRec / LobiRanking所提供的畫面，以及使用其功能

<a name="3.2"></a>

### 設定viewController

為顯示LobiSDK的聊天與個人資料畫面等，以`LobiCore`的`setRootViewController`函式設定UIWindow Class所設定的viewController。  

請在AppDelegate的`application:didFinishLaunchingWithOptions:`函式中插入以下程式碼。 

```objectivec
/// 中間省略...

    viewController = [[RootViewController alloc] initWithNibName:nil bundle:nil];
    viewController.wantsFullScreenLayout = YES;
    viewController.view = __glView;
    
    // Set RootViewController to window
    if ( [[UIDevice currentDevice].systemVersion floatValue] < 6.0)
    {
        // warning: addSubView doesn't work on iOS6
        [window addSubview: viewController.view];
    }
    else
    {
        // use this method on ios6
        [window setRootViewController:viewController];
    }

    [LobiCore setRootViewController:viewController];

```  

![](images/modularize/common06.png)  


<a name="3.3"></a>

### 針對URL配置的支援處理

為了掌控因URL配置而不同的事件，請在AppDelegate中新增以下程式碼。

```objectivec
- (BOOL)application:(UIApplication *)application
            openURL:(NSURL *)url
  sourceApplication:(NSString *)sourceApplication
         annotation:(id)annotation
{
    if ([LobiCore handleOpenURL:url]) {
        return YES;
    }
    return NO;
}
```  

![](images/modularize/common05.png)  

<a name="3.4"></a>

### 確認處理程序

以上即為安裝LobiRecSDK所需的最低限度安裝。請確認接下來的事項有正確執行。

- 應用程式會在safari存取"nakamapapp-<Client ID>://"後啟動。




<a name="4"></a>

## 安裝程式 - 插入錄影程式碼

- [確認CCES2Renderer Class](#4.1)
- [LobiRec的import](#4.2)
- [安裝createFramebuffer函式](#4.3)

<a name="4.1"></a>

### 確認CCES2Renderer Class

安裝至`CCES2Renderer`Class (插入執行錄影所須的程式碼)  
![](images/modularize/rec-common03.png)  

<a name="4.2"></a>

### LobiRec的import

匯入`<LobiRec/LobiRec.h>`。  

```objectivec
#import <LobiRec/LobiRec.h>
```  

<a name="4.3"></a>

### 安裝createFramebuffer函式

將`CCES2Renderer`初始化時所建構的框緩衝區`defaultFramebuffer_`  
傳給`LobiRec`Class的  
`+ (void)createFramebuffer:(GLuint)framebufferRef`  
之參數。  

請安裝於`CCES2Renderer`Class的下列函式內。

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
/// ... 中間省略
        [LobiRec createFramebuffer:defaultFramebuffer_];
    }
    return self;
}
```  

![](images/modularize/rec-common04.png)

----

- [確認EAGLView Class](#4.4)
- [LobiRec的import](#4.5)
- [安裝setCurrentContext函式](#4.6)
- [安裝prepareFrame函式](#4.7)
- [安裝appendFrame函式](#4.8)

<a name="4.4"></a>

### 確認EAGLView Class

安裝至`EAGLView`Class內 (插入執行錄影所須的程式碼)  

![](images/rec/EAGLView_file.png)

<a name="4.5"></a>

### LobiRec的import

匯入`<LobiRec/LobiRec.h>`。

```objectivec
#import <LobiRec/LobiRec.h>
```  

<a name="4.6"></a>

### 安裝setCurrentContext函式

將`CCES2Renderer`Class底下的`EAGLContext *context` 與 `EAGLView` 的view實例傳給 
`LobiRec`Class的  
`+ (void)setCurrentContext:(EAGLContext*)context withGLView:(UIView*)glView`。  


請安裝於`EAGLView`Class的下列函式內。  

```objectivec
-(BOOL) setupSurfaceWithSharegroup:(EAGLSharegroup*)sharegroup
{
// 中間省略...
    if (!renderer_)
        return NO;
    
    context_ = [renderer_ context];
    
    [LobiRec setCurrentContext:context_ withGLView:self];

    //discardFramebufferSupported_ = [[CCConfiguration sharedConfiguration] supportsDiscardFramebuffer];
    
    CHECK_GL_ERROR();
    
    return YES;
}
```  

![](images/modularize/rec-common06.png)  

<a name="4.7"></a>

### 安裝prepareFrame函式

在`[_context presentRenderbuffer:GL_RENDERBUFFER]`的前方
插入`LobiRec`Class的  
`- (BOOL)prepareFrame`。

<a name="4.8"></a>

### 安裝appendFrame函式

在`[_context presentRenderbuffer:GL_RENDERBUFFER]`的後方  
插入`LobiRec`Class的  
`- (BOOL)appendFrame:(GLuint)framebufferRef`。

請安裝於`EAGLView`Class的下列函式內。  

```objectivec
- (void) swapBuffers
{
    // IMPORTANT:
    // - preconditions
    //    -> context_ MUST be the OpenGL context
    //    -> renderbuffer_ must be the the RENDER BUFFER
    
// 中間省略...

#endif // __IPHONE_4_0
    
    [LobiRec prepareFrame];
    

     if(![context_ presentRenderbuffer:GL_RENDERBUFFER])
        {
//         CCLOG(@"cocos2d: Failed to swap renderbuffer in %s\n", __FUNCTION__);
        }

    [LobiRec appendFrame:[renderer_ defaultFrameBuffer]];

#if COCOS2D_DEBUG
    CHECK_GL_ERROR();
#endif
    
    // We can safely re-bind the framebuffer here, since this will be the
    // 1st instruction of the new main loop
    if( multiSampling_ )
        glBindFramebuffer(GL_FRAMEBUFFER, [renderer_ msaaFrameBuffer]);    
}
```  

![](images/modularize/rec-common07.png)  

<a name="5"></a>

## 安裝程式 - 錄影開始／結束

### 錄影開始處理

遊戲錄影可在任何時候執行。要開始錄影就會叫出  
`LobiRec`Class的 
`+ (void)startCapturing`。


錄影開始前，可做下列的錄影設定。  

- `@property (nonatomic, assign) KLVLiveWipeStatus liveWipeStatus;`  
設定錄影過程中所顯示的子畫面狀態。  

- `@property (nonatomic, assign) CGFloat wipePositionX;`  
設定錄影過程中所顯示的子畫面x座標。每個裝置都要各別做設定。   

- `@property (nonatomic, assign) CGFloat wipePositionY;`   
設定錄影過程中所顯示的子畫面y座標。每個裝置都要各別做設定。    

- `@property (nonatomic, assign) CGFloat wipeSquareSize;`  
設定錄影過程中所顯示的子畫面大小。 

- `@property (nonatomic, assign) CGFloat gameSoundVolume;`  
設定錄影過程中的遊戲音量大小。(0.0 - 1.0)  

- `@property (nonatomic, assign) CGFloat afterRecordingVolume;`  
設定實況後製錄影過程中的音量大小。(0.0 - 1.0)  

- `@property (nonatomic, assign) CGFloat micVolume;`  
設定錄影過程中麥克風輸入的音量大小。(0.0 - 1.0)  

- `@property (nonatomic, assign) BOOL micEnable;`  
設定錄影過程中是否允許麥克風輸入。  

- `@property (nonatomic, assign) BOOL preventSpoiler;`  
當該屬性在錄影過程中為true時，將為遊戲錄影檔案加上馬賽克處理。  

- `@property (nonatomic, assign) BOOL hideFaceOnPreview;`  
當該屬性在錄影過程中為true時，遊戲畫面上將不顯示子畫面。

- `@property (nonatomic, assign) NSUInteger capturePerFrame;`  
設定描繪迴圈的畫格輸出到遊戲錄影檔案中的次數。   

製作介面，使LobiRec框架可從遊戲安裝中呼叫出來。(c++)

錄影開始處理的介面 

```objectivec
namespace LobiInterface
{
    void recStart();
```  

安裝錄影開始處理的介面      

```objectivec
void LobiInterface::recStart()
{
    static int const offset   = 8;
    static int const wipesize = 100;
    [LobiRec sharedInstance].liveWipeStatus  = KLVWipeStatusInCamera;
    [LobiRec sharedInstance].wipeSquareSize  = wipesize;
    [LobiRec sharedInstance].wipePositionX   = offset;
    [LobiRec sharedInstance].wipePositionY   = offset;
    [LobiRec sharedInstance].micEnable       = YES;
    [LobiRec sharedInstance].micVolume       = 1;
    [LobiRec sharedInstance].gameSoundVolume = 1;
    [LobiRec sharedInstance].hideFaceOnPreview = NO;
    [LobiRec sharedInstance].preventSpoiler    = NO;
    [LobiRec sharedInstance].capturePerFrame   = 1;
    [LobiRec startCapturing];
}
```  

### 錄影結束處理

要結束錄影就會叫出    
`+ (void)stopCapturing`。  



錄影結束處理的介面 

```objectivec
namespace LobiInterface
{
// 中間省略...

    void recStop();
```  

安裝錄影結束處理的介面    

```objectivec
void LobiInterface::recStop()
{
    [LobiRec stopCapturing];
}
```  

<a name="6"></a>

## 安裝程式 - 遊戲實況影片的分享畫面

遊戲實況影片分享畫面的介面

```objectivec
namespace LobiInterface
{
// 中間省略...

    void presentShare();
```  

安裝遊戲實況影片的分享畫面 

```objectivec
void LobiInterface::presentShare()
{
    NSString *postTitle = @"分享遊戲實況影片！";
    NSString *postDescriotion = @"玩得如此出神入化，好讚！";
    [LobiRec presentLobiPostWithTitle:postTitle
                       postDescrition:postDescriotion
                            postScore:100
                         postCategory:@""
                    hidePostAnotation:NO
                       prepareHandler:^{
                           cocos2d::CCDirector::sharedDirector()->stopAnimation();
                       } afterHandler:^{
                           cocos2d::CCDirector::sharedDirector()->startAnimation();
                       }];
}
```  


要顯示錄好的遊戲實況影片分享畫面時，  

```objectivec
+ (void)presentLobiPostWithTitle:(NSString *)title
                  postDescrition:(NSString *)postDescrition
                       postScore:(int64_t)postScore
                    postCategory:(NSString *)postCategory
               hidePostAnotation:(BOOL)hidePostAnotation
                  prepareHandler:(void(^)(void))prepareHandler
                    afterHandler:(void(^)(void))afterHandler;
```
請使用上述程式碼。  
遊戲實況影片的分享畫面上，

- 分享標題
- 留言
- 得分
- 類別
- 發佈完成時訊息提示的非顯示標記
- 開啟處理程序
- 關閉處理程序

可將以上項目設為參數以顯示。  

- 類別

類別處會設定[Lobi Developer](https://developer.lobi.co/ja)網站[應用程式管理頁面](https://developer.lobi.co/myapps)中所新增的類別ID。  
類別是將所上傳的影片依照遊戲關卡等來做分門別類顯示的功能。 

- 發佈完成時訊息提示的非顯示標記

上傳影片後將自LobiRec框架顯示上傳完成時的訊息提示。  
若欲從遊戲應用程式端顯示自製的訊息提示等，不想使用該訊息提示的時候，請設定為`YES`來關閉顯示。  

藉由監視後面所述的`KLVDismissingPostVideoViewControllerNotification`通知名稱，可接收到包含影片是否上傳成功的資訊。  

- 開啟處理程序、關閉處理程序

顯示遊戲實況影片的分享畫面時，需要掌控對於cocos2d動畫進行停止／開始的處理。 
請於prepareHandler處理程序安裝動畫停止的處理。   
`cocos2d::CCDirector::sharedDirector()->stopAnimation();`
  
請於afterHandler處理程序安裝動畫開始的處理。   
`cocos2d::CCDirector::sharedDirector()->startAnimation();`

<a name="6.1"></a>

## 安裝程式 - 標籤功能

詳細內容請參閱[Lobi Rec 關於影片背景資料的功能](https://github.com/kayac/Lobi/wiki/Lobi-VideoMetaData-TW)。


<a name="7"></a>

## 安裝程式 - 遊戲過程影片的一覽畫面

遊戲過程影片一覽畫面的介面   

```
namespace LobiInterface
{
// 中間省略...

    void presentLobiPlay();
```  

安裝遊戲過程影片的一覽畫面  

```
void LobiInterface::presentShare()
{
	// 錄影時不顯示。
    if (![LobiRec sharedInstance].isCapturing) {
        [LobiRec presentLobiPlay];
    }
}
```  

<a name="8"></a>

## 安裝程式 - 通知處理

Lobi Rec在下列事件發生時將發出通知。  
收到通知時請做適當的處理。  

- `NSString *const KLVDryingUpInStorageNotification;`  
當儲存遊戲錄影檔案的剩餘空間低於200MB時，將停止錄影處理，而此通知名稱將囊括nil到userInfo裡並發出通知。    

- `NSString *const KLVMovieCreatedNotification;`  
當遊戲錄影資訊發佈到伺服器時，此通知名稱將囊括關鍵值為「url」的[http://play.lobi.co](http://play.lobi.co)之預覽網址到userInfo裡並發出通知。  

- `NSString *const KLVMovieCreatedErrorNotification;`  
當遊戲錄影資訊發佈到伺服器時發生錯誤，此通知名稱將囊括nil到userInfo裡並發出通知。

- `NSString *const KLVMovieUploadedNotification;`  
當遊戲錄影檔案發佈到伺服器時，此通知名稱將囊括nil到userInfo裡並發出通知。    

- `NSString *const KLVMovieUploadedErrorNotification;`  
當遊戲錄影檔案發佈到伺服器時發生錯誤，此通知名稱將囊括nil到userInfo裡並發出通知。  

- `NSString *const KLVDismissingPostVideoViewControllerNotification;`  
關閉影片發佈的viewController時，此通知名稱將囊括是否已處理影片發佈的資訊到userInfo裡並發出通知。  

<a name="9"></a>

## LobiSDK多語系支援

LobiSDK目前支援日文與英文的顯示。
當遊戲為純日文，而該遊戲內的LobiSDK卻僅顯示英文時，必須變更所導入之專案本身的預設語言。

如下圖所示，從TARGET的Info頁籤，將`Localization native development region`的數值設定為`Japan`，並且將`Localizations`的數值更改為`Japanese`後即可支援。

變更預設語言也無法顯示日文的LobiSDK時，請在專案內新增`InfoPlist.strings`。

![](images/chat/infoplist_string01.png)

開啟Xcode右方的公用程式，執行`InfoPlist.strings`在地化。

![](images/chat/infoplist_string02.png)

新增完畢的InfoPlist.strings將會依照各語言建立。

![](images/chat/infoplist_string03.png)

----

<a name="10"></a>

## 其他框架的安裝及導入

- [Lobi Ranking的安裝及導入(iOS)](./iOS-Implement-LobiRankingSDK-TW)  

