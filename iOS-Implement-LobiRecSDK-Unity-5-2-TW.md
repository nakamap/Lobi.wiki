# Unity Lobi Rec SDK 導入流程說明書

![](images/modularize/rec-common14.png)  

- [Unity導入準備](#1)
- [安裝步驟 - iOS Unity](#2)
	- [新增至Unity專案](#2.1)
	- [設定AudioSettings.outputSampleRate](#2.2)
	- [安裝錄影程式碼](#2.3)
	- [安裝顯示遊戲實況影片的分享畫面之程式碼](#2.4)
	- [安裝顯示影片一覽畫面之程式碼](#2.5)
	- [輸出Xcode專案](#2.6)
	- [新增至Xcode專案](#2.7)
	- [設定Other Linker Flags](#2.8)
	- [設定Info.plist](#2.9)
	- [新增LobiRec框架](#2.10)
	- [新增相依函式庫](#2.11)
- [安裝程式 - Lobi SDK初始化處理](#3)
- [安裝程式 - Lobi Rec SDK錄影處理](#4)
- [安裝程式 - 通知處理](#5)
- [LobiSDK多語系支援](#6)

----

- [其它框架的安裝及導入](#7)


## 請事先閱讀下列內容

- [Lobi Rec的功用](./About-LobiRecSDK-TW)
- [Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)   

<a name="1"></a>

## Unity 導入準備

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

## 安裝步驟 - iOS Unity

### Unitypackage的結構

- Lobi.unitypackage  
本文件包囊括了讓LobiSDK與Unity程式連動的檔案。

包含以下檔案。

- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.m
- Plugins/iOS/LobiRankingBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRankingBridge.cs
- Scripts/LobiRankingAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs

請於各框架中使用所須的程式碼。為了與LobiCore相依，請在所有框架中包含LobiCore*。

（例）使用LobiRec框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRecBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRecBridge.cs
- Scripts/LobiRecAPIBridge.cs
```

（例）使用LobiChat框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
```

（例）使用LobiRanking框架時所須的程式碼

```
- Plugins/iOS/LobiCoreCommon.h
- Plugins/iOS/LobiCoreAPICommon.h
- Plugins/iOS/LobiCoreAPICommon.m
- Plugins/iOS/LobiCoreBridge.h
- Plugins/iOS/LobiCoreBridge.m
- Plugins/iOS/LobiCoreAPIBridge.m
- Plugins/iOS/LobiRankingBridge.m
- Scripts/LobiCoreBridge.cs
- Scripts/LobiCoreAPIBridge.cs
- Scripts/LobiRankingBridge.cs
- Scripts/LobiRankingAPIBridge.cs
```


<a name="2.1"></a>

### 新增至Unity專案

與一般的文件包相同，請由`Assets->Import Package->Custom Package...`選擇`Lobi.unitypackage`以匯入專案。  

<a name="2.2"></a>

### 設定AudioSettings.outputSampleRate

請記述以下程式碼，以使應用程式啟動時得以執行`AudioSettings.outputSampleRate = 44100`。  

```csharp

public class Sample : MonoBehaviour {
	// Use this for initialization
	void Start () {
		// 使用 Lobi Rec SDK 時，務必於啟動時進行以下設定。
        #if UNITY_IOS || UNITY_IPHONE
		AudioSettings.outputSampleRate = 44100;
        #endif
	}

```


<a name="2.3"></a>

### 安裝錄影程式碼

請將下列程式碼，記述於欲開始錄影及結束錄影處。

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void StartRecoding() {
        LobiRecBridge.SetMicEnable(true);             // 開啟實況用麥克風
        LobiRecBridge.SetMicVolume(1.0f);          // 設定麥克風輸入音量
        LobiRecBridge.SetGameSoundVolume(0.2f);    // 設定遊戲輸入音量
    
        LobiRecBridge.SetLiveWipeStatus(LobiRecBridge.LiveWipeStatus.InCamera);    // 開啟實況用鏡頭
        LobiRecBridge.SetWipePositionX(100.0f);                                    // 設定自裝置左端開始的位置(non-retina)
        LobiRecBridge.SetWipePositionY(100.0f);                                    // 設定自裝置上端開始的位置(non-retina)
        LobiRecBridge.SetWipeSquareSize(100.0f);                                   // 設定子畫面的大小(non-retina)
    
        LobiRecBridge.SetCapturePerFrame(2);    // 設定每幾個畫格數錄影一次。

        LobiRecBridge.StartCapturing();         // 開始錄影
    }

    void StopRecoding() {
        LobiRecBridge.StopCapturing();          // 結束錄影
    }
}

```

<a name="2.4"></a>

### 安裝顯示遊戲實況影片的分享畫面之程式碼

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPost(){
        LobiRecBridge.PresentLobiPost(
            "sample title",          // 設定影片標題。
            "sample description",    // 設定影片資訊。
            123,                     // 設定遊戲得分等項目。
            "Category"               // 設定與得分綁定的類別。
        );
    }
}

```

> **NOTE**  
> 有關類別的詳細資訊請參閱開發人員專屬頁面。

<a name="2.5"></a>

### 安裝顯示影片一覽畫面之程式碼

```csharp

using Kayac.Lobi.SDK;
...

public class RecWrapper : object {

    void PresentLobiPlay(){
        LobiRecBridge.PresentLobiPlay();
    }
}

```

<a name="2.6"></a>

### 輸出Xcode專案

與一般的Unity專案相同，請將Xcode專案輸出。

<a name="2.7"></a>

### 新增至Xcode專案

#### 新增LobiCore框架

於LobiSDK使用聊天、錄影、排名等各項功能時，必須要有LobiCore框架。
將LobiCore.framework、LobiCore.bundle自檔案系統拖曳至Xcode專案中以做新增。

![](images/modularize/common01.png)  

<a name="2.8"></a>
 
### 設定Other Linker Flags 

設定TARGETS -> 若Build Settings的Other Linker Flags中沒有`-ObjC`，請新增此程式碼。

![](images/modularize/common02.png)  

<a name="2.9"></a>

### 設定Info.plist
 
為連結帳號至Lobi主要應用程式及建立應用程式間的連動性，需設定URL配置。
請以`nakamapapp-<Client ID>`的形式，登錄URL配置。  
關於如何取得Client ID，請參照[Lobi SDK的導入前置流程](./iOS-Introduction-LobiSDK-TW)。  

![](images/modularize/common03.png)  


<a name="2.10"></a>

### 新增LobiRec框架

將LobiRec.framework、LobiRec.bundle自檔案系統拖曳至Xcode專案中以做新增。

![](images/modularize/rec-common02.png)  


<a name="2.11"></a>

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

為取得Unity的ViewController，以及進行Lobi SDK初始化，請對`Classes/UnityAppController.mm`進行以下修正。


```objectivec

#import "UnityAppController.h"
#import "iPhone_Sensors.h"

...

// 匯入Lobi專用的標頭
#import <LobiCore/LobiCore.h>
#include "../Libraries/LobiCoreBridge.h"
// 僅於使用錄影功能時需要
#include "../Libraries/LobiRecBridge.h"

... 

- (BOOL)application:(UIApplication*)application didFinishLaunchingWithOptions:(NSDictionary*)launchOptions
{
    // 取得Unity的ViewController
    LobiCore_set_root_view_controller_func(UnityGetGLViewController);

    // 取得UnityPause函數
    LobiRec_set_unity_pause_func(UnityPause);

    // 執行初始化
    [LobiCore setupClientId:@"<Client ID>"
            accountBaseName:@"<預設的使用者名稱>"];
}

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

- `clientID` (必備)  
請指定由開發人員專屬頁面([http://developer.lobi.co](http://developer.lobi.co))所取得的ID。

- `accountBaseName` (必備)  
註冊LobiSDK時所使用的預設使用者名稱。  
當使用者名稱重複時。將會自動變更為不同的使用者名稱。 
例如，當`accountBaseName`取名為「勇者」時，使用者名稱將會變更為「勇者1」、「勇者2」、「勇者3」...以此類推。
製作的應用程式存有帳號概念時，建議將該帳號名稱取為`accountBaseName`。
若應用程式並無帳號概念，也可以輸入固定值。 

#### ※LobiSDK的初始化設定必須在以下事件發生前執行完畢。  

- 使用LobiAPI Class，並使用API
- 顯示LobiCore / LobiRec / LobiRanking所提供的畫面，以及使用其功能

<a name="4"></a>

## 安裝程式 - Lobi Rec SDK錄影處理

為了擷取影片，請於`Classes/Unity/GlesHelper.mm`插入**LobiRec**的處理

- `setCurrentContext:withGLView:` 函式
- `createFramebuffer:` 函式
- `activeFramebufferCallback` 屬性
- `isCapturing` 屬性
- `appendFrame:` 函式
- `prepareFrame` 函式

進行以上的插入處理。

```objectivec

#include <OpenGLES/ES1/gl.h>
#include <OpenGLES/ES1/glext.h>
#include <OpenGLES/ES2/glext.h>

#include <stdio.h>

#include "GlesHelper.h"
#include "EAGLContextHelper.h"

#include "iPhone_Profiler.h"

// 匯入Lobi專用的標頭
#import "iPhone_View.h"
#import <LobiRec/LobiRec.h>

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

    // 設定內容及框緩衝區
    [LobiRec setCurrentContext:surface->context withGLView:UnityGetGLView()];
    [LobiRec createFramebuffer:surface->systemFB];
    [LobiRec sharedInstance].activeFramebufferCallback = ^(GLuint activeFramebuffer){
        gDefaultFBO = activeFramebuffer;
    };
}

...

void PreparePresentRenderingSurface(UnityRenderingSurface* surface, EAGLContext* mainContext)
{
    // 取得是否正在錄影的資訊
    BOOL isCapturing = [LobiRec sharedInstance].isCapturing;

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
    // 新增錄影框架
    else {
        [LobiRec appendFrame:surface->systemFB];
    }
    
#if GL_EXT_discard_framebuffer
	// if(_supportsDiscard)
    if(!isCapturing && _supportsDiscard)    // 將「是否正在錄影的資訊」新增至條件內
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
    // 準備錄影框架
    [LobiRec prepareFrame];
}

...

```

<a name="6"></a>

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

<a name="7"></a>

## 其他框架的安裝及導入

- [Lobi Ranking的安裝及導入(iOS)](./iOS-Implement-LobiRankingSDK-Unity-TW) 
